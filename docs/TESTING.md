# Automated tests

translate5 has two test runs:

| Run | When | Content | Target time |
|---|---|---|---|
| Fast test stage | automatically on every pull request | unit + integration tests | under 10 minutes |
| Full test run | custom pipeline `test`, started manually | all tests, including the API tests with all services | under 30 minutes |

Write a new test as a unit or integration test whenever possible, so that it runs on every pull request
and keeps the full test run short (see [Writing fast tests](#writing-fast-tests)).

## Rules for new tests

These rules apply to everyone adding or changing tests, including coding agents. Follow them in this order
and take the first test type that can show the behaviour:

1. **Unit test** (`testcases/Unit`, `Plugins/*/tests/Unit`): for logic that can run without a DB, e.g. parsers,
   converters, validators, value objects, and services whose dependencies can be mocked. Extend
   `UnitTestAbstract`, or `MockedTaskTestAbstract` for code that needs a task object.
2. **Integration test** (`testcases/Integration`, `Plugins/*/tests/Integration`): for code that reads or writes
   the DB, e.g. repositories, models, operations, workers called directly. Create the preconditions with the
   fixtures in `MittagQI\Translate5\Test\Fixtures` (customers, users, tasks, files, segments, jobs, language
   resources), never with an import.
3. **API test** (`testcases/editorAPI`, `Plugins/*/tests`): only when the HTTP endpoint, the import, the workers
   running in the instance or a real service are what is tested. Then:
   - **It tests the import** (a file format, an import option, an import worker, the import result): add the
     assertions to the existing import test of that format if there is one, otherwise create an import test with
     `protected static bool $isImportTest = true;`.
   - **It needs a task only as starting point:** declare `protected static bool $importFromSnapshot = true;`,
     create the snapshot with `t5 test:snapshot <TestClass>` and commit the `snapshots/` folder together with
     the test (see [Writing a new API test with snapshots](#writing-a-new-api-test-with-snapshots)).
   - **Only if the setup is not supported by snapshots** (language resources, term collections, pretranslation,
     analysis, several target languages, data outside the task such as the statistics): import for real, and
     say in the class doc block why snapshots are not used.

Before calling a test done:

- **Run it the way the pipeline does:** run unit and integration tests with
  `build-tools/fast-tests/fast-tests.sh` (or in the php container of a test instance), never with the PHPUnit
  of the host. Run API tests on a test instance with `t5 test:run <TestClass>`, and a snapshot-based class
  also once with `t5 test:run --real-import <TestClass>`: both must pass.
- **Check the cost:** a unit or integration test class should take well under a second, an API test class
  well under a minute (see the duration printed at the end of the run). A slower API test class needs a
  reason.
- **Keep classes independent:** no class may rely on data or state left by another one (see
  [Test shards](#test-shards)).
- **Changed the import result?** When a change to a parser, an import worker or the import defaults changes
  what an import produces, refresh the snapshots of the classes using that input format with
  `t5 test:snapshot` (`t5 test:list-import-tests` lists them) and commit them with the change.

## Fast test stage

The step "Unit + integration tests" in the pull request pipeline runs the suites `unit` and `integration`
of `application/modules/editor/testcases/fast-test-suites.xml`:

- `Unit`: `testcases/Unit` and `Plugins/*/tests/Unit`
- `Integration`: `testcases/Integration` and `Plugins/*/tests/Integration`

It runs on a fresh DB that only has the schema, without apache and without any service
(Okapi, t5memory, TermTagger, LanguageTool, ...). Tests that need a configured service use the
`RequiresServiceTrait` and are skipped in this stage.

### Running the fast tests locally

`build-tools/fast-tests/fast-tests.sh` runs exactly the same script as the pipeline in an isolated
docker compose project. The project name comes from the path of the checkout, so it never shares
containers, volumes or ports with your development stack or with other checkouts.

```bash
build-tools/fast-tests/fast-tests.sh                        # install + run all fast tests
build-tools/fast-tests/fast-tests.sh --testsuite unit       # install + run with phpunit arguments
build-tools/fast-tests/fast-tests.sh rerun --filter FooTest # run again without composer / DB install
build-tools/fast-tests/fast-tests.sh shell                  # bash in the php container
build-tools/fast-tests/fast-tests.sh down                   # remove containers and volumes
```

The script writes its own `application/config/installation.ini`, and it refuses to overwrite one it did not
create. So use it in a separate checkout or worktree, not in the checkout of your development instance.

## Full test run

The custom pipeline `test` runs all tests in 4 parallel steps ("Tests 1/4" to "Tests 4/4").
Each step starts its own instance with all services, using the scripts of the docker repository,
and runs a quarter of the test classes (`build-tools/full-tests/bitbucket-shard.sh`).

- **Docker repository branch:** the steps use the docker repository branch with the same name as the
  tested branch, if there is one, otherwise `main`. This works the same way as the submodule branches.
- **Pipeline variables:**
  - `SPECIFIC_TEST_OR_SUITE` runs one test or suite, unsharded, in step 1; steps 2–4 end immediately.
  - `GIT_BRANCH_FALLBACK`, `PHPSTAN` and `MASTER_TESTS` work as before.
- **Reports:**
  - A step with failed or broken tests posts them to Slack and to the PR, marked with its shard. Successful
    steps post nothing.
  - When all steps are done, step 1 posts one summary of the whole run (result, duration and test counts of
    each step) to Slack and to the PR (`build-tools/full-tests/pipeline-summary.sh` in its after-script).
    The repository variable `BITBUCKET_TOKEN` needs the scopes to read pipelines and to write pull requests.
  - Bitbucket merges the JUnit reports of all steps in the "Tests" tab.
  - The artifacts of each step contain `data/test-reports/` with the JUnit report and the class
    durations of that shard, and `data/logs/`.

### Test shards

The test classes are split by `MittagQI\Translate5\Test\TestShard`:

- **Assignment by class:** a class is always run as a whole in one shard, so its tests keep running in
  their order and share their import.
- **Balancing:** the classes are balanced by their measured duration from
  `application/modules/editor/testcases/class-durations.csv`.
- **Unit and integration tests:** they always run in shard 1 (namespace part `Unit` or `Integration`). They
  take about a minute altogether and run in the fast test stage of every pull request anyway.
- **Unknown classes:** API test classes that are not in that file yet are assigned by a hash of their name.
- **Other shards:** the classes of the other shards are removed from the test suite before the run, so they
  are neither run nor reported as skipped.
- **No dependencies between classes:** the shards run on separate instances, so a test class must never
  rely on data or state left by another test class. Classes that only work in a certain order fail randomly.

A shard can also be run locally on a development instance:

```bash
t5 test:apprun --shard 2/4
TEST_SHARD=2/4 t5 test:apprun
```

### Updating the class durations

The `ClassDurationListener` (configured in `testcases/phpunit.xml`) writes the duration of every test
class to `data/test-reports/class-durations[-shardN].csv`, except classes whose tests were all skipped (e.g.
because of missing configs). At the end of each run it also prints the 30 slowest classes.

Update `class-durations.csv` in the PrivatePlugins repository (`testcases` is a link into it):

- when many new or much slower test classes were added;
- when the steps of a full test run differ by more than a few minutes.

To update it, combine the files from the artifacts of the 4 steps, keeping the longest duration of each class
(a class can appear in several files, e.g. when it was not in the file yet).

```bash
{ echo 'class,seconds,tests'
  awk -F, 'FNR > 1 && (!($1 in s) || $2 + 0 > s[$1] + 0) { s[$1] = $2; t[$1] = $3 }
      END { for (c in s) print c "," s[c] "," t[c] }' shard*/class-durations-shard*.csv \
  | sort -t, -k2,2 -g -r
} > application/modules/editor/testcases/class-durations.csv
```

## Writing fast tests

1. **Choose the cheapest test type.**

   | Test type | Base class | DB | Services | Where | Runs in |
   |---|---|---|---|---|---|
   | Unit test | `UnitTestAbstract`, or `MockedTaskTestAbstract` for code that needs a task | — | — | `testcases/Unit`, `Plugins/*/tests/Unit` | fast stage, full run |
   | Integration test | `PHPUnit\Framework\TestCase` with the fixtures | test DB, data from `MittagQI\Translate5\Test\Fixtures\*` | — | `testcases/Integration`, `Plugins/*/tests/Integration` | fast stage, full run |
   | API test | `ImportTestAbstract` / `JsonTestAbstract` | full | all | `testcases/editorAPI`, `Plugins/*/tests` | full run only |

   API tests are by far the most expensive: most of their time is spent on importing tasks and
   language resources in `setUpBeforeClass` and on cleaning up afterwards, not in the test methods.
   An API test is only needed when the HTTP endpoints, the workers or the services themselves are under test.

2. **Create data with fixtures instead of imports.** The fixtures create customers, users, tasks, files,
   segments, jobs and language resources directly in the DB within milliseconds. Use them for the
   preconditions; an import is only needed when the import itself is under test.

3. **Use task snapshots for API tests that do not test the import.** See
   [Task snapshots and import tests](#task-snapshots-and-import-tests).

4. **Keep API tests cheap.**
   - Import once per class in `setupImport()`, and put tests that share an import into the same class
     instead of importing the same files in several classes.
   - Use the smallest import file that shows the behaviour.
   - Never wait with `sleep()`: use `DbHelper::waitForWorkers()`, `Helper::waitForTaskState()` and the
     other `wait...` helpers. They poll every 250 ms and return as soon as the expected state is reached.
   - Only require the plugins (`$requiredPlugins`) and services the test really needs.

5. **Keep test classes independent.** A test class must set up everything it needs and clean up after
   itself. It must not depend on other classes running before it or in the same instance (see
   [Test shards](#test-shards)).

6. **Skip instead of failing when something external is missing.** For example, use `$skipIfOptionsMissing`
   or `$requiredRuntimeOptions` for API keys, and the `RequiresServiceTrait` for services. Tests that cause
   costs at external providers should only run in the master test run: check `ApiTestAbstract::isMasterTest()`, which is enabled by the
   pipeline variable `MASTER_TESTS`.

7. **Check the duration.** After a full test run, check the list of the slowest classes at the end of the
   log. A new class that takes more than a minute should be split, use fixtures or a task snapshot, or share
   its import with an existing class.

## Task snapshots and import tests

Most API test classes need an imported task only as starting point for testing editing, workflows,
statistics, exports, etc. Instead of running the import again for every class, such a class can restore its
tasks from **task snapshots**: the stored result of a real import (the DB rows of the task and its data
directory). A restore takes about a second instead of the 10–60 s of an import.

The import itself is tested by the **import tests**, which always import for real.

### Which kind of test class?

| The class tests ... | Declare | The tasks are ... |
|---|---|---|
| the import: a file format, an import option, an import worker, an import/export round trip, the qualities or statistics directly after the import | `protected static bool $isImportTest = true;` | always imported for real |
| something else and imports a single task without language resources, term collections (also none created from a TBX in the import package), pretranslation/analysis and with one target language | `protected static bool $importFromSnapshot = true;` | restored from snapshots |
| something else with an unsupported import setup | nothing | imported for real |

- **Unsupported setups fail:** a class declaring `$importFromSnapshot` with an unsupported setup (or together
  with `$isImportTest`) fails in its setup with a message naming the reason.
- **Move import assertions:** when converting a class to snapshots, move its assertions on the direct import
  result to an import test for the same input. Every input format used with snapshots must have an import test.
  If the class is the only one checking that input and can't use snapshots anyway (like
  `BasicSegmentEditingTest`, whose import package contains a TBX), mark it as import test instead of adding a
  second class that imports the same files.
- **Data outside the task:** a snapshot contains only the DB rows and the data directory of the task. Classes
  that check data stored elsewhere, e.g. the segment statistics in SQLite or ClickHouse
  (`StatisticsAggregateTest`, `KpiTest`), can't use snapshots.
- **Listing:** `t5 test:list-import-tests` lists the import tests with their import files and the classes
  using snapshots, including subclasses inheriting the declaration.
- **Subclasses** inherit `$importFromSnapshot` and need their own snapshot (their test data folder has the
  name of the subclass), or declare `$importFromSnapshot = false`.

### Writing a new API test with snapshots

1. Create the class with its test data folder (`testcases/editorAPI/<TestClass>/`) and import the task in
   `setupImport()` as usual, with the smallest file that shows the behaviour:

   ```php
   class Translate1234Test extends ImportTestAbstract
   {
       protected static bool $importFromSnapshot = true;

       protected static function setupImport(Config $config): void
       {
           $config
               ->addTask('de', 'en')
               ->addUploadFolder('testfiles');
       }

       public function testSomething(): void
       {
           // works on the restored task like on an imported one: static::api()->getTask(), ...
       }
   }
   ```

2. Make sure an import test covers the input format. If the class checks the direct import result, move
   these assertions to the import test.
3. Create the snapshot on a test instance: `t5 test:snapshot Translate1234Test`. It writes
   `Translate1234Test/snapshots/task-0.t5snapshot` (one file per task).
4. Run the class from the snapshot and with `--real-import`, then commit the class, its test data and the
   snapshot together.

If `t5 test:snapshot` or the class setup rejects the import setup, remove `$importFromSnapshot` and import for
real (see the table above).

### Creating and refreshing snapshots

The snapshots are stored next to the test data of the class, `<TestClass>/snapshots/task-<n>.t5snapshot`,
and are committed with it. Create or refresh them on a test instance with the plugins of the test run active:

```bash
t5 test:snapshot T5connectTest TrackChangesTest        # test classes in editorAPI
t5 test:snapshot application/modules/editor/Plugins/Foo/tests/FooTest.php
```

- **How it works:** the command imports the tasks of the classes for real, writes their snapshots after the
  import (before the users are assigned) and skips the test methods. It fails when the run of a class fails,
  and removes the snapshots of tasks the class no longer imports.
- **Size:** it warns when a snapshot is bigger than 1 MB; use smaller import files then.
- **Rejected imports:** it fails for a class that doesn't opt in or uses an unsupported setup, and when the
  import created a term collection (e.g. from a TBX in the import package); remove `$importFromSnapshot` then.
- **When to refresh:** whenever the import result changes, e.g. after changing a file parser, an import
  worker or the import defaults. Otherwise the snapshot-based tests keep testing the old import result.

### Outdated snapshots and real-import mode

- **Fingerprint:** each snapshot stores a fingerprint of its import input: the uploaded files, the task
  properties and the task configs of the import. When it differs, the run summary names the changed input.
- **DB schema:** the tables of a snapshot must still have the same columns, and every table with rows in the
  snapshot must exist. After a DB update changing or removing one of them, the snapshot is outdated.
- **Not checked:** the active plugins, the code of the import and the instance and customer configuration
  (e.g. `runtimeOptions.import.initialTaskUsageMode`). The snapshots are recorded and restored on test
  instances set up the same way, and the configuration changes during a test run. The real imports of the
  import tests and of the master test run show when the import result changed.
- **Instance values:** the restored task gets the customer of the test (the default customer if the test
  gives none, like a real import), the task name and the order date of the import request.
- **Fallback:** if the snapshot is missing, outdated or cannot be restored, the task is imported for real
  instead. The test is then slower, but never wrong. At the end of the run, a summary lists these snapshots
  with the `t5 test:snapshot` command to refresh them.
- **Real-import mode:** `--real-import` on the test commands, or `TEST_REAL_IMPORT=1`, ignores all
  snapshots. The **master test run always imports for real**, so every snapshot-based class is regularly
  checked against the real import result.
- **Restore correctness:** `ImportSnapshotCompareTest` checks that a restored task equals the imported task
  (DB rows, task and segments via API, export). Extend it when a new kind of import data is added.
