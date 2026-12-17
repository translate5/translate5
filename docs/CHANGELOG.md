# Change Log

All notable changes to translate5 will be documented here.

For a reference to the issue keys see http://jira.translate5.net

Missing Versions are merged into in the next upper versions, so no extra section is needed.

We follow semantic versioning MAJOR.MINOR.PATCH, with the following definition:
- MAJOR version change with backwards incompatible changes in API and big/very important UI changes
- MINOR version change: New features and smaller UI / Usability changes (pointed to in important release notes)
- PATCH version change: Only bug fixes and small enhancements

All bugfix and feature updates are (downwards) compatible! If not, this is a major update and it is listed in the important release notes.
r.



 saving a segment.


r pair intact.



## [7.48.5] - 2026-12-17

### Important Notes:
 


### Bugfixes
**[TRANSLATE-6026](https://jira.translate5.net/browse/TRANSLATE-6026): Search & Replace (editor) - Search & Replace: JS error when opening a segment after the search window was closed** <br>
Fixed an issue that could prevent a segment from opening for editing after you closed Search & Replace.

**[TRANSLATE-6024](https://jira.translate5.net/browse/TRANSLATE-6024): Workflows - Editor crashes on initial workflow step filter for a step outside the step chain** <br>
Tasks assigned to a step outside the workflow sequence now open correctly and start with the segment list filtered to that step when initial filtering is enabled.

**[TRANSLATE-6023](https://jira.translate5.net/browse/TRANSLATE-6023): VisualReview / VisualTranslation - VisualReview: zoom and show/hide visual shortcuts cause an error in tasks without visual** <br>
VisualReview’s zoom and show/hide shortcuts no longer cause errors in tasks without a visual preview, and the menu and toolbar now stay in sync when you show or hide the preview.

**[TRANSLATE-6022](https://jira.translate5.net/browse/TRANSLATE-6022): SpellCheck (LanguageTool integration) - SpellCheck: "Ignore error" in the context menu fails with "Not found" for errors of a not yet saved segment** <br>
SpellCheck’s “Ignore error” and “Ignore all errors of this kind” options become available after you save the segment containing the newly flagged error.

**[TRANSLATE-6021](https://jira.translate5.net/browse/TRANSLATE-6021): Editor general - Editor: CKEditor error "reading _source" in scrollToTheSelection after deleting a selection** <br>
Fixed an editor error that could occur when a browser extension sent keystrokes to a task you had already closed.

**[TRANSLATE-6017](https://jira.translate5.net/browse/TRANSLATE-6017): LanguageResources - Opening and leaving a task quickly fails in the language resources panel** <br>
You can now leave or switch tasks while language resources are loading without triggering an error or seeing the previous task’s language resources panel.


## [7.48.4] - 2026-12-16

### Important Notes:
 


### Bugfixes
**[TRANSLATE-6011](https://jira.translate5.net/browse/TRANSLATE-6011): Comments - Comment navigation tooltip error after leaving the task** <br>
Fixed an error that could occur when leaving a task just before a comment tooltip appeared.

**[TRANSLATE-6001](https://jira.translate5.net/browse/TRANSLATE-6001): SpellCheck (LanguageTool integration) - SpellCheck / editor: manual spell check pollutes undo history, async modifier run id race, nested spell check highlights** <br>
Running a manual spell check with Shift+F7 now preserves your undo and redo history and shows the results even if you move the cursor without editing. Repeating the check refreshes spelling highlights while keeping term highlights intact. Spelling errors are highlighted on the correct words around line breaks, emojis, leading spaces, tags, and tracked deletions. Applying a suggestion replaces the highlighted word even after you type before it. The spell check button now shows the correct shortcut, Shift+F7.

**[TRANSLATE-5994](https://jira.translate5.net/browse/TRANSLATE-5994): Editor general - Repetition editor: saving state shared by all segment savings** <br>
If a segment fails to save, its repetitions show their previous text and are editable again. When several segments are saved at the same time, each segment’s repetitions are processed only after that segment saves successfully.


## [7.48.3] - 2026-12-15

### Important Notes:
#### [TRANSLATE-5992](https://jira.translate5.net/browse/TRANSLATE-5992)
This update requires the latest (version-2.5) docker image of translate5/frontendmessagebus
 


### Changed
**[TRANSLATE-5992](https://jira.translate5.net/browse/TRANSLATE-5992): Editor general - Repetition editor: end pending repetitions by a batch ID instead of the message order** <br>
Next-segment shortcuts now skip repetitions that are still being updated, even when several saves overlap. This requires message bus version 2.5.


### Bugfixes
**[TRANSLATE-6070](https://jira.translate5.net/browse/TRANSLATE-6070): TermPortal - TermPortal: language shown as id when opening a sub-language term from the editor with sub-languages disabled** <br>
When sub-languages are disabled, opening a term such as German (Germany) from the editor now displays the term in TermPortal with its main language selected.

**[TRANSLATE-6065](https://jira.translate5.net/browse/TRANSLATE-6065): Editor general - Length restriction: leading whitespace after a track changes deletion is not counted in the segment editor** <br>
The segment editor now counts leading spaces left by tracked deletions and refreshes the displayed length as soon as another segment in the same translation unit finishes saving.

**[TRANSLATE-6025](https://jira.translate5.net/browse/TRANSLATE-6025): TermPortal - TermPortal: JS error after deleting a term when the entry has a language not in the language list** <br>
After you delete a term, TermPortal now refreshes the language selector even if another term in the entry uses a language outside your available list.

**[TRANSLATE-6018](https://jira.translate5.net/browse/TRANSLATE-6018): Configuration - Import wizard: JS error on closing after collapsing a config group while editing** <br>
The import wizard can now close or start the import after you collapse a settings group while editing one of its values.

**[TRANSLATE-6015](https://jira.translate5.net/browse/TRANSLATE-6015): usability task overview - Task overview: removing a filter chip fails with setActive is not a function** <br>
You can now remove an active filter from the task overview after opening the menu of a column that has no filter.

**[TRANSLATE-6006](https://jira.translate5.net/browse/TRANSLATE-6006): TermPortal - TermPortal Light UI: browser page translation shows wrong terms and breaks the UI** <br>
TermPortal Light UI disables browser page translation so terms appear as stored and controls such as expanding a term keep working.

**[TRANSLATE-5993](https://jira.translate5.net/browse/TRANSLATE-5993): Editor general - Next/previous segment: wrong index when the segment grid is filtered by workflow step** <br>
The next and previous workflow shortcuts now open the correct segment when the grid is filtered by workflow step.

**[TRANSLATE-5983](https://jira.translate5.net/browse/TRANSLATE-5983): API, Hotfolder Import, Workflows - Automatic job deadline can be one day earlier than the task deadline** <br>
Automatic job deadlines now use the full time available for the task, including partial days, and match the task deadline when the job deadline setting is 100%.

**[TRANSLATE-5947](https://jira.translate5.net/browse/TRANSLATE-5947): TermPortal - TermPortal: "Cannot read properties of null (reading 'getDataIndex')" on double-click outside grid cells** <br>
Double-clicking below the last row or on the scrollbar of an editable TermPortal grid no longer causes an error.

**[TRANSLATE-5806](https://jira.translate5.net/browse/TRANSLATE-5806): Hotfolder Import, VisualReview / VisualTranslation - Visual for vtt/mp4 backend import doesnt work** <br>
7.48.3: Fixed Hotfolder imports of projects with an MP4 video and WebVTT subtitles.


## [7.48.2] - 2026-12-10

### Important Notes:
 


### Bugfixes
**[TRANSLATE-6061](https://jira.translate5.net/browse/TRANSLATE-6061): TermTagger integration - Stanza term tagging: task import fails when a segment contains an unclosed "<"** <br>
Task imports now continue when Stanza cannot tag a segment containing a < in plain text, such as a product code. The task log lists any segments skipped during term tagging.


**[TRANSLATE-6048](https://jira.translate5.net/browse/TRANSLATE-6048): Auto-QA, SpellCheck (LanguageTool integration) - Spell check errors not underlined in the segment grid after rows were rendered while a segment was open** <br>
Spelling underlines now stay visible in the segment grid when you scroll or change the quality filter while editing a segment, and reappear on that segment when you close it.


## [7.48.1] - 2026-12-09

### Important Notes:
 


### Changed
**[TRANSLATE-5714](https://jira.translate5.net/browse/TRANSLATE-5714): localization - Update Localizations EN and DE** <br>
Updated English and German wording across the translate5 interface and help pages.

**[TRANSLATE-5444](https://jira.translate5.net/browse/TRANSLATE-5444): localization - translate5 Localization: Improve Help-Page Localizations** <br>
Improved how translate5 handles translated help text and video guides.


### Bugfixes
**[TRANSLATE-6053](https://jira.translate5.net/browse/TRANSLATE-6053): Package Ex and Re-Import, TrackChanges - Package re-import: target deleted by a previous re-import is not restored when re-imported again** <br>
With Track Changes enabled, re-importing a translator package now restores previously deleted translations as insertions. For segments updated by the re-import, earlier tracked edits are resolved and the previous version remains in the segment history.

**[TRANSLATE-6009](https://jira.translate5.net/browse/TRANSLATE-6009): Content Protection - Content protection: t5memory requests fail when protected content contains a double quote** <br>
t5memory now handles protected content with double quotation marks or ampersands when finding matches, saving translations and importing TMX files.

**[TRANSLATE-6008](https://jira.translate5.net/browse/TRANSLATE-6008): Main back-end mechanisms (Worker, Logging, etc.), TermTagger integration - Segment processing workers on small tasks can be deleted by a sibling worker, terms stay untagged on import** <br>
Fixed an import issue that could leave terms untagged in small tasks, particularly when importing several tasks at once.

**[TRANSLATE-6004](https://jira.translate5.net/browse/TRANSLATE-6004): Editor general - OpenAI prompt management shows empty prompts in release builds** <br>
OpenAI prompt management, RAG-based prompting and the training window now show the saved prompt details, including messages and language pairs.

**[TRANSLATE-5991](https://jira.translate5.net/browse/TRANSLATE-5991): Editor general, TrackChanges - TrackChanges: paired tag in own insertion shifts the following automatically deleted paired tags** <br>
Track Changes now marks subsequent tags as deleted at the correct positions when the same edit removes a matching tag from text you just inserted.

**[TRANSLATE-5990](https://jira.translate5.net/browse/TRANSLATE-5990): Editor general - Editor: caret one position too far after deleting a selection with its paired tag in front** <br>
The cursor now stays at the correct position when deleting a selection also removes a matching tag before it.

**[TRANSLATE-5977](https://jira.translate5.net/browse/TRANSLATE-5977): Editor general, TrackChanges - TrackChanges: automatically deleted paired tag is placed one position too far** <br>
Track Changes now marks matching tags as deleted at their original positions when a selection removes tags from multiple pairs.

**[TRANSLATE-5976](https://jira.translate5.net/browse/TRANSLATE-5976): Editor general - Editor: Backspace / Delete on a selection next to a tag deletes only the tag** <br>
Backspace and Delete now remove the selected content correctly when the selection starts at or next to a tag.

**[TRANSLATE-5972](https://jira.translate5.net/browse/TRANSLATE-5972): Editor general - Editor: "records is not iterable" error when loading segments fails with an inconsistency quality filter active** <br>
Fixed an additional editor error that occurred when segments failed to load with the Inconsistent source or Inconsistent target filter active.

**[TRANSLATE-5971](https://jira.translate5.net/browse/TRANSLATE-5971): Search & Replace (editor) - Search & Replace: JS error when "find next" is clicked quickly in a non editable column** <br>
Fixed an error in Search & Replace when clicking Find next rapidly while searching a read-only column or locked segments.

**[TRANSLATE-5970](https://jira.translate5.net/browse/TRANSLATE-5970): Editor general - Editor: JS error "this.getSegmentGrid() is undefined" when the task is left while typing in a segment** <br>
Fixed an error when leaving a task while editing a segment, including when job access is revoked. The next task opens without a warning to save the previous segment.

**[TRANSLATE-5950](https://jira.translate5.net/browse/TRANSLATE-5950): Import/Export, User Management - Give editor the possibility to download translator package** <br>
The new Offline User role lets editors download and re-import translator packages for open jobs in the current workflow step. Job coordinators now also need this role for package access, and editors who lack package permissions can no longer re-import packages through the API.

**[TRANSLATE-5749](https://jira.translate5.net/browse/TRANSLATE-5749): Editor general - Wrong Character length count for ContentProtection elements** <br>
Character limits now count quotation marks, ampersands and angle brackets in protected content correctly. Re-import affected tasks to correct their counts.


## [7.48.0] - 2026-12-02

### Important Notes:
 


### Added
**[TRANSLATE-5904](https://jira.translate5.net/browse/TRANSLATE-5904): translate5 AI - Claude (Anthropic) as additional AI language resource** <br>
You can now use Anthropic’s Claude for pretranslation, machine translation in the editor, InstantTranslate, and translation quality estimation. Administrators can configure access system-wide or per client.

**[TRANSLATE-5280](https://jira.translate5.net/browse/TRANSLATE-5280): translate5 AI - Automated post-editing** <br>
MQM-based quality estimation can now automatically apply suggested corrections to editable translations in batches that fall below a quality threshold, reassess them for up to three correction passes, and keep the version with the strongest lowest segment score. Corrections appear as tracked changes when TrackChanges is enabled, and automatic post-editing also works for InstantTranslate file translations.


### Changed
**[TRANSLATE-5843](https://jira.translate5.net/browse/TRANSLATE-5843): TermTagger integration - TermTagger: recognise terms that contain protected content (number tags)** <br>
translate5 now recognises and highlights terms that contain protected numbers, dates, or codes. Protected content that overlaps a matched term becomes plain text permanently.

**[TRANSLATE-5815](https://jira.translate5.net/browse/TRANSLATE-5815): InstantTranslate - Introduce new InstantTranslate API endpoint** <br>
InstantTranslate API v2 lets integrations list the clients and language resources they can access and choose which client and resource to use for each translation request.

**[TRANSLATE-5527](https://jira.translate5.net/browse/TRANSLATE-5527): VisualReview / VisualTranslation - Visual: Improve visual exchange by enabling a vector-only conversion for a PDF-upload in a certain workflow-step** <br>
Administrators can use {{vectorizeImportedOrExchangedPdf}} to enable vector conversion for PDF visuals uploaded or replaced at selected workflow steps.

**[TRANSLATE-5526](https://jira.translate5.net/browse/TRANSLATE-5526): Configuration - Workflow-Step variants of configurations** <br>
Administrators can give supported settings different values at different workflow steps, system-wide or per client.


### Bugfixes
**[TRANSLATE-6007](https://jira.translate5.net/browse/TRANSLATE-6007): Content Protection - Content protection produces ill-formed TMX when a rule matches entity-encoded markup around a number** <br>
Fixed a content protection issue that could cause TMX imports and t5memory conversions to fail when protected numbers were surrounded by escaped tags.

**[TRANSLATE-6003](https://jira.translate5.net/browse/TRANSLATE-6003): Editor general - Plugin texts in the user interface sometimes stay untranslated ("#UT#" prefix)** <br>
Plugin labels, including those on the Analysis tab, now appear in the selected interface language when the page opens.

**[TRANSLATE-5969](https://jira.translate5.net/browse/TRANSLATE-5969): VisualReview / VisualTranslation - VisualReview: annotation without xpath breaks loading the visual** <br>
Visual Review now loads even when an annotation cannot be placed on the page. You can still find the affected annotation in the annotations panel.

**[TRANSLATE-5965](https://jira.translate5.net/browse/TRANSLATE-5965): Client management - Client overview: JS error "reading 'save'" when pressing Enter in the client grid filter field** <br>
Pressing Enter in a client list filter now works without triggering a save or showing an error.

**[TRANSLATE-5964](https://jira.translate5.net/browse/TRANSLATE-5964): VisualReview / VisualTranslation - VisualReview: JS error "reading 'removeEventListener'" when hiding the split view after a pivot toggle** <br>
In Visual Review, synchronized scrolling continues to work after you switch the pivot view, and you can close the split view without an error.

**[TRANSLATE-5922](https://jira.translate5.net/browse/TRANSLATE-5922): t5memory - t5memory: TMX import with framing tag stripping also strips and merges the existing memory content** <br>
When you import a TMX file into t5memory with “Strip framing tags” enabled, the option applies only to the uploaded file and preserves existing entries that differ by their framing tags.

**[TRANSLATE-5866](https://jira.translate5.net/browse/TRANSLATE-5866): Editor general - Allow hex color code to be pasted in colour picker** <br>
Paste a hex code into the colour picker to reuse an exact colour. The palette and sliders update automatically.

**[TRANSLATE-5751](https://jira.translate5.net/browse/TRANSLATE-5751): Workflows - unwanted markup in text for email "Task finsished"** <br>
Task completion emails for review now display changed text without stray formatting code.

**[TRANSLATE-5551](https://jira.translate5.net/browse/TRANSLATE-5551): User Management, Workflows - InstantTranslate users selectable for job assignment** <br>
7.48.0: Instances set up in an editor only scenario could not add new users due that feature. This is fixed now.
7.47.0: Job assignment now lists only users who can access and edit tasks, so jobs cannot be assigned to users who cannot work on them.

**[TRANSLATE-4785](https://jira.translate5.net/browse/TRANSLATE-4785): Auto-QA, Content Protection - Different error category for content protection errors / user decides, what protection tag to remove** <br>
AutoQA now reports missing content protection tags separately. When you intentionally omit a tag, you can confirm the omission and choose the matching source tag if several are possible.


## [7.47.6] - 2026-12-01

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5988](https://jira.translate5.net/browse/TRANSLATE-5988): Editor general - Shortcuts in editor not working for repetitions** <br>
Save-and-navigate shortcuts (e.g. CTRL+ENTER) and buttons now skip repetitions being updated by the save and open the next eligible segment in the chosen direction.

**[TRANSLATE-5967](https://jira.translate5.net/browse/TRANSLATE-5967): VisualReview / VisualTranslation - VisualReview: segment mapping fails with "Invalid JSON" (HTTP 414) for visuals with many pages** <br>
VisualReview now keeps segments in very long documents linked to their corresponding rows in the editor grid.

**[TRANSLATE-5966](https://jira.translate5.net/browse/TRANSLATE-5966): PlunetConnector - Plugin PlunetConnector: Plunet V11 Translate5 does not show up in Plunets CAT-Tools list any more** <br>
translate5 is available again in the CAT tool list for quotes, orders, and jobs in Plunet 11.

**[TRANSLATE-5963](https://jira.translate5.net/browse/TRANSLATE-5963): Search & Replace (editor) - Search & Replace: JS error "reading 'start'" on replace after the hit count in the segment decreased** <br>
You can now continue replacing matches one at a time in the same segment, even if you start with the last match.


**[TRANSLATE-5956](https://jira.translate5.net/browse/TRANSLATE-5956): InstantTranslate - InstantTranslate: JS error "reading 'get'" after leaving a task** <br>
Fixed an InstantTranslate error that could occur when closing or finishing a task on a slow connection.


**[TRANSLATE-5955](https://jira.translate5.net/browse/TRANSLATE-5955): VisualReview / VisualTranslation - VisualReview: JS error "Editor.data.task.get is not a function" when segments are processed while the task is being opened** <br>
VisualReview now opens correctly from a task link even if another user or browser tab updates segments while the task loads.


**[TRANSLATE-5954](https://jira.translate5.net/browse/TRANSLATE-5954): SpellCheck (LanguageTool integration) - SpellCheck: JS error "reading 'set'" in spell check window after a task was left and opened again** <br>
The spell check window now shows spelling errors and suggestions correctly when you reopen a task or switch to another one.


**[TRANSLATE-5953](https://jira.translate5.net/browse/TRANSLATE-5953): Editor general - Editor: JS error "reading 'setHidden'" in help button when the task is left before the help content is loaded** <br>
Fixed an editor error that could occur if you left or reopened a task while its help content was still loading.


**[TRANSLATE-5952](https://jira.translate5.net/browse/TRANSLATE-5952): Search & Replace (editor) - Search & Replace: JS error "reading 'node'" when marking hits in Turkish text with capital İ** <br>
Search & Replace now highlights matches correctly in text containing the Turkish dotted capital İ when Match case is off.


**[TRANSLATE-5942](https://jira.translate5.net/browse/TRANSLATE-5942): SpellCheck (LanguageTool integration) - SpellCheck: JS error for Chinese/Japanese/Korean spell check and stale SpellChecker components after leaving the task** <br>
Manual spell check now works for Chinese, Japanese, and Korean target text. The spell check window and menu close when you leave a task.


**[TRANSLATE-5937](https://jira.translate5.net/browse/TRANSLATE-5937): Editor general - Segment grid: JS error on fast arrow key navigation over not yet loaded segments** <br>
When you hold down an arrow key in the segment grid, navigation now pauses while more segments load and resumes when they’re ready.


**[TRANSLATE-5921](https://jira.translate5.net/browse/TRANSLATE-5921): Editor general - Show processing steps in the task progress tooltip** <br>
Hover over a task’s progress to see which import or processing steps are waiting, running, complete, or failed, along with elapsed time and progress where available.


**[TRANSLATE-5809](https://jira.translate5.net/browse/TRANSLATE-5809): Editor general - CTRL+Enter shortcut causes jumping oscillation between segments** <br>
Ctrl+Enter now moves consistently to the next eligible segment when you revisit and save a previously edited segment.



## [7.47.5] - 2026-11-26

### Important Notes:
 


### Changed
**[TRANSLATE-5995](https://jira.translate5.net/browse/TRANSLATE-5995): API - No job is created on external job-creation via API** <br>
7.47.5: translate5 now logs more details when character encoding errors prevent external connectors from creating jobs, making these failures easier to investigate - not solved yet

**[TRANSLATE-5697](https://jira.translate5.net/browse/TRANSLATE-5697): Authentication - Improve SSO secret expiration communication to the client** <br>
translate5 now tells users when an expired single sign-on key is preventing them from signing in.


### Bugfixes
**[TRANSLATE-5986](https://jira.translate5.net/browse/TRANSLATE-5986): Main back-end mechanisms (Worker, Logging, etc.), MatchAnalysis & Pretranslation - Workers run without DB metadata cache: repeated DESCRIBE queries slow down match analysis** <br>
Match analysis and other background jobs run faster by avoiding repeated database lookups.


**[TRANSLATE-5979](https://jira.translate5.net/browse/TRANSLATE-5979): Editor general - DeepL translation requests can block workers indefinitely** <br>
If DeepL stops responding, translate5 reports an error after a limited number of attempts so pre-translation can stop waiting.


**[TRANSLATE-5932](https://jira.translate5.net/browse/TRANSLATE-5932): LanguageResources - DeepL glossary sync ignores customer term process status config and does not prefer finalized terms** <br>
When syncing a customer’s glossary to DeepL, translate5 uses that customer’s term process status settings and gives finalized translations priority when several terms qualify.


**[TRANSLATE-5910](https://jira.translate5.net/browse/TRANSLATE-5910): Main back-end mechanisms (Worker, Logging, etc.), MatchAnalysis & Pretranslation - Task import cancelled after 48 hours: match analysis queued twice on import and dead worker processes stay running for 24 hours** <br>
Task imports avoid duplicate match analysis and pre-translation, apply the latest import wizard settings while analysis is still queued, and detect interrupted processing sooner.



## [7.47.4] - 2026-11-25

### Important Notes:
 


### Added
**[TRANSLATE-3361](https://jira.translate5.net/browse/TRANSLATE-3361): Main back-end mechanisms (Worker, Logging, etc.) - Speed up initial loading of translate5** <br>
7.74.4: general role out
7.47.3: Added a tool to check bundled JavaScript files
7.41.1: BETA role out build JS files for faster application loading - currently disabled must be enabled in application.ini


### Changed
**[TRANSLATE-5936](https://jira.translate5.net/browse/TRANSLATE-5936): TermTagger integration, TrackChanges - Term tagging: allow internal tags and track changes inside term tags** <br>
The editor can now highlight terms that contain inline tags, and tracked insertions and deletions remain fully visible inside highlighted terms.


**[TRANSLATE-5846](https://jira.translate5.net/browse/TRANSLATE-5846): Editor general, usability editor - Tag handling in translate5 editor** <br>
The editor now warns you immediately when you use a keyboard shortcut to insert a tag that is already in the segment.



### Bugfixes
**[TRANSLATE-5973](https://jira.translate5.net/browse/TRANSLATE-5973): VisualReview / VisualTranslation - Update ghostscript in pdfconverter** <br>
Visual pdfconverter: Fix vulnerability in ghostscript (CVE-2026-125396)

**[TRANSLATE-5960](https://jira.translate5.net/browse/TRANSLATE-5960): User Management, VisualReview / VisualTranslation - HOTFIX Show visual in PDF viewer of browser not allowed** <br>
When enabled, “Show PDF in Browser” now works for editors and is available during print approval.


**[TRANSLATE-5959](https://jira.translate5.net/browse/TRANSLATE-5959): VisualReview / VisualTranslation - HOTFIX: Reflow-Errors do not lead to generating a visual without WYSIWYG** <br>
If PDF text reflow fails, the task still imports without WYSIWYG editing and the task log records the problem.


**[TRANSLATE-5949](https://jira.translate5.net/browse/TRANSLATE-5949): Content Protection - Active input rule is created when confirmation is declined** <br>
Choosing “No” when asked to confirm a new active input rule now keeps the form open so you can continue editing or cancel without creating the rule.


**[TRANSLATE-5946](https://jira.translate5.net/browse/TRANSLATE-5946): VisualReview / VisualTranslation - VisualReview: JS error "reading 'scrollLeft'" when the split visual is reloaded before the main visual** <br>
Fixed an error that could reload the editor when the split view in Visual Review finished loading before the main view.


**[TRANSLATE-5945](https://jira.translate5.net/browse/TRANSLATE-5945): Editor general - Editor: JS error in the server error handling when a failed request returns JSON without error details** <br>
The editor now shows a general error message when a server request fails without providing details.

**[TRANSLATE-5944](https://jira.translate5.net/browse/TRANSLATE-5944): Editor general - Editor: "getVisibleGridColumns" error when the task is left while the segment grid scrolls to a segment** <br>
Fixed an error that could occur when leaving the editor while it was scrolling to a segment.

**[TRANSLATE-5943](https://jira.translate5.net/browse/TRANSLATE-5943): Editor general - Editor: JS error "mask" when the message bus connection drops after the application was left** <br>
Fixed an error that could appear if the connection for live updates dropped after you left translate5 with the browser tab still open.


**[TRANSLATE-5941](https://jira.translate5.net/browse/TRANSLATE-5941): Editor general - Editor: JS error 'isSynchronized' on message dialogs after the application was left** <br>
Messages such as session expiration notices now display correctly if the browser tab stays open after you leave translate5.


**[TRANSLATE-5940](https://jira.translate5.net/browse/TRANSLATE-5940): Editor general - Editor: JS error after failed segment save when access to the job was lost** <br>
If your access to a job is withdrawn while you save a segment, the editor now shows the access message and returns you to the task overview without a second error.


**[TRANSLATE-5939](https://jira.translate5.net/browse/TRANSLATE-5939): Editor general - Editor: segment action menu "Don't save, open previous/next segment" throws JS error and does nothing** <br>
The editor’s current segment menu now lets you jump to a segment or move to the previous or next unconfirmed editable segment without saving.


**[TRANSLATE-5934](https://jira.translate5.net/browse/TRANSLATE-5934): Editor general - Editor: "grid.headerCt" error when the task is left while a segment save is running** <br>
Fixed an error that could occur when a task closed while the editor was saving one segment before opening the next.


**[TRANSLATE-5933](https://jira.translate5.net/browse/TRANSLATE-5933): VisualReview / VisualTranslation - Visual: import fails with TypeError in SpecialChars::convertChars for HTML with big embedded images** <br>
Fixed an issue that prevented HTML files with large embedded images from being imported for Visual Review.

**[TRANSLATE-5931](https://jira.translate5.net/browse/TRANSLATE-5931): Task Management - Job save: "Cannot read properties of undefined (reading 'status')" when server answer is no valid JSON** <br>
When you save or delete a job and translate5 cannot read the server’s response, it now shows an error message.


**[TRANSLATE-5930](https://jira.translate5.net/browse/TRANSLATE-5930): TrackChanges - Track changes: deletion directly before a deletion inside a term or spellcheck mark is undone with an error** <br>
Track Changes now correctly records a character deletion immediately before previously deleted text within a highlighted term or spelling error.


**[TRANSLATE-5928](https://jira.translate5.net/browse/TRANSLATE-5928): TM Maintenance - TM Maintenance: search crashes and reloads the page ("Cannot read properties of null (reading 'replace')")** <br>
TM Maintenance now lists translation memory entries when you search with empty text fields, without reloading the page.


**[TRANSLATE-5924](https://jira.translate5.net/browse/TRANSLATE-5924): Editor general - Editor: "document-selection-wrong-position" crash when copying source to target** <br>
Fixed an issue that could reload the editor when you copied source text into the target segment.


**[TRANSLATE-5923](https://jira.translate5.net/browse/TRANSLATE-5923): Editor general, TermTagger integration - Editor terminology panel: terms of different term entries shown as one entry, term images shown as escaped HTML** <br>
The editor’s terminology panel now keeps separate entries from different collections distinct and displays term images in the details tooltip.


**[TRANSLATE-5902](https://jira.translate5.net/browse/TRANSLATE-5902): Editor general - Failed segment save is shown as saved and the changes are lost on Esc** <br>
If a segment fails to save, the editor marks it as unsaved and keeps your edits so you can retry before leaving the task or reloading the segments.

**[TRANSLATE-5894](https://jira.translate5.net/browse/TRANSLATE-5894): LanguageResources - ExtJS: "Cannot set properties of null (setting 'component')" in finishRender when opening language resources overview** <br>
Fixed an issue that could leave the Language Resources overview only partially displayed when opened.


**[TRANSLATE-5887](https://jira.translate5.net/browse/TRANSLATE-5887): SpellCheck (LanguageTool integration) - SpellCheck: "h.items is null" in tooltip after cancelling leave task** <br>
You can use the spell check menu as usual after cancelling the “Leave task” dialog.


**[TRANSLATE-5882](https://jira.translate5.net/browse/TRANSLATE-5882): file format settings - Several smaller fixes for Pipeline / Steps and FPRMs in Bconfs** <br>
You can now update BCONF pipelines that use XSLT and add steps such as Search and Replace. Importing a BCONF also preserves OpenXML Code Finder rules.

**[TRANSLATE-5847](https://jira.translate5.net/browse/TRANSLATE-5847): Editor general, usability editor - Tag handling in translate5 editor - tag pairs** <br>
When the same tag pair appears twice in a segment, deleting one tag now removes its matching partner and leaves the other pair intact.



## [7.47.3] - 2026-11-17

### Important Notes:
 


### Added
**[TRANSLATE-3361](https://jira.translate5.net/browse/TRANSLATE-3361): Main back-end mechanisms (Worker, Logging, etc.) - Speed up initial loading of translate5** <br>
7.47.3: Added a tool to check bundled JavaScript files
7.41.1: BETA role out build JS files for faster application loading - currently disabled must be enabled in application.ini


### Changed
**[TRANSLATE-5878](https://jira.translate5.net/browse/TRANSLATE-5878): Content Protection - Content Protection: support exponent numbers with plus sign like 1,00E+02** <br>
Content Protection now recognizes scientific notation with an explicit positive exponent, such as 1.00E+02, and correctly converts scientific notation using custom number formats.



### Bugfixes
**[TRANSLATE-5929](https://jira.translate5.net/browse/TRANSLATE-5929): Export - SDLXLIFF export with track changes fails on deleted paired tags split over several marks** <br>
Fixed SDLXLIFF export with tracked changes when matching opening and closing tags were deleted in separate changes.


**[TRANSLATE-5918](https://jira.translate5.net/browse/TRANSLATE-5918): Editor general - Forward PHP E9999 errors to Bugsink through a configurable log writer** <br>
Administrators can now configure PHP error reporting to central error reporting system, including error details, application version, and installation information to help diagnose problems.

**[TRANSLATE-5917](https://jira.translate5.net/browse/TRANSLATE-5917): MatchAnalysis & Pretranslation, t5memory - Concurrent TMX import disables the t5memory resource for running match analyses** <br>
Match analysis and pre-translation now wait for a concurrent TMX import to finish instead of disabling the affected t5memory language resource for the remainder of the analysis.

**[TRANSLATE-5914](https://jira.translate5.net/browse/TRANSLATE-5914): MatchAnalysis & Pretranslation, t5memory - Match analysis with t5memory is slow: status calls, exclusive lock and missing cache hits on every query** <br>
Improved the speed of match analysis and pre-translation with t5memory, especially when several tasks use the same translation memory simultaneously.


**[TRANSLATE-5913](https://jira.translate5.net/browse/TRANSLATE-5913): Editor general - Editor: "can't access property 'isMasked', me.getViewport() is undefined" on key press after window close fallback** <br>
Fixed a keyboard error on the “Application left successfully” screen when the browser tab could not be closed automatically.

**[TRANSLATE-5912](https://jira.translate5.net/browse/TRANSLATE-5912): Task Management - Task management: "can't access property 'get', this.task is undefined" when selecting a user assignment with no task selected** <br>
The project overview now clears the previous task’s user assignments when no task is selected, preventing errors when switching projects.


**[TRANSLATE-5911](https://jira.translate5.net/browse/TRANSLATE-5911): Task Management - Task management: "Cannot read properties of null (reading 'select')" when user assignment panel is closed while loading users** <br>
Fixed an error when closing a user assignment panel or the import wizard while the list of users or coordinators was still loading.


**[TRANSLATE-5893](https://jira.translate5.net/browse/TRANSLATE-5893): TrackChanges - TrackChanges: "can't access property tagName, item is undefined" in findNextTag on Accept/Reject and next** <br>
Fixed an error that interrupted tracked-change review when “Accept and next” or “Reject and next” was used rapidly or after the segment content changed.


**[TRANSLATE-5892](https://jira.translate5.net/browse/TRANSLATE-5892): Task Management - Task management: "Cannot read properties of undefined (reading 'isTranslatorPackageAvailable')" on loading task properties** <br>
Fixed an intermittent error that prevented task properties from opening in the project overview, particularly when following a direct link to a task.


**[TRANSLATE-5889](https://jira.translate5.net/browse/TRANSLATE-5889): translate5 AI - OpenAI: "Cannot read properties of null (reading 'isLoading')" when opening RAG window without prompt management right** <br>
RAG and fine-tuning actions for AI language resources are now hidden from users without prompt management permission, preventing errors when opening these functions.


**[TRANSLATE-5885](https://jira.translate5.net/browse/TRANSLATE-5885): TermPortal - TermPortal: "can't access property 'toLowerCase'" in doQueryResultClick on search URL hash navigation** <br>
Fixed an error that could leave TermPortal term details stuck loading when opening a direct link to search results.


**[TRANSLATE-5884](https://jira.translate5.net/browse/TRANSLATE-5884): TermPortal - TermPortal: "Cannot read properties of undefined (reading 'type')" in onTermFieldFocusLeave on pasted input** <br>
Fixed an error when pasting text or selecting a browser autocomplete suggestion while proposing a term in TermPortal.


**[TRANSLATE-5875](https://jira.translate5.net/browse/TRANSLATE-5875): Editor general - Editor: batch 'Set to final processing status' / 'Set to draft' does nothing when task option lockLocked is off** <br>
Fixed the batch actions “Set to final processing status” and “Set to draft state” for tasks imported with the SDLXLIFF option to preserve segment locks disabled.


**[TRANSLATE-5844](https://jira.translate5.net/browse/TRANSLATE-5844): Editor general - ExtJS: "Cannot read properties of null (reading 'style')" in Element.unmask when a tooltip is re-enabled** <br>
Fixed a rare editor error when clicking while a tooltip was visible, for example when saving a segment.



## [7.47.2] - 2026-11-11

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5908](https://jira.translate5.net/browse/TRANSLATE-5908): Content Protection, Import/Export - XLIFF import assigns duplicate tag numbers after removing framing tags** <br>
Fixed duplicate tag numbers introduced during XLIFF import when surrounding tags were removed, preventing save errors and content loss when tag errors were ignored. Administrators can check existing tasks and repair affected protected-number tags with “t5 patch:duplicate-tag-numbers”; other affected segments require reimporting or manual correction.

**[TRANSLATE-5891](https://jira.translate5.net/browse/TRANSLATE-5891): Editor general - ExtJS: "Cannot read properties of null (reading 'contains')" in QuickTip onTargetOver when a tooltip target was removed** <br>
Fixed an error that could repeatedly occur when moving the mouse over the editor and prevent tooltips from appearing.

**[TRANSLATE-5890](https://jira.translate5.net/browse/TRANSLATE-5890): TermPortal - TermPortal: UnhandledRejection with value undefined from ExtJS cached rejected promise** <br>
Prevented an unnecessary browser error from being logged during TermPortal searches; search functionality is unchanged.

**[TRANSLATE-5888](https://jira.translate5.net/browse/TRANSLATE-5888): Editor general - HtmlEditor: "can't access property maxOffset" in replaceDataT5Format when editor root is empty** <br>
Fixed an occasional error that prevented matches from being inserted into a segment using Ctrl+number.

**[TRANSLATE-5886](https://jira.translate5.net/browse/TRANSLATE-5886): TM Maintenance - TM Maintenance: "nothing to repeat" when highlighting search text with special characters** <br>
TM Maintenance now displays search results and correctly highlights matching text when searches contain special characters such as asterisks or parentheses.


## [7.47.1] - 2026-11-10

### Important Notes:
 


### Added
**[TRANSLATE-5682](https://jira.translate5.net/browse/TRANSLATE-5682): Import/Export - External preprocessing of import files before task import** <br>
Task imports can optionally be paused for external preprocessing before the actual import starts.


### Changed
**[TRANSLATE-5842](https://jira.translate5.net/browse/TRANSLATE-5842): Hotfolder Import - COTI import: optionally set job deadlines from the COTI project due-date** <br>
A new optional customer setting calculates job deadlines from the COTI project’s delivery date, making deadlines visible to translators and language service providers without manual entry. The setting is called runtimeOptions.import.projectDeadline.jobDeadlineFraction and is disabled by default.

**[TRANSLATE-5838](https://jira.translate5.net/browse/TRANSLATE-5838): Editor general - On JavaScript errors reload the application instead of logging out the user** <br>
After an application error, translate5 now reloads instead of logging you out, so you do not have to sign in again.


### Bugfixes
**[TRANSLATE-5901](https://jira.translate5.net/browse/TRANSLATE-5901): SpellCheck (LanguageTool integration) - Edited segment is not saved when LanguageTool is not available** <br>
Edited segments and their repetitions are now saved even when LanguageTool is unavailable or fails to respond. A warning informs users when spelling could not be checked.

**[TRANSLATE-5900](https://jira.translate5.net/browse/TRANSLATE-5900): TermTagger integration - Edited segment is not saved when the TermTagger is not reachable** <br>
Edited segments are now saved even when the TermTagger is unavailable or fails to respond. Existing term markings are preserved, and a warning informs users when terminology could not be checked.

**[TRANSLATE-5897](https://jira.translate5.net/browse/TRANSLATE-5897): Editor general - Segment saves that lose the edited content are not detected reliably** <br>
Fixed an issue that could discard segment edits when saving, particularly in segments with source terminology. Optional diagnostic logging now identifies saving problems more accurately.

**[TRANSLATE-5895](https://jira.translate5.net/browse/TRANSLATE-5895): t5memory - TMX import into t5memory slows down and gets terminated when author names are longer than 39 bytes** <br>
TMX files with long author names now import into t5memory without the severe slowdowns and failures previously caused by those names.

**[TRANSLATE-5883](https://jira.translate5.net/browse/TRANSLATE-5883): Authentication, Security Related - Login reuses an API session of the user: CSRF protection switched off in the browser** <br>
Browser login now excludes API sessions and expired sessions when reusing an existing session, preserving CSRF protection and preventing related page-loading failures, immediate logouts and single sign-on loops.

**[TRANSLATE-5868](https://jira.translate5.net/browse/TRANSLATE-5868): TermPortal - Bugsink: Cannot read properties of undefined (reading 'length')** <br>
Fixed an error that could occur when opening a term for editing in the TermPortal.

**[TRANSLATE-5535](https://jira.translate5.net/browse/TRANSLATE-5535): Content Protection - Placeables: Detection of placeables fails if opening replaced tags are referenced** <br>
Fixed placeable detection when the referenced opening tags are represented as placeholders in XLIFF files.


## [7.47.0] - 2026-11-05

### Important Notes:
#### [TRANSLATE-5731](https://jira.translate5.net/browse/TRANSLATE-5731)
Tracked changes are now enabled by default for Japanese JA , Korean KO, and Chinese ZH.
 


### Added
**[TRANSLATE-5617](https://jira.translate5.net/browse/TRANSLATE-5617): TermPortal, translate5 AI - make attributes from TermCollections selectable to send to LLM** <br>
You can now choose which term collection attributes are sent to AI during pre-translation, giving it more context for selecting the right terms.

**[TRANSLATE-5261](https://jira.translate5.net/browse/TRANSLATE-5261): InstantTranslate, translate5 AI - InstantTranslate & translate5 AI: Support Term-RAG for AI-based translations text-field translations** <br>
InstantTranslate can now use available term collections for AI text translations, helping keep terminology consistent.


### Changed
**[TRANSLATE-5744](https://jira.translate5.net/browse/TRANSLATE-5744): Editor general - Editor: Renaming of "Show/hide visual" check box in "Settings" menu** <br>
"Show/hide visuals" renamed to "Hide visuals" in dropdown menu

**[TRANSLATE-5731](https://jira.translate5.net/browse/TRANSLATE-5731): Configuration - include Asian languages per default for tracked changes** <br>
Tracked changes are now enabled by default for Japanese, Korean, and Chinese.


### Bugfixes
**[TRANSLATE-5862](https://jira.translate5.net/browse/TRANSLATE-5862): t5memory - t5memory TMX import: invalid character in tu attribute becomes t5:n tag on one-line TUs and breaks XML** <br>
TMX imports now handle invalid characters in attributes of compact translation units without breaking the XML.

**[TRANSLATE-5742](https://jira.translate5.net/browse/TRANSLATE-5742): InstantTranslate - InstantTranslate show only languages where resources are available** <br>
In InstantTranslate, the language lists now show only combinations supported by available translation resources. Selecting a source or target language narrows the other list, helping you avoid combinations that cannot be translated.

**[TRANSLATE-5551](https://jira.translate5.net/browse/TRANSLATE-5551): User Management, Workflows - InstantTranslate users selectable for job assignment** <br>
Job assignment now lists only users who can access and edit tasks, so jobs cannot be assigned to users who cannot work on them.


## [7.46.8] - 2026-11-05

### Important Notes:
 


### Added
**[TRANSLATE-5566](https://jira.translate5.net/browse/TRANSLATE-5566): translate5 AI - Configurable TQE batch size in the language resource settings** <br>
The number of segments sent to the AI in one TQE request can now be set per AI language resource with the new "Max. batch size for TQE" field in the resource settings (default 10, as before).


### Bugfixes
**[TRANSLATE-5877](https://jira.translate5.net/browse/TRANSLATE-5877): TermTagger integration - TermTagger: retry requests while the load balancer reports the service as temporarily unavailable** <br>
Temporary TermTagger service interruptions are now retried automatically, reducing failed terminology processing.


## [7.46.7] - 2026-11-04

### Important Notes:
#### [TRANSLATE-5830](https://jira.translate5.net/browse/TRANSLATE-5830)
On Premise: Please docker pull and update the frontendmessagebus image / container.
 


### Changed
**[TRANSLATE-5863](https://jira.translate5.net/browse/TRANSLATE-5863): TermTagger integration - TermTagger: use the URL pools by segment processing mode** <br>
TermTagger now uses separate configured services for editing and imports, reducing competition between these operations.

**[TRANSLATE-5830](https://jira.translate5.net/browse/TRANSLATE-5830): Editor general - Make "No access on job anymore" not to produce crash and not to logout user anymore** <br>
Opening the same task in multiple tabs or briefly losing your connection no longer causes unexpected “No access on job anymore” errors or logs you out. 


### Bugfixes
**[TRANSLATE-5876](https://jira.translate5.net/browse/TRANSLATE-5876): TermTagger integration - Task terminology gets switched off permanently after a failed TBX load: Re-check leaves terms untagged** <br>
After a temporary terminology load failure, Re-check can retry term tagging without requiring term collections to be reassigned

**[TRANSLATE-5874](https://jira.translate5.net/browse/TRANSLATE-5874): Editor Length Check - Editor: length restriction spanning multiple segments does not turn red when exceeded** <br>
Length limits spanning several segments now use their combined length and show an error when the limit is exceeded.

**[TRANSLATE-5873](https://jira.translate5.net/browse/TRANSLATE-5873): t5memory - t5memory TMX import: silent 1-hour status polling timeout leaves incomplete or empty TM without error log** <br>
Long-running t5memory imports now report timeouts instead of silently leaving an incomplete or empty translation memory.

**[TRANSLATE-5871](https://jira.translate5.net/browse/TRANSLATE-5871): TermTagger integration - TermTagger: TBX unloaded while in use by parallel workers, term finder lock files accumulate** <br>
TermTagger now avoids unloading terminology while parallel processes use it and limits the growth of lock files.

**[TRANSLATE-5870](https://jira.translate5.net/browse/TRANSLATE-5870): TermTagger integration - TermTagger: concurrent upload of the same TBX fails with E1116** <br>
Parallel processing no longer fails simply because the same terminology file is being loaded into TermTagger at the same time.

**[TRANSLATE-5859](https://jira.translate5.net/browse/TRANSLATE-5859): LanguageResources - Language resource log fails to load when an event's extra data exceeds 64 KB** <br>
Language resource logs remain accessible when an event contains unusually large extra data.

**[TRANSLATE-5857](https://jira.translate5.net/browse/TRANSLATE-5857): Editor general - Automatically repair missing user roles implied by ACL rules** <br>
Missing automatically assigned user roles are now repaired during installation and updates.

**[TRANSLATE-5855](https://jira.translate5.net/browse/TRANSLATE-5855): SpellCheck (LanguageTool integration) - SpellCheck: false typographical errors at content protection placeholders** <br>
Fixed false SpellCheck errors reported at protected content, e.g. the french hyphen/dash rule.

**[TRANSLATE-5845](https://jira.translate5.net/browse/TRANSLATE-5845): Repetition editor - Prevent duplicate repetition saves from crashing the editor** <br>
Confirming repetitions during a segment save no longer causes duplicate saves that can crash the editor.

**[TRANSLATE-5837](https://jira.translate5.net/browse/TRANSLATE-5837): Task Management - Closing the browser tab throws "task.getId is not a function" and does not unlock the task if opening it failed** <br>
Closing or reloading a tab after a task fails to open no longer causes an error or leaves an opened task locked.

**[TRANSLATE-5827](https://jira.translate5.net/browse/TRANSLATE-5827): VisualReview / VisualTranslation - VisualReview: editing a segment with a protected number crashes the editor (replaceNumbers TypeError)** <br>
Editing segments with protected numbers while VisualReview is open no longer crashes the editor.

**[TRANSLATE-5813](https://jira.translate5.net/browse/TRANSLATE-5813): Editor general - Secure Content-Disposition filename handling for downloads** <br>
Downloads now provide usable filenames when task or file names contain special or Unicode characters.

**[TRANSLATE-5793](https://jira.translate5.net/browse/TRANSLATE-5793): t5memory - Some invalid XML character result in t5memory import error** <br>
TMX files with uppercase hexadecimal character references can now be imported into t5memory without an XML error.


## [7.46.6] - 2026-10-30

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5823](https://jira.translate5.net/browse/TRANSLATE-5823): Editor general - Error in track changes** <br>
Fixed error which might have appeared when editing a segment containing tracked changes with "Display tracked changes" unchecked

**[TRANSLATE-5790](https://jira.translate5.net/browse/TRANSLATE-5790): LanguageResources - Unresolved val is not iterable error in filters** <br>
Fixed error which might have appeared while filtering tasks by languages


## [7.46.5] - 2026-10-28

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5856](https://jira.translate5.net/browse/TRANSLATE-5856): translate5 AI - Azure: client level config ignored when creating/deleting deployment of client level language resource** <br>
Fixed Azure language resources with client level API key creating their model deployment with the system level Azure configuration.

**[TRANSLATE-5841](https://jira.translate5.net/browse/TRANSLATE-5841): Security Related - Frontend error tracking: session ID is sent to Bugsink in clear text** <br>
Improved logging some errors into bugreporting system

**[TRANSLATE-5822](https://jira.translate5.net/browse/TRANSLATE-5822): Editor general - Error when copying segment text containing complex markup** <br>
Fixed error which might have appeared when copying segment content containing complex markup

**[TRANSLATE-5791](https://jira.translate5.net/browse/TRANSLATE-5791): Editor general - Error when saving editor content** <br>
Improved reliability of the frontend in case editor fails to open.


## [7.46.4] - 2026-10-27

### Important Notes:
#### [TRANSLATE-5853](https://jira.translate5.net/browse/TRANSLATE-5853)
**Security update for visual converter containers** (PHP CVE-2026-109618 / CVE-2026-109619 and Brotli CVE-2026-111497).
**On-premise installations:** Pull the latest images (`translate5/visualconverter`, `translate5/pdfconverter`, `translate5/officeconverter`) and recreate the containers using `docker compose up -d`. If specific image tags are pinned in your Docker Compose configuration, update them to `latest` first.
The `visualconverter` image now uses Ubuntu 22.04 with a current Google Chrome instead of the outdated browserless/Chrome image (Chromium 98 / Node.js 18). No configuration changes are required.

#### [TRANSLATE-5821](https://jira.translate5.net/browse/TRANSLATE-5821)
The previous external UI error logger has been replaced with a solution hosted within our own infrastructure.
JavaScript errors are now automatically reported to our central logging system without user confirmation, as screenshots and videos are no longer captured.
Error logging can be disabled via `runtimeOptions.debug.enableJsLogger`, although we strongly recommend keeping it enabled. Existing disabled configurations remain unchanged.
**On-premise:** Disable via configuration.  
**Hosted:** Contact our support team to disable logging.
 


### Changed
**[TRANSLATE-5853](https://jira.translate5.net/browse/TRANSLATE-5853): VisualReview / VisualTranslation - Update PHP images of visual containers** <br>
Updated converter containers (visualconverter, pdfconverter, officeconverter, browserconverter) with security fixes for PHP and Brotli (CVE-2026-109618, CVE-2026-109619, CVE-2026-111497). The visualconverter now uses an Ubuntu 22.04 base with a current Google Chrome. PHP session upload progress has been disabled in all converter containers.

**[TRANSLATE-5829](https://jira.translate5.net/browse/TRANSLATE-5829): Editor general - Make the error E1381  not to produce a crash** <br>
Error E1381 doesn't produce a UI crash anymore

**[TRANSLATE-5821](https://jira.translate5.net/browse/TRANSLATE-5821): Editor general - Changes to JavaScript Error Logging** <br>
Replaced the external JavaScript error logger with a self-hosted solution. Errors are now reported automatically without user confirmation. Screenshots and videos are no longer captured.

**[TRANSLATE-5819](https://jira.translate5.net/browse/TRANSLATE-5819): TermPortal - Autostart search for any terms** <br>
Wildcard search is now auto-started in TermPortal

**[TRANSLATE-5812](https://jira.translate5.net/browse/TRANSLATE-5812): TermPortal - Same image upload problem** <br>
FIXED: same image can be uploaded for multiple term entries one by one

**[TRANSLATE-5754](https://jira.translate5.net/browse/TRANSLATE-5754): translate5 AI - Improve display of MQM TQE reasoning** <br>
Improve MQM-TQE reasoning. Suggestions will be listed for the detected error by the AI.


### Bugfixes
**[TRANSLATE-5834](https://jira.translate5.net/browse/TRANSLATE-5834): Workflows - User cannot approve job in a task where he is PM** <br>
Fix for: User cannot approve job in a task where he is PM

**[TRANSLATE-5831](https://jira.translate5.net/browse/TRANSLATE-5831): t5memory - TMX import correct src-language for skipings** <br>
Use correct src-language for TMX filtering on import

**[TRANSLATE-5828](https://jira.translate5.net/browse/TRANSLATE-5828): VisualReview / VisualTranslation - VisualReview: opening a task crashes when the split (source/pivot) visual cannot be loaded** <br>
Fixed error that might have appeared in case visual pivot is failed to load for some reason

**[TRANSLATE-5826](https://jira.translate5.net/browse/TRANSLATE-5826): localization, TermPortal - Label of button in Termportal and InstantTranslate** <br>
FIXED: default UI labels are now used when client-specific ones are missing for TermPortal

**[TRANSLATE-5825](https://jira.translate5.net/browse/TRANSLATE-5825): Editor general - Error when repositioning the editor on the screen** <br>
Fixed error that might have appear when repositioning the editor on the screen

**[TRANSLATE-5824](https://jira.translate5.net/browse/TRANSLATE-5824): Editor general - Error in spellcheck** <br>
Improved handling timeouts for spellcheck. Now it doesn't produce error.

**[TRANSLATE-5817](https://jira.translate5.net/browse/TRANSLATE-5817): Workflows - Workflow: competitive assignment: step on "waiting" instead of "open"** <br>
Fix change of job status on job confirmation

**[TRANSLATE-5814](https://jira.translate5.net/browse/TRANSLATE-5814): InstantTranslate - InstantTranslate: send to human revision will not show in project overview** <br>
InstantTranslate project becomes a visible human-revision project when a task is sent to human revision

**[TRANSLATE-5805](https://jira.translate5.net/browse/TRANSLATE-5805): Content Protection, Editor general - [Bug] Editor: QS category "Space after line break" / "Segment begins with a tag followed by a space"** <br>
Fixed issue with "Space after line break" QA error if segment contains protected numbers

**[TRANSLATE-5803](https://jira.translate5.net/browse/TRANSLATE-5803): Editor general - [Bug] Editor: Visibility of spaces** <br>
Fixed issue which caused invisible characters to disappear on first segment open for editing

**[TRANSLATE-5801](https://jira.translate5.net/browse/TRANSLATE-5801): Editor general - Scrolling in editable, long segment not possible** <br>
FIXED: tall segment content is now scrollable in editor to fit into grid viewport

**[TRANSLATE-5799](https://jira.translate5.net/browse/TRANSLATE-5799): Editor general, theRootCause - Task list: Filter order date produces crash** <br>
FIXED: problem with pre-saved filters on date-columns in Task overview

**[TRANSLATE-5789](https://jira.translate5.net/browse/TRANSLATE-5789): VisualReview / VisualTranslation - Unresolved T5VisualSegmentUpdater is not defined error** <br>
Fixed error that might have appeared while loading visual review

**[TRANSLATE-5786](https://jira.translate5.net/browse/TRANSLATE-5786): translate5 AI - AI language resources: newer GPT models (GPT-6 and later) are not recognized and get the unsupported max_tokens parameter** <br>
Update moder models matching logic for old not supported API parameters.

**[TRANSLATE-5740](https://jira.translate5.net/browse/TRANSLATE-5740): Configuration - System configuration value refresh** <br>
FIXED: updated value in Preferences > Configuration is now visible immediately

**[TRANSLATE-5738](https://jira.translate5.net/browse/TRANSLATE-5738): TermTagger integration, translate5 AI - Pivot pre-translation with AI resources uses task target-language terminology in the pivot prompt** <br>
FIX: AI pretransation: Evaluated Terminology for the Pivot language may not be accurate

**[TRANSLATE-5735](https://jira.translate5.net/browse/TRANSLATE-5735): MatchAnalysis & Pretranslation - Repetition match is not used when master translation cannot be applied** <br>
In pre-translation repetition match was not used when master translation cannot be applied. Now it is used.

**[TRANSLATE-5734](https://jira.translate5.net/browse/TRANSLATE-5734): Editor general, translate5 AI - MQM-based TQE: fixes from the first test round** <br>
Additional improvements to MQM - TQE.

**[TRANSLATE-5671](https://jira.translate5.net/browse/TRANSLATE-5671): Editor general - copy source to target will not copy edited source** <br>
When copying source to target with CTRL+. shortcut and source editing is enabled for a task now "edited source" is copied instead of "source at the time of import"

**[TRANSLATE-5604](https://jira.translate5.net/browse/TRANSLATE-5604): translate5 AI - translate5 AI: TQE sends not the edited segment when requesting a TQE refresh after editing** <br>
FIX: Requesting the TQE when editing a segment did not request the last edited version

**[TRANSLATE-5540](https://jira.translate5.net/browse/TRANSLATE-5540): Import/Export - Short tag number assigned incorrectly** <br>
Fix assignment of short tag number for internal tags


## [7.46.3] - 2026-10-15

### Important Notes:
#### [TRANSLATE-1626](https://jira.translate5.net/browse/TRANSLATE-1626)
On Update the installer lists now modified files and files not belonging to the install package being installed - asking if update should be proceeded or not.
Automatic deletion of additional files is planned but disabled at the moment - so its save to continue on update.
 


### Changed
**[TRANSLATE-5820](https://jira.translate5.net/browse/TRANSLATE-5820): Main back-end mechanisms (Worker, Logging, etc.) - replace external javascript error monitoring with internal solution** <br>
The external UI error monitoring was replaced by an pure internal solution.
If logger was disabled in the past, it remains disabled. 
No video logging is possible anymore, config is removed.

**[TRANSLATE-5810](https://jira.translate5.net/browse/TRANSLATE-5810): Okapi integration - New okapi version** <br>
Introduce Okapi 149-snapshot-3


### Bugfixes
**[TRANSLATE-5818](https://jira.translate5.net/browse/TRANSLATE-5818): OpenId Connect - Fix user editable flag validation after save** <br>
Fixed user editable flag validation after saving a user.

**[TRANSLATE-5816](https://jira.translate5.net/browse/TRANSLATE-5816): OpenId Connect - [E9999 core] Syntax error or access violation - error in SQL syntax** <br>
PHP error fixed

**[TRANSLATE-5811](https://jira.translate5.net/browse/TRANSLATE-5811): InstantTranslate - InstantTranslate: outdated description of the footer disclaimer configuration** <br>
Improve instant-translate footer disclaimer config description.

**[TRANSLATE-5807](https://jira.translate5.net/browse/TRANSLATE-5807): PlunetConnector - add additional role "Task-Overview" to new created user** <br>
Plugin PlunetConnector: add additional role "Task Overview" to users created by plugin.

**[TRANSLATE-5797](https://jira.translate5.net/browse/TRANSLATE-5797): Export - Nested track changes exported incorrectly in SDLXLIFF export** <br>
SDLXLIFF Export: Fix invalid tag structure on segments with nested track changes

**[TRANSLATE-5767](https://jira.translate5.net/browse/TRANSLATE-5767): Editor general - CTRL+Enter shows same behaviour as CTRL+Alt+Enter** <br>
Fixed behavior of the CTRL+Enter shortcut

**[TRANSLATE-5760](https://jira.translate5.net/browse/TRANSLATE-5760): Editor general - UI error when saving content in editor** <br>
Fix the error which may caused difficulties while editing a segment containing a text with <,> or & symbols

**[TRANSLATE-1626](https://jira.translate5.net/browse/TRANSLATE-1626): Installation & Update - Installer must be able to clean up translate5 installations** <br>
7.46.3: The installer lists now modified files and files not belonging to the install package being installed - asking if update should be proceeded or not. Automatic deletion of additional files is disabled at the moment.


## [7.46.2] - 2026-10-12

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5802](https://jira.translate5.net/browse/TRANSLATE-5802): TermTagger integration, TrackChanges - Inserted or moved tags with track changes mark the rest of the segment as inserted** <br>
Fix problem where moving tags with track changes mark the rest of the segment as new insertion.

**[TRANSLATE-5795](https://jira.translate5.net/browse/TRANSLATE-5795): LanguageResources - Unconfigured resources are not listed in the list anymore** <br>
Fixed the issue which might cause unconfigured resources to not be listed in the select when creating a new language resource

**[TRANSLATE-5792](https://jira.translate5.net/browse/TRANSLATE-5792): Editor general - Error in segment grid** <br>
Fixed error that might have occurred randomly when filtering segments in the task

**[TRANSLATE-5788](https://jira.translate5.net/browse/TRANSLATE-5788): Editor general - Cannot read properties of undefined (reading 'mqmNotSupporterTooltip')** <br>
Fixed UI crash that might have appeared when using replace all in task with manual QA


## [7.46.1] - 2026-10-08

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5798](https://jira.translate5.net/browse/TRANSLATE-5798): I10N - UI language stuck to fallback language English** <br>
The initialisation of the UI language used by the user was at a to late place, leading now to that language stuck.

**[TRANSLATE-5778](https://jira.translate5.net/browse/TRANSLATE-5778): Editor general - Clear cache after enabling plugins** <br>
Enabling plugins now refreshes cached frontend and localization data automatically to prevent stale translation data and JavaScript loading errors.


## [7.46.0] - 2026-10-07

### Important Notes:
#### [TRANSLATE-5694](https://jira.translate5.net/browse/TRANSLATE-5694)
Setup of a new service container is needed. Instructions will follow in one of the next minor / bugfix updates.
 


### Changed
**[TRANSLATE-5694](https://jira.translate5.net/browse/TRANSLATE-5694): TermTagger integration - Add term tagging via stanza support** <br>
7.46.0 - add stanza support for term tagging - prepared for role out - still disabled at the moment


## [7.45.2] - 2026-10-06

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5781](https://jira.translate5.net/browse/TRANSLATE-5781): LanguageResources - Unable to assign a language resource defaults for AI resource** <br>
Fixed an issue which may prevent default assignments to be added when creating a new language resource of the Translate5AI type with no client config overrides

**[TRANSLATE-5779](https://jira.translate5.net/browse/TRANSLATE-5779): Task Management - Task guid saved incorrectly in audit log** <br>
Guid saved correctly

**[TRANSLATE-5777](https://jira.translate5.net/browse/TRANSLATE-5777): Export - Xml entities handled incorrectly on xlf export** <br>
Fix XLF export of xml entitites

**[TRANSLATE-5759](https://jira.translate5.net/browse/TRANSLATE-5759): Editor general - UI error in editor** <br>
Fix error in editor that might appear when using search-replace

**[TRANSLATE-5732](https://jira.translate5.net/browse/TRANSLATE-5732): TermPortal - TermCollection "Export proposals" always empty** <br>
Empty export proposals for term collections are fixed


## [7.45.1] - 2026-09-30

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5776](https://jira.translate5.net/browse/TRANSLATE-5776): LanguageResources - language resource creation faulty** <br>
Fixed bug which may prevent new language resource to be created when there are no client config overrides for the current user

**[TRANSLATE-5775](https://jira.translate5.net/browse/TRANSLATE-5775): PlunetConnector - Plugin PlunetConnnector: error on create task** <br>
Added debug code to identify dedicated problems

**[TRANSLATE-5772](https://jira.translate5.net/browse/TRANSLATE-5772): Editor general - [E9999 core] TypeError: ZfExtended_Models_User::customersToCustomerIds(): Argument #1 ($customers) must be of type string, null given** <br>
PHP error fixed

**[TRANSLATE-5649](https://jira.translate5.net/browse/TRANSLATE-5649): Editor general - MQM tag can be deleted completely** <br>
Fixed bug which allowed MQM tag to be deleted completely out of the segment omitting tracked changes


## [7.45.0] - 2026-09-29

### Important Notes:
 


### Added
**[TRANSLATE-5599](https://jira.translate5.net/browse/TRANSLATE-5599): Workflows - Add custom fields to workflow mails** <br>
7.45.0: Another template fix
7.44.1: Fix line breaks and change to forgotten mail template
7.44.0: Add a new custom field type for tasks so that the field data can be rendered in workflow mails

**[TRANSLATE-5556](https://jira.translate5.net/browse/TRANSLATE-5556): translate5 AI - Azure API key on client level** <br>
Added possibility to override system configs for Translate5AI plugin on a client level


### Changed
**[TRANSLATE-5610](https://jira.translate5.net/browse/TRANSLATE-5610): file format settings - exclude white space options for Office filetypes** <br>
Remove (disable) Okapi internal handling of tabs/line breaks in favour of the translate5 whitespace handling and recognition as internal tags.

**[TRANSLATE-4487](https://jira.translate5.net/browse/TRANSLATE-4487): job coordinator - Restrict Jobcoordinator access to workflow steps** <br>
Restrict Job Сoordinator access to workflow steps


### Bugfixes
**[TRANSLATE-4428](https://jira.translate5.net/browse/TRANSLATE-4428): Workflows - admin or PM cannot open task in their role when assigned an editor job and job not ready** <br>
Fixed workflow handling for PMs and admins: Open workflow jobs assigned to them are now opened in the editor role, while they retain their PM role for jobs in any other state.


## [7.44.3] - 2026-09-29

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5771](https://jira.translate5.net/browse/TRANSLATE-5771): MatchAnalysis & Pretranslation, TermTagger integration, translate5 AI - AI pre-translation and TQE are slow for tasks with large term collections** <br>
Improve pre-translation and tqe speeds when terminology is assigned to a task.


## [7.44.2] - 2026-09-24

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5769](https://jira.translate5.net/browse/TRANSLATE-5769): Editor general - [E9999 core] TypeError: CreateTbxFileResponse::__construct(): Argument #1 ($uuid) must be of type string, null given** <br>
PHP error fixed

**[TRANSLATE-5768](https://jira.translate5.net/browse/TRANSLATE-5768): Editor general - [E9999 core.mail.audit] TypeError: MailAudit::rawContent()** <br>
PHP error fixed in the context of mail audit logging


## [7.44.1] - 2026-09-23

### Important Notes:
 


### Added
**[TRANSLATE-5719](https://jira.translate5.net/browse/TRANSLATE-5719): InstantTranslate - InstantTranslate: configurable disclaimer text in the portal footer** <br>
New configs where admins can configure footer disclaimer in instant-translate.

**[TRANSLATE-5599](https://jira.translate5.net/browse/TRANSLATE-5599): Workflows - Add custom fields to workflow mails** <br>
7.44.1: Fix line breaks and change to forgotten mail template
7.44.0: Add a new custom field type for tasks so that the field data can be rendered in workflow mails


### Changed
**[TRANSLATE-5608](https://jira.translate5.net/browse/TRANSLATE-5608): translate5 AI - translate5 AI: Add instruction not to answer meta-comments to our default prompts** <br>
Enhancement: Add instruction to not answer with meta-comments to the system default prompts


### Bugfixes
**[TRANSLATE-5764](https://jira.translate5.net/browse/TRANSLATE-5764): Hotfolder Import - COTI Upload fails** <br>
Fix foreign index handling and export problems due worker concurrency.

**[TRANSLATE-5762](https://jira.translate5.net/browse/TRANSLATE-5762): Editor general - [E9999 core] TypeError: SpecifyTerms::getBestTermData(): Return value must be of type TermData** <br>
PHP error fixed

**[TRANSLATE-5758](https://jira.translate5.net/browse/TRANSLATE-5758): Editor general - UI error in false positive controller** <br>
Fixed UI error which may appear for some segments containing false-positive QA errors.

**[TRANSLATE-5750](https://jira.translate5.net/browse/TRANSLATE-5750): Editor general - ContentProtection for elements with & will destroy (OKAPI) export** <br>
Fix rendering and processing of protected html entities

**[TRANSLATE-5745](https://jira.translate5.net/browse/TRANSLATE-5745): TermTagger integration - Handle HTML-escaped characters (e.g. `>` to `&gt;`) in TermTagger responses without skipping terminology markup** <br>
Fix processing of segments with characters that may be escaped by TermTagger

**[TRANSLATE-5740](https://jira.translate5.net/browse/TRANSLATE-5740): Configuration - System configuration value refresh** <br>
FIXED: updated value in Preferences > Configuration is now visible immediately

**[TRANSLATE-5739](https://jira.translate5.net/browse/TRANSLATE-5739): Configuration - Whitespace problem in system configuration search field** <br>
FIXED: white-spaces are not replaced by %20 anymore in search field in Preferences > System configuration

**[TRANSLATE-5648](https://jira.translate5.net/browse/TRANSLATE-5648): Editor general - Tags are flipped when deleting** <br>
Fix bug which might cause tags flip when deleting a tag between two already deleted tags

**[TRANSLATE-5513](https://jira.translate5.net/browse/TRANSLATE-5513): Editor general - shortcut "ALT + 0" will open accessibility help** <br>
Fixed handling of the ALT+0 shortcut


## [7.44.0] - 2026-09-16

### Important Notes:
 


### Added
**[TRANSLATE-5599](https://jira.translate5.net/browse/TRANSLATE-5599): Workflows - Add custom fields to workflow mails** <br>
Add a new custom field type for tasks so that the field data can be rendered in workflow mails

**[TRANSLATE-5408](https://jira.translate5.net/browse/TRANSLATE-5408): Workflows - Dedicated email history view** <br>
Added outgoing mail log: system-wide in Preferences, and task-related in the new task tab.


### Changed
**[TRANSLATE-5621](https://jira.translate5.net/browse/TRANSLATE-5621): Main back-end mechanisms (Worker, Logging, etc.) - log audit logs for filetype settings and segmentation rules** <br>
Added audit logging for the file filters:
Bconf lifecycle: upload, clone, create, update (name/description/customer), delete
Bconf defaults: set as instance default; default bconf per client
Segmentation: SRX upload (including purpose source/target and file name)
Pipeline: pipeline upload
Custom filters: create, change (name/extensions), delete
Filter settings: .fprm saved via the filter editor, .fprm uploaded
Extension mapping: extensions changed, filter removed from the mapping

**[TRANSLATE-5565](https://jira.translate5.net/browse/TRANSLATE-5565): Main back-end mechanisms (Worker, Logging, etc.) - Log audit logs for changing configs via UI or cmd** <br>
Log audit logs for User model

**[TRANSLATE-5563](https://jira.translate5.net/browse/TRANSLATE-5563): Main back-end mechanisms (Worker, Logging, etc.) - Log audit logs for all attempts to illegally increase access privileges (priviledge escalation)** <br>
Log audit logs for User model

**[TRANSLATE-5559](https://jira.translate5.net/browse/TRANSLATE-5559): Main back-end mechanisms (Worker, Logging, etc.) - Log audit logs for language resources** <br>
Log audit logs for User model

**[TRANSLATE-5470](https://jira.translate5.net/browse/TRANSLATE-5470): VisualReview / VisualTranslation, Workflows - Update translation approval completion email** <br>
Several smaller changes and fixes in the PM visual approved notification e-mail of the VisualApprover workflow

**[TRANSLATE-5396](https://jira.translate5.net/browse/TRANSLATE-5396): Main back-end mechanisms (Worker, Logging, etc.) - Add audit log for all failed login attempts** <br>
Add audit log for all failed login attempts

**[TRANSLATE-5395](https://jira.translate5.net/browse/TRANSLATE-5395): Main back-end mechanisms (Worker, Logging, etc.) - Log audit logs for Task model** <br>
Log audit logs for Task model

**[TRANSLATE-5394](https://jira.translate5.net/browse/TRANSLATE-5394): Main back-end mechanisms (Worker, Logging, etc.) - Log audit logs for Customer model** <br>
Log audit logs for Customer model

**[TRANSLATE-5393](https://jira.translate5.net/browse/TRANSLATE-5393): Main back-end mechanisms (Worker, Logging, etc.) - Log audit logs for User model** <br>
Log audit logs for User model

**[TRANSLATE-3806](https://jira.translate5.net/browse/TRANSLATE-3806): Main back-end mechanisms (Worker, Logging, etc.) - Log specific additional system events for warranty reasons / audit log** <br>
Add specific or additional log entries for crucial actions, see the several sub issues for details.


### Bugfixes
**[TRANSLATE-5440](https://jira.translate5.net/browse/TRANSLATE-5440): LanguageResources - concordance search will find forbidden terms** <br>
FIXED: added missing status icons with tooltips for terminology-based results in 'Concordance search'-tab, for Status and Process status x for Source and Target terms


## [7.43.1] - 2026-09-16

### Important Notes:
 


### Changed
**[TRANSLATE-5463](https://jira.translate5.net/browse/TRANSLATE-5463): Export - Preserve Content Protection in Export(Package export)** <br>
7.43.1: Fix when config preserveGeneratedXlfFiles is disabled
7.40.5: New feature where we can configure if the protected content will be exported as tags or un-protected.


### Bugfixes
**[TRANSLATE-5756](https://jira.translate5.net/browse/TRANSLATE-5756): Editor general - PHP Error: E9999 TypeErrorTermData::sameTermEntry()** <br>
PHP error fixed

**[TRANSLATE-5605](https://jira.translate5.net/browse/TRANSLATE-5605): translate5 AI - translate5 AI: TQE fails to parse a very simple response, After 5 retries Server error is presented to the user** <br>
FIX: Improve parsing of TQE responses, avoid presenting a server error to the user

**[TRANSLATE-4753](https://jira.translate5.net/browse/TRANSLATE-4753): LanguageResources - languages for term collection in task's resource tab are incorrect** <br>
FIXED: source and target languages for TermCollections shown in task's 'Language resources' tab - are now best matching to task's ones, where possible


## [7.43.0] - 2026-09-14

### Important Notes:
#### [TRANSLATE-5525](https://jira.translate5.net/browse/TRANSLATE-5525)
on premise: docker pull on pdfconverter image - must be updated to latest (which is 1.6 at the moment)

This feature changes the sort order behaviour of visual files on import!
 


### Added
**[TRANSLATE-5409](https://jira.translate5.net/browse/TRANSLATE-5409): VisualReview / VisualTranslation - Add a "open in native PDF viewer" Button to the visual to be able to rotate the PDF** <br>
Visual: Add optional Button to open the source-PDFs in the browsers native PDF viewer


### Changed
**[TRANSLATE-5733](https://jira.translate5.net/browse/TRANSLATE-5733): InstantTranslate - InstantTranslate client selection for text field** <br>
Introduce client selection for text based InstantTranslate - same as already exists for filebased InstantTranslate

**[TRANSLATE-5525](https://jira.translate5.net/browse/TRANSLATE-5525): VisualReview / VisualTranslation - Visual: Make uploaded/exchanged File List in frontend orderable** <br>
Enhancement: Make Visual sources added in the import-wizard orderable by dragging the items & clicking the file-header. Please note, that this changes the old behaviour of a forced order by name.

**[TRANSLATE-5473](https://jira.translate5.net/browse/TRANSLATE-5473): t5memory - Create checkbox in TM import window to transform TMX languages** <br>
Added a checkbox in TM import window to convert not matching sub languages to the TM language. Example: if TM has only en as language but TMX contains en-GB entries they can now be imported instead dropped.


### Bugfixes
**[TRANSLATE-5743](https://jira.translate5.net/browse/TRANSLATE-5743): TM Maintenance - Layout error in TMMaintenance** <br>
Fixed layout issue in TM Maintenance which may cause sometimes header to overflow the search form.


## [7.42.4] - 2026-09-14

### Important Notes:
 


### Changed
**[TRANSLATE-5193](https://jira.translate5.net/browse/TRANSLATE-5193): Editor general - Search and replace improvement** <br>
Improved search and replace usability


### Bugfixes
**[TRANSLATE-5753](https://jira.translate5.net/browse/TRANSLATE-5753): Task Management - segment finish count filter not working due wrong rounding** <br>
Due wrong rounding the finish count filter of the task list was not working properly.

**[TRANSLATE-5752](https://jira.translate5.net/browse/TRANSLATE-5752): TermTagger integration - Termtagger includes additional characters into terms** <br>
Fixed character processing of content protection placeholders in TermTagger integration

**[TRANSLATE-5748](https://jira.translate5.net/browse/TRANSLATE-5748): General, translate5 AI - AI terminology lookup fails for edited segments (duplicate "target" field)** <br>
Fix problem where terminology was ignored when requesting translations and TQE.

**[TRANSLATE-5747](https://jira.translate5.net/browse/TRANSLATE-5747): Configuration - 3.9 Config controller did not check properly config name (I1.1)** <br>
When passing invalid configuration names to the config API that did lead to strange errors not properly logged but disclosing some server paths.

**[TRANSLATE-5729](https://jira.translate5.net/browse/TRANSLATE-5729): Import/Export - "annotates source column" for empty comment** <br>
Empty XLF notes were creating empty comments on import, now empty notes are just ignored.

**[TRANSLATE-5718](https://jira.translate5.net/browse/TRANSLATE-5718): Main back-end mechanisms (Worker, Logging, etc.) - Fix possibility to get and manipulate data on server side** <br>
Fix possibility to get and manipulate data on server side


**[TRANSLATE-5705](https://jira.translate5.net/browse/TRANSLATE-5705): Workflows - Task workflow step calculated incorrectly** <br>
Fix task workflow step recalculation in some specific cases.

**[TRANSLATE-5668](https://jira.translate5.net/browse/TRANSLATE-5668): Export - COTI Export for connected tasks exports only last finished task correctly** <br>
COTI: Fix export of connected tasks

**[TRANSLATE-5388](https://jira.translate5.net/browse/TRANSLATE-5388): TermPortal - CrossReference-attributes problem** <br>
FIXED: unstable validity detection for attributes of type 'crossReference' at termEntry-level

**[TRANSLATE-4060](https://jira.translate5.net/browse/TRANSLATE-4060): Editor general - selection of tag-view mode in editor should be persistent** <br>
FIXED: Segment tags visibility mode is now persisted into user preferences


## [7.42.3] - 2026-09-05

### Important Notes:
 


### Changed
**[TRANSLATE-5730](https://jira.translate5.net/browse/TRANSLATE-5730): Package Ex and Re-Import, TermTagger integration, TrackChanges - Sequence of tags may cause error on term tagging** <br>
Fix tag sequence issues


### Bugfixes
**[TRANSLATE-5736](https://jira.translate5.net/browse/TRANSLATE-5736): TermTagger integration - Tags have invalid overlapping start positions** <br>
Fix term tagging in segments with html entities


## [7.42.2] - 2026-08-31

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5728](https://jira.translate5.net/browse/TRANSLATE-5728): General - Too few arguments to function in SynchronisationService::create** <br>
Fix problem where terminology synchronization produces error.

**[TRANSLATE-5727](https://jira.translate5.net/browse/TRANSLATE-5727): Excel ex- and re-import - Error appears in case Excel reimport generates error on the backend** <br>
Fixed UI crash that might apper in case Excel reimport produces error


## [7.42.1] - 2026-08-28

### Important Notes:
 


### Added
**[TRANSLATE-5454](https://jira.translate5.net/browse/TRANSLATE-5454): VisualReview / VisualTranslation - Align order of workfiles on the visual** <br>
7.42.0: Visual: Align the order of workfiles on the visual
7.42.1:  Fix for loading of visual files in the UI


### Bugfixes
**[TRANSLATE-5726](https://jira.translate5.net/browse/TRANSLATE-5726): General, MatchAnalysis & Pretranslation, translate5 AI - AI pre-translation fails when a term ends with a quote character** <br>
FIX: pre-translation with AI may fails when a text/segment was ending with a quote 


## [7.42.0] - 2026-08-27

### Important Notes:
 


### Added
**[TRANSLATE-5572](https://jira.translate5.net/browse/TRANSLATE-5572): translate5 AI - MQM-based TQE: AI marks MQM issues, translate5 calculates the match rate** <br>
New feature where AI will suggest translation issues in the segments and with the help of MQM tags those issues are marked visible in editor.

**[TRANSLATE-5455](https://jira.translate5.net/browse/TRANSLATE-5455): VisualReview / VisualTranslation - Visual: Option for Synchrounous scrolling** <br>
Visual: Add option to scroll the visual synchronously

**[TRANSLATE-5454](https://jira.translate5.net/browse/TRANSLATE-5454): VisualReview / VisualTranslation - Align order of workfiles on the visual** <br>
Visual: Align the order of workfiles on the visual


### Changed
**[TRANSLATE-5721](https://jira.translate5.net/browse/TRANSLATE-5721): General - Broken tests + wrong symlink** <br>
Improve internal testing system

**[TRANSLATE-5693](https://jira.translate5.net/browse/TRANSLATE-5693): General - Update JS libraries reported by npm audit** <br>
Updated some JS dependencies

**[TRANSLATE-5650](https://jira.translate5.net/browse/TRANSLATE-5650): job coordinator - Create user jobs from default coordinator user jobs when Coordinator job is created** <br>
Create user jobs from default coord user jobs when Coordinator job is created

**[TRANSLATE-5614](https://jira.translate5.net/browse/TRANSLATE-5614): TermTagger integration - Use TermTagger as word finder** <br>
Redo Term Tagger integration logic.

**[TRANSLATE-5602](https://jira.translate5.net/browse/TRANSLATE-5602): VisualReview / VisualTranslation - Visual: Add warning that with mixed format Imports a PDF will be exported as HTML** <br>
Visual improvement: Add a warning if a PDF is used as workfile together with other formats when the visual PDF import is active. In case of mixed workfiles the PDF would be exported as HTML.


### Bugfixes
**[TRANSLATE-5724](https://jira.translate5.net/browse/TRANSLATE-5724): Workflows - Coordinator is prohibited to open first job in task** <br>
Allow Coordinator to open his first job in task with "no workflow" step.

**[TRANSLATE-5704](https://jira.translate5.net/browse/TRANSLATE-5704): TBX-Import - TBX import fails on existing transacGrp with empty person link** <br>
Fixed TBX re-import failures caused by legacy transaction metadata with missing person links.

**[TRANSLATE-5593](https://jira.translate5.net/browse/TRANSLATE-5593): LanguageResources - Review security of ExtJS iframe file upload responses (jsontext / text/html)** <br>
Enhanced content type handling to improve system security.   

**[TRANSLATE-5587](https://jira.translate5.net/browse/TRANSLATE-5587): Security Related - JS lib DOMPurify is outdated** <br>
The DOMpurify library for content sanitation was outdated. 

**[TRANSLATE-5426](https://jira.translate5.net/browse/TRANSLATE-5426): Import/Export - BUG: "Remove framing tags" feature may leave leading/trailing whitespace in the segment** <br>
FIX: The "ignoreFramingTags" option in the import may left leading/trailing whitespace in the segment

**[TRANSLATE-5347](https://jira.translate5.net/browse/TRANSLATE-5347): job coordinator, User Management, Workflows - Copy default user assignments not respecting job type** <br>
Fixed bugs with default user assignments copying


## [7.41.6] - 2026-08-25

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5723](https://jira.translate5.net/browse/TRANSLATE-5723): Workflows - Task remains locked after setting status open to unconfirmed job in project overview** <br>
Fix task locking logic

**[TRANSLATE-5722](https://jira.translate5.net/browse/TRANSLATE-5722): Editor general - Linebreaks only visualized in the editable fields** <br>
Fixed styling issue which caused linebreaks to look like linebreaks only in sourceEdit and targetEdit fields.

**[TRANSLATE-5720](https://jira.translate5.net/browse/TRANSLATE-5720): Task Management - Task remains locked after failing to assign an already assigned user job** <br>
Release task lock after failing to assign an already assigned user job

**[TRANSLATE-5712](https://jira.translate5.net/browse/TRANSLATE-5712): file format settings - OKAPI: CodeFinder Rules create invalid properties, error in IDML editor** <br>
FIX In the File Format Settings all Formats utilizing CodeFinder rules may create faulty properties when editing, the IDML editor created errors when defining formatting threshholds

**[TRANSLATE-4323](https://jira.translate5.net/browse/TRANSLATE-4323): Editor general - moved tags inserted as text after external editing in excel** <br>
7.41.6: The remove algorithm was ignoring the order of the nesting when removing nested tags, what may lead to changed nesting-order or changed nesting of bordering singular tags
7.41.4: Excel reimport produced errors when a lot of nested tags were given
7.37.7: Excel reimport lost tags when importing with track changes.


## [7.41.5] - 2026-08-21

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5717](https://jira.translate5.net/browse/TRANSLATE-5717): Editor general, VisualReview / VisualTranslation - Error rowToEditOrigHeight** <br>
Fixed bug which caused UI error in visual tasks time to time

**[TRANSLATE-5716](https://jira.translate5.net/browse/TRANSLATE-5716): MatchAnalysis & Pretranslation - Match analysis: wrong categorization in the Trados-compatible XML report** <br>
Filter out and ignore invalid segment match rates from resources.

**[TRANSLATE-5701](https://jira.translate5.net/browse/TRANSLATE-5701): Export - SDLXLIFF Export: Fix redundant structure tag generated during track changes export** <br>
SDLXLIFF Export: Fix redundant structure tag generated during track changes export

**[TRANSLATE-5700](https://jira.translate5.net/browse/TRANSLATE-5700): Editor general - "Show repetitions and hide first" works incorrectly** <br>
Now first segment to hide in repetition filtering always chosen by segment number in task.

**[TRANSLATE-5699](https://jira.translate5.net/browse/TRANSLATE-5699): InstantTranslate - InstantTranslate: Error in check if task is pretranslated** <br>
InstantTranslate: Fixed checking if file translation is fully pretranslated and can be downloaded

**[TRANSLATE-5640](https://jira.translate5.net/browse/TRANSLATE-5640): Editor general, TrackChanges - Tag is duplicated when drag'n'dropping it to different location** <br>
Fixed bug which may produce tag dupplicates in some cases when drag'n'drop a tag to a different location within the same segment

**[TRANSLATE-5519](https://jira.translate5.net/browse/TRANSLATE-5519): Editor general - for some segments status "reviewed, unchanged" broken** <br>
Fix setting of segment status for Reviewer role


## [7.41.4] - 2026-08-20

### Important Notes:
 


### Added
**[TRANSLATE-5226](https://jira.translate5.net/browse/TRANSLATE-5226): translate5 AI - Speed up of AI-based pre-translations by parallelization of requests to the AI** <br>
7.41.4: Some fixes regarding batch parallelism
7.41.0: Improve pre-translation speed when using AI resources.


### Changed
**[TRANSLATE-5471](https://jira.translate5.net/browse/TRANSLATE-5471): VisualReview / VisualTranslation - Do not Export outdated annotations in a Visual to PDF** <br>
Visual: Exclude outdated annotations from the visual export


### Bugfixes
**[TRANSLATE-5715](https://jira.translate5.net/browse/TRANSLATE-5715): Auto-QA - QA incorrectly reports tag errors** <br>
Fix QA checks for Content Protection tags

**[TRANSLATE-5647](https://jira.translate5.net/browse/TRANSLATE-5647): Editor general - Styling issue in editor when there is a tag deletion** <br>
Fixed styling issue which may cause the black line appear in the middle of the editor.

**[TRANSLATE-5639](https://jira.translate5.net/browse/TRANSLATE-5639): Workflows - Workflow: users of different workflow steps can work on tasks simultaneously** <br>
Forbid users to work on task before their turn.

**[TRANSLATE-4323](https://jira.translate5.net/browse/TRANSLATE-4323): Editor general - moved tags inserted as text after external editing in excel** <br>
7.41.4: Excel reimport produced errors when a lot of nested tags were given
7.37.7: Excel reimport lost tags when importing with track changes.


## [7.41.3] - 2026-08-18

### Important Notes:
 


### Changed
**[TRANSLATE-5709](https://jira.translate5.net/browse/TRANSLATE-5709): Workflows - Schedule workers in preparation state in hotfloder plugins** <br>
Schedule workers in preparation state in hotfolder plugins

**[TRANSLATE-5706](https://jira.translate5.net/browse/TRANSLATE-5706): file format settings - OKAPI: Prevent Export-Worker run twice at a time for a task** <br>
Enhancement: With workflow-Actions it can happen, a task-export is triggered twice. To prevent corrupted exports we prevent, an OKAPI Export workers can run parallel for a task


### Bugfixes
**[TRANSLATE-5708](https://jira.translate5.net/browse/TRANSLATE-5708): Workflows - Workflow logic works incorrectly** <br>
Fix workflow actions handling

**[TRANSLATE-5698](https://jira.translate5.net/browse/TRANSLATE-5698): VisualReview / VisualTranslation - Comment navigation for annotations does not work properly** <br>
FIX: Comment Navigation in Grid does not highlight correct Annotations when page-numbers are greater 8

**[TRANSLATE-5622](https://jira.translate5.net/browse/TRANSLATE-5622): translate5 AI - translate5 AI: A system-message  textfield will not grow properly when pasting text** <br>
FIX: A system-message component was not growing properly when text had been pasted

**[TRANSLATE-5578](https://jira.translate5.net/browse/TRANSLATE-5578): Editor general - Improper zooming when using mouse wheel** <br>
Fixed behavior of the zoom in/out with ctrl + mouse wheel


## [7.41.2] - 2026-08-13

### Important Notes:
 


### Changed
**[TRANSLATE-5669](https://jira.translate5.net/browse/TRANSLATE-5669): PlunetConnector - Plugin PlunetConnector: respect runtimeOptions.import.edit100PercentMatch on task creation** <br>
Plugin PlunetConnector: respect config runtimeOptions.import.edit100PercentMatch for tasks created by Plugin PlunetConnector

**[TRANSLATE-5595](https://jira.translate5.net/browse/TRANSLATE-5595): LanguageResources, translate5 AI - Make Azure and OpenAI model configurable for existing language resources** <br>
Engine field in model properties modal is now editable for Azure language resources


### Bugfixes
**[TRANSLATE-5692](https://jira.translate5.net/browse/TRANSLATE-5692): Editor general - E1334 DeepL error in task log is missing concrete error message - improve glossary error handling** <br>
Some DeepL errors did not properly write the error to the task log

**[TRANSLATE-5658](https://jira.translate5.net/browse/TRANSLATE-5658): Workflows - task state not respecting workflow state when last step deleted in PrintApproval workflow** <br>
Send Visual Approval e-mail if last open Print Approval job was deleted

**[TRANSLATE-5642](https://jira.translate5.net/browse/TRANSLATE-5642): Editor general - Optimize max_parallel handling for scalable pooled services** <br>
Improve throughput for scalable pooled services by allowing configurable parallel worker capacity per reported service endpoint.

**[TRANSLATE-5629](https://jira.translate5.net/browse/TRANSLATE-5629): file format settings - File-Format-Settings: XLIFF filter is not editable in the GUI** <br>
FIX: The XLIFF Filter was not editable with the GUI

**[TRANSLATE-5581](https://jira.translate5.net/browse/TRANSLATE-5581): Editor general - Segment menu doesn't disappear when clicking on the menu items** <br>
Add hiding segment menu when click on "Copy segment source to target" in current segment menu

**[TRANSLATE-5575](https://jira.translate5.net/browse/TRANSLATE-5575): Client management - Filter in client tab also effects list of clients on create project** <br>
FIXED: Customers dropdown in Project Wizard is not affected anymore by filtering in Clients tab, if any applied

**[TRANSLATE-5549](https://jira.translate5.net/browse/TRANSLATE-5549): Editor general - delete tag by hitting backspace only once** <br>
Now tag is deleted by pressing backspace or del key only once instead of two times.

**[TRANSLATE-5503](https://jira.translate5.net/browse/TRANSLATE-5503): Repetition editor - repetition editor: "only replace if target is empty" not respected** <br>
Fix "only replace if target is empty" behaviour


## [7.41.1] - 2026-07-30

### Important Notes:
 


### Added
**[TRANSLATE-3361](https://jira.translate5.net/browse/TRANSLATE-3361): Main back-end mechanisms (Worker, Logging, etc.) - Speed up initial loading of translate5** <br>
7.41.1: BETA role out build JS files for faster application loading - currently disabled must be enabled in application.ini


### Changed
**[TRANSLATE-5362](https://jira.translate5.net/browse/TRANSLATE-5362): Import/Export - COTI: Use more fields from COTI.xml as task params** <br>
7.41.1: Fix to re-enable usage of custom fields UI
7.38.0: Use more fields from COTI.xml as task params


### Bugfixes
**[TRANSLATE-5664](https://jira.translate5.net/browse/TRANSLATE-5664): Editor general - Remove obsolete worker API endpoint** <br>
7.41.1: Removed an obsolete worker API endpoint that is no longer required for background processing.
7.40.6: Just disabled the endpoint in the backport release

**[TRANSLATE-5663](https://jira.translate5.net/browse/TRANSLATE-5663): Editor general - Avoid exposing internal PHP error details in REST responses** <br>
Reduced internal diagnostic details returned in REST error responses.

**[TRANSLATE-5662](https://jira.translate5.net/browse/TRANSLATE-5662): Editor general - Sanitize task custom field schema updates** <br>
Fixed unsafe SQL generation when creating task custom fields.

**[TRANSLATE-5661](https://jira.translate5.net/browse/TRANSLATE-5661): Editor general - Improve XLIFF import metadata parsing** <br>
Improved parsing of translate5-specific XLIFF metadata during import.

**[TRANSLATE-5641](https://jira.translate5.net/browse/TRANSLATE-5641): Editor general - Add Logging and warning if a segment saving does not save the actual content (presumably due to mobile network latencies)** <br>
7.40.6 / 7.41.1: FIX: Detected segment savings that actually are not saved are only logged due to many false-positive detections 
7.40.5: FIX: Add detection and warning of segment savings that actually were not saved presumably due to high mobile network latencies

**[TRANSLATE-5601](https://jira.translate5.net/browse/TRANSLATE-5601): VisualReview / VisualTranslation - Visual: Pretranslation of WYSIWYG stops when left frame is invisible** <br>
FIX: Prestranslation of WYSIWYG may fails if left frame of the visual is hidden

**[TRANSLATE-5006](https://jira.translate5.net/browse/TRANSLATE-5006): Import/Export - Multiple problems with segment materialised view** <br>
7.41.1: general role out of the feature
7.29.6: The materialized views of per task segment data are created as innodb tables and cleaned up daily only now


## [7.41.0] - 2026-07-28

### Important Notes:
 

### Added
**[TRANSLATE-5226](https://jira.translate5.net/browse/TRANSLATE-5226): translate5 AI - Speed up of AI-based pre-translations by parallelization of requests to the AI** <br>
Improve pre-translation speed when using AI resources.

**[TRANSLATE-4986](https://jira.translate5.net/browse/TRANSLATE-4986): InstantTranslate - SSO: add possibility to define multiple clients for user** <br>
7.41.0: arrays of clients are directly supported, not only comma separated lists
7.40.5: Make role validation more flexible for special use cases
7.37.4: The custom customer claim now supports multiple customers as coma separated values.


### Changed
**[TRANSLATE-5630](https://jira.translate5.net/browse/TRANSLATE-5630): MatchAnalysis & Pretranslation - Add test to cover pre-translation of repetitions with MT resource** <br>
Provide additional tests

**[TRANSLATE-5543](https://jira.translate5.net/browse/TRANSLATE-5543): Main back-end mechanisms (Worker, Logging, etc.) - Change theRootCause.io error-window** <br>
When error pops, user will now be informed about that re-login is needed, and logout is now done on error submit


### Bugfixes
**[TRANSLATE-5656](https://jira.translate5.net/browse/TRANSLATE-5656): Editor general - Correct Dari language direction flag** <br>
Corrected the Dari language direction flag so Dari is handled as right to left.

**[TRANSLATE-5651](https://jira.translate5.net/browse/TRANSLATE-5651): Editor general - Introduce reusable frontend logging component** <br>
Improve frontend diagnostics by centralizing custom and system log submission in a reusable JavaScript component.

**[TRANSLATE-5574](https://jira.translate5.net/browse/TRANSLATE-5574): TermPortal - TermPortal solve XSS attack vectors** <br>
7.41.0: Correct some string sanitations and fixed some translations
7.39.1: Fixed some XSS vulnerabilities in Termportal

**[TRANSLATE-5547](https://jira.translate5.net/browse/TRANSLATE-5547): Editor general - Several issues in editor** <br>
Added writing debug information needed for improving editor stability


## [7.40.7] - 2026-07-30

### Bugfixes
**[TRANSLATE-5664](https://jira.translate5.net/browse/TRANSLATE-5664): Editor general - Remove obsolete worker API endpoint** <br>
7.41.1: Removed an obsolete worker API endpoint that is no longer required for background processing.
7.40.6: Just disabled the endpoint in the backport release

**[TRANSLATE-5661](https://jira.translate5.net/browse/TRANSLATE-5661): Editor general - Improve XLIFF import metadata parsing** <br>
Improved parsing of translate5-specific XLIFF metadata during import.


## [7.40.6] - 2026-07-29

### Important Notes:
 

### Bugfixes
**[TRANSLATE-5641](https://jira.translate5.net/browse/TRANSLATE-5641): Editor general - Add Logging and warning if a segment saving does not save the actual content (presumably due to mobile network latencies)** <br>
7.40.6 / 7.41.1: FIX: Detected segment savings that actually are not saved are only logged due to many false-positive detections 
7.40.5: FIX: Add detection and warning of segment savings that actually were not saved presumably due to high mobile network latencies


## [7.40.5] - 2026-07-27

### Important Notes:
 


### Added
**[TRANSLATE-4986](https://jira.translate5.net/browse/TRANSLATE-4986): InstantTranslate - SSO: add possibility to define multiple clients for user** <br>
7.40.5: Make role validation more flexible for special use cases
7.37.4: The custom customer claim now supports multiple customers as coma separated values.


### Changed
**[TRANSLATE-5646](https://jira.translate5.net/browse/TRANSLATE-5646): Hotfolder Import - Notify responsible manager for Hotfolder task export fails** <br>
Notify responsible manager if hotfolder task export fails

**[TRANSLATE-5597](https://jira.translate5.net/browse/TRANSLATE-5597): Installation & Update - Implement per-package integrity manifests for installation integrity checks** <br>
Added integrity checks for translate5 installations. The system can now detect locally modified, missing, or unexpected additional files.

**[TRANSLATE-5463](https://jira.translate5.net/browse/TRANSLATE-5463): Export - Preserve Content Protection in Export(Package export)** <br>
New feature where we can configure if the protected content will be exported as tags or un-protected.


### Bugfixes
**[TRANSLATE-5643](https://jira.translate5.net/browse/TRANSLATE-5643): TermTagger integration - Fix track changes handling in TermTagger integration logic** <br>
Fix track changes handling in TermTagger integration logic

**[TRANSLATE-5641](https://jira.translate5.net/browse/TRANSLATE-5641): Editor general - Add Logging and warning if a segment saving does not save the actual content (presumably due to mobile network latencies)** <br>
FIX: Add detection and warning of segment savings that actually were not saved presumably due to high mobile network latencies

**[TRANSLATE-5635](https://jira.translate5.net/browse/TRANSLATE-5635): Editor general - JS: document-selection-wrong-position {"range":{"start":{"root":"main","path":[0,65],"stickiness":"toNone"},"end":{"root":"main","path":[0,65],"stickin...** <br>
7.40.5: Fixed another small bug introduced with previous bugfix
7.40.4: Fixed error which may caused some segments to cause error on opening. Fixed bug with calculating pixel length for some unicode characters.

**[TRANSLATE-5625](https://jira.translate5.net/browse/TRANSLATE-5625): Hotfolder Import - Add command to initiate HOTFOLDER exports by CLI** <br>
Add command to trigger Hotfolder-exports via CLI

**[TRANSLATE-5623](https://jira.translate5.net/browse/TRANSLATE-5623): TermPortal - RootCause: Cannot read properties of null (reading 'first')** <br>
FIXED: added a small delay to make sure collection list component is initialized


## [7.40.4] - 2026-07-22

### Important Notes:
#### [TRANSLATE-5553](https://jira.translate5.net/browse/TRANSLATE-5553)
The runtimeOptions.import.fileparser.options.protectTags is removed in favour of using Okapi for doing similar things.
 


### Changed
**[TRANSLATE-5474](https://jira.translate5.net/browse/TRANSLATE-5474): usability language resources - Warn user of mismatch of language resource and task language pairs** <br>
Warn user of mismatch of language resource and task language pairs


### Bugfixes
**[TRANSLATE-5637](https://jira.translate5.net/browse/TRANSLATE-5637): job coordinator - Error on change of job step by Coordinator** <br>
Provide user friendly message for invalid job step provided by Coordinator

**[TRANSLATE-5635](https://jira.translate5.net/browse/TRANSLATE-5635): Editor general - JS: document-selection-wrong-position {"range":{"start":{"root":"main","path":[0,65],"stickiness":"toNone"},"end":{"root":"main","path":[0,65],"stickin...** <br>
Fixed error which may caused some segments to cause error on opening. Fixed bug with calculating pixel length for some unicode characters.

**[TRANSLATE-5634](https://jira.translate5.net/browse/TRANSLATE-5634): Editor general - JS: row.getHtml is not a function** <br>
UI error fixed: row.getHtml is not a function

**[TRANSLATE-5631](https://jira.translate5.net/browse/TRANSLATE-5631): General - Server Error: _clone method called on non-object** <br>
Fix logger error

**[TRANSLATE-5627](https://jira.translate5.net/browse/TRANSLATE-5627): Workflows - Workflow finished even though workflow step is still open** <br>
Fix workflow step recalculation for Coordinator group jobs

**[TRANSLATE-5624](https://jira.translate5.net/browse/TRANSLATE-5624): Editor general - Clean up stale temporary files in data/tmp and font-lib system tmp files** <br>
Stale temporary files in translate5's tmp directory and leftover font processing files are cleaned up automatically once per day.

**[TRANSLATE-5553](https://jira.translate5.net/browse/TRANSLATE-5553): Import/Export - Remove implementation and protectTags config** <br>
The runtimeOptions.import.fileparser.options.protectTags is removed in favour of using Okapi for doing similar things.

**[TRANSLATE-5545](https://jira.translate5.net/browse/TRANSLATE-5545): VisualReview / VisualTranslation - Visual: When visual is hidden, highlighting a segment may triggers an JS-error** <br>
FIX: When visual is hidden, highlighting/selecting a segment may causes a JS error

**[TRANSLATE-5510](https://jira.translate5.net/browse/TRANSLATE-5510): LanguageResources, Workflows - locked segments will be saved to master TM on workflow finish** <br>
Added ignoring locked segments during reimporting segments to master TM on task finish


## [7.40.3] - 2026-07-16

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5626](https://jira.translate5.net/browse/TRANSLATE-5626): MatchAnalysis & Pretranslation - Repetition propagation: wrong tag sequence used** <br>
Fixed repetition propagation in pre-translation for MT resources

**[TRANSLATE-5541](https://jira.translate5.net/browse/TRANSLATE-5541): file format settings - CSV import does not work with OKAPI nor with the internal CSV parser** <br>
FIX: csv-files could not be imported anymore because OKAPIs okf_multiparser Filter does not work properly, use okf_table_csv instead.
FIX: internal CSV parser to properly process UTF-8 files with BOM


## [7.40.2] - 2026-07-15

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5620](https://jira.translate5.net/browse/TRANSLATE-5620): Editor general - XLIFF tag dialects: missing text on result restore when a paired tag carries the placeable marker** <br>
Fix for a problem where decoding protected content can wrongly evaluate non protected/placeable tags.

**[TRANSLATE-5619](https://jira.translate5.net/browse/TRANSLATE-5619): t5memory - Error on import of TMX file with whitespaces in name** <br>
Error was popping on import of TMX file with whitespaces in name.
Issue is now fixed


## [7.40.1] - 2026-07-13

### Important Notes:
 


### Changed
**[TRANSLATE-5324](https://jira.translate5.net/browse/TRANSLATE-5324): TermPortal - Fetching attributes for all terms in a termEntry** <br>
TermPortal HTTP API response is now ready to work with simplified UI → already in 7.40.0 but missed in changelog

**[TRANSLATE-5159](https://jira.translate5.net/browse/TRANSLATE-5159): TermPortal - Link custom attributes to specific TermCollection** <br>
custom/proprietary attribute datatypes are now linked only to TermCollections these datatypes were originating from → already in 7.40.0 but missed in changelog


### Bugfixes
**[TRANSLATE-5618](https://jira.translate5.net/browse/TRANSLATE-5618): TM Maintenance - Editor banner is visible in tm maintenance** <br>
Removed Rich Text Editor banner in TM Maintenance interface

**[TRANSLATE-5616](https://jira.translate5.net/browse/TRANSLATE-5616): TrackChanges - Unable to delete characters at segment start in case trackchanges are invisible** <br>
Fixed error which may prevent characters at the beginning of the segment to be deleted if trackchanges are active, but invisible for user or hidden.

**[TRANSLATE-5615](https://jira.translate5.net/browse/TRANSLATE-5615): Editor general - Editing History Export is Broken in case a Language-Resource was deleted** <br>
FIX: Editing history export failed when language-resource used for pretranslation was deleted

**[TRANSLATE-5589](https://jira.translate5.net/browse/TRANSLATE-5589): ConnectWorldserver - Private Plugin ConnectWorldserver. Set task lockLocked** <br>
Plugin ConnectWorldserver now sets attribute "lockLocked" on creating projects/tasks. Then sdlxliff locked segments are also locked in Translate5.

**[TRANSLATE-5504](https://jira.translate5.net/browse/TRANSLATE-5504): Editor general - Fix "Open next segment" logic** <br>
Fix "Open next segment" logic


## [7.40.0] - 2026-07-12

### Important Notes:
#### [TRANSLATE-5213](https://jira.translate5.net/browse/TRANSLATE-5213)
Introduce a slim user friendly TermPortal for term searchers.
If you have customized UI texts via client-specific overwrite please contact us before installing this release.
 


### Added
**[TRANSLATE-5472](https://jira.translate5.net/browse/TRANSLATE-5472): TermPortal - Per-level visiblity for basic & proprietary attributes, and for properties** <br>
Added ability to define per-level visibility for static properties and attribute datatypes

**[TRANSLATE-5443](https://jira.translate5.net/browse/TRANSLATE-5443): KPI Statistics - New editor columns for Levenshtein and post-editing time** <br>
New segment columns for levenshtein and post editing statistics.

**[TRANSLATE-5289](https://jira.translate5.net/browse/TRANSLATE-5289): kpi - Export Levenshtein distance, post-editing time and TQE in "Export editing history per workflow step"** <br>
Levenshtein distance and post editing time is included in editing history export.

**[TRANSLATE-5213](https://jira.translate5.net/browse/TRANSLATE-5213): TermPortal - TermPortal: Very simple UI for "search only"** <br>
Introduce a slim user friendly TermPortal for term searchers.

**[TRANSLATE-4441](https://jira.translate5.net/browse/TRANSLATE-4441): LanguageResources, TermPortal - TermCollection statistics** <br>
Introduce statistics for TermCollections

**[TRANSLATE-3034](https://jira.translate5.net/browse/TRANSLATE-3034): TermPortal - Manage custom attributes in TermPortal GUI** <br>
Added ability to create/update/delete proprietary attribute datatypes


### Changed
**[TRANSLATE-5594](https://jira.translate5.net/browse/TRANSLATE-5594): Editor general - Show "Leave task" popup even if task has critical QA errors** <br>
Show "Leave task" popup even if task has critical QA errors, still an information about the QA errors is popping up.

**[TRANSLATE-5544](https://jira.translate5.net/browse/TRANSLATE-5544): Package Ex and Re-Import - Improve user permissions for Translator package export** <br>
Improve user permissions for Translator package export

**[TRANSLATE-5413](https://jira.translate5.net/browse/TRANSLATE-5413): MatchAnalysis & Pretranslation - pretranslate internal fuzzy** <br>
Do not skip pre-translation of segments if internal fuzzy is active.


### Bugfixes
**[TRANSLATE-5584](https://jira.translate5.net/browse/TRANSLATE-5584): Workflows - job coordinator does not receive finish job notification** <br>
Make it possible for Coordinator to receive e-mail when group user finishes his job




## [7.39.4] - 2026-07-16

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5626](https://jira.translate5.net/browse/TRANSLATE-5626): MatchAnalysis & Pretranslation - Repetition propagation: wrong tag sequence used** <br>
Fixed repetition propagation in pre-translation for MT resources

**[TRANSLATE-5620](https://jira.translate5.net/browse/TRANSLATE-5620): Editor general - XLIFF tag dialects: missing text on result restore when a paired tag carries the placeable marker** <br>
Fix for a problem where decoding protected content can wrongly evaluate non protected/placeable tags.


## [7.39.3] - 2026-07-13

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5616](https://jira.translate5.net/browse/TRANSLATE-5616): TrackChanges - Unable to delete characters at segment start in case trackchanges are invisible** <br>
Fixed error which may prevent characters at the beginning of the segment to be deleted if trackchanges are active, but invisible for user or hidden.


## [7.39.2] - 2026-07-08

### Important Notes:
 


### Changed
**[TRANSLATE-5609](https://jira.translate5.net/browse/TRANSLATE-5609): Hotfolder Import - Add retry for filesystem operations** <br>
Add retry for filesystem operations

**[TRANSLATE-5534](https://jira.translate5.net/browse/TRANSLATE-5534): Editor general, TermTagger integration - Improve terms markup** <br>
Improved styling for terms markup.

**[TRANSLATE-5483](https://jira.translate5.net/browse/TRANSLATE-5483): SpellCheck (LanguageTool integration) - Improvements for spellchecker** <br>
Several improvements and bugfixes to the SpellChecker UI

**[TRANSLATE-5436](https://jira.translate5.net/browse/TRANSLATE-5436): User Management - Hide PM Light role** <br>
Hide PM Light role. Role is deprecated and will be removed.

**[TRANSLATE-5236](https://jira.translate5.net/browse/TRANSLATE-5236): Docker Setup - Create new docker image to build sencha applications** <br>
Create new docker image to build sencha applications


### Bugfixes
**[TRANSLATE-5588](https://jira.translate5.net/browse/TRANSLATE-5588): translate5 AI - Improve RAG Management: Post release fixes** <br>
OpenAI Rag Management Improvements:
* Add description for Exampleset-settings in the RAG
* Add SaveAs-button for prompts in the RAG


**[TRANSLATE-5577](https://jira.translate5.net/browse/TRANSLATE-5577): file format settings - OKAPI: XSLT Files are prepended before SRXs but they must be in the same order as the steps** <br>
FIX: Pipelines with an XSLT step not being the first step were invalidly packed

**[TRANSLATE-5573](https://jira.translate5.net/browse/TRANSLATE-5573): InstantTranslate, User Management - changing UI language in InstantTranslate not working** <br>
Fix problem where language switch is not working in instant-translate.

**[TRANSLATE-5554](https://jira.translate5.net/browse/TRANSLATE-5554): localization - Small Localization Problem** <br>
FIX minor localization quirk

**[TRANSLATE-5508](https://jira.translate5.net/browse/TRANSLATE-5508): Editor general - Editor history is not cleared between segments** <br>
Fixed error related to editing history which was shared between different segments editing

**[TRANSLATE-5497](https://jira.translate5.net/browse/TRANSLATE-5497): Workflows - view only role will block workflow to finish** <br>
view only jobs did block normal workflow flow, this is fixed

**[TRANSLATE-5464](https://jira.translate5.net/browse/TRANSLATE-5464): Editor general, SpellCheck (LanguageTool integration) - Spell-Check looses "ignore state" and is not always triggered** <br>
False positive state of the spellcheck error now persists after segment is saved in case it has the same position in the segment. Fixed spellcheck qualities appearing after using "Save segment and go to next".

**[TRANSLATE-5445](https://jira.translate5.net/browse/TRANSLATE-5445): SpellCheck (LanguageTool integration) - Make SpellCheck to treat segments as separate sentences** <br>
FIXED: SpellCheck now treats segments as separate sentences


## [7.39.1] - 2026-06-30

### Important Notes:
#### [TRANSLATE-5585](https://jira.translate5.net/browse/TRANSLATE-5585)
Update/pull of the translate5/okapi docker container is required
 


### Changed
**[TRANSLATE-5585](https://jira.translate5.net/browse/TRANSLATE-5585): Okapi integration - New OKAPI 1.49 snapshot 2** <br>
Added new okapi version 1.49-snapshot-2

**[TRANSLATE-5400](https://jira.translate5.net/browse/TRANSLATE-5400): t5memory - Wait to acquire lock on t5memory queries** <br>
Wait to acquire lock on t5memory queries to improve user experience in UI


### Bugfixes
**[TRANSLATE-5582](https://jira.translate5.net/browse/TRANSLATE-5582): Export - Error on Export of track changes in sdlxliff** <br>
Fix Export of track changes in sdlxliff

**[TRANSLATE-5576](https://jira.translate5.net/browse/TRANSLATE-5576): TM Maintenance - Reorganise status for search in language resource popups too often** <br>
Improve t5memory status check

**[TRANSLATE-5574](https://jira.translate5.net/browse/TRANSLATE-5574): TermPortal - TermPortal solve XSS attack vectors** <br>
7.39.1: Fixed some XSS vulnerabilities in Termportal

**[TRANSLATE-5564](https://jira.translate5.net/browse/TRANSLATE-5564): translate5 AI - FIX extJs error when refreshing segment** <br>
FIX bug with missing reference when refreshing segment

**[TRANSLATE-5528](https://jira.translate5.net/browse/TRANSLATE-5528): t5memory - TMX export dir composed incorrectly** <br>
Fix TMX export dir compose logic


## [7.39.0] - 2026-06-25

### Important Notes:
 


### Changed
**[TRANSLATE-5557](https://jira.translate5.net/browse/TRANSLATE-5557): Hotfolder Import - Rename Hotfolder plugin** <br>
Rename Hotfolder plugin

**[TRANSLATE-5420](https://jira.translate5.net/browse/TRANSLATE-5420): translate5 AI - Improve RAG Management: Add "Add new prompt" Button** <br>
Improve RAG Management: Added "add prompt" button

**[TRANSLATE-5419](https://jira.translate5.net/browse/TRANSLATE-5419): translate5 AI - Improve RAG Management: Add sent prompt preview just as in training window** <br>
Improve RAG Management: Add sent prompt preview just as in training window

**[TRANSLATE-5418](https://jira.translate5.net/browse/TRANSLATE-5418): translate5 AI - Improve RAG Management: Save As, Combine Action Buttons & Title Bar** <br>
Improve RAG Management: Added "Save As", combined action buttons & prompt title bar

**[TRANSLATE-5417](https://jira.translate5.net/browse/TRANSLATE-5417): translate5 AI - Improve RAG Management: Add Reordering capabilities of Prompts via drag & drop, fix removal** <br>
Improve RAG Management: Added reordering capabilities of prompts via drag & drop

**[TRANSLATE-5416](https://jira.translate5.net/browse/TRANSLATE-5416): translate5 AI - Improve RAG Management: Remove Examples, remove "Add sys message"** <br>
Improve RAG Management: Remove Examples, remove "Add sys message"

**[TRANSLATE-5415](https://jira.translate5.net/browse/TRANSLATE-5415): translate5 AI - Translate5 AI: Improve RAG prompt management** <br>
Translate5 AI: Improved usability of RAG prompt management and solve sluggish UI problems due to too much components in the UI

**[TRANSLATE-5273](https://jira.translate5.net/browse/TRANSLATE-5273): Editor general - Tag-Conversation-Dialect: xliff** <br>
New tag conversion dialect Xliff and introduce repair capabilities for it.

**[TRANSLATE-5272](https://jira.translate5.net/browse/TRANSLATE-5272): Editor general - Tag conversation dialect** <br>
Introduce resource dialects. Configurable option for language resource where it is sellectable how resource talks to AI, MT etc.

**[TRANSLATE-5271](https://jira.translate5.net/browse/TRANSLATE-5271): Editor general - Xml tag repair: advance tag repair strategy** <br>
New repair strategy where missing or misplaced tags are proportionally placed based on source tag possition.

**[TRANSLATE-3666](https://jira.translate5.net/browse/TRANSLATE-3666): LanguageResources - Placeables and Content protection: Use placeables content also when requesting LLMs** <br>
Use the text content of Placeables also when requesting MachineTranslation Engines to improve the translations


### Bugfixes
**[TRANSLATE-5360](https://jira.translate5.net/browse/TRANSLATE-5360): Main back-end mechanisms (Worker, Logging, etc.) - Send valid xml with paired tag handler** <br>
7.39.0: Additional improvements, see separate issues in this release
7.36.1: Send valid xml tags with the xml paired tags tag dialect


## [7.38.1] - 2026-06-25

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5568](https://jira.translate5.net/browse/TRANSLATE-5568): Editor general - Prevent "Rich Text Editor" label appearing inside target segments** <br>
Fixed an issue where "Rich Text Editor" could appear inside opened target segments with a general approach (outdated assets in cache).


**[TRANSLATE-5550](https://jira.translate5.net/browse/TRANSLATE-5550): InstantTranslate, User Management - download of human-revised file restricted for InstantTranslate user** <br>
Enable export for human revision tasks for users with human revision roles.


## [7.38.0] - 2026-06-22

### Important Notes:
#### [TRANSLATE-5490](https://jira.translate5.net/browse/TRANSLATE-5490)
Update/pull of the translate5/okapi docker container is required
 


### Changed
**[TRANSLATE-5505](https://jira.translate5.net/browse/TRANSLATE-5505): Editor general - Remove check that prohibits saving an empty segment** <br>
Allow saving of empty segments

**[TRANSLATE-5490](https://jira.translate5.net/browse/TRANSLATE-5490): Okapi integration - Make okapi-longhorn_all-platforms_1.49.0-SNAPSHOT-2026-06-08 the new default in translate5** <br>
Added new okapi version 1.49-snapshot-1

**[TRANSLATE-5362](https://jira.translate5.net/browse/TRANSLATE-5362): Import/Export - COTI: Use more fields from COTI.xml as task params** <br>
Use more fields from COTI.xml as task params

**[TRANSLATE-5178](https://jira.translate5.net/browse/TRANSLATE-5178): Export - Export all tasks of a project from project menu** <br>
Added ability to export tasks of a project from project menu

**[TRANSLATE-4474](https://jira.translate5.net/browse/TRANSLATE-4474): LanguageResources - add new languages** <br>
Added Tigrinya languages to language list.


## [7.37.7] - 2026-06-18

### Important Notes:
#### [TRANSLATE-5490](https://jira.translate5.net/browse/TRANSLATE-5490)
Update/pull of the translate5/okapi docker container is required
 


### Changed
**[TRANSLATE-5531](https://jira.translate5.net/browse/TRANSLATE-5531): Editor general, Workflows - Add writing log when executing callback on workflow finish** <br>
Added writing a log record when workflow is finished and there is a callback URL configured for 'handleAllFinishOfARole'.

**[TRANSLATE-5524](https://jira.translate5.net/browse/TRANSLATE-5524): TermTagger integration - Add sublanguages where stemming is disabled for term tagging** <br>
Add sublanguages where stemming is disabled for term tagging

**[TRANSLATE-5490](https://jira.translate5.net/browse/TRANSLATE-5490): Okapi integration - Make okapi-longhorn_all-platforms_1.49.0-SNAPSHOT-2026-06-08 the new default in translate5** <br>
Added new okapi version 1.49-snapshot-1

**[TRANSLATE-5435](https://jira.translate5.net/browse/TRANSLATE-5435): InstantTranslate - Make instant translate result to be editable** <br>
MT results in Instant Translate are editable now. 


### Bugfixes
**[TRANSLATE-5555](https://jira.translate5.net/browse/TRANSLATE-5555): Task Management - Prevent browser crash when importing very large task files** <br>
Very large task import files no longer cause the browser to crash during upload preparation.

**[TRANSLATE-5546](https://jira.translate5.net/browse/TRANSLATE-5546): t5connect - Detect project-name from T5Connect bundledTasks** <br>
Private Plugin:
Improve detection of the projectname to sync Status to Plunet

**[TRANSLATE-5538](https://jira.translate5.net/browse/TRANSLATE-5538): Editor general - Spaces are not rendered at the end of each line** <br>
Fixed rendering of a space (in case of space visibility enabled) when segment is opened for editing.

**[TRANSLATE-5537](https://jira.translate5.net/browse/TRANSLATE-5537): file format settings - Create OKAPI Command to search for strings in aspects of all BCONFs of an instance** <br>
OKAPI: Add CLI command to search all BCONFs of an instance

**[TRANSLATE-5523](https://jira.translate5.net/browse/TRANSLATE-5523): Authentication - IP-based user garbage collector deletes tasks that are still being imported** <br>
Fix for a problem where IP based users which is also PM of a task can produce errors

**[TRANSLATE-5520](https://jira.translate5.net/browse/TRANSLATE-5520): t5memory - Error message when initiating search in specific translation memories** <br>
Fix concordance search memory init

**[TRANSLATE-5266](https://jira.translate5.net/browse/TRANSLATE-5266): Task Management, Workflows - task state not respecting workflow state when last step deleted** <br>
Fix behaviour of task job delete

**[TRANSLATE-4323](https://jira.translate5.net/browse/TRANSLATE-4323): Editor general - moved tags inserted as text after external editing in excel** <br>
Excel reimport lost tags when importing with track changes.


## [7.37.6] - 2026-05-28

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5522](https://jira.translate5.net/browse/TRANSLATE-5522): Editor general, SpellCheck (LanguageTool integration) - Part of segment can disappear after spellcheck markup is applied** <br>
Fixed error which caused segment content to disappear if segment contains certain special characters

**[TRANSLATE-5514](https://jira.translate5.net/browse/TRANSLATE-5514): Editor general - Crash on editing source text** <br>
Fixed error that might have occurred in SpellChecker under certain circumstances when opening segment source for editing

**[TRANSLATE-5506](https://jira.translate5.net/browse/TRANSLATE-5506): Editor general - trailing space deleted on opening segment for editing** <br>
Fixed error when trailing space might have been cut on segment open for editing


## [7.37.5] - 2026-05-21

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5515](https://jira.translate5.net/browse/TRANSLATE-5515): Excel ex- and re-import - Refactor Excel reimport tag handling and harden unknown tag cleanup** <br>
Improved Excel reimport stability by refactoring tag processing and automatically removing unresolved placeholder tags with user-visible warning.

**[TRANSLATE-5512](https://jira.translate5.net/browse/TRANSLATE-5512): Workflows - New open job do not change task workflow** <br>
Fix workflow behaviour on new open job

**[TRANSLATE-5509](https://jira.translate5.net/browse/TRANSLATE-5509): Editor general - Wrong tab when opening segment for editing** <br>
Fixed selecting Fuzzy match tab when opening a segment for editing

**[TRANSLATE-5401](https://jira.translate5.net/browse/TRANSLATE-5401): t5memory - Queryable memories collected incorrectly in fuzzy search** <br>
Fix reorganise status check when collecting memories for fuzzy search

**[TRANSLATE-5380](https://jira.translate5.net/browse/TRANSLATE-5380): MatchAnalysis & Pretranslation - autopropagate repetitions** <br>
Auto-propagate repetitions in pre-translation


## [7.37.4] - 2026-05-13

### Important Notes:
 


### Added
**[TRANSLATE-4986](https://jira.translate5.net/browse/TRANSLATE-4986): InstantTranslate - SSO: add possibility to define multiple clients for user** <br>
The custom customer claim now supports multiple customers as coma separated values.


### Changed
**[TRANSLATE-5438](https://jira.translate5.net/browse/TRANSLATE-5438): Translate5 CLI - Improve Araya TMX import conversion CLI** <br>
Change ⇡superscript↡ and ⇣subscript↡ to propper bpt-/ept-tag pairs for <sup>supperscript</sup> and <sub>subscript</sub>



### Bugfixes
**[TRANSLATE-5482](https://jira.translate5.net/browse/TRANSLATE-5482): Editor general - rename column title to source editable** <br>
FIX: Proper column title for the "editable source" column

**[TRANSLATE-5451](https://jira.translate5.net/browse/TRANSLATE-5451): Editor general - URLs out of config must be added automatically to HTTP CSP rules** <br>
If there are custom help pages configured the URLs are now automatically allowed by CSP header rules.

**[TRANSLATE-5403](https://jira.translate5.net/browse/TRANSLATE-5403): Editor general, TrackChanges - Error in trackchanges controller** <br>
Fixed error that might have appeared in certain cases if trackchanges is disabled for task


## [7.37.3] - 2026-05-05

### Important Notes:
#### [TRANSLATE-5286](https://jira.translate5.net/browse/TRANSLATE-5286)
Due a bug the statistics DB was broken.
Please re-init it with:
t5 statistics:sqlite:init --re-create --aggregate
this will run a longer time.
 


### Changed
**[TRANSLATE-5446](https://jira.translate5.net/browse/TRANSLATE-5446): TrackChanges - Highlight comments with same per-user colors as track changes** <br>
Comments in left and right panels of segment grid are now highlighted with same colors as trackchanges - i.e. different colors per different authors


### Bugfixes
**[TRANSLATE-5496](https://jira.translate5.net/browse/TRANSLATE-5496): t5memory - Bug in process of Segment delete in t5memory** <br>
Fix process of segment deletion in t5memory

**[TRANSLATE-5495](https://jira.translate5.net/browse/TRANSLATE-5495): MatchAnalysis & Pretranslation - Fuzzy in pivot pre-translation doesn't wait for available status of TM** <br>
Make fuzzy search in pivot pre-translation wait for available status of TM

**[TRANSLATE-5494](https://jira.translate5.net/browse/TRANSLATE-5494): SpellCheck (LanguageTool integration) - When spellcheck error is next to a tag it swallows a space before** <br>
Fixed SpellCheker error which might have caused spaces before a tag to disappear when spellchech markup is applied in opened editor

**[TRANSLATE-5491](https://jira.translate5.net/browse/TRANSLATE-5491): t5memory - Additional tags from TM processed incorrectly** <br>
Fix processing of Additional tags from TM

**[TRANSLATE-5485](https://jira.translate5.net/browse/TRANSLATE-5485): file format settings - File-Format-Settings: Cloned Filter/FPRM may not be shown** <br>
FIX: a cloned filter in the file-format-settings may not be shown if the filter-grid is filtered

**[TRANSLATE-5480](https://jira.translate5.net/browse/TRANSLATE-5480): InstantTranslate - Instant-Translate: fuzzy language mapping for file pre-selections** <br>
Fix file translation default pre-select when target language is not exactly matching the language variant.

**[TRANSLATE-5469](https://jira.translate5.net/browse/TRANSLATE-5469): translate5 AI - Translate5 AI: quality score column filters** <br>
Fix problem where quality score filter did not filter correct values in the segments editor.

**[TRANSLATE-5450](https://jira.translate5.net/browse/TRANSLATE-5450): TrackChanges - Accept change and go to next works wrong** <br>
Fixed jumping to the next segment with trackchange when using CTR+F9 (Accept change and jump to next)

**[TRANSLATE-5448](https://jira.translate5.net/browse/TRANSLATE-5448): Editor general - MQM tags surrounding only internal tag are removed on save** <br>
Fixed issue when MQM tags surrounding only internal tag(s) may disappear on segment save.

**[TRANSLATE-5412](https://jira.translate5.net/browse/TRANSLATE-5412): VisualReview / VisualTranslation - Visual: FIX: In Paragraphs newlines will be stripped no matter what** <br>
Stripping of newlines in paragraphs in the visual did ignore the "stripWhitespaceFromSegments" setting, this is fixed now.

**[TRANSLATE-5403](https://jira.translate5.net/browse/TRANSLATE-5403): Editor general, TrackChanges - Error in trackchanges controller** <br>
Fixed error that might have appeared in certain cases if trackchanges is disabled for task

**[TRANSLATE-5385](https://jira.translate5.net/browse/TRANSLATE-5385): Content Protection - ContentProtection DB RegEx settings should be case sensitive** <br>
ContentProtection DB RegEx field is now case sensitive

**[TRANSLATE-5286](https://jira.translate5.net/browse/TRANSLATE-5286): Task Management - live updateing of levenshtein and post-editing time statistics does not seem to work** <br>
7.37.3: Continue aggregation when for one segment no distance could be calculated
7.35.1: Fix the calculation of the levenshtein distance of segments with internal tags.


## [7.37.2] - 2026-04-30

### Important Notes:
 


### Changed
**[TRANSLATE-5421](https://jira.translate5.net/browse/TRANSLATE-5421): translate5 AI - FIX E1313 Error Message** <br>
FIX: E1313 Error message was missing the error-message

**[TRANSLATE-5414](https://jira.translate5.net/browse/TRANSLATE-5414): translate5 AI - Translate5 AI: Simplify adding language-variant of prompt** <br>
Translate5 AI: Simplified the adding of language variants for prompts


### Bugfixes
**[TRANSLATE-5488](https://jira.translate5.net/browse/TRANSLATE-5488): t5memory - cURL error 55: Send failure: Broken pipe** <br>
Add new error code for t5memory network handling

**[TRANSLATE-5487](https://jira.translate5.net/browse/TRANSLATE-5487): Workflows - User Job fetched incorrectly** <br>
Fix User Job fetching

**[TRANSLATE-5484](https://jira.translate5.net/browse/TRANSLATE-5484): Main back-end mechanisms (Worker, Logging, etc.) - Missing message ID in Mailer** <br>
The internal mailer is not setting a message ID - some relay servers are adding one automatically, some others not. In the case of not adding one the mail might be refused.

**[TRANSLATE-4691](https://jira.translate5.net/browse/TRANSLATE-4691): LanguageResources - Use paging in language resource event log** <br>
The event log of language resources did not use paging, leading to timeouts for language resources with a lot of log entries.


## [7.37.1] - 2026-04-29

### Important Notes:
 


### Changed
**[TRANSLATE-5479](https://jira.translate5.net/browse/TRANSLATE-5479): Content Protection - Improve float and integer parsing** <br>
Improve float and integer parsing

**[TRANSLATE-5398](https://jira.translate5.net/browse/TRANSLATE-5398): VisualReview / VisualTranslation - Improve Officeconverter Container to remove field functions before conversion** <br>
Visual: remove dynamic field functions before converting office documents to PDFs

**[TRANSLATE-5136](https://jira.translate5.net/browse/TRANSLATE-5136): t5connect - add new languages for simplified Chinese and Japan (as used in Across)** <br>
- add new languages for simplified Chinese and Japan (as used in Across)


### Bugfixes
**[TRANSLATE-5477](https://jira.translate5.net/browse/TRANSLATE-5477): Editor general - Fix phpstan findings** <br>
7.37.1: Fix first bunch of several coding problems found by static analysis.

**[TRANSLATE-5476](https://jira.translate5.net/browse/TRANSLATE-5476): Import/Export - Task Config only saved for last task of multi-target import** <br>
FIX: task-Config was not properly set for multi-target tasks

**[TRANSLATE-5431](https://jira.translate5.net/browse/TRANSLATE-5431): TermPortal - PHP error when user has no customers assigned** <br>
PHP error fixed

**[TRANSLATE-5427](https://jira.translate5.net/browse/TRANSLATE-5427): t5memory - non-ASCII characters handled incorrectly on TMX transform** <br>
Fix non-ASCII characters in author name


## [7.37.0] - 2026-04-28

### Important Notes:
 


### Added
**[TRANSLATE-4440](https://jira.translate5.net/browse/TRANSLATE-4440): Editor general - Simple filters in editor UI** <br>
Added filters toolbar at the very top of segments grid, toggleable with CTRL+ALT+F keyboard shortcut


### Changed
**[TRANSLATE-5383](https://jira.translate5.net/browse/TRANSLATE-5383): Okapi integration - Import Across abbreviations or language segmentation rules** <br>
OKAPI: Add CLI command to import Across Segmentation Settings regarding Abbrevation ("terms") to an SRX as used in translate5

**[TRANSLATE-5365](https://jira.translate5.net/browse/TRANSLATE-5365): SpellCheck (LanguageTool integration), TermTagger integration - No languagetool error inside term mark-up** <br>
In case spellcheck error is inside the existing terminology entry it is now skipped.

**[TRANSLATE-3707](https://jira.translate5.net/browse/TRANSLATE-3707): usability editor - Enhance handling of spelling errors** <br>
Added a spellcheck window for working with the spellcheck errors for all segments. Added capability to apply spellcheck replacement for closed segment. 


## [7.36.3] - 2026-04-29

### Important Notes:


### Bugfixes
**[TRANSLATE-5476](https://jira.translate5.net/browse/TRANSLATE-5476): Import/Export - Task Config only saved for last task of multi-target import** <br>
FIX: task-Config was not properly set for multi-target tasks


## [7.36.2] - 2026-04-28

### Important Notes:
#### [TRANSLATE-5381](https://jira.translate5.net/browse/TRANSLATE-5381)
⚠️ Security Header Changes (Content Security Policy & Framing Restrictions)

We have introduced stricter security headers, including a Content Security Policy (CSP) and optional frame restrictions.

These changes may impact:
- Integration of external JavaScript, styles, or APIs not explicitly whitelisted
- Single Sign-On (SSO) setups relying on external resources
- Embedding the application in iframes on other domains
- Use of third-party widgets or HTML snippets

If you are using custom integrations or embedding the application, please verify compatibility and update your configuration (e.g., CSP whitelists) accordingly.
 


### Changed
**[TRANSLATE-5447](https://jira.translate5.net/browse/TRANSLATE-5447): Content Protection - ContentProtection improve default rule** <br>
Improve default rule

**[TRANSLATE-5381](https://jira.translate5.net/browse/TRANSLATE-5381): Editor general, Security Related - Add headers suggested by HTTP Observatory** <br>
7.36.2: help video fix
7.36.0: Some new headers were added for security reasons.
Content-Security-Policy and X-Frame-Options may influence how the application works if you have custom scripts or styles loaded from different source or you load translate5 in <iframe> or <embed>
To make headers be configurable we added the following config values, which can be added to installation.ini: 
runtimeOptions.headers.enableXFrameHeader
runtimeOptions.headers.defaultSrcUrls
runtimeOptions.headers.scriptSrcUrls
runtimeOptions.headers.connectSrcUrls
runtimeOptions.headers.styleSrcUrls
runtimeOptions.headers.imgSrcUrls
runtimeOptions.headers.fontSrcUrls

Please check the reference in the application.ini file

**[TRANSLATE-5372](https://jira.translate5.net/browse/TRANSLATE-5372): Task Management - Language selection in Create Project wizard through comma-separated input** <br>
Added ability to paste comma-separated language codes (.g. “cs-CZ, de-DE, es-ES, ja-JP") into 'Target language'-tagfield in project import wizard


### Bugfixes
**[TRANSLATE-5462](https://jira.translate5.net/browse/TRANSLATE-5462): LanguageResources - Deep linking for Language Resources overview** <br>
Improved navigation by adding deep-link support for Language Resources, including direct jump-and-select from task-assigned language resources and URL-based state restoration.

**[TRANSLATE-5461](https://jira.translate5.net/browse/TRANSLATE-5461): Okapi integration - Add --list option to okapi:upgrade-to-latest to show available Okapi endpoints per configured server** <br>
Added a new --list mode to okapi:upgrade-to-latest so admins can preview available Okapi endpoints per configured server without performing an upgrade.

**[TRANSLATE-5433](https://jira.translate5.net/browse/TRANSLATE-5433): translate5 AI - Translate5AI: TQE Stop retrying when language resource uses incompatible model** <br>
Fix problem where TQE will re-try to evaluate segment with resource with invalide model configured.

**[TRANSLATE-5430](https://jira.translate5.net/browse/TRANSLATE-5430): t5memory - Escaped apostrophe processed incorrectly in TMX import** <br>
Fix html entities processing in TMX import

**[TRANSLATE-5428](https://jira.translate5.net/browse/TRANSLATE-5428): Workflows - inconsistent workflow prevents working in task** <br>
Fix user permissions to enter tasks

**[TRANSLATE-5248](https://jira.translate5.net/browse/TRANSLATE-5248): Export - Check user permissions in task export action** <br>
7.36.2: Fix InstantTranslate downloads
7.36.0: Use permission checks in task export action

**[TRANSLATE-5010](https://jira.translate5.net/browse/TRANSLATE-5010): Task Management, User Management - Performance issues with userlistAction** <br>
Loading users for tasks may lead to excessive full scans and per-row subquery execution, slowing down the DB. This is optimised.


## [7.36.1] - 2026-04-16

### Important Notes:
 


### Changed
**[TRANSLATE-5383](https://jira.translate5.net/browse/TRANSLATE-5383): Okapi integration - Import Across abbreviations or language segmentation rules** <br>
OKAPI: Add CLI command to import Across Segmentation Settings regarding Abbrevation ("terms") to an SRX as used in translate5

**[TRANSLATE-5164](https://jira.translate5.net/browse/TRANSLATE-5164): TBX-Import - Plugin TermImport: leave SFTP instruction.ini where it is** <br>
Added new config to instruction.ini file to keep that file in Import-directory on sftp host, that allows to reuse that file for further imports, so only tbx-files are needed to be uploaded into that directory for any further imports


### Bugfixes
**[TRANSLATE-5424](https://jira.translate5.net/browse/TRANSLATE-5424): translate5 AI - Translate5 AI: make reasoning effort configurable** <br>
Make reasoning effort configurable in model properties for reasoning models.

**[TRANSLATE-5399](https://jira.translate5.net/browse/TRANSLATE-5399): translate5 AI - Rag promt: UI error on loading multiple prompts** <br>
7.36.1: prevent additional UI error
7.36.0: Fix for a problem where UI error was triggered if the user loads a lot of prompts for RAG.

**[TRANSLATE-5360](https://jira.translate5.net/browse/TRANSLATE-5360): Main back-end mechanisms (Worker, Logging, etc.) - Send valid xml with paired tag handler** <br>
Send valid xml tags with the xml paired tags tag handler.

**[TRANSLATE-5097](https://jira.translate5.net/browse/TRANSLATE-5097): Editor general - RootCause: Strange request to GET /Editor.model.admin.TaskUserAssoc leading to RootCause error. 4rd attempt** <br>
FIXED: missing URL for loading associated users for a task that is in status Import

**[TRANSLATE-4795](https://jira.translate5.net/browse/TRANSLATE-4795): Export - Implement clean up of the data/Export folder to save disk space** <br>
7.36.1: Enabled for all instances
7.26.0: Enabled for some instances - sometimes data generated for export is not properly cleaned up, what might lead to unneeded hard disk usage. An automatic clean up for such data is generated.


## [7.36.0] - 2026-04-15

### Important Notes:
#### [TRANSLATE-5381](https://jira.translate5.net/browse/TRANSLATE-5381)
⚠️ Security Header Changes (Content Security Policy & Framing Restrictions)

We have introduced stricter security headers, including a Content Security Policy (CSP) and optional frame restrictions.

These changes may impact:
- Integration of external JavaScript, styles, or APIs not explicitly whitelisted
- Single Sign-On (SSO) setups relying on external resources
- Embedding the application in iframes on other domains
- Use of third-party widgets or HTML snippets

If you are using custom integrations or embedding the application, please verify compatibility and update your configuration (e.g., CSP whitelists) accordingly.

#### [TRANSLATE-5355](https://jira.translate5.net/browse/TRANSLATE-5355)
Due the rework of the statistic feature the data also must be re-aggregated what is time consuming on large installations. By default this is done on update automatically. It is possible to do the re-aggregation separately. 
Therefore disable statistics in installation.ini: 
Set or add "resources.db.statistics.enabled = 0" in installation.ini config file. Then update the installation. When its suitable, enable statistics again and call "t5 statistics:sqlite:init --re-create --aggregate"

#### [TRANSLATE-5294](https://jira.translate5.net/browse/TRANSLATE-5294)
If you want to mimic what this setting change for translate5 default IDML setting does, you need to empty the field "Protect listed whitespace characters" in the IDML filter settings of your customized file format conversion settings.

#### [TRANSLATE-5196](https://jira.translate5.net/browse/TRANSLATE-5196)
Refactoring of Localization: Customized locale-files in ./client-specific/locales are automatically reformatted to ".zxliff". The old ".xliff" files can be deleted. Use the CLI command "l10n:upgrade-clientspecific" if this somehow did not work. 
IMPORTANT: client-specific/locales folder and its files must belong to the www-data user and group in order that the tool might modify the files. Check the sys log for warnings in that regard.

#### [TRANSLATE-5093](https://jira.translate5.net/browse/TRANSLATE-5093)
This FIX reqires version 1.5 of the pdfconverter container
 


### Added
**[TRANSLATE-5260](https://jira.translate5.net/browse/TRANSLATE-5260): translate5 AI - Add TQE as filter option in task grid and for KPI calculation** <br>
New advance filter TQE: translation quality estimate score is available.

**[TRANSLATE-4289](https://jira.translate5.net/browse/TRANSLATE-4289): VisualReview / VisualTranslation - Optionally hide the visual in editor** <br>
Visual review now have a stateful show/hide functionality: toggle button for simple segments grid, and a menu item for settings dropdown in normal/detailed segments grid.

**[TRANSLATE-3536](https://jira.translate5.net/browse/TRANSLATE-3536): Editor general, usability editor - Make optionally space visible (like in MS Word)** <br>
In the target text editor spaces visibility can now be toggled on/of


### Changed
**[TRANSLATE-5384](https://jira.translate5.net/browse/TRANSLATE-5384): t5memory - Introduce TMX processor to delete prop tags from seg tags** <br>
Introduce TMX processor to delete prop tags from seg tags

**[TRANSLATE-5381](https://jira.translate5.net/browse/TRANSLATE-5381): Editor general, Security Related - Add headers suggested by HTTP Observatory** <br>
Some new headers were added for security reasons.
Content-Security-Policy and X-Frame-Options may influence how the application works if you have custom scripts or styles loaded from different source or you load translate5 in <iframe> or <embed>
To make headers be configurable we added the following config values, which can be added to installation.ini: 
runtimeOptions.headers.enableXFrameHeader
runtimeOptions.headers.defaultSrcUrls
runtimeOptions.headers.scriptSrcUrls
runtimeOptions.headers.connectSrcUrls
runtimeOptions.headers.styleSrcUrls
runtimeOptions.headers.imgSrcUrls
runtimeOptions.headers.fontSrcUrls

Please check the reference in the application.ini file

**[TRANSLATE-5370](https://jira.translate5.net/browse/TRANSLATE-5370): t5memory - Process author, document and creation time from TUV** <br>
Process author, document and creation time from TUV

**[TRANSLATE-5343](https://jira.translate5.net/browse/TRANSLATE-5343): Task Management - Group advanced filters in field sets** <br>
Rearranged filters in Task grid's advanced filters window

**[TRANSLATE-5325](https://jira.translate5.net/browse/TRANSLATE-5325): Auto-QA - Reimport of Translator Package: Add AutoQA after reimport, Fix diffing strategy / target at import time** <br>
Enhancement: Add AutoQA after translator-package reimport to show accurate QA and show & fix potential tag-errors

**[TRANSLATE-5306](https://jira.translate5.net/browse/TRANSLATE-5306): Import/Export, LanguageResources - TMX-Import: further segmentation may lead to empty entries in TM** <br>
Fix re-segmentation of TMX segments

**[TRANSLATE-5250](https://jira.translate5.net/browse/TRANSLATE-5250): LanguageResources - Adding new languages (bo, za, ug)** <br>
add new language 'Zhuang', existing languages 'Tibetisch' and 'Uigurisch'

**[TRANSLATE-5230](https://jira.translate5.net/browse/TRANSLATE-5230): t5memory - Log non-tmx files in zip import** <br>
Log non-tmx files in zip import

**[TRANSLATE-5217](https://jira.translate5.net/browse/TRANSLATE-5217): Workflows - improve message to user when assigning same step to same user twice** <br>
Improve message to user when assigning same step to same user twice

**[TRANSLATE-5196](https://jira.translate5.net/browse/TRANSLATE-5196): localization - Localization Workflow tools** <br>
7.36.0 Finalize refactoring of Localization:
* replace most german localizations with the english targets to clean up the source code
* Add several tools to enable a localzation workflow independant from developers (CLI tools to extract, update and create tasks for the localization of t5)
* JSON based localizations now also will be exported/imported as XLIFF in the localization tasks to enable the proper use of TMs
7.34.0: First set of internal CLI tools for internal application translation management released

**[TRANSLATE-5195](https://jira.translate5.net/browse/TRANSLATE-5195): file format settings - Improve File Format Segmentation Rules after colons, fix OKAPI quirk** <br>
File Format Settings: Improve Segmentation after Colons: Take quotes into account

**[TRANSLATE-5189](https://jira.translate5.net/browse/TRANSLATE-5189): Okapi integration - Make OKAPI-1.48-snapshot-6 the new default in translate5** <br>
new default Okapi version Okapi-1.48-snapshot-6

**[TRANSLATE-5076](https://jira.translate5.net/browse/TRANSLATE-5076): LanguageResources, Task Management - Change language filters in project, task and language resource overviews for better usability** <br>
Added a new filter type langtagfield and used it for language filtering in the projects/tasks/language resources tabs

**[TRANSLATE-5052](https://jira.translate5.net/browse/TRANSLATE-5052): TM Maintenance - Search for entries with quotes in TM-Maintenance** <br>
Search for entries with quotes in TM-Maintenance

**[TRANSLATE-4987](https://jira.translate5.net/browse/TRANSLATE-4987): Editor general - Allow to save incorrect tags structure if it is incorrect in source** <br>
Now if reference field contains incorrect tags structure editor will allow to save target with incorrect tags structure too

**[TRANSLATE-4720](https://jira.translate5.net/browse/TRANSLATE-4720): t5memory - Escape UTF characters that are not allowed by XML** <br>
Added escaping UTF characters that are not allowed in XML 1.0 or 1.1 in comunication with t5memory

**[TRANSLATE-4233](https://jira.translate5.net/browse/TRANSLATE-4233): Content Protection, LanguageResources - Exclude task TMs from Content Protection's "Convert all" TM conversion** <br>
Exclude task TMs from Content Protection's "Convert all" TM conversion


### Bugfixes
**[TRANSLATE-5399](https://jira.translate5.net/browse/TRANSLATE-5399): translate5 AI - Rag promt: UI error on loading multiple prompts** <br>
Fix for a problem where UI error was triggered if the user loads a lot of prompts for RAG.

**[TRANSLATE-5389](https://jira.translate5.net/browse/TRANSLATE-5389): LanguageResources - remove git commit from tmx header** <br>
On TMX export remove git commit from tmx header

**[TRANSLATE-5366](https://jira.translate5.net/browse/TRANSLATE-5366): file format settings - File Format Settings: Save Export-Bconf at the time the task is imported in the okapi-data dir and use it from there** <br>
File Format Settings: Save BCONF to be used on export in the task's okapi-data dir to be able to delete existing BCONF's at any time and be immune against quirks when bconfs are updated

**[TRANSLATE-5355](https://jira.translate5.net/browse/TRANSLATE-5355): kpi - KPI (Levenshtein and Post-editinig time): Unchanged segments are not taken into account in current active workflow step** <br>
Completly reworked the levenshtein and postediting time statistic feature due several bugs and changes in conception

**[TRANSLATE-5354](https://jira.translate5.net/browse/TRANSLATE-5354): kpi, Repetition editor - Repetitions are not correctly handled with task statistics feature** <br>
For repetitions the postediting time and levenshtein distances statistical data was not recorded.

**[TRANSLATE-5353](https://jira.translate5.net/browse/TRANSLATE-5353): Workflows - Workflow jumps on finished, when last step is finished, but other one not** <br>
Fix workflow behaviour.

**[TRANSLATE-5338](https://jira.translate5.net/browse/TRANSLATE-5338): Content Protection, Editor general - adding a protected number in source editing will not save it** <br>
Fix source editing

**[TRANSLATE-5308](https://jira.translate5.net/browse/TRANSLATE-5308): LanguageResources - TMX import sometimes does not delete temporary files** <br>
Implemented automatic deletion of temporary files created on TMX import

**[TRANSLATE-5294](https://jira.translate5.net/browse/TRANSLATE-5294): Okapi integration - IDML default settings: Field "Protect listed whitespace characters" should be empty for translate5** <br>
If this field is not empty, all special whitespacse characters from Indesign are normal tags in translate5, because Okapi then protects them as such. To enable translate5 to treat them as special whitespace, this setting must be empty.

**[TRANSLATE-5248](https://jira.translate5.net/browse/TRANSLATE-5248): Export - Check user permissions in task export action** <br>
Use permission checks in task export action

**[TRANSLATE-5245](https://jira.translate5.net/browse/TRANSLATE-5245): VisualReview / VisualTranslation - Visual: Annotation in non-document encodings are scrambled** <br>
FIX: The visual export may rendered annotations in non-document charsets with broken characters

**[TRANSLATE-5198](https://jira.translate5.net/browse/TRANSLATE-5198): LanguageResources - add warning on tmx import when languages not matching TM** <br>
Add to log on tmx import when translation unit languages not matching TM languages

**[TRANSLATE-5179](https://jira.translate5.net/browse/TRANSLATE-5179): Editor general - Multiple strange behaviors of segment with tags in new editor when editing the segment** <br>
[🐞 Fix] Improved experience in the Track Changes plugin so now it handles changes more correct

**[TRANSLATE-5156](https://jira.translate5.net/browse/TRANSLATE-5156): LanguageResources - Language Resource glossary synchronisation window improvements** <br>
Make glossary synchronisation grid scrollable

**[TRANSLATE-5137](https://jira.translate5.net/browse/TRANSLATE-5137): VisualReview / VisualTranslation - Visual segmentation does not take protected content into account** <br>
Visual: Protected Content was not respected correctly in the segmentation or WYSIWYG leading to e.g. doubling of numbers in the visual export

**[TRANSLATE-5096](https://jira.translate5.net/browse/TRANSLATE-5096): Auto-QA - run AutoQA tag check for all InstantTranslate tasks** <br>
InstantTranslate: For all InstantTranslate File translation tasks, the tag-check of the AutoQA is active so tag-errors are repaired automatically. When sending such tasks to Humanevision, a full AutoQA will be added.

**[TRANSLATE-5093](https://jira.translate5.net/browse/TRANSLATE-5093): VisualReview / VisualTranslation - Office conversion with more than 20 files fails** <br>
FIX: Visual office conversion or PDF import with more than 20 files fails

**[TRANSLATE-4868](https://jira.translate5.net/browse/TRANSLATE-4868): VisualReview / VisualTranslation - Remove "blue overflow background" when printing the visual as PDF** <br>
Improvement: Remove "blue background" hinting at longer pages when printing the Visual to PDF

**[TRANSLATE-4865](https://jira.translate5.net/browse/TRANSLATE-4865): Configuration - reset customer-specific config is not possible** <br>
Allow to reset customer-specific config


## [7.35.6] - 2026-04-13

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5407](https://jira.translate5.net/browse/TRANSLATE-5407): t5memory - Retry request on "Transfer closed with outstanding read data remaining" error** <br>
Improve t5memory network handling

**[TRANSLATE-5387](https://jira.translate5.net/browse/TRANSLATE-5387): translate5 AI - TQE: encoded html special character affects score** <br>
Fix problem where the HTML characters where not handled correctly in TQE evaluation.

**[TRANSLATE-5376](https://jira.translate5.net/browse/TRANSLATE-5376): t5memory - Incorrect handling of utf-16 tmx files** <br>
Re-enable processing of UTF-16 TMX files

**[TRANSLATE-5373](https://jira.translate5.net/browse/TRANSLATE-5373): Editor general - RootCause: currentDate.getHours is not a function** <br>
FIXED: error on Deadline-field's datetime picker expand in User assignment form at the 2nd step of project import wizard

**[TRANSLATE-5371](https://jira.translate5.net/browse/TRANSLATE-5371): TermPortal - Improve Typing in Search Filter in TermPortal** <br>
FIXED: dropdown search with keyword now works for any matches rather than only for matches at the beginning of dropdown choice label

**[TRANSLATE-5312](https://jira.translate5.net/browse/TRANSLATE-5312): InstantTranslate - Instant-Translate: empty translation from resource not processed correctly** <br>
Fix for a problem where when empty translation was returned and the requested translation is part of the segmented query, the empty result is rendered even if some other resource delivers non empty result.

**[TRANSLATE-5296](https://jira.translate5.net/browse/TRANSLATE-5296): TrackChanges - Checked state not preserved for 'Display tracked changes' menu item** <br>
FIXED: checked state is now preserved for  'Display tracked changes' menu item, by default TrackChanges are always visible

**[TRANSLATE-5285](https://jira.translate5.net/browse/TRANSLATE-5285): Task Management - Excel-exported task meta data shows language id instead of short-cut** <br>
Display a properly formatted language filter in the task Excel export.

**[TRANSLATE-5224](https://jira.translate5.net/browse/TRANSLATE-5224): Repetition editor - RootCause: null is not an object (evaluating 'alikes')** <br>
FIXED: prevented duplicated processing of repetitions


## [7.35.5] - 2026-04-08

### Important Notes:
#### [TRANSLATE-5317](https://jira.translate5.net/browse/TRANSLATE-5317)
The POST parameter "locale" that could be added to any request to switch the current users locale is removed.
 


### Changed
**[TRANSLATE-5378](https://jira.translate5.net/browse/TRANSLATE-5378): t5memory - New installations set t5memory skipAuthor to true by default** <br>
For new installations t5memory skipAuthor is enabled by default. For existing instances the configuration is not automatically changed.

**[TRANSLATE-5268](https://jira.translate5.net/browse/TRANSLATE-5268): InstantTranslate - Instant-translate: Move plugin specific user defaults to separate entity** <br>
Reorganise internal storage for InstantTranslate specific features. 

**[TRANSLATE-4176](https://jira.translate5.net/browse/TRANSLATE-4176): Auto-QA - highlighted segment should stay after unfiltering of QA** <br>
FIXED: segments grid is now scrolled to the last selected segment if quality filters were unset


### Bugfixes
**[TRANSLATE-5392](https://jira.translate5.net/browse/TRANSLATE-5392): t5memory - Type error in reorganise** <br>
Prevent type error before increasing reorganise attempts

**[TRANSLATE-5391](https://jira.translate5.net/browse/TRANSLATE-5391): t5memory - Incorrect handling for replace rules in case if entity protected only on TM side** <br>
Provide output format for rule to render TM only entity

**[TRANSLATE-5390](https://jira.translate5.net/browse/TRANSLATE-5390): t5connect - Concordance triggers reorganise for first search** <br>
Prevents probable problems with concordance search and reorganisation of TMs.

**[TRANSLATE-5382](https://jira.translate5.net/browse/TRANSLATE-5382): translate5 AI - Terms are ignored on translation re-try for LLM resources** <br>
Solves problem where terminology is ignored when failed segment translation is re-send.

**[TRANSLATE-5375](https://jira.translate5.net/browse/TRANSLATE-5375): Task Management, Workflows - no deadline reminder for tasks in state unconfirmed** <br>
Send deadline reminder e-mail for tasks in state unconfirmed

**[TRANSLATE-5369](https://jira.translate5.net/browse/TRANSLATE-5369): Import/Export - Excel Re-Import: Import Tag-Parsing seems to produce broken markup** <br>
FIX: The Excel-Reimport parser did produce broken markup in rare situations

**[TRANSLATE-5367](https://jira.translate5.net/browse/TRANSLATE-5367): t5memory - Tags remapping depends on the order of matches for t5memoryxliff tag handler** <br>
Fixed bug which may cause tags to be improperly remapped in segment target.

**[TRANSLATE-5364](https://jira.translate5.net/browse/TRANSLATE-5364): InstantTranslate - send to human revision not respecting client selection** <br>
Fix problem where customer was changed for human revision tasks in case the user has more than one customer assigned.

**[TRANSLATE-5361](https://jira.translate5.net/browse/TRANSLATE-5361): t5memory - t5memory produces invalid xml and can't process html entities in tu tag attributes** <br>
Fix TU nodes on TMX export from t5memory
Cleanup TU attributes on import to t5memory

**[TRANSLATE-5359](https://jira.translate5.net/browse/TRANSLATE-5359): Task Management - User association window save button now always visible** <br>
User Association: When adding or editing a user, the Save/Cancel buttons are now always visible; scrolling only applies to the form content.

**[TRANSLATE-5356](https://jira.translate5.net/browse/TRANSLATE-5356): Hotfolder Import - COTI: Check for archives in standard correct folder structure** <br>
Check for archives in standard correct folder structure

**[TRANSLATE-5349](https://jira.translate5.net/browse/TRANSLATE-5349): MatchAnalysis & Pretranslation - Term collection repetitions not counted in the analysis** <br>
Fix for a problem where term collection repetitions where skipped in the analysis.

**[TRANSLATE-5346](https://jira.translate5.net/browse/TRANSLATE-5346): translate5 AI - Improve TQE for empty target segments** <br>
Improve TQE empty target reasoning message.

**[TRANSLATE-5337](https://jira.translate5.net/browse/TRANSLATE-5337): Content Protection, Editor general - edit source field in editor displays target format of content protection rule** <br>
Fix displaying content protected tag while editing segment source.

**[TRANSLATE-5319](https://jira.translate5.net/browse/TRANSLATE-5319): Editor general - PHP Error [E9999 core] Zend_Db_Statement_Exception: SQLSTATE[21000]: Cardinality violation** <br>
PHP error fixed

**[TRANSLATE-5318](https://jira.translate5.net/browse/TRANSLATE-5318): job coordinator, User Management - job coordinator cannot notify users: forbidden** <br>
Allow Job Coordinator to send job notifications

**[TRANSLATE-5317](https://jira.translate5.net/browse/TRANSLATE-5317): Editor general, localization - UI language switch in grid broken** <br>
FIX: The GUI-locale switch in the segment-grid did not show all available locales and was not working properly

**[TRANSLATE-5304](https://jira.translate5.net/browse/TRANSLATE-5304): InstantTranslate - InstantTranslate fails to load on specific customer / file filter combinations** <br>
Fixed that InstantTranslate did not load in some situations.

**[TRANSLATE-5244](https://jira.translate5.net/browse/TRANSLATE-5244): Package Ex and Re-Import - Reimport of Translator Package leads to invalid Markup** <br>
FIX: translator package reimport may lead to errors due to tag-errors in diffing to evaluate track-changes

**[TRANSLATE-5205](https://jira.translate5.net/browse/TRANSLATE-5205): InstantTranslate - Backend for missing default PM error not shown on human revision usage** <br>
Do not clear and remove important error messages.

**[TRANSLATE-5194](https://jira.translate5.net/browse/TRANSLATE-5194): Repetition editor, Search & Replace (editor) - search and replace dialogue and repetitions** <br>
FIXED: Search & Replace window is now prevent from overlapping Repetitions window

**[TRANSLATE-5151](https://jira.translate5.net/browse/TRANSLATE-5151): InstantTranslate - pre-selected languages in InstantTranslate not remembered** <br>
Fix the problem where default instant translate pre-selected languages config was not evaluated correctly.


## [7.35.4] - 2026-03-09

### Important Notes:
 


### Changed
**[TRANSLATE-5341](https://jira.translate5.net/browse/TRANSLATE-5341): Hotfolder Import, VisualReview / VisualTranslation - COTI: Import visual files from sub-folders** <br>
COTI Hotfolder: Import visual files from sub-folders


### Bugfixes
**[TRANSLATE-5348](https://jira.translate5.net/browse/TRANSLATE-5348): Content Protection - Integer rule "default generic with NNBSP separator" faulty** <br>
Fix integer rules formatter

**[TRANSLATE-5345](https://jira.translate5.net/browse/TRANSLATE-5345): Content Protection - Converse memory worker is broken** <br>
Fix ConverseMemoryWorker

**[TRANSLATE-5332](https://jira.translate5.net/browse/TRANSLATE-5332): Editor general - Insert from source produces error** <br>
When editing a segment and using ctrl a to select all then ctrl . to copy source content did lead to an error.

**[TRANSLATE-5322](https://jira.translate5.net/browse/TRANSLATE-5322): Editor general - Statistics DB is locked** <br>
PHP error about locked statistics DB is fixed - pre-release to test the fix

**[TRANSLATE-5307](https://jira.translate5.net/browse/TRANSLATE-5307): Hotfolder Import - COTI: ZIP contains Windows-style backslashes stored as literal characters** <br>
COTI: Improve handling of ZIP that contains Windows-style backslashes stored as literal characters

## [7.35.3] - 2026-03-05

### Important Notes:
 


### Added
**[TRANSLATE-4898](https://jira.translate5.net/browse/TRANSLATE-4898): t5memory - Add retry if t5memory rejects request due to restart** <br>
Added proper handling of the error if t5memory rejects request due to scheduled restart


### Changed
**[TRANSLATE-5267](https://jira.translate5.net/browse/TRANSLATE-5267): Editor general - Add highlighting a comment by click on segment in the grid** <br>
[:gear:  Improvement] Comment in the left "Comments" panel is now highlighted when clicked on the segment 

**[TRANSLATE-5090](https://jira.translate5.net/browse/TRANSLATE-5090): t5memory - Introduce settings for TMX filter and tmx-utils** <br>
Introduce settings for TMX filter and tmx-utils

**[TRANSLATE-5088](https://jira.translate5.net/browse/TRANSLATE-5088): t5memory - Improve segment filtering on TMX import** <br>
Improve segment filtering on TMX import

**[TRANSLATE-5087](https://jira.translate5.net/browse/TRANSLATE-5087): t5memory - Check for duplicates on segment updates** <br>
Check for duplicates on segment updates

**[TRANSLATE-5073](https://jira.translate5.net/browse/TRANSLATE-5073): t5memory - Improve fuzzy and concordance search results providing** <br>
Improve fuzzy and concordance search results providing

**[TRANSLATE-5050](https://jira.translate5.net/browse/TRANSLATE-5050): t5memory - Redo TMX export in parallel** <br>
TMX will exported in parallel parts form t5memory

**[TRANSLATE-4845](https://jira.translate5.net/browse/TRANSLATE-4845): Content Protection - Make t5n tags smaller to save segment space on t5memory side** <br>
t5n tags on t5memory side will become smaller so that longer segments may be saved into memory

**[TRANSLATE-3764](https://jira.translate5.net/browse/TRANSLATE-3764): InstantTranslate - make runtimeOptions.InstantTranslate.user.defaultLanguages possible in UI** <br>
translate5 - 7.2.0: Default selected languages for instant translate are configurable.
translate5 - 7.35.3: Fix availability of new config for new installations too (was working only for udpated installations)


### Bugfixes
**[TRANSLATE-5340](https://jira.translate5.net/browse/TRANSLATE-5340): Content Protection - Key is not generated for new Content protection rules** <br>
Fix key generation of Content protection rules

**[TRANSLATE-5339](https://jira.translate5.net/browse/TRANSLATE-5339): Translate5 CLI - Warn on CLI execution as root to prevent permission problems** <br>
In order to prevent permission problems in the file system the CLI tools are printing a confirm warning when running as root.

**[TRANSLATE-5335](https://jira.translate5.net/browse/TRANSLATE-5335): Repetition editor - Master segment saved twice on repetition editor confirm** <br>
Fix events on repetition editor actions

**[TRANSLATE-5310](https://jira.translate5.net/browse/TRANSLATE-5310): Content Protection, MatchAnalysis & Pretranslation - blocked segments are processed with Content Protection** <br>
Do not process blocked segments are processed with Content Protection

**[TRANSLATE-5293](https://jira.translate5.net/browse/TRANSLATE-5293): Main back-end mechanisms (Worker, Logging, etc.) - Task clone leads to an error** <br>
Fix for error when clone task produces errors in rare cases.

**[TRANSLATE-5244](https://jira.translate5.net/browse/TRANSLATE-5244): Package Ex and Re-Import - Reimport of Translator Package leads to invalid Markup** <br>
FIX: translator package reimport may lead to exceptions due to tag-errors in diffing to evaluate track-changes

**[TRANSLATE-5216](https://jira.translate5.net/browse/TRANSLATE-5216): translate5 AI - Check why gpt 5.1 and 5.2 work only very inconsistently in MS Azure AI foundry and not at all at openai** <br>
[🐞 Fix]  Added support of GPT-5 model


## [7.35.2] - 2026-03-03

### Important Notes:
#### [TRANSLATE-5034](https://jira.translate5.net/browse/TRANSLATE-5034)
7.35.x: IMPORTANT FOR INSTALLATIONS WHERE CONTENT PROTECTION IS USED!
Due to the feature all TMs using Content Protection rules are listed as "not converted" and conversion should be started afterwards.
On Premise clients: please handle manually after the update. 
Hosting clients: is done and ensured by MittagQI.
 


### Changed
**[TRANSLATE-5034](https://jira.translate5.net/browse/TRANSLATE-5034): t5memory - Filter TMX on import** <br>
7.35.2: conversion script did fail for empty TMs
7.35.0: Apply filters on TMX on import time from translate5 side
All Translate5 TMs in instance will be marked as "not converted" and matches may have lower matches.
Language resources affected by this should be converted manually.


### Bugfixes
**[TRANSLATE-5292](https://jira.translate5.net/browse/TRANSLATE-5292): MatchAnalysis & Pretranslation - 104 match faulty** <br>
FIXED: sublanguage penalties detection problem for TermCollections, caused by usage of terms having not the best matching languages possible


## [7.35.1] - 2026-03-02

### Important Notes:
#### [TRANSLATE-5286](https://jira.translate5.net/browse/TRANSLATE-5286)
Due a bug the statistics DB was broken.
Please re-init it with:
t5 statistics:sqlite:init --re-create --aggregate
this will run a longer time.
 


### Changed
**[TRANSLATE-5326](https://jira.translate5.net/browse/TRANSLATE-5326): Editor general - Segment markup: Allow whitespace-tags in terminology-tags** <br>
FIX: allow whitespace-tags in terminology tags as valid segment markup

**[TRANSLATE-5313](https://jira.translate5.net/browse/TRANSLATE-5313): t5memory - T5Memory &nbsp; crashes import** <br>
Decode html entities on TMX import to prevent import errors


### Bugfixes
**[TRANSLATE-5330](https://jira.translate5.net/browse/TRANSLATE-5330): t5memory - Concordance search fails in certain cases** <br>
[🐞 Fix] Fix concordance search error which rarely might have occurred in certain cases

**[TRANSLATE-5329](https://jira.translate5.net/browse/TRANSLATE-5329): translate5 AI - Do not relay on no alikes on TQE segment check** <br>
Fix for a problem where noAllikes flag was evaluated on single segment TQE check.

**[TRANSLATE-5327](https://jira.translate5.net/browse/TRANSLATE-5327): Editor general - Cannot read properties of undefined (reading 'replace') error** <br>
[🐞 Fix] Fixed warning in console when saving segment

**[TRANSLATE-5321](https://jira.translate5.net/browse/TRANSLATE-5321): Workflows - Adjust Email Headers for certain Outlook Versions having Problems with encoded headers** <br>
ENHANCEMENT: Avoid typographical quotes in mail-subjects to avoid encoding the headers which lead to problems in some outlook versions

**[TRANSLATE-5316](https://jira.translate5.net/browse/TRANSLATE-5316): Auto-QA - RootCause: can't access property "set", rec is undefined** <br>
FIXED: improved segment grid record detection (to apply false-positivity styling for when needed)

**[TRANSLATE-5315](https://jira.translate5.net/browse/TRANSLATE-5315): Editor general - Multiple issues with copy/paste content with tags** <br>
[🐞 Fix] Fixed issues with copy/paste with tags 

**[TRANSLATE-5314](https://jira.translate5.net/browse/TRANSLATE-5314): Authentication - Session overflow on heavy API access** <br>
On installations with API usage (for example with t5connect) to much sessions are produced with to long lifetime leading to problems with the session table.

**[TRANSLATE-5309](https://jira.translate5.net/browse/TRANSLATE-5309): TermTagger integration - BUG in Terminology Provider for OpenAI and InstantTranslate** <br>
FIX: Terminology in certain cases was not evalueted completely for a segment in OpenAI & InstantTranslate requests

**[TRANSLATE-5286](https://jira.translate5.net/browse/TRANSLATE-5286): Task Management - live updateing of levenshtein and post-editing time statistics does not seem to work** <br>
Fix the calculation of the levenshtein distance of segments with internal tags.

**[TRANSLATE-5277](https://jira.translate5.net/browse/TRANSLATE-5277): Task Management - improve info message about deleted task** <br>
Made error message when task is not found more user-friendly

**[TRANSLATE-5206](https://jira.translate5.net/browse/TRANSLATE-5206): LanguageResources, translate5 AI - Adding examples to a prompt faulty** <br>
FIXED: problem with discarding changes, validating examplesets and made blue Save-button to save examplesets-changes (if any) as well

**[TRANSLATE-5155](https://jira.translate5.net/browse/TRANSLATE-5155): translate5 AI - angle brackets in prompts not shown in UI and break other prompts** <br>
Encode html entities in prompt messages.


## [7.35.0] - 2026-02-25

### Important Notes:
#### [TRANSLATE-5034](https://jira.translate5.net/browse/TRANSLATE-5034)
IMPORTANT FOR INSTALLATIONS WHERE CONTENT PROTECTION IS USED!
Due to the feature all TMs using Content Protection rules are listed as "not converted" and conversion should be started afterwards.
On Premise clients: please handle manually after the update. 
Hosting clients: is done and ensured by MittagQI.
 


### Changed
**[TRANSLATE-5192](https://jira.translate5.net/browse/TRANSLATE-5192): t5memory - Repair wrong Tags for 100% Matches** <br>
[🆕 Feature] added tags guessing when in response from t5memory we have excess tags. 

**[TRANSLATE-5140](https://jira.translate5.net/browse/TRANSLATE-5140): t5memory - Use dash as context instead of segment number in task** <br>
Use dash as context instead of segment number in task

**[TRANSLATE-5103](https://jira.translate5.net/browse/TRANSLATE-5103): t5memory - Improve deletion of Segments in Maintenance** <br>
Improve deletion of Segments in Maintenance:
Improve deletion of singular segments
Add new button "Delete all with same source"
Add new button "Delete all with same source + target"

**[TRANSLATE-5034](https://jira.translate5.net/browse/TRANSLATE-5034): t5memory - Filter TMX on import** <br>
Apply filters on TMX on import time from translate5 side
All Translate5 TMs in instance will be marked as "not converted" and matches may have lower matches.
Language resources affected by this should be converted manually.


### Bugfixes
**[TRANSLATE-5303](https://jira.translate5.net/browse/TRANSLATE-5303): LanguageResources - Microsoft translator: textType parameter** <br>
Add textType parameter when query microsoft api for translations.

**[TRANSLATE-5038](https://jira.translate5.net/browse/TRANSLATE-5038): Editor general - selecting CP tag and text will swallow space when pasting in editor** <br>
FIXED: copy-pasting text with tags will respect white spaces

**[TRANSLATE-4978](https://jira.translate5.net/browse/TRANSLATE-4978): Auto-QA - inconsistency check faulty** <br>
FIXED: missing background colors for inconsistent sources/targets in cases when there are more than 200 segments in the task


## [7.34.5] - 2026-02-24

### Important Notes:
 


### Changed
**[TRANSLATE-5305](https://jira.translate5.net/browse/TRANSLATE-5305): InstantTranslate - Instant-Translate: Link filename to download** <br>
On finished Instant-Translate files the filename is now also clickable to download the file.

**[TRANSLATE-5290](https://jira.translate5.net/browse/TRANSLATE-5290): Translate5 CLI - Add hosting backup check as system requirement module** <br>
Add hosting backup check as system requirement module

**[TRANSLATE-5210](https://jira.translate5.net/browse/TRANSLATE-5210): Editor general - Make new line tags actually look like new line** <br>
[🆕 Feature] New line tag now actually have a line break so content is actually looks like a new line


### Bugfixes
**[TRANSLATE-5302](https://jira.translate5.net/browse/TRANSLATE-5302): LanguageResources - Google resource: invalid default option for format** <br>
Fix default options for google format api parameter.

**[TRANSLATE-5286](https://jira.translate5.net/browse/TRANSLATE-5286): Task Management - live updateing of levenshtein and post-editing time statistics does not seem to work** <br>
Fix the calculation of the levenshtein distance of segments with internal tags.

**[TRANSLATE-5282](https://jira.translate5.net/browse/TRANSLATE-5282): translate5 AI - TQE: quota exceeded error not handled** <br>
Detect and log error when LLM quota is exceeded.

**[TRANSLATE-5269](https://jira.translate5.net/browse/TRANSLATE-5269): MatchAnalysis & Pretranslation - use internal fuzzies switch broken** <br>
Disabling internal fuzzy will pre-translate segments marked as internal fuzzy on analysis run.

**[TRANSLATE-5256](https://jira.translate5.net/browse/TRANSLATE-5256): t5memory - Reimport pushes all segment to the TM** <br>
[🐞 Fix] Fixed ignorance of blocked segments in reimport to TM process


## [7.34.4] - 2026-02-17

### Important Notes:
 


### Added
**[TRANSLATE-4834](https://jira.translate5.net/browse/TRANSLATE-4834): translate5 AI - Translation Quality Estimation (TQE): base implementation** <br>
7.34.4: Added log entry when all segment views were dropped
7.34.2: DB migration file checks to prevent previously fixed DB problems in future
7.34.1: Fix for installations without AI plug-in
7.34.0: Translation Quality Estimation (TQE) is now possible with translate5 AI.


### Changed
**[TRANSLATE-5288](https://jira.translate5.net/browse/TRANSLATE-5288): translate5 AI - Filters for TQE and TQE reasoning columns in editor** <br>
UI filters for TQE columns.

**[TRANSLATE-5287](https://jira.translate5.net/browse/TRANSLATE-5287): translate5 AI - TQE reasoning should always be done in English** <br>
Added new TQE system prompt to force the reasoning only on English.

**[TRANSLATE-5066](https://jira.translate5.net/browse/TRANSLATE-5066): ConnectWorldserver - Private Plugin Connect Worldserver: bundle one WS project into one Translate5 task** <br>
7.34.4: Private Plugin Connect Worldserver: bundle one WS project into one Translate5 project


### Bugfixes
**[TRANSLATE-5300](https://jira.translate5.net/browse/TRANSLATE-5300): Content Protection - Conversion worker fails unexpectedly if language resource is deleted** <br>
Fix behaviour for Conversion worker in case if language resource is no longer exists

**[TRANSLATE-5297](https://jira.translate5.net/browse/TRANSLATE-5297): Editor general - Segment view not on archive operation.** <br>
PHP error fixed

**[TRANSLATE-5284](https://jira.translate5.net/browse/TRANSLATE-5284): Task Management - Match-rate filter in task overview advanced filters does not work** <br>
Technical error in UI led to non working match rate filter when using 0 as filter value

**[TRANSLATE-5274](https://jira.translate5.net/browse/TRANSLATE-5274): InstantTranslate, User Management - user role send to humann revision should require role InstantTranslate** <br>
Fix auto set role for human revision.

**[TRANSLATE-5264](https://jira.translate5.net/browse/TRANSLATE-5264): Editor general - Error customer not found fixed** <br>
PHP error fixed

**[TRANSLATE-5126](https://jira.translate5.net/browse/TRANSLATE-5126): InstantTranslate - Instant translate: open task for editing leaves task locked** <br>
7.34.4: Reactivated the fixed unlock on browser close functionality
7.32.10: Deactivated the buggy unlock on browser close functionality until fixes are ready
7.32.8: Task will be unlocked and the job will be closed when user closes the browser.

**[TRANSLATE-5037](https://jira.translate5.net/browse/TRANSLATE-5037): Editor general - copying from editor will insert terminology markup** <br>
7.34.4: Additional fix
7.34.3: improved detection of whether copying is done from opened richtext editor


## [7.34.3] - 2026-02-11

### Important Notes:
 


### Changed
**[TRANSLATE-5262](https://jira.translate5.net/browse/TRANSLATE-5262): InstantTranslate - Improve instant-translate segmentation config description** <br>
Config description improvement.


### Bugfixes
**[TRANSLATE-5276](https://jira.translate5.net/browse/TRANSLATE-5276): InstantTranslate - InstantTranslate: Language DropDown Empty** <br>
FIX InstantTranslate: Standalone language dropdown empty in standalone mode

**[TRANSLATE-5265](https://jira.translate5.net/browse/TRANSLATE-5265): Editor general - Project description limit is 500 chars however error appears on 1000** <br>
[🐞 Fix] Increase check for project description max length to the allowed value

**[TRANSLATE-5259](https://jira.translate5.net/browse/TRANSLATE-5259): SpellCheck (LanguageTool integration) - PHP error when trying to access non existent languages in spellchecker** <br>
PHP error in context of spellcheck fixed.

**[TRANSLATE-5037](https://jira.translate5.net/browse/TRANSLATE-5037): Editor general - copying from editor will insert terminology markup** <br>
FIXED: improved detection of whether copying is done from opened richtext editor

**[TRANSLATE-4957](https://jira.translate5.net/browse/TRANSLATE-4957): Editor general - RootCause: No access on job anymore** <br>
[DEBUG] Added logging to trace job access problem origin


## [7.34.2] - 2026-02-05

### Important Notes:
 


### Added
**[TRANSLATE-5197](https://jira.translate5.net/browse/TRANSLATE-5197): Editor general - Add icon for inserting complete source segment and for revert/redo last change** <br>
[🆕 Feature] Added new buttons to segment toolbar

**[TRANSLATE-4834](https://jira.translate5.net/browse/TRANSLATE-4834): translate5 AI - Translation Quality Estimation (TQE): base implementation** <br>
7.34.2: DB migration file checks to prevent previously fixed DB problems in future
7.34.1: Fix for installations without AI plug-in
7.34.0: Translation Quality Estimation (TQE) is now possible with translate5 AI.


### Changed
**[TRANSLATE-5258](https://jira.translate5.net/browse/TRANSLATE-5258): InstantTranslate - Instant-translate file translation: selected MT engine not used** <br>
Fixed problem where the selected MT resource was not used in instant-translate file translation.

**[TRANSLATE-5253](https://jira.translate5.net/browse/TRANSLATE-5253): Import/Export - Check for string tag id in defs of sdlxliff** <br>
Correct check for string tag ids in tag definition section of sdlxliff file

**[TRANSLATE-5207](https://jira.translate5.net/browse/TRANSLATE-5207): Task Management - Make creating materialized view atomic to prevent race conditions** <br>
7.34.2 - [:bug:  Bugfix] when using config matViewEngineInnoDB segment views could not be created anymore
7.34.0 - [:gear:  Improvement] Improved task materialized view creation to prevent possible race condition

**[TRANSLATE-5054](https://jira.translate5.net/browse/TRANSLATE-5054): Editor general - Editor: tags change position after saving** <br>
FIX: rarely, a sequence of TrackChanges tags lead to invalidly merging some of them


### Bugfixes
**[TRANSLATE-5257](https://jira.translate5.net/browse/TRANSLATE-5257): translate5 AI - translate5 AI: maxToken to low for reasoning models** <br>
The default value for calculating max tokens for the LLM's is increased so reasoning models dont run into limits.

**[TRANSLATE-5254](https://jira.translate5.net/browse/TRANSLATE-5254): translate5 AI - translate5 AI: error when sending segments as xliff to LLMs** <br>
Fix for a problem where error was triggered when sending segments as xliff to the LLMs.

**[TRANSLATE-5249](https://jira.translate5.net/browse/TRANSLATE-5249): Editor general - API endpoint /editor/languages is not available for normal users** <br>
The available languages were available only for API users via the API. 
Now also ordinary users can fetch them via API.

**[TRANSLATE-5247](https://jira.translate5.net/browse/TRANSLATE-5247): Task Management - In some cases change of deadline date in project wizard may throw an error** <br>
Fix change of deadline date in project wizard

**[TRANSLATE-5243](https://jira.translate5.net/browse/TRANSLATE-5243): Editor general - Error occurrs in editor** <br>
[🐞 Fix] Improved stability of the editor

**[TRANSLATE-5237](https://jira.translate5.net/browse/TRANSLATE-5237): Editor general - RootCause: Cannot read properties of undefined (reading 'isSynchronized')** <br>
DEBUG: added logging for further insvestigation of a rare problem related to messagebox shown based on WebSocket event

**[TRANSLATE-5235](https://jira.translate5.net/browse/TRANSLATE-5235): Editor general - RootCause: Cannot read properties of undefined (reading 'coordinatorGroup')** <br>
FIXED: problem with tooltip for 'Coordinator Groups'-tab 

**[TRANSLATE-5231](https://jira.translate5.net/browse/TRANSLATE-5231): Editor general - RootCause: can't access property "get", this.task is undefined** <br>
FIXED: project task management is now temporarily disabled while project tasks grid is loading

**[TRANSLATE-5229](https://jira.translate5.net/browse/TRANSLATE-5229): Editor general - RootCause: Cannot read properties of undefined (reading 'cantSaveEmptySegment')** <br>
FIXED: error popping on attempt to save empty segment

**[TRANSLATE-5223](https://jira.translate5.net/browse/TRANSLATE-5223): TermPortal - RootCause: Cannot read properties of undefined (reading 'getKey')** <br>
FIXED: problem popping while typing keyword for terms search

**[TRANSLATE-5221](https://jira.translate5.net/browse/TRANSLATE-5221): Editor general - Use a UI lib for HTML sanitizing instead just htmlEncode** <br>
Use a more sophisticated UI lib for HTML sanitising instead just encoding it.

**[TRANSLATE-5220](https://jira.translate5.net/browse/TRANSLATE-5220): Task Management - InstantTranslate task multilingual visible for simple admins and PMs** <br>
Acl will be applied for multi instant-translate tasks.

**[TRANSLATE-5216](https://jira.translate5.net/browse/TRANSLATE-5216): translate5 AI - Check why gpt 5.1 and 5.2 work only very inconsistently in MS Azure AI foundry and not at all at openai** <br>
[🐞 Fix]  Added support of GPT-5 models

**[TRANSLATE-5209](https://jira.translate5.net/browse/TRANSLATE-5209): Editor general - Error when opening a segment** <br>
[🐞 Fix] Fix opening segment in case it has wrong internal tags markup

**[TRANSLATE-5202](https://jira.translate5.net/browse/TRANSLATE-5202): Editor general - RootCause: can't access property "down", me.getTaskManagement() is undefined** <br>
FIXED: problem with too quick start of task editing after language resource associations were changed

**[TRANSLATE-5200](https://jira.translate5.net/browse/TRANSLATE-5200): Editor general - Error occurs on attempt to save an empty segment** <br>
[🐞 Fix] Fixed error being occurred on attempt to save an empty segment

**[TRANSLATE-5199](https://jira.translate5.net/browse/TRANSLATE-5199): Editor general - Hardly (or not at all) visible spell check mark-up in some cases** <br>
[🐞 Fix] Make spellcheck visible when min-max length is enabled

**[TRANSLATE-5190](https://jira.translate5.net/browse/TRANSLATE-5190): Editor general - JS error in front end on random operations** <br>
Fix front end popping error

**[TRANSLATE-5172](https://jira.translate5.net/browse/TRANSLATE-5172): LanguageResources - Syncronize customer-LR assoc data between LR-tab and Clients-tab's LR-subtab** <br>
FIXED: added missing syncronization between 'Language resources'-tab and 'Clients'-tab's 'Language resources'-subtab

**[TRANSLATE-5058](https://jira.translate5.net/browse/TRANSLATE-5058): Editor general - Improve segment content sanitation to prevent XSS attacks (finding  H1.1)** <br>
7.34.2: Improve segment content checks
7.33.0: Solve an XSS attack vector in segment content.

**[TRANSLATE-4920](https://jira.translate5.net/browse/TRANSLATE-4920): Editor general, TrackChanges - Accept-reject trackchanges works wrong** <br>
Fixed accept/reject trackchanges

**[TRANSLATE-4902](https://jira.translate5.net/browse/TRANSLATE-4902): Editor general - RootCause: E1381 error on the backend (on segment save)** <br>
FIXED: task ID detection on segment saving


## [7.34.1] - 2026-01-22

### Important Notes:
 


### Added
**[TRANSLATE-4834](https://jira.translate5.net/browse/TRANSLATE-4834): translate5 AI - Translation Quality Estimation (TQE): base implementation** <br>
7.34.1: Fix for installations without AI plug-in
7.34.0: Translation Quality Estimation (TQE) is now possible with translate5 AI.


### Bugfixes
**[TRANSLATE-5182](https://jira.translate5.net/browse/TRANSLATE-5182): LanguageResources - Track changes stripped when sendWhitespaceAsTag is evaluated** <br>
Fix problem where track changes where stripped when runtimeOptions.LanguageResources.{resource}.sendWhitespaceAsTag is enabled

**[TRANSLATE-4554](https://jira.translate5.net/browse/TRANSLATE-4554): LanguageResources - Foreign task TMs shown for first language only in project wizard** <br>
Show foreign Task TMs in wizard for all languages of project


## [7.34.0] - 2026-01-21

### Important Notes:
 


### Added
**[TRANSLATE-4834](https://jira.translate5.net/browse/TRANSLATE-4834): translate5 AI - Translation Quality Estimation (TQE): base implementation** <br>
Translation Quality Estimation (TQE) is now possible with translate5 AI.


### Changed
**[TRANSLATE-5207](https://jira.translate5.net/browse/TRANSLATE-5207): Task Management - Make creating materialized view atomic to prevent race conditions** <br>
[:gear:  Improvement] Improved task materialized view creation to prevent possible race condition

**[TRANSLATE-5196](https://jira.translate5.net/browse/TRANSLATE-5196): localization - Localization Workflow tools** <br>
7.34.0: First set of internal CLI tools for internal application translation management released


## [7.33.3] - 2026-01-20

### Important Notes:
 


### Changed
**[TRANSLATE-5214](https://jira.translate5.net/browse/TRANSLATE-5214): ConnectWorldserver - Plugin Connect Worldserver: Integrity Constraint Violation on deleting Pretranslation task** <br>
Plugin Connect Worldserver:
- improved auto-deleting of pretranslation tasks

**[TRANSLATE-5211](https://jira.translate5.net/browse/TRANSLATE-5211): Comments - Excel Export gets now also comments in translate5.** <br>
Task excel export contains now also the existing comments in translate5.

**[TRANSLATE-5175](https://jira.translate5.net/browse/TRANSLATE-5175): Editor general - Rework internal localization of translate5 texts and add FR and IT** <br>
7.33.3: Proper encoding of special characters in different languages
7.33.1: Fix so that client specific texts are working again
7.33.0: Rework of localization: Cleanup of existing localization XLIFFs and introduce IT and FR as new translations of the application.


**[TRANSLATE-5168](https://jira.translate5.net/browse/TRANSLATE-5168): InstantTranslate - imrpovement form field "send to human revision"** <br>
Improve locales in human revision prompt window.


### Bugfixes
**[TRANSLATE-5169](https://jira.translate5.net/browse/TRANSLATE-5169): InstantTranslate - custom name for InstantTranslate not shown correctly for InstantTranslate only users** <br>
Standalone instant-translate tab will share same title as when combined with term-portal.


## [7.33.2] - 2026-01-15

### Important Notes:
#### [TRANSLATE-5191](https://jira.translate5.net/browse/TRANSLATE-5191)
For API using clients: When creating T5memory language resources via API from now on the serviceType must be editor_Services_T5Memory. Same for the resourceId. Currently opentm2 values are converted automatically to t5memory and warning is logged - so old styled calls should still work
 


### Changed
**[TRANSLATE-5191](https://jira.translate5.net/browse/TRANSLATE-5191): t5memory - Rename from OpenTM2 to t5memory in UI** <br>
7.33.2: convert the serviceType OpenTM2 automatically to T5Memory and create deprecation warning into the log when creating language resources via API and use old serviceType name
7.33.0: Rename OpenTM2 to T5Memory


### Bugfixes
**[TRANSLATE-5204](https://jira.translate5.net/browse/TRANSLATE-5204): Comments, Import/Export - Comments produced by XLF resname field are not imported properly** <br>
The resname information of segments in XLF are imported as comments but they were not shown as comment in the segment grid.

**[TRANSLATE-5203](https://jira.translate5.net/browse/TRANSLATE-5203): Editor general - RootCause: Cannot read properties of null (reading 'editableNext')** <br>
FIXED: handled case when where is no next segment

**[TRANSLATE-5201](https://jira.translate5.net/browse/TRANSLATE-5201): Editor general - RootCause: can't access property "unmask" of null** <br>
FIXED: added handling for cases when prompt details window is closed before request callback received

**[TRANSLATE-5130](https://jira.translate5.net/browse/TRANSLATE-5130): VisualReview / VisualTranslation - Visual exchange: window shrinks** <br>
Fixed window shrinking when adding or exchanging a file for visual

**[TRANSLATE-5035](https://jira.translate5.net/browse/TRANSLATE-5035): Configuration - changed company name not respected for email sender** <br>
The variable {companyName} is now replaced in the configured from name of the sender e-mail


## [7.33.1] - 2026-01-13

### Important Notes:
 


### Changed
**[TRANSLATE-5175](https://jira.translate5.net/browse/TRANSLATE-5175): Editor general - Rework internal localization of translate5 texts and add FR and IT** <br>
7.33.1: Fix so that client specific texts are working again
7.33.0: Rework of localization: Cleanup of existing localization XLIFFs and introduce IT and FR as new translations of the application.



## [7.33.0] - 2026-01-12

### Important Notes:
#### [TRANSLATE-5125](https://jira.translate5.net/browse/TRANSLATE-5125)
KPI statistics for Levenshtein distance and post-editing time will be enabled now by default. This may require significant processing time on large databases on activation. The calculations can run automatically during an update or be triggered manually alongside the active installation.
To skip automatic statistics generation during update, set:
resources.db.statistics.enabled = 0 
in installation.ini before starting the update.
To generate statistics manually after the update, set the flag to 1 and run:
statistics:sqlite:init --aggregate.

Note for installations with statistics already enabled (resources.db.statistics.enabled = 1):
Starting with this release, the default statistics engine has been changed to sqlite. If you want to continue using the previous default (mariadb), add the following to your installation.ini:
resources.db.statistics.engine = "mariadb"
 


### Changed
**[TRANSLATE-5191](https://jira.translate5.net/browse/TRANSLATE-5191): t5memory - Rename from OpenTM2 to t5memory in UI** <br>
Rename OpenTM2 to T5Memory

**[TRANSLATE-5175](https://jira.translate5.net/browse/TRANSLATE-5175): Editor general - Rework internal localization of translate5 texts and add FR and IT** <br>
Rework of localization: Cleanup of existing localization XLIFFs and introduce IT and FR as new translations of the application.


**[TRANSLATE-5160](https://jira.translate5.net/browse/TRANSLATE-5160): Okapi integration - Modify default okapi MIF settings** <br>
Introduced modified default okapi MIF settings as t5 default Adobe FrameMaker MIF documents' settings

**[TRANSLATE-5125](https://jira.translate5.net/browse/TRANSLATE-5125): Installation & Update, Workflows - Activate KPI statistics feature for on-premise clients** <br>
Enabled KPI statistics for Levenshtein distance and post-editing time across all installations

**[TRANSLATE-5115](https://jira.translate5.net/browse/TRANSLATE-5115): Test framework - Solve failing test "OkapiExportBconfTest" in local test-runs** <br>
FIX: Test-suite was not running properly

**[TRANSLATE-5101](https://jira.translate5.net/browse/TRANSLATE-5101): InstantTranslate - InstantTranslate form make use of project description a config** <br>
Task description field can be configured if visible or not in human revision popup.

**[TRANSLATE-5089](https://jira.translate5.net/browse/TRANSLATE-5089): t5memory - Set mock context for segments on update** <br>
Set mock context for segments on update

**[TRANSLATE-5077](https://jira.translate5.net/browse/TRANSLATE-5077): Editor general - Introduce info icon and tooltip with segment meta data in concordance search analogous to fuzzy panel** <br>
Concordance search results now display a popup with meta data, just like in the "Matches" tab

**[TRANSLATE-4950](https://jira.translate5.net/browse/TRANSLATE-4950): Editor general - Implement a helper to find XSS vulnerabilities in translate5 and fix found vulnerabilities** <br>
7.33.0: Fix a place in termportal what was not working anymore due the XSS fixes + additional XSS preventions
7.29.2: In order to be save against XSS attacks a helper tool to find them while implementation is introduced, so found vulnerabilities are fixed too.

**[TRANSLATE-4872](https://jira.translate5.net/browse/TRANSLATE-4872): Editor general - Add possibility to hide languages to be used as source or target language** <br>
[🆕 Feature] Added possibility to hide languages via CLI command in the front-end selection fields


### Bugfixes
**[TRANSLATE-5068](https://jira.translate5.net/browse/TRANSLATE-5068): InstantTranslate - custom field "required" not met for send to human revision pop-up** <br>
Required flag will be respected in human revision popup for custom fields

**[TRANSLATE-5058](https://jira.translate5.net/browse/TRANSLATE-5058): Editor general - Improve segment content sanitation to prevent XSS attacks (finding  H1.1)** <br>
Solve an XSS attack vector in segment content.


## [7.32.10] - 2026-01-08

### Important Notes:
#### [TRANSLATE-5185](https://jira.translate5.net/browse/TRANSLATE-5185)
Multi target language select feature is now activated by default in instant-translate. If not needed disable it via: runtimeOptions.plugins.InstantTranslate.enableMultiLanguageFileTranslation
 


### Changed
**[TRANSLATE-5176](https://jira.translate5.net/browse/TRANSLATE-5176): LanguageResources - Force service name for language resources** <br>
Fill internal DB field with proper service type of the affected language resource


### Bugfixes
**[TRANSLATE-5185](https://jira.translate5.net/browse/TRANSLATE-5185): InstantTranslate - Enable multi language picker in instant translate enabled by default** <br>
Multi select for file translation will be enabled by default in instant translate.

**[TRANSLATE-5181](https://jira.translate5.net/browse/TRANSLATE-5181): Search & Replace (editor) - RootCause: Cannot read properties of null (reading 'editor')** <br>
FIXED: problem with Search/Replace dialog

**[TRANSLATE-5126](https://jira.translate5.net/browse/TRANSLATE-5126): InstantTranslate - Instant translate: open task for editing leaves task locked** <br>
7.32.10: Deactivated the buggy unlock on browser close functionality until fixes are ready
7.32.8: Task will be unlocked and the job will be closed when user closes the browser.

**[TRANSLATE-4338](https://jira.translate5.net/browse/TRANSLATE-4338): TrackChanges - Deleted and added MQM-tags look the same with trackChanges** <br>
FIXED: added missing striked-through style for MQM-tags in segments grid


## [7.32.9] - 2025-12-18

### Important Notes:
 


### Changed
**[TRANSLATE-5167](https://jira.translate5.net/browse/TRANSLATE-5167): t5memory - Create TMX processor to fix tu creation dates** <br>
Add TMX processor to fix TU creation dates

**[TRANSLATE-5166](https://jira.translate5.net/browse/TRANSLATE-5166): translate5 AI - Tag-Handling may fails for OpenAI if model response unexpectedly returned an array instead of string** <br>
FIX potential BUG when model LLM  responce unexpectedly represents an array

**[TRANSLATE-5152](https://jira.translate5.net/browse/TRANSLATE-5152): LanguageResources - Improve search of synchronisable language resource** <br>
7.32.9: Minor fix in comparing languages
7.32.8: Improve search of synchronisable language resource

**[TRANSLATE-4099](https://jira.translate5.net/browse/TRANSLATE-4099): LanguageResources - Update DeepL SDK recurring issue** <br>
Internal update of the DeepL SDK (Internal API)


### Bugfixes
**[TRANSLATE-5171](https://jira.translate5.net/browse/TRANSLATE-5171): TermTagger integration - Add automatic fixing on task-export for rare terminology-tag nesting errors created when termtagging** <br>
FIX: Rare problem when the termtagger creates invalidly nested tags are automatically fixed on export

**[TRANSLATE-5163](https://jira.translate5.net/browse/TRANSLATE-5163): Main back-end mechanisms (Worker, Logging, etc.), TermPortal - Increase the api client timeout** <br>
The request timeout is increased to 2mins for the internal api client.

**[TRANSLATE-5158](https://jira.translate5.net/browse/TRANSLATE-5158): Editor general - tracked changes in closed segments not visible** <br>
Pure UI Fix: deleted words/symbols are now correctly displayed inside spellchecked words

**[TRANSLATE-5142](https://jira.translate5.net/browse/TRANSLATE-5142): VisualReview / VisualTranslation - Task import fails because of comma in a filename** <br>
Fixed task import failing when comma in a filename was present

**[TRANSLATE-5138](https://jira.translate5.net/browse/TRANSLATE-5138): InstantTranslate, LanguageResources, Task Management - InstantTranslate user wrong TM usage** <br>
[🐞 Fix] When opening file translation in InstantTranslate, TMs are assigned with read access only regardless of the default settings

**[TRANSLATE-5113](https://jira.translate5.net/browse/TRANSLATE-5113): MatchAnalysis & Pretranslation, TermPortal - Termcollection pretranslation doesn't regard sublanguage** <br>
7.32.9: Implemented remaining open things to the issue
7.32.3: Fixed that the sub-language penalty is respected for pure term translations: e.g. for en-gb task the en-us term is used for pretranslation. When there are multiple target terms the best one is used.

**[TRANSLATE-4579](https://jira.translate5.net/browse/TRANSLATE-4579): Main back-end mechanisms (Worker, Logging, etc.) - Worker queue is called frequently and chained** <br>
7.32.9: Fix for delayed workers
7.32.6: small fix for tests
7.32.2: set processdaemon as new default worker trigger
7.21.3: Performance improvement for the workers, prevention of system overload when scheduling thousands of workers.

**[TRANSLATE-4576](https://jira.translate5.net/browse/TRANSLATE-4576): TM Maintenance - nbsp-tag dragged to end of segment results in "undefined" in TM maintenance** <br>
[🐞 Fix] Fixed tag drag'n'drop in TM Maintenance

**[TRANSLATE-4572](https://jira.translate5.net/browse/TRANSLATE-4572): Editor general - uncaught error in new editor** <br>
[🐞 Fix] Fixed inserting whitespace tag which could produce error in certain cases

**[TRANSLATE-4550](https://jira.translate5.net/browse/TRANSLATE-4550): Editor general - Validate if a bad markup problem from the old editor persists in the new editor** <br>
[🐞 Fix] Added automatic fixing for improper markup in editor


## [7.32.8] - 2025-12-11

### Important Notes:
#### [TRANSLATE-5150](https://jira.translate5.net/browse/TRANSLATE-5150)
IMPORTANT: session id is cleaned now when user is logged out when browser window is closed and new one will be generate on next authentication. Before the fix the old session_id was reused on each authentication.
 


### Changed
**[TRANSLATE-5152](https://jira.translate5.net/browse/TRANSLATE-5152): LanguageResources - Improve search of synchronisable language resource** <br>
7.32.8: Improve search of synchronisable language resource

**[TRANSLATE-5033](https://jira.translate5.net/browse/TRANSLATE-5033): Import/Export - Improve visual PDF export to solve getting actual downloads in short intervals** <br>
IMPROVEMENT: Visual Export will be refreshed every time, it is initiated without any waiting-time


### Bugfixes
**[TRANSLATE-5162](https://jira.translate5.net/browse/TRANSLATE-5162): InstantTranslate - 100% matches shown twice in InstantTranslate** <br>
Group matches in t5memory connector translate method call

**[TRANSLATE-5157](https://jira.translate5.net/browse/TRANSLATE-5157): TermTagger integration - Problem with Termtagger creating invalid nesting in seldom circumstances** <br>
* FIX: Termtagger may produces invalidly nested tags in rare situation - which are now automatically fixed

**[TRANSLATE-5150](https://jira.translate5.net/browse/TRANSLATE-5150): Main back-end mechanisms (Worker, Logging, etc.) - Logout on windows close never clean user session** <br>
Solves problem where user session was not cleaned up when closing the browser.

**[TRANSLATE-5149](https://jira.translate5.net/browse/TRANSLATE-5149): Installation & Update - Implement a check in database:update to prevent FKs without explicit names** <br>
Newer DB version has changed foreign key naming scheme, therefore a check was implemented that on development always names are given for foreign keys.

**[TRANSLATE-5148](https://jira.translate5.net/browse/TRANSLATE-5148): TermTagger integration - Bug in Termtagging Code changing term id's directly in segment targets** <br>
FIX: Changed terms might lead to markup-errors in a segments target if the segment contained the replaced term

**[TRANSLATE-5143](https://jira.translate5.net/browse/TRANSLATE-5143): Editor general - RootCause: Cannot read properties of undefined (reading 'down')** <br>
Fixed an error in the front-end on removing language resources from tasks in the clients tab

**[TRANSLATE-5126](https://jira.translate5.net/browse/TRANSLATE-5126): InstantTranslate - Instant translate: open task for editing leaves task locked** <br>
Task will be unlocked and the job will be closed when user closes the browser.

**[TRANSLATE-5098](https://jira.translate5.net/browse/TRANSLATE-5098): InstantTranslate - Customers file filters are not used for file extension checking** <br>
Custom customers file filters are not used for file extension checking when using file translation in InstantTranslate


## [7.32.7] - 2025-12-02

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5147](https://jira.translate5.net/browse/TRANSLATE-5147): Editor general - Tags can not be selected anymore** <br>
[🐞 Fix] Fixed error wich caused tags to be not selectable in segment grid


## [7.32.6] - 2025-12-01

### Important Notes:
 


### Added
**[TRANSLATE-4797](https://jira.translate5.net/browse/TRANSLATE-4797): Export - Add batch operation for task export "original format, translated/reviewed"** <br>
7.32.6: Tests fixed
7.32.5: Test fix related to worker problems
7.30.2: Improved queueing of batch export workers
7.30.0: Added batch operation for task export "original format, translated/reviewed"



### Changed
**[TRANSLATE-4099](https://jira.translate5.net/browse/TRANSLATE-4099): LanguageResources - Update DeepL SDK recurring issue** <br>
Internal update of the DeepL SDK (Internal API)


### Bugfixes
**[TRANSLATE-5145](https://jira.translate5.net/browse/TRANSLATE-5145): Task Management - autoclose not triggered for unconfirmed tasks** <br>
Include unconfirmed tasks in auto-close job evaluation.

**[TRANSLATE-5144](https://jira.translate5.net/browse/TRANSLATE-5144): Repetition editor - Wrong repetition hash calculation** <br>
Fix hash calculation of repetitions

**[TRANSLATE-4579](https://jira.translate5.net/browse/TRANSLATE-4579): Main back-end mechanisms (Worker, Logging, etc.) - Worker queue is called frequently and chained** <br>
7.32.6: small fix for tests
7.32.2: set processdaemon as new default worker trigger
7.21.3: Performance improvement for the workers, prevention of system overload when scheduling thousands of workers.


## [7.32.5] - 2025-11-27

### Important Notes:
#### [TRANSLATE-5141](https://jira.translate5.net/browse/TRANSLATE-5141)
Don't call "docker pull" on update till we provide a solution! 
MariaDB would be updated to 12.1 which is not compatible with translate5 at the moment!
 


### Added
**[TRANSLATE-4797](https://jira.translate5.net/browse/TRANSLATE-4797): Export - Add batch operation for task export "original format, translated/reviewed"** <br>
7.32.5: Test fix related to worker problems
7.30.2: Improved queueing of batch export workers
7.30.0: Added batch operation for task export "original format, translated/reviewed"



### Changed
**[TRANSLATE-5141](https://jira.translate5.net/browse/TRANSLATE-5141): Docker Setup - Incompatible MariaDB update** <br>
Don't call docker pull till we provide a solution! 
MariaDB would be updated to 12.1 which is not compatible with translate5 at the moment! 

**[TRANSLATE-5114](https://jira.translate5.net/browse/TRANSLATE-5114): t5memory - Improve fuzzy uplifting tag handling** <br>
Improve fuzzy uplifting tag handling


### Bugfixes
**[TRANSLATE-5139](https://jira.translate5.net/browse/TRANSLATE-5139): Workflows - Workflow-action error for visualApprove workflow** <br>
* Fix potentially wrong ClassName in Workflow-Configuration for Visual Workflow Actions

**[TRANSLATE-5131](https://jira.translate5.net/browse/TRANSLATE-5131): InstantTranslate - Double encoding problem in InstantTranslate** <br>
FIXED: ampersand and doublequote characters are not double-encoded anymore

**[TRANSLATE-5129](https://jira.translate5.net/browse/TRANSLATE-5129): Repetition editor - Save and open next segment with repetition editor results in race condition** <br>
Fix of race condition with confirmation window when using repetition editor

**[TRANSLATE-5128](https://jira.translate5.net/browse/TRANSLATE-5128): InstantTranslate - Instant translate: customer dropdown wrongly evaluated on text translation** <br>
Fixed problem where client dropdown in file translation will filter the resources also for text translation.

**[TRANSLATE-5120](https://jira.translate5.net/browse/TRANSLATE-5120): MatchAnalysis & Pretranslation - Wrong tag handler used with Term Collection** <br>
Set paired xliff tag handler for Term Collection usage

**[TRANSLATE-5119](https://jira.translate5.net/browse/TRANSLATE-5119): InstantTranslate - pre-selected languages in InstantTranslate always alphabetical first** <br>
Fix the problem where default instant translate pre-selected languages config was not evaluated correctly.

**[TRANSLATE-5104](https://jira.translate5.net/browse/TRANSLATE-5104): Main back-end mechanisms (Worker, Logging, etc.) - There are more processing workers run than is actually needed for a task** <br>
For small tasks to much termtagger workers were scheduled leading to follow up problems

**[TRANSLATE-5100](https://jira.translate5.net/browse/TRANSLATE-5100): Editor general - Create tests for draft status** <br>
7.32.5: Added tests for draft status

**[TRANSLATE-5080](https://jira.translate5.net/browse/TRANSLATE-5080): TM Maintenance - error message in case of lost session in TM maintenance** <br>
Redirect to login page on no auth error

**[TRANSLATE-5062](https://jira.translate5.net/browse/TRANSLATE-5062): Editor general - Editor: drag & drop tag in open segment removes adjacent tag** <br>
[🐞 Fix] Now dropping a tag between two other tags does not cause tag disappearing when moving tags with drag'n'drop

**[TRANSLATE-4999](https://jira.translate5.net/browse/TRANSLATE-4999): TM Maintenance - segment editing faulty in TM maintenance** <br>
[🐞 Fix] repaired editing segments in TM Maintenance


## [7.32.4] - 2025-11-19

### Important Notes:


### Bugfixes
**[TRANSLATE-5135](https://jira.translate5.net/browse/TRANSLATE-5135): Sometimes the UI produces strange TrackChanges mark-up** <br>
Sometimes the UI produces strange TrackChanges mark-up



## [7.32.3] - 2025-11-13

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5116](https://jira.translate5.net/browse/TRANSLATE-5116): Editor general - Add proper support of the right-to-left languages to the editor** <br>
[🐞 Fix] Added proper support of right-to-left languages

**[TRANSLATE-5113](https://jira.translate5.net/browse/TRANSLATE-5113): MatchAnalysis & Pretranslation, TermPortal - Termcollection pretranslation doesn't regard sublanguage** <br>
Fixed that the sub-language penalty is respected for pure term translations: e.g. for en-gb task the en-us term is used for pretranslation. When there are multiple target terms the best one is used.

**[TRANSLATE-5112](https://jira.translate5.net/browse/TRANSLATE-5112): Installation & Update - Fix logged deprecation messages** <br>
Several smaller fixes to prevent PHP deprecation messages in the log and be ready for the next PHP version.

**[TRANSLATE-5109](https://jira.translate5.net/browse/TRANSLATE-5109): Editor general - copy-paste in comment not possible with opened segment** <br>
FIXED: custom logic for pasting from clipboard is now skipped when pasting into comment field

**[TRANSLATE-5085](https://jira.translate5.net/browse/TRANSLATE-5085): Import/Export - Excel ex and re-import does not care about non editable segments** <br>
Excel re-import is now respecting non editable columns. A new column in excel to show that its not editable is added.

**[TRANSLATE-5059](https://jira.translate5.net/browse/TRANSLATE-5059): Export - Prevent formulas to be used in different excel exports** <br>
7.32.3: Fixed proper rendering of currency columns
7.31.1: Updated used spreadsheet generation libraries, ensured that now malicious formulas could be generated

**[TRANSLATE-4477](https://jira.translate5.net/browse/TRANSLATE-4477): User Management - Emailadresses with the valid TLD marketing can not be created in the UI** <br>
FIXED: updated email validation to support newer and longer top level domains like .marketing


## [7.32.2] - 2025-11-06

### Important Notes:
 


### Bugfixes
**[TRANSLATE-5108](https://jira.translate5.net/browse/TRANSLATE-5108): LanguageResources - System slow - language resources overview doesn't load** <br>
Performance bottleneck in language resource overview resolved. 

**[TRANSLATE-5107](https://jira.translate5.net/browse/TRANSLATE-5107): Content Protection - Unprotect content in text translate flow** <br>
Unprotect content in text translate flow

**[TRANSLATE-4947](https://jira.translate5.net/browse/TRANSLATE-4947): Editor general - User approve ends in error when task is created with intial state "unconfirmed"** <br>
Unconfirmed task could not be approved.

**[TRANSLATE-4579](https://jira.translate5.net/browse/TRANSLATE-4579): Main back-end mechanisms (Worker, Logging, etc.) - Worker queue is called frequently and chained** <br>
7.32.2: set processdaemon as new default worker trigger
7.21.3: Performance improvement for the workers, prevention of system overload when scheduling thousands of workers.


## [7.32.1] - 2025-11-03

### Important Notes:
 


### Changed
**[TRANSLATE-5042](https://jira.translate5.net/browse/TRANSLATE-5042): t5memory - Redo TMX cut off functionality** <br>
7.31.2 & 7.32.1: Fix in file naming
7.31.0: Improve RAM usage on TMX import process


### Bugfixes
**[TRANSLATE-5099](https://jira.translate5.net/browse/TRANSLATE-5099): Editor general - F3 shortcut problem when source editing is enabled** <br>
FIXED: problem with F3 shortcut when source editing is enabled

**[TRANSLATE-5091](https://jira.translate5.net/browse/TRANSLATE-5091): TermTagger integration - Sort terms in TermPortlet not working in certain scenarios** <br>
FIXED: fixed terms sorting logic for TermPortlet


## [7.32.0] - 2025-10-29

### Important Notes:
 


### Added
**[TRANSLATE-4444](https://jira.translate5.net/browse/TRANSLATE-4444): InstantTranslate - InstantTranslate: file translation into multiple languages at once** <br>
New feature where files in instant-translate can be translated to multiple languages. To enable it, activate: runtimeOptions.plugins.InstantTranslate.enableMultiLanguageFileTranslation 


### Changed
**[TRANSLATE-3710](https://jira.translate5.net/browse/TRANSLATE-3710): usability editor - Introduce new processing status "draft" for segments** <br>
Introduced new processing status "draft" for segments


### Bugfixes
**[TRANSLATE-5095](https://jira.translate5.net/browse/TRANSLATE-5095): Search & Replace (editor) - Replace button click produces Js error** <br>
[🐞 Fix] Fixed error that might have popped up in the dev tools when replacing a text with search/replace tool

**[TRANSLATE-5094](https://jira.translate5.net/browse/TRANSLATE-5094): Import/Export - Replace Task-Meta for Okapi to resolve Import Event interdependencies** <br>
Refactor Task-Meta handling in OKAPI to plugin-specific data to resolve Import 

**[TRANSLATE-5036](https://jira.translate5.net/browse/TRANSLATE-5036): LanguageResources - Pretranslation crashes on specific language combinations** <br>
Resolved match analysis / pre-translation crashes for specific language combinations.

**[TRANSLATE-5007](https://jira.translate5.net/browse/TRANSLATE-5007): InstantTranslate - Improve filetranslation speed for small tasks** <br>
Instanttranslate file translation speed for small translations improved


## [7.31.1] - 2025-10-28

### Important Notes:
#### [TRANSLATE-5086](https://jira.translate5.net/browse/TRANSLATE-5086)
Default value for runtimeOptions.plugins.DeepL.api.parametars.tagHandling changes from none to XML.

#### [TRANSLATE-4993](https://jira.translate5.net/browse/TRANSLATE-4993)
Visual: officeconverter container needs to be pulled
 


### Changed
**[TRANSLATE-5016](https://jira.translate5.net/browse/TRANSLATE-5016): t5memory - Redo reorganise call** <br>
7.31.1: Fix reorganize worker
7.30.0: T5Memory: replaced reorganize with export/import for better processes

**[TRANSLATE-4877](https://jira.translate5.net/browse/TRANSLATE-4877): t5memory - Make re-try calls on update of segments in t5memory** <br>
7.31.1: Fix reimport segments timestamp
7.30.0: Updates of segments in t5memory will re-try calls now in case of service down time


### Bugfixes
**[TRANSLATE-5086](https://jira.translate5.net/browse/TRANSLATE-5086): LanguageResources - Change default config value for deepl taghandling to xml** <br>
Default value for runtimeOptions.plugins.DeepL.api.parametars.tagHandling changes from none to XML since this gives better results.

**[TRANSLATE-5071](https://jira.translate5.net/browse/TRANSLATE-5071): Client management - Cannot save the default user assignment without a deadline** <br>
User association can be saved now when deadline is empty in Clients/User assignment defaults

**[TRANSLATE-5059](https://jira.translate5.net/browse/TRANSLATE-5059): Export - Prevent formulas to be used in different excel exports** <br>
Updated used spreadsheet generation libraries, ensured that now malicious formulas could be generated

**[TRANSLATE-5051](https://jira.translate5.net/browse/TRANSLATE-5051): Editor general - Repetition filtering and exclude first repetition not working as expected** <br>
The segment repetition filters were misleading the user about what is in the current filter what not.

**[TRANSLATE-5039](https://jira.translate5.net/browse/TRANSLATE-5039): TermTagger integration - TermTagging TBX export problem** <br>
FIXED: problem with exporting terms under wrong term entries

**[TRANSLATE-5017](https://jira.translate5.net/browse/TRANSLATE-5017): Auto-QA - must be zero quality and allow tag errors faulty** <br>
Auto-QA: user is allowed to finish the task if tag errors are absent if they are configured to be

**[TRANSLATE-4993](https://jira.translate5.net/browse/TRANSLATE-4993): VisualReview / VisualTranslation - Libreoffice conversion process timeouts on complex documents in officeconverter container** <br>
Increased Libreoffice conversion process' timeout to handle complex documents by officeconverter

**[TRANSLATE-4290](https://jira.translate5.net/browse/TRANSLATE-4290): Editor general - Make concordance search in editor and TM Maintenance NOT scroll down** <br>
FIXED: concordance and TMMaintenance search results are not auto-scrolled down anymore to prevent user distraction


## [7.31.0] - 2025-10-22

### Important Notes:
#### [TRANSLATE-4374](https://jira.translate5.net/browse/TRANSLATE-4374)
Important: The latest translate5 docker image (with PHP 8.3) is required for the updated OpenAI library
 


### Added
**[TRANSLATE-4374](https://jira.translate5.net/browse/TRANSLATE-4374): AI - RAG-based prompting for LLMs (GPT, OpenAI, Azure AI Foundry, Llama, ect.)** <br>
OpenAI Plugin: 
* add RAG-based prompting for LLM based language-resources
* Improve Icons & prompt layouts
* add option to use xliff-format for single text translations (InstantTranslate)

**[TRANSLATE-3694](https://jira.translate5.net/browse/TRANSLATE-3694): usability editor - Finalize status of all segments in the current filtering** <br>
Added ability to change status of all segments in the current filtering


### Changed
**[TRANSLATE-5042](https://jira.translate5.net/browse/TRANSLATE-5042): t5memory - Redo TMX cut off functionality** <br>
Improve RAM usage on TMX import process


## [7.30.4] - 2025-10-21

### Important Notes:
 


### Changed
**[TRANSLATE-5069](https://jira.translate5.net/browse/TRANSLATE-5069): t5memory - Change error handling for too long segments** <br>
Change error handling for too long segments

**[TRANSLATE-5067](https://jira.translate5.net/browse/TRANSLATE-5067): User Management - "No access granted" for user with assigned job** <br>
Fix permissions of ClientPM


### Bugfixes
**[TRANSLATE-5070](https://jira.translate5.net/browse/TRANSLATE-5070): Export - Random errors on import/export of a large task with Okapi** <br>
Fixed occasional random errors on import/export with Okapi with large tasks


## [7.30.3] - 2025-10-17

### Important Notes:
#### [TRANSLATE-4673](https://jira.translate5.net/browse/TRANSLATE-4673)
ON PREMISE: MariaDB version must be updated to be at least 11.4.5: docker compose pull; docker compose up -d
 


### Changed
**[TRANSLATE-5057](https://jira.translate5.net/browse/TRANSLATE-5057): Configuration - Increase deadlock retries** <br>
Increase retries on DB queries after a deadlock occurred.

**[TRANSLATE-5056](https://jira.translate5.net/browse/TRANSLATE-5056): MatchAnalysis & Pretranslation - Refactor t5memory communication in pre-translation scope** <br>
Improve speed of pre-translation by t5emory

**[TRANSLATE-5047](https://jira.translate5.net/browse/TRANSLATE-5047): t5memory - Error 500 on saving a segment with empty target (into T5Memory)** <br>
Don't send segments with empty targets to t5memory on update in editor

**[TRANSLATE-5045](https://jira.translate5.net/browse/TRANSLATE-5045): t5memory - Retry t5memory API calls on not acquired lock error** <br>
Retry t5memory API calls on not acquired lock error

**[TRANSLATE-5043](https://jira.translate5.net/browse/TRANSLATE-5043): t5memory - Look only for best match in t5memory fuzzy query in pre-translation** <br>
Look only for best match in t5memory fuzzy query in pre-translation

**[TRANSLATE-5027](https://jira.translate5.net/browse/TRANSLATE-5027): TM Maintenance - Improve batch delete in TM Maintenance** <br>
Improve batch delete in TM Maintenance


### Bugfixes
**[TRANSLATE-5049](https://jira.translate5.net/browse/TRANSLATE-5049): Content Protection - Name of rule put into tag incorrectly** <br>
Fix rule name escaping in tag compose process

**[TRANSLATE-5044](https://jira.translate5.net/browse/TRANSLATE-5044): t5memory - WipeService generates next memory name incorrectly** <br>
Fix how WipeService generates next memory name

**[TRANSLATE-5041](https://jira.translate5.net/browse/TRANSLATE-5041): Main back-end mechanisms (Worker, Logging, etc.) - Text selection not working in system log** <br>
FIXED: text selection is now working in row expander in system log

**[TRANSLATE-5031](https://jira.translate5.net/browse/TRANSLATE-5031): Editor general - Number protection tags are not selectable in source text** <br>
FIXED: number-protection tags are now also selectable

**[TRANSLATE-4981](https://jira.translate5.net/browse/TRANSLATE-4981): Editor general - Error when trying to replace a text with search/replace** <br>
[🐞 Fix] Fixed Search/Replace error when replacing a word at the end of the segment to a shorter word, fixed error when replacing a word inside the trackchanges

**[TRANSLATE-4673](https://jira.translate5.net/browse/TRANSLATE-4673): TermPortal - No DB index used when searching for plain terms** <br>
No proper DB index is used when using terminology for pre translations leading to slow performance there.


## [7.30.2] - 2025-10-09

### Important Notes:
 


### Added
**[TRANSLATE-4797](https://jira.translate5.net/browse/TRANSLATE-4797): Export - Add batch operation for task export "original format, translated/reviewed"** <br>
7.30.0: Added batch operation for task export "original format, translated/reviewed"
7.30.2: Improved queueing of batch export workers


### Changed
**[TRANSLATE-5025](https://jira.translate5.net/browse/TRANSLATE-5025): file format settings - Link relevant Help-Page for Font-mappings** <br>
File Format Settings: Link relevant help-page for Font-Mappings 


### Bugfixes
**[TRANSLATE-5030](https://jira.translate5.net/browse/TRANSLATE-5030): Editor general - Problem with searching in opened task via CTRL+F** <br>
Fixed issue with 'Search and Replace' dialog


## [7.30.1] - 2025-10-07

### Important Notes:
 


### Changed
**[TRANSLATE-5029](https://jira.translate5.net/browse/TRANSLATE-5029): t5memory, Translate5 CLI - Improve translate5 cli commands for downgrading t5memory version** <br>
Improved command for t5memory language resources migration 


### Bugfixes
**[TRANSLATE-5032](https://jira.translate5.net/browse/TRANSLATE-5032): t5memory - Reorganise issues** <br>
Fix reorganise calls


## [7.30.0] - 2025-10-03

### Important Notes:
 


### Added
**[TRANSLATE-4797](https://jira.translate5.net/browse/TRANSLATE-4797): Export - Add batch operation for task export "original format, translated/reviewed"** <br>
7.30.0: Added batch operation for task export "original format, translated/reviewed"

**[TRANSLATE-4700](https://jira.translate5.net/browse/TRANSLATE-4700): InstantTranslate - InstantTranslate: Add form fields to "Send to human revision" for more info for PM** <br>
InstantTranslate: When creating a task for human revision, users can set task fields before the task is created


### Changed
**[TRANSLATE-5016](https://jira.translate5.net/browse/TRANSLATE-5016): t5memory - Redo reorganise call** <br>
T5Memory: replaced reorganize with export/import for better processes

**[TRANSLATE-5014](https://jira.translate5.net/browse/TRANSLATE-5014): t5memory - Improve commands for working with t5memory** <br>
Improved t5memory CLI commands to provide more functionality

**[TRANSLATE-4896](https://jira.translate5.net/browse/TRANSLATE-4896): Editor general - Check keyboard shortcuts** <br>
Made sure all keyboard shortcuts work in new richtext editor, except trackchanges-related ones

**[TRANSLATE-4877](https://jira.translate5.net/browse/TRANSLATE-4877): t5memory - Make re-try calls on update of segments in t5memory** <br>
Updates of segments in t5memory will re-try calls now in case of service down time

**[TRANSLATE-4876](https://jira.translate5.net/browse/TRANSLATE-4876): t5memory - Make re-try calls on fuzzy search with t5memory** <br>
Fuzzy searches with t5memory will re-try calls in case when it is down

**[TRANSLATE-4821](https://jira.translate5.net/browse/TRANSLATE-4821): ConnectWorldserver - Plugin ConnectWorldserver: assign customer to auto-created user** <br>
Plugin ConnectWorldserver:
assign the customer of the task the auto-created user

**[TRANSLATE-4771](https://jira.translate5.net/browse/TRANSLATE-4771): AI - Use XLIFF as exchange-format for LLM-batches optionally** <br>
Improvement: Optionally XLIFF can be used as agreed format with OpenAI/LLM to translate batches apart from JSON to improve the reliability of batches

**[TRANSLATE-3760](https://jira.translate5.net/browse/TRANSLATE-3760): InstantTranslate - InstantTranslate: End user switch to select, which MT language resource should be used to translate a file** <br>
InstantTranslate: New button to select which resource to use when file pre-translation is used


### Bugfixes
**[TRANSLATE-5028](https://jira.translate5.net/browse/TRANSLATE-5028): Editor general - RootCause: Cannot read properties of null (reading 'toString')** <br>
FIXED: added check for non-empty text selection in richtext editor

**[TRANSLATE-5024](https://jira.translate5.net/browse/TRANSLATE-5024): InstantTranslate - & escaped in InstantTranslate text field DeepL translations** <br>
InstantTranslate: ampersand chars are not escaped anymore for single-segment translations

**[TRANSLATE-5003](https://jira.translate5.net/browse/TRANSLATE-5003): TM Maintenance - TM maintenance: in DE UI the delete all button stays inactive** <br>
TM maintenance: Fixed "Delete all" button being inactive in DE UI

**[TRANSLATE-5000](https://jira.translate5.net/browse/TRANSLATE-5000): Editor general - TrackChanges Tags: The new Editor may creates nested track-changes tags** <br>
New editor: fixed possible creation of nested TrackChanges-tags (inserts in deletions) that may create false tag-errors in the AutoQA and problems with task-export

**[TRANSLATE-4967](https://jira.translate5.net/browse/TRANSLATE-4967): TrackChanges - Track changes removed incorrectly on segment save** <br>
Fixed track changes removal logic


## [7.30.0] - 2025-10-02

### Important Notes:
 


### Added
**[TRANSLATE-4797](https://jira.translate5.net/browse/TRANSLATE-4797): Export - Add batch operation for task export "original format, translated/reviewed"** <br>
7.30.0: Added batch operation for task export "original format, translated/reviewed"

**[TRANSLATE-4700](https://jira.translate5.net/browse/TRANSLATE-4700): InstantTranslate - InstantTranslate: Add form fields to "Send to human revision" for more info for PM** <br>
InstantTranslate: When creating a task for human revision, users can set task fields before the task is created


### Changed
**[TRANSLATE-5016](https://jira.translate5.net/browse/TRANSLATE-5016): t5memory - Redo reorganise call** <br>
T5Memory: replaced reorganize with export/import for better processes

**[TRANSLATE-5014](https://jira.translate5.net/browse/TRANSLATE-5014): t5memory - Improve commands for working with t5memory** <br>
Improved t5memory CLI commands to provide more functionality

**[TRANSLATE-4896](https://jira.translate5.net/browse/TRANSLATE-4896): Editor general - Check keyboard shortcuts** <br>
Made sure all keyboard shortcuts work in new richtext editor, except trackchanges-related ones

**[TRANSLATE-4877](https://jira.translate5.net/browse/TRANSLATE-4877): t5memory - Make re-try calls on update of segments in t5memory** <br>
Updates of segments in t5memory will re-try calls now in case of service down time

**[TRANSLATE-4876](https://jira.translate5.net/browse/TRANSLATE-4876): t5memory - Make re-try calls on fuzzy search with t5memory** <br>
Fuzzy searches with t5memory will re-try calls in case when it is down

**[TRANSLATE-4821](https://jira.translate5.net/browse/TRANSLATE-4821): ConnectWorldserver - Plugin ConnectWorldserver: assign customer to auto-created user** <br>
Plugin ConnectWorldserver:
assign the customer of the task the auto-created user

**[TRANSLATE-4771](https://jira.translate5.net/browse/TRANSLATE-4771): AI - Use XLIFF as exchange-format for LLM-batches optionally** <br>
Improvement: Optionally XLIFF can be used as agreed format with OpenAI/LLM to translate batches apart from JSON to improve the reliability of batches

**[TRANSLATE-3760](https://jira.translate5.net/browse/TRANSLATE-3760): InstantTranslate - InstantTranslate: End user switch to select, which MT language resource should be used to translate a file** <br>
InstantTranslate: New button to select which resource to use when file pre-translation is used


### Bugfixes
**[TRANSLATE-5024](https://jira.translate5.net/browse/TRANSLATE-5024): InstantTranslate - & escaped in InstantTranslate text field DeepL translations** <br>
InstantTranslate: ampersand chars are not escaped anymore for single-segment translations

**[TRANSLATE-5003](https://jira.translate5.net/browse/TRANSLATE-5003): TM Maintenance - TM maintenance: in DE UI the delete all button stays inactive** <br>
TM maintenance: Fixed "Delete all" button being inactive in DE UI

**[TRANSLATE-5000](https://jira.translate5.net/browse/TRANSLATE-5000): Editor general - TrackChanges Tags: The new Editor may creates nested track-changes tags** <br>
New editor: fixed possible creation of nested TrackChanges-tags (inserts in deletions) that may create false tag-errors in the AutoQA and problems with task-export

**[TRANSLATE-4967](https://jira.translate5.net/browse/TRANSLATE-4967): TrackChanges - Track changes removed incorrectly on segment save** <br>
Fixed track changes removal logic


## [7.29.6] - 2025-09-30

### Important Notes:
 


### Changed
**[TRANSLATE-4006](https://jira.translate5.net/browse/TRANSLATE-4006): Translate5 CLI - CLI service:autodiscovery should work also for disabled plugins in cloud installer** <br>
CLI: Service Autodiscovery gets a new option to run also on disabled plugins.


### Bugfixes
**[TRANSLATE-5022](https://jira.translate5.net/browse/TRANSLATE-5022): LanguageResources - Performance issue with languageresources log counting query** <br>
Improved performance of log statistics queries by optimizing database indexing and query execution for faster results when counting language resource logs - executed on each language resource overview.

**[TRANSLATE-5015](https://jira.translate5.net/browse/TRANSLATE-5015): VisualReview / VisualTranslation - Visual: Disable auto-conversion of Spreadsheets (XLSX, ...) on Import** <br>
Visual: Disable automatic conversion of Excel/spreadsheets on import when automatic conversion of office files is active

**[TRANSLATE-5009](https://jira.translate5.net/browse/TRANSLATE-5009): TermPortal - Optimize term image handling for huge term sets** <br>
The query that removes unused image records has been optimized. It now uses better indexing and avoids unnecessary full table scans, resulting in a faster cleanup of old data.

**[TRANSLATE-5006](https://jira.translate5.net/browse/TRANSLATE-5006): Import/Export - Multiple problems with segment materialised view** <br>
The materialized views of per task segment data are created as innodb tables and cleaned up daily only now

**[TRANSLATE-5002](https://jira.translate5.net/browse/TRANSLATE-5002): Search & Replace (editor) - RootCause: Cannot read properties of null (reading 'editor')** <br>
Fixed JS error by doing search retry on richeditor instantiation if it was not successful within the previous attempt

**[TRANSLATE-5001](https://jira.translate5.net/browse/TRANSLATE-5001): Editor general - RootCause: can't access property "setAttribute", me.inputCmp.el.down(...).dom is undefined** <br>
Fixed JS error by adding check for opened segment editor prior it's height sync

**[TRANSLATE-4991](https://jira.translate5.net/browse/TRANSLATE-4991): Editor general - comments and search fields: copy+paste not possible any more** <br>
Copy/paste is not prevented anymore when segment is not opened

**[TRANSLATE-4990](https://jira.translate5.net/browse/TRANSLATE-4990): TermTagger integration - Wrong Term - Segment connection / assignment** <br>
Source terms' languages are now aligned to match task source language (unless there's a sublanguage mismatch) to make those terms recognizable by TermTagger

**[TRANSLATE-4989](https://jira.translate5.net/browse/TRANSLATE-4989): Client management - prevent deletion of defaultcustomer** <br>
Deletion of defaultcustomer is no longer possible as deleted defaultcustomer leads to a non working installation.

**[TRANSLATE-4988](https://jira.translate5.net/browse/TRANSLATE-4988): Export - LF (Line feeds) inserted in im XLIFF 2.1 Export** <br>
Removed extra line feeds inserted in XLIFF 2.1 export

**[TRANSLATE-4970](https://jira.translate5.net/browse/TRANSLATE-4970): Editor general - Strange request to GET /Editor.model.admin.TaskUserAssoc leading to RootCause error. 3rd attempt** <br>
Fixed reason of a strange GET request

**[TRANSLATE-4959](https://jira.translate5.net/browse/TRANSLATE-4959): Auto-QA - QA logic problem for added/removed whitespaces** <br>
Removed whitespace tags' indices from the QA detection logic

**[TRANSLATE-4954](https://jira.translate5.net/browse/TRANSLATE-4954): Task Management - task property tabs not acessible for ended tasks** <br>
Inner components (fields, cell-editors, buttons) within 'Users', 'Language resources' and 'Properties' task-tabs are now disabled instead of those tabs themselves

**[TRANSLATE-4270](https://jira.translate5.net/browse/TRANSLATE-4270): Installation & Update - Service Autodiscovery does not work with custom ports** <br>
Service autodiscovery is not able to deal with custom ports.


## [7.29.5] - 2025-09-17

### Important Notes:
 


### Bugfixes
**[TRANSLATE-4984](https://jira.translate5.net/browse/TRANSLATE-4984): Editor general - Error when editing a text next to a tag** <br>
[🐞 Fix] Fixed error which might appear in certain cases when cursor is next to a tag

**[TRANSLATE-4979](https://jira.translate5.net/browse/TRANSLATE-4979): Editor general - Error on open segment** <br>
[🐞 Fix] Fixed error on trying to open segment that contains some unexpected data


## [7.29.4] - 2025-09-16

### Important Notes:
 


### Bugfixes
**[TRANSLATE-4982](https://jira.translate5.net/browse/TRANSLATE-4982): Editor general - Error if segment has locked tag** <br>
[🐞 Fix] Fixed error that appeared on a try to edit a segment that contains a "locked" tag

**[TRANSLATE-4980](https://jira.translate5.net/browse/TRANSLATE-4980): Editor general - Error on unhandled promise rejection when trying to log the error** <br>
[🐞 Fix] Fixed error that might happen on unsuccessful spellcheck request in certain cases

**[TRANSLATE-4977](https://jira.translate5.net/browse/TRANSLATE-4977): LanguageResources - OpenAI service-state evaluation produces PHP-warnings flooding logs** <br>
[🐞 Fix] OpenAI service evaluation could create PHP-warnings flooding logs

**[TRANSLATE-4972](https://jira.translate5.net/browse/TRANSLATE-4972): Editor general - Error on processing trackchanges** <br>
[🐞 Fix] Fixed error that was happening sometimes when trying to apply trackchanges on typing in editor


## [7.29.3] - 2025-09-15

### Important Notes:
 


### Bugfixes
**[TRANSLATE-4973](https://jira.translate5.net/browse/TRANSLATE-4973): TrackChanges - Problem with TrackChanges permission on client panel open** <br>
[🐞 Fix] Fixed JS error in client panel

**[TRANSLATE-4968](https://jira.translate5.net/browse/TRANSLATE-4968): Editor general - calculation of length differs from backend to frontend** <br>
[🐞 Fix] Fixed calculation of tags width for pixel based length restriction

**[TRANSLATE-4960](https://jira.translate5.net/browse/TRANSLATE-4960): Editor Length Check - Length-restriction limits are not shown/calculated** <br>
[🐞 Fix] Fixed calculating max length for single line


## [7.29.2] - 2025-09-13

### Important Notes:
 


### Changed
**[TRANSLATE-4950](https://jira.translate5.net/browse/TRANSLATE-4950): Editor general - Implement a helper to find XSS vulnerabilities in translate5 and fix found vulnerabilities** <br>
In order to be save against XSS attacks a helper tool to find them while implementation is introduced, so found vulnerabilities are fixed too.


## [7.29.1] - 2025-09-11

### Important Notes:
#### [TRANSLATE-3569](https://jira.translate5.net/browse/TRANSLATE-3569)
FOR ON PREMISE USERS ONLY:
translate5 now because of this feature needs officeconverter container added in Dockerfile:

    officeconverter:
        image: translate5/officeconverter:1.0

docker compose up -d officeconverter (download and start the container)
t5 system:check (check if the requirements are met)
 


### Added
**[TRANSLATE-3569](https://jira.translate5.net/browse/TRANSLATE-3569): VisualReview / VisualTranslation - provide Visual for MS Office files via LibreOffice CMD** <br>
7.29.1: Added service to autodiscovery
7.28.7: Added service to autodiscovery
7.28.0: Added ability to have a visual from MS Office of LibreOffice-Files without having to upload the PDF version


### Changed
**[TRANSLATE-4939](https://jira.translate5.net/browse/TRANSLATE-4939): Installation & Update - Update tfpdf library** <br>
The tfpdf library is updated to 1.33 v


### Bugfixes
**[TRANSLATE-4964](https://jira.translate5.net/browse/TRANSLATE-4964): Main back-end mechanisms (Worker, Logging, etc.) - User customer column need more characters** <br>
[🐞 Fix] The size of the column for user customers is increased.

**[TRANSLATE-4963](https://jira.translate5.net/browse/TRANSLATE-4963): Editor general - RootCause: Cannot read properties of null (reading 'getStore')** <br>
[🐞 Fix] Concordance search request is now aborted on task leave

**[TRANSLATE-4962](https://jira.translate5.net/browse/TRANSLATE-4962): Editor general - Cannot read properties of undefined (reading 'reverseTransform')** <br>
[🐞 Fix] Prevent saving segment when editor is not yet properly instantiated

**[TRANSLATE-4961](https://jira.translate5.net/browse/TRANSLATE-4961): VisualReview / VisualTranslation - Visual Exchange at times runs into an worker-exception and is stuck** <br>
[🐞 Fix] Some exceptions in visual workers need special handling when occurring within a visual exchange

**[TRANSLATE-4956](https://jira.translate5.net/browse/TRANSLATE-4956): Editor general - RootCause: The segment could not be opened for editing, since the previously opened segment was not correctly saved yet.** <br>
[🐞 Fix] Added a fix for the possible wrong check implementation to see if this help

**[TRANSLATE-4955](https://jira.translate5.net/browse/TRANSLATE-4955): User Management - Show all login log entries to a user and unlock user via CLI** <br>
[🐞 Fix] Show all login log entries to a user (failed were missing) and unlock user via CLI instead of direct DB.

**[TRANSLATE-4951](https://jira.translate5.net/browse/TRANSLATE-4951): VisualReview / VisualTranslation - Better titles for visual configs pointing at InstantTranslate's file-translation** <br>
[🐞 Fix] Improve titles/descriptions for Visual configs relevant for InstantTranslate

**[TRANSLATE-4949](https://jira.translate5.net/browse/TRANSLATE-4949): Main back-end mechanisms (Worker, Logging, etc.) - Maintenance Mode check blocks application** <br>
[🐞 Fix] A check in the UI if the maintenance mode is still active was implemented in a way what could led to totally blocked server.

**[TRANSLATE-4948](https://jira.translate5.net/browse/TRANSLATE-4948): Export - Internal Tags get lost when "surrounded" by trackchanges del-tags** <br>
[🐞 Fix] Tags may get lost when surrounded by trackchanges deletions without other content inbetween

**[TRANSLATE-4945](https://jira.translate5.net/browse/TRANSLATE-4945): Editor general - RootCause: Cannot read properties of undefined (reading 'editingPlugin')** <br>
[🐞 Fix] Editor-specific event handlers are now cleaned up on task exit

**[TRANSLATE-4944](https://jira.translate5.net/browse/TRANSLATE-4944): MatchAnalysis & Pretranslation, t5memory - Long segment causes error in fuzzy** <br>
[🐞 Fix]  Fixed error preventing pretranslation to run in case task contains to long segments

**[TRANSLATE-4943](https://jira.translate5.net/browse/TRANSLATE-4943): Editor general - deletion not treated as deletion (length restriction)** <br>
[🐞 Fix] Fixed issue when deleted new line tag was not treated as deleted and was taking into account in length restriction calculation

**[TRANSLATE-4942](https://jira.translate5.net/browse/TRANSLATE-4942): Workflows - Problem with TrackChanges permission on job creation** <br>
[🐞 Fix] Fix permission checkboxes on user job creation

**[TRANSLATE-4941](https://jira.translate5.net/browse/TRANSLATE-4941): Editor general - Whitespace in the end of written text is removed** <br>
[🐞 Fix] Fixed removing whitespace at the end of the written text after applying spellcheck markup

**[TRANSLATE-4931](https://jira.translate5.net/browse/TRANSLATE-4931): Content Protection - Content Protection: plus/minus sign not in output** <br>
[🐞 Fix] Handling of symbol prefix in rules with transforming feature

**[TRANSLATE-4911](https://jira.translate5.net/browse/TRANSLATE-4911): Editor general - Ctrl + V and Ctrl + 1 not working reliably** <br>
[🐞 Fix] problems with Ctrl+V and Ctrl+1 keyboard shortcuts when used outside of htmleditor


## [7.29.0] - 2025-09-03

### Important Notes:
 


### Added
**[TRANSLATE-4829](https://jira.translate5.net/browse/TRANSLATE-4829): AI - Max number of segments in request to LLM** <br>
[🆕 Feature] AI-Plugin: 
* updated model-list & model capabilities to match OpenAI latest changes
* improved token-limit calculations
* added model configuration to customize batch-size for pretranslation and disable batching all together

**[TRANSLATE-4815](https://jira.translate5.net/browse/TRANSLATE-4815): AI - MS Azure AI Foundry integeration: Allow passing of model deployment name on language resource creation** <br>
[🆕 Feature]  Added capabilities to use Azure cloud as LLM without the necessary credentials to manage/deploy models. In this case, the models need to be deployed by the user


### Changed
**[TRANSLATE-4903](https://jira.translate5.net/browse/TRANSLATE-4903): Configuration - Update phpstan to newer version** <br>
[🛠️ Improvement] Updated software dependency

**[TRANSLATE-4889](https://jira.translate5.net/browse/TRANSLATE-4889): t5memory - Document http://{{socket}}/t5memory/{{mem_name}}/addtotable end point** <br>
[🛠️ Improvement] Update t5memory documentation.

**[TRANSLATE-4438](https://jira.translate5.net/browse/TRANSLATE-4438): AI - Integrate Llama 3 as language resource analogous to GPT** <br>
[🆕 Feature]  Added Meta Llama as available integration into Translate5 AI plugin


### Bugfixes
**[TRANSLATE-4924](https://jira.translate5.net/browse/TRANSLATE-4924): TermTagger integration - TermTagging: Editing Segments should not run into an Exception when all TermCollections have been removed** <br>
[🐞 Fix] Do not throw Exception when all TermCollections were Removed and thus the task-TBX is not valid anymore when editing a segment.

**[TRANSLATE-4899](https://jira.translate5.net/browse/TRANSLATE-4899): Import/Export - Repetition hash calculated incorrectly** <br>
[🐞 Fix] Changed logic to calculate segment hashed. Will affect newly imported tasks only.

**[TRANSLATE-4879](https://jira.translate5.net/browse/TRANSLATE-4879): LanguageResources, t5memory - Reimport fails in case after task finish language resource is unassigned** <br>
[🐞 Fix] Changed reimport to work even in case when language resource is unassigned

**[TRANSLATE-4856](https://jira.translate5.net/browse/TRANSLATE-4856): Auto-QA - AutoQA: Unchanged Fuzzy Match check also lists not-changed MT pre-translations** <br>
translate5 - 7.26.4: [🐞 Fix] MT-translations are not counted as Unedited fuzzy matches anymore
translate5 - 7.29.0: [🐞 Fix] Additional improvements and fixes.



## [7.28.7] - 2025-09-11

### Important Notes:
#### [TRANSLATE-3569](https://jira.translate5.net/browse/TRANSLATE-3569)
FOR ON PREMISE USERS ONLY:
translate5 now because of this feature needs officeconverter container added in Dockerfile:

    officeconverter:
        image: translate5/officeconverter:1.0

docker compose up -d officeconverter (download and start the container)
t5 system:check (check if the requirements are met)
 


### Added
**[TRANSLATE-3569](https://jira.translate5.net/browse/TRANSLATE-3569): VisualReview / VisualTranslation - provide Visual for MS Office files via LibreOffice CMD** <br>
7.29.1: Added service to autodiscovery
7.28.7: Added service to autodiscovery
7.28.0: Added ability to have a visual from MS Office of LibreOffice-Files without having to upload the PDF version


### Changed
**[TRANSLATE-4939](https://jira.translate5.net/browse/TRANSLATE-4939): Installation & Update - Update tfpdf library** <br>
The tfpdf library is updated to 1.33 v


### Bugfixes
**[TRANSLATE-4964](https://jira.translate5.net/browse/TRANSLATE-4964): Main back-end mechanisms (Worker, Logging, etc.) - User customer column need more characters** <br>
[🐞 Fix] The size of the column for user customers is increased.

**[TRANSLATE-4963](https://jira.translate5.net/browse/TRANSLATE-4963): Editor general - RootCause: Cannot read properties of null (reading 'getStore')** <br>
[🐞 Fix] Concordance search request is now aborted on task leave

**[TRANSLATE-4962](https://jira.translate5.net/browse/TRANSLATE-4962): Editor general - Cannot read properties of undefined (reading 'reverseTransform')** <br>
[🐞 Fix] Prevent saving segment when editor is not yet properly instantiated

**[TRANSLATE-4961](https://jira.translate5.net/browse/TRANSLATE-4961): VisualReview / VisualTranslation - Visual Exchange at times runs into an worker-exception and is stuck** <br>
[🐞 Fix] Some exceptions in visual workers need special handling when occurring within a visual exchange

**[TRANSLATE-4956](https://jira.translate5.net/browse/TRANSLATE-4956): Editor general - RootCause: The segment could not be opened for editing, since the previously opened segment was not correctly saved yet.** <br>
[🐞 Fix] Added a fix for the possible wrong check implementation to see if this help

**[TRANSLATE-4955](https://jira.translate5.net/browse/TRANSLATE-4955): User Management - Show all login log entries to a user and unlock user via CLI** <br>
[🐞 Fix] Show all login log entries to a user (failed were missing) and unlock user via CLI instead of direct DB.

**[TRANSLATE-4951](https://jira.translate5.net/browse/TRANSLATE-4951): VisualReview / VisualTranslation - Better titles for visual configs pointing at InstantTranslate's file-translation** <br>
[🐞 Fix] Improve titles/descriptions for Visual configs relevant for InstantTranslate

**[TRANSLATE-4949](https://jira.translate5.net/browse/TRANSLATE-4949): Main back-end mechanisms (Worker, Logging, etc.) - Maintenance Mode check blocks application** <br>
[🐞 Fix] A check in the UI if the maintenance mode is still active was implemented in a way what could led to totally blocked server.

**[TRANSLATE-4948](https://jira.translate5.net/browse/TRANSLATE-4948): Export - Internal Tags get lost when "surrounded" by trackchanges del-tags** <br>
[🐞 Fix] Tags may get lost when surrounded by trackchanges deletions without other content inbetween

**[TRANSLATE-4945](https://jira.translate5.net/browse/TRANSLATE-4945): Editor general - RootCause: Cannot read properties of undefined (reading 'editingPlugin')** <br>
[🐞 Fix] Editor-specific event handlers are now cleaned up on task exit

**[TRANSLATE-4944](https://jira.translate5.net/browse/TRANSLATE-4944): MatchAnalysis & Pretranslation, t5memory - Long segment causes error in fuzzy** <br>
[🐞 Fix]  Fixed error preventing pretranslation to run in case task contains to long segments

**[TRANSLATE-4943](https://jira.translate5.net/browse/TRANSLATE-4943): Editor general - deletion not treated as deletion (length restriction)** <br>
[🐞 Fix] Fixed issue when deleted new line tag was not treated as deleted and was taking into account in length restriction calculation

**[TRANSLATE-4942](https://jira.translate5.net/browse/TRANSLATE-4942): Workflows - Problem with TrackChanges permission on job creation** <br>
[🐞 Fix] Fix permission checkboxes on user job creation

**[TRANSLATE-4941](https://jira.translate5.net/browse/TRANSLATE-4941): Editor general - Whitespace in the end of written text is removed** <br>
[🐞 Fix] Fixed removing whitespace at the end of the written text after applying spellcheck markup

**[TRANSLATE-4931](https://jira.translate5.net/browse/TRANSLATE-4931): Content Protection - Content Protection: plus/minus sign not in output** <br>
[🐞 Fix] Handling of symbol prefix in rules with transforming feature

**[TRANSLATE-4911](https://jira.translate5.net/browse/TRANSLATE-4911): Editor general - Ctrl + V and Ctrl + 1 not working reliably** <br>
[🐞 Fix] problems with Ctrl+V and Ctrl+1 keyboard shortcuts when used outside of htmleditor


## [7.28.6] - 2025-09-02

### Important Notes:
 


### Changed
**[TRANSLATE-4940](https://jira.translate5.net/browse/TRANSLATE-4940): t5memory - Add error 504 and 512 to reorganize errors list** <br>
Added errors 504 and 512 to the list of errors that should trigger t5memory memory automatic reorganize


### Bugfixes
**[TRANSLATE-4937](https://jira.translate5.net/browse/TRANSLATE-4937): Editor general - Cursor is on wrong position in case segment has spellcheck but no trackchanges** <br>
[🐞 Fix] of the issue which may causing cursor to appear on the left of the typed letter in case segment has spellcheck markup and no trackchanges

**[TRANSLATE-4936](https://jira.translate5.net/browse/TRANSLATE-4936): Export - Deleted content present in export** <br>
[🐞 Fix] Track changes not completely removed on export when del-tag contained only singular internal tag

**[TRANSLATE-4935](https://jira.translate5.net/browse/TRANSLATE-4935): Editor general - Error when applying match to editor** <br>
[🐞 Fix] Applying a match from match panel to the editor produces error.

**[TRANSLATE-4933](https://jira.translate5.net/browse/TRANSLATE-4933): Editor general - Inserting tags works wrong** <br>
[🐞 Fix] Corrected detecting tag pairs when inserting a tag to the segment with a CTRL+, shortcut

**[TRANSLATE-4932](https://jira.translate5.net/browse/TRANSLATE-4932): User Management - Custom Plugin: correct Plunet status-calculation for task** <br>
[🐞 Fix] Set TUA-state "edit" equal to "open" for calculation, so state will be calculated correct as "in Arbeit"

**[TRANSLATE-4928](https://jira.translate5.net/browse/TRANSLATE-4928): VisualReview / VisualTranslation - Visual: Reduce waiting-time until Visual export will be cleaned/deleted** <br>
[🐞 Fix] Reduce time, an visual-export will not be recreated immediately to 30 sec.

**[TRANSLATE-4926](https://jira.translate5.net/browse/TRANSLATE-4926): Editor general - when using backspace on a tracked deletion cursor will jump** <br>
[🐞 Fix] Cursor position when typing with trackchanges is stable now and don't jump over the segment.


## [7.28.5] - 2025-08-28

### Important Notes:
 


### Changed
**[TRANSLATE-4914](https://jira.translate5.net/browse/TRANSLATE-4914): Editor general - F3 shortcut for concordance search does not work with new editor** <br>
Added missing F3 shortcut row editor's source column


### Bugfixes
**[TRANSLATE-4927](https://jira.translate5.net/browse/TRANSLATE-4927): Editor general - Translation containing html is processed wrong** <br>
[🐞 Fix] HTML-like content rendering in the editor now works correct without losing data

**[TRANSLATE-4925](https://jira.translate5.net/browse/TRANSLATE-4925): Auto-QA - AutoQA: duplicated 'interactive' flag added on segment edit** <br>
[🐞 Fix] Prevent duplicate 'interactive' flag from being added on segment edit

**[TRANSLATE-4923](https://jira.translate5.net/browse/TRANSLATE-4923): Editor general - Single tags resolved incorrectly on segment save in editor** <br>
[🐞 Fix] Fixed single tag handling in editor

**[TRANSLATE-4919](https://jira.translate5.net/browse/TRANSLATE-4919): VisualReview / VisualTranslation - Fix potential JS error in the Visual** <br>
[🐞 Fix] Potential JS-Error in Visual when segment-data is not properly set

**[TRANSLATE-4916](https://jira.translate5.net/browse/TRANSLATE-4916): Editor general - New editor: Apostroph gets converted to HTML entity** <br>
[🐞 Fix] Fixed bug which caused some special characters inside trackchanges to be shown as HTML encoded symbols

**[TRANSLATE-4915](https://jira.translate5.net/browse/TRANSLATE-4915): Editor general - Length check with new editor ignores changes in line count** <br>
[🐞 Fix] Fixed issue when deleted newline is shown by TrackChanges

**[TRANSLATE-4913](https://jira.translate5.net/browse/TRANSLATE-4913): Editor general - New segment editor: Spaces get removed upon saving** <br>
[🐞 Fix]  Fixed issue when changed whitespace processing in new editor may lead to disappearing blanks after saving a segment

**[TRANSLATE-4912](https://jira.translate5.net/browse/TRANSLATE-4912): Editor general - New segment editor bug: Loss of whitespace and apostroph char on export** <br>
[🐞 Fix]  Fixed issue when sequences of trackchanges deleting word-separating whitespace may lead to all whitespaces between two words being removed

**[TRANSLATE-4907](https://jira.translate5.net/browse/TRANSLATE-4907): Editor general - RootCause: Cannot read properties of undefined (reading 'rowToEditOrigHeight')** <br>
[🐞 Fix]  Used correct way to reference row editor


## [7.28.4] - 2025-08-26

### Important Notes:
 


### Bugfixes
**[TRANSLATE-4910](https://jira.translate5.net/browse/TRANSLATE-4910): Editor general - Approve job popup is not shown** <br>
Fix problem where approve job popup was not displayed on task open

**[TRANSLATE-4909](https://jira.translate5.net/browse/TRANSLATE-4909): Editor general - Prompt for leaving the task when requests are pending** <br>
Prompt will be shown when task leave button is clicked while there are pending requests.

**[TRANSLATE-4908](https://jira.translate5.net/browse/TRANSLATE-4908): Editor general - RootCause: arrLength is not defined** <br>
FIXED: incorrect visiblity for couple of variables

**[TRANSLATE-4905](https://jira.translate5.net/browse/TRANSLATE-4905): Editor general - Strange request to GET /Editor.model.admin.TaskUserAssoc leading to RootCause error. 2nd attempt** <br>
DEBUG: added more debug code, plus added a fix to see if it help

**[TRANSLATE-4904](https://jira.translate5.net/browse/TRANSLATE-4904): Editor general - RootCause undefined is not an object (evaluating 'string.replace')** <br>
Fixed bug which prevented some special characters to be inserted in visual review

**[TRANSLATE-4901](https://jira.translate5.net/browse/TRANSLATE-4901): Editor general - RootCause: E1381 error on the backend (caused by VisualReview)** <br>
FIXED: segment refresh for 1st user when changed by 2nd user - is now prevented if 1st user left the task or it's another task


## [7.28.3] - 2025-08-21

### Important Notes:
 


### Bugfixes
**[TRANSLATE-4900](https://jira.translate5.net/browse/TRANSLATE-4900): Editor general, TermPortal - RootCause: [PromiseRejectionEvent] undefined** <br>
FIXED: this error seems to happen somewhere internally in ExtJS and it don't have stack trace to be investigated, so it's now made to be ignored

**[TRANSLATE-4897](https://jira.translate5.net/browse/TRANSLATE-4897): Editor general - Editor breaks long words** <br>
Fixed breaking long words in trackchanges nodes

**[TRANSLATE-4895](https://jira.translate5.net/browse/TRANSLATE-4895): Editor general - RootCause: undefined is not an object (evaluating 'string.replace')** <br>
Added logging for debug purposes

**[TRANSLATE-4894](https://jira.translate5.net/browse/TRANSLATE-4894): Editor general - Strange request to GET /Editor.model.admin.TaskUserAssoc leading to RootCause error** <br>
DEBUG: added debug code for further investigation

**[TRANSLATE-4893](https://jira.translate5.net/browse/TRANSLATE-4893): Editor general - ALT+F3 hotkey doesn't work** <br>
Fixed ALT+F3 hotkey

**[TRANSLATE-4871](https://jira.translate5.net/browse/TRANSLATE-4871): Import/Export - Enhance error message on missing files on re-import of translator package** <br>
Improve error message text when zip structure is not correct.

**[TRANSLATE-4866](https://jira.translate5.net/browse/TRANSLATE-4866): MatchAnalysis & Pretranslation - Repeated 100%-Matches should be pre-translated and potentially locked** <br>
Fix tag handling in repetition processing


## [7.28.2] - 2025-08-19

### Important Notes:
 


### Bugfixes
**[TRANSLATE-4892](https://jira.translate5.net/browse/TRANSLATE-4892): Editor general - Cursor at the wrong position when deleting a character** <br>
Fixed cursor position when using a DEL key

**[TRANSLATE-4891](https://jira.translate5.net/browse/TRANSLATE-4891): Editor general - F3 hotkey doesn't work** <br>
Fixed F3 hotkey

**[TRANSLATE-4890](https://jira.translate5.net/browse/TRANSLATE-4890): Editor general - Whitespace tags are removed on segment save** <br>
Fixed saving segment containing whitespace tags

**[TRANSLATE-4888](https://jira.translate5.net/browse/TRANSLATE-4888): Editor general - Applying a match from match panel does not work** <br>
Fixed CTRL+digit hotkey for applying match from matches panel

**[TRANSLATE-4882](https://jira.translate5.net/browse/TRANSLATE-4882): Editor general - New segment editor largely hides next segment in case of length check of char count actively shown** <br>
FIXED: currently edited segment row height now fits the html-editor height to prevent overlapping the next segment row

**[TRANSLATE-4870](https://jira.translate5.net/browse/TRANSLATE-4870): Editor general - HOTFIX: Frequently/rarely, Segments are not saved /saved with empty content** <br>
Added logging for segment save.


## [7.28.1] - 2025-08-18

### Important Notes:
 


### Bugfixes
**[TRANSLATE-4887](https://jira.translate5.net/browse/TRANSLATE-4887): Editor general - Spaces are deleted on segment save** <br>
Fixed bug wich may caused spaces in segment to disappear after segment is saved

**[TRANSLATE-4886](https://jira.translate5.net/browse/TRANSLATE-4886): Editor general - Cursor at the wrong position when inserting source text via hotkey** <br>
Fixed cursor position after inserting content with CTRL+. and CTRL+, hotkeys


## [7.28.0] - 2025-08-15

### Important Notes:
#### [TRANSLATE-4880](https://jira.translate5.net/browse/TRANSLATE-4880)
Config "Enable file translation task editing for InstantTranslate user" (runtimeOptions.plugins.InstantTranslate.enableTaskEdit) is now enabled by default for all so if you do not want to allow edit task button in Instant translate please disable it manually.

#### [TRANSLATE-4778](https://jira.translate5.net/browse/TRANSLATE-4778)
This Feature needs the latest OKAPI-java11 container to work properly (translate5/okapi-longhorn:combined-java11)

#### [TRANSLATE-4645](https://jira.translate5.net/browse/TRANSLATE-4645)
This Feature needs the newest Versions of the pdfconverter (1.4) and visualconverter (0.17). The Visual Plugin will not work with older versions anymore !

#### [TRANSLATE-3569](https://jira.translate5.net/browse/TRANSLATE-3569)
FOR ON PREMISE USERS ONLY:
translate5 now because of this feature needs officeconverter container added in Dockerfile:

    officeconverter:
        image: translate5/officeconverter:1.0

docker compose up -d officeconverter (download and start the container)
t5 system:check (check if the requirements are met)
 


### Added
**[TRANSLATE-4784](https://jira.translate5.net/browse/TRANSLATE-4784): MatchAnalysis & Pretranslation - Uplifting fuzzy matches by looking what content protection tags we do not have in the fuzzy match** <br>
Improve fuzzy matches fetching for segments with content protection

**[TRANSLATE-3569](https://jira.translate5.net/browse/TRANSLATE-3569): VisualReview / VisualTranslation - provide Visual for MS Office files via LibreOffice CMD** <br>
Added ability to have a visual from MS Office of LibreOffice-Files without having to upload the PDF version

**[TRANSLATE-3118](https://jira.translate5.net/browse/TRANSLATE-3118): Editor general, usability editor - Rework Richtext Editor** <br>
The editing component in translate5's editor (the open segment) has been rewritten from the scratch. The old editing component was still written to support Internent Explorer 11. With it there were problems like jumping cursor in certain situations and other usability flaws. This is now solved. Also the new editing component moves now with the scrolling, a mulitply requested usability enhancement.


### Changed
**[TRANSLATE-4880](https://jira.translate5.net/browse/TRANSLATE-4880): InstantTranslate - Enable instant translate task edits by default** <br>
Instant translate task edit is now enabled by default

**[TRANSLATE-4846](https://jira.translate5.net/browse/TRANSLATE-4846): Okapi integration - Update Okapi to Java 17 and Jetty 12** <br>
Updated Okapi to Java 17 and Jetty 12

**[TRANSLATE-4831](https://jira.translate5.net/browse/TRANSLATE-4831): VisualReview / VisualTranslation - Visual: API-Test for the new Features (Print Visual, PDF-Import as Reflown HTML)** <br>
API-tests for the visual features "Export visual as PDF" and "Import PDF(s) as text-reflown HTML"

**[TRANSLATE-4794](https://jira.translate5.net/browse/TRANSLATE-4794): Editor general - Editor in grid is behind the row** <br>
Fixed bug with the editor which might have caused editing a segment to be impossible

**[TRANSLATE-4778](https://jira.translate5.net/browse/TRANSLATE-4778): file format settings - Add entities to File-Format-Settings to patch imported XML files** <br>
Added entities to File-Format-Settings to patch imported XML files

**[TRANSLATE-4774](https://jira.translate5.net/browse/TRANSLATE-4774): VisualReview / VisualTranslation, Workflows - Optionally attach visual printed to PDF into email to PM in "Review and print approval" workflow** <br>
Added optional attachment of visual printed to PDF into mail to PM in "Review and print approval" workflow

**[TRANSLATE-4645](https://jira.translate5.net/browse/TRANSLATE-4645): Import/Export - PDF Import/Export: Use HTML generated by Visual Reflow as source for a PDF workfile** <br>
VISUAL: Utilize the Visual Test-reflow as source for PDF imports optionally

**[TRANSLATE-3717](https://jira.translate5.net/browse/TRANSLATE-3717): usability editor - Enlarge opened editable segment, if text is too large for the field** <br>
Editor is now growing vertically if content is longer than the editor

**[TRANSLATE-2183](https://jira.translate5.net/browse/TRANSLATE-2183): SpellCheck (LanguageTool integration) - Cursor not inside segment after replacing spelling error or after pop-up points to tag error or when spell check adds decorations** <br>
Cursor is now inside the segment after applying a replacement suggested by spellcheck


### Bugfixes
**[TRANSLATE-4883](https://jira.translate5.net/browse/TRANSLATE-4883): Editor general - Cursor at the wrong position after inserting tags** <br>
Fixed cursor position after inserting tag with CTRL+, hotkey

**[TRANSLATE-4881](https://jira.translate5.net/browse/TRANSLATE-4881): Editor general - Tags are missing after segment save** <br>
Fixed bug which caused tags evaporating after segment is saved

**[TRANSLATE-4878](https://jira.translate5.net/browse/TRANSLATE-4878): Content Protection - Priority of keep content rules always higher then other rules** <br>
Fix priority handling of rules

**[TRANSLATE-4867](https://jira.translate5.net/browse/TRANSLATE-4867): Client management - Zend_Db_Statement_Exception when loading customers** <br>
Fixed a bug when no customers were set to a language resource.

**[TRANSLATE-4725](https://jira.translate5.net/browse/TRANSLATE-4725): Import/Export - Termcollections: outdated docs, endpoint fix** <br>
FIXED: TermCollections API problems solved, documentation updated

**[TRANSLATE-3873](https://jira.translate5.net/browse/TRANSLATE-3873): Editor general - Integrate new rich text segment editor into translate5 overall editor** <br>
Integrated new rich text editor into segments grid in the way of how old one was integrated but except the scrolling behaviour so that roweditor panel is now scrolled with the grid


## [7.27.0] - 2025-08-08

### Important Notes:
#### [TRANSLATE-4822](https://jira.translate5.net/browse/TRANSLATE-4822)
Due to a t5memory bug since some time segments, that share the same source but differ only in target and timestamp are saved as duplicates.
Usually the newer segment should overwrite the older one in such a situation. And duplicates should only be stored, if author or other attributes differ.
With soon coming t5memory 0.7 this will be solved and per default such duplicates will be overwritten again - what will lead to loss of all those duplicates in case of content conversion or TM reorganize, for example.
As preparation for t5memory 0.7 we introduce the new system config saveDifferentTargetsForSameSource. By default it is disabled. If you activate it, even with t5memory 0.7 those duplicates will still be saved/kept.

#### [TRANSLATE-4743](https://jira.translate5.net/browse/TRANSLATE-4743)
ONLY FOR ON PREMISE USERS:
!!! For on-premise useres: BACK COMPATIBILITY BREAK !!!
End of support of t5memory older then version 0.6.x. Please make sure, you pulled t5memory "latest" in your docker setup (what you should do anyway with each update). If you still should be running TMs with 0.4 version, you need to migrate them with the "t5 t5memory:migrate" command. Get in touch with translate5 support in this case.

#### [TRANSLATE-4231](https://jira.translate5.net/browse/TRANSLATE-4231)
FOR ON PREMISE USERS:
This Feature needs the newest Versions of the pdfconverter (1.3) and visualconverter (0.16). The Visual Plugin will not work with older versions anymore !
A docker pull should normally solve that, since :latest is pointing to the above mentioned versions now. A t5 system:check after the update checks the versions.
 


### Added
**[TRANSLATE-4822](https://jira.translate5.net/browse/TRANSLATE-4822): t5memory - Save multiple target for the same source to t5memory** <br>
Added config which purpose is to force t5memory to store segments with the same source as duplicates

**[TRANSLATE-4231](https://jira.translate5.net/browse/TRANSLATE-4231): VisualReview / VisualTranslation - Offer WYSIWYG side of the visual as PDF download** <br>
Visual: Add capabilities to export the visual as PDF for most visual types (Not Video obviously)


### Changed
**[TRANSLATE-4861](https://jira.translate5.net/browse/TRANSLATE-4861): t5memory - Add t5memory error code 5017 to list of codes, that triggers reorganize** <br>
Added error 5017 to the errors list that are supposed to trigger t5memory memory reorganize process

**[TRANSLATE-4841](https://jira.translate5.net/browse/TRANSLATE-4841): Workflows - Print approval: add size limit check for PDF attachment** <br>
Print approval: added size limit check for PDF attachment


### Bugfixes
**[TRANSLATE-4743](https://jira.translate5.net/browse/TRANSLATE-4743): MatchAnalysis & Pretranslation - Omit versioning strategy for t5memory API** <br>
ONLY FOR ON PREMISE USERS:
!!! For on-premise useres: BACK COMPATIBILITY BREAK !!!
End of support of t5memory older then version 0.6.x. Please make sure, you pulled t5memory "latest" in your docker setup (what you should do anyway with each update). If you still should be running TMs with 0.4 version, you need to migrate them with the "t5 t5memory:migrate" command. Get in touch with translate5 support in this case.


## [7.26.5] - 2025-08-07

### Important Notes:
 


### Bugfixes
**[TRANSLATE-4863](https://jira.translate5.net/browse/TRANSLATE-4863): Editor general - RootCause: Cannot read properties of undefined (reading 'match')** <br>
URGENT: added a fix for previously added debug code leading to errors in segment editor for bigger tasks


## [7.26.4] - 2025-08-06

### Important Notes:
 


### Changed
**[TRANSLATE-4858](https://jira.translate5.net/browse/TRANSLATE-4858): TermPortal - Make sure TermPortal is compatible with PHP 8.3** <br>
FIXED TermPortal compatibility problems with PHP 8.3

**[TRANSLATE-4684](https://jira.translate5.net/browse/TRANSLATE-4684): Main back-end mechanisms (Worker, Logging, etc.) - Upgrade translate5 to PHP 8.3** <br>
Upcoming switch to PHP 8.3: 
7.26.4: fix things producing deprecated messages
7.26.3: compatibility related fixes


### Bugfixes
**[TRANSLATE-4860](https://jira.translate5.net/browse/TRANSLATE-4860): t5memory - TMX import: tag content is imported** <br>
Add new TMX processor and config with regex to filter problematic TUs from TMX on import

**[TRANSLATE-4856](https://jira.translate5.net/browse/TRANSLATE-4856): Auto-QA - AutoQA: Unchanged Fuzzy Match check also lists not-changed MT pre-translations** <br>
FIXED: MT-translations are not counted as Unedited fuzzy matches anymore

**[TRANSLATE-4855](https://jira.translate5.net/browse/TRANSLATE-4855): Editor general - RootCause: Invalid JSON - answer seems not to be from translate5 - x-translate5-version header is missing.** <br>
DEBUG: added debug code for further investigation

**[TRANSLATE-4853](https://jira.translate5.net/browse/TRANSLATE-4853): VisualReview / VisualTranslation - Cannot read properties of null (reading 'segmentHasComments')** <br>
FIX: JS-error in visual when delivery of data is very slow

**[TRANSLATE-4852](https://jira.translate5.net/browse/TRANSLATE-4852): Workflows - list changed segments in review finished notification to PM again** <br>
The changed segments in the review finished notification to the PM are listed again

**[TRANSLATE-4850](https://jira.translate5.net/browse/TRANSLATE-4850): TermPortal - RootCause: can't access property "get", a.getRecord() is null** <br>
FIXED: fixed problem popping on switching between TermCollections in Attributes management screen

**[TRANSLATE-4843](https://jira.translate5.net/browse/TRANSLATE-4843): VisualReview / VisualTranslation - RootCause: Cannot read properties of undefined (reading 'length')** <br>
FIX: Visual scroller might causes RootCause-error due to unitialized variable

**[TRANSLATE-4842](https://jira.translate5.net/browse/TRANSLATE-4842): Workflows - Always skip the second confirmation window for finishing print approval** <br>
The second confirmation window for finishing print approval is skipped now

**[TRANSLATE-4840](https://jira.translate5.net/browse/TRANSLATE-4840): TermPortal - batch set for "process status" in TermCollection not working** <br>
7.26.4: added more loading masks
7.26.2: added loading mask until request completes - to prevent concurring requests

**[TRANSLATE-4839](https://jira.translate5.net/browse/TRANSLATE-4839): t5memory - Check and potentially solve some output of logging of potentially problematic answers of t5memory** <br>
Fix logging for some t5memory errors 


## [7.26.3] - 2025-07-31

### Important Notes:
 


### Changed
**[TRANSLATE-4684](https://jira.translate5.net/browse/TRANSLATE-4684): Main back-end mechanisms (Worker, Logging, etc.) - Upgrade translate5 to PHP 8.3** <br>
Upcoming switch to PHP 8.3: compatibility related fixes


## [7.26.2] - 2025-07-31

### Important Notes:
 


### Changed
**[TRANSLATE-4823](https://jira.translate5.net/browse/TRANSLATE-4823): TBX-Import - TermCollection-Update: (At least) one term is lost, although in tbx** <br>
FIXED: 'same' terms check is now case sensitive

**[TRANSLATE-4793](https://jira.translate5.net/browse/TRANSLATE-4793): Configuration - Rename config runtimeOptions.worker.server** <br>
The config name runtimeOptions.worker.server is misleading since its used in general for internal connections not only for workers. So its renamed to 
runtimeOptions.server.internalURL.


### Bugfixes
**[TRANSLATE-4840](https://jira.translate5.net/browse/TRANSLATE-4840): TermPortal - batch set for "process status" in TermCollection not working** <br>
UI: added loading mask until request completes - to prevent concurring requests

**[TRANSLATE-4838](https://jira.translate5.net/browse/TRANSLATE-4838): t5memory - Type error on reorganise call** <br>
Fix call of reorganise in fuzzy search logic

**[TRANSLATE-4826](https://jira.translate5.net/browse/TRANSLATE-4826): file format settings - RootCause: controller.createInfoSpan is not a function** <br>
FIXED: problem with incorrect handling of invalid uploaded filter/fprm file

**[TRANSLATE-4825](https://jira.translate5.net/browse/TRANSLATE-4825): MatchAnalysis & Pretranslation - In pre-translation repetitions get tags in mixed oreder** <br>
Fix tags order for repetitions in pre-translation

**[TRANSLATE-4824](https://jira.translate5.net/browse/TRANSLATE-4824): Editor general - RootCause: Cannot read properties of undefined (reading 'isEmptyStore')** <br>
FIXED: 'Language resources' combobox won't now be shown in 'Tasks'-tab's 'Advanced filters' window if current user have no rights for 'Language resources' tab

**[TRANSLATE-4820](https://jira.translate5.net/browse/TRANSLATE-4820): t5memory - t5memory clean-up command deletes memories from other instances** <br>
Fix t5memory:clean-up command. Provide new reimport commands

**[TRANSLATE-4817](https://jira.translate5.net/browse/TRANSLATE-4817): Hotfolder Import - Integrity constraint error on failing hotfolder import** <br>
On specific import failures of the hotfolder import the error is not handled properly and will lead to follow up errors. 

**[TRANSLATE-4669](https://jira.translate5.net/browse/TRANSLATE-4669): AI - translate5 AI: Show already trained prompts separated in training window** <br>
Prompts that have been sent to training remain now separated in training window after training


## [7.26.1] - 2025-07-23

### Important Notes:
 


### Changed
**[TRANSLATE-4816](https://jira.translate5.net/browse/TRANSLATE-4816): LanguageResources - Implement duration logging of language resources** <br>
Implement the logging of needed times for using language resources in pivot filling, analysis and pre-translation.

**[TRANSLATE-4811](https://jira.translate5.net/browse/TRANSLATE-4811): Main back-end mechanisms (Worker, Logging, etc.) - Implement php level profiling for workers** <br>
Import performance needs improvement; bottlenecks must be identified first, for which a PHP profiler suitable for production will be implemented.


### Bugfixes
**[TRANSLATE-4812](https://jira.translate5.net/browse/TRANSLATE-4812): t5connect, Workflows - Make the relevant t5connect steps configurable** <br>
Avoid duplicate optional workflow step labels in job's workflow steps list

**[TRANSLATE-4810](https://jira.translate5.net/browse/TRANSLATE-4810): Import/Export - White spaces and line breaks appear on xlf import** <br>
Fixed import of line breaks in XLF import

**[TRANSLATE-4809](https://jira.translate5.net/browse/TRANSLATE-4809): Workflows - changeEdit100PercentMatch workflow action should set task property** <br>
The execution of changeEdit100PercentMatch workflow action now sets the related property in the task

**[TRANSLATE-4808](https://jira.translate5.net/browse/TRANSLATE-4808): Editor general - RootCause: task is null** <br>
Fixed error on 'Notify users' button click in Users-tab

**[TRANSLATE-4807](https://jira.translate5.net/browse/TRANSLATE-4807): Content Protection - Content protection internal tag regex is no longer valid** <br>
Fixed content protection internal tag regex

**[TRANSLATE-4804](https://jira.translate5.net/browse/TRANSLATE-4804): Editor general - Nextsegments HTTP request fails for PM** <br>
Fixed error when fetching info about next segments for PM user

**[TRANSLATE-4802](https://jira.translate5.net/browse/TRANSLATE-4802): Editor general - RootCause: can't access property "get", task is undefined** <br>
Fixed task being not deselected in project tasks grid anymore when project's batch-editing checkbox (in project grid) is clicked, so link to currently selected task is not broken

**[TRANSLATE-4801](https://jira.translate5.net/browse/TRANSLATE-4801): Editor general - Internal tag numbers are processed wrong when saving segment** <br>
Fixed bug which may cause wrong tag numbering saved to t5memory

**[TRANSLATE-4800](https://jira.translate5.net/browse/TRANSLATE-4800): t5memory - Diff in matches in match table are shown incorrectly** <br>
Fixed incorrect displaying of diff in match table's matches

**[TRANSLATE-4796](https://jira.translate5.net/browse/TRANSLATE-4796): Editor general - RootCause: Cannot read properties of null (reading 'get')** <br>
Fixed an error about missing task data in UI

**[TRANSLATE-4790](https://jira.translate5.net/browse/TRANSLATE-4790): file format settings - OKAPI BCONF Import: SRX-files might be not imported if pipeline not correct** <br>
Fixed case when BCONFs imported from RAINBOW could have SRX-files not detected when the PIPELINE settings were not valid (what can easily happen in Rainbow but has no effect in Longhorn)

**[TRANSLATE-4781](https://jira.translate5.net/browse/TRANSLATE-4781): AI - translate5 AI: do not merge user defined system prompts on fine tuning** <br>
When generating jsonl file, training pairs are now sent with assigned system message from the prompt

**[TRANSLATE-4762](https://jira.translate5.net/browse/TRANSLATE-4762): Content Protection - Change display of content protection tags in fuzzy match panel** <br>
Show protected content tags from TM in match table even if task segment does not have corresponding tag

**[TRANSLATE-4669](https://jira.translate5.net/browse/TRANSLATE-4669): openai - translate5 AI: Show already trained prompts separated in training window** <br>
Prompts that have been sent to training remain now separated in training window after training


## [7.26.0] - 2025-07-16

### Important Notes:
 


### Added
**[TRANSLATE-4680](https://jira.translate5.net/browse/TRANSLATE-4680): LanguageResources - Re-Segment TMX on TMX import** <br>
Add new Re-segment TMX on import feature


### Changed
**[TRANSLATE-4751](https://jira.translate5.net/browse/TRANSLATE-4751): TM Maintenance - TM maintenance: column selection not persistent** <br>
All columns in TM segments grid are now visible by default

**[TRANSLATE-4747](https://jira.translate5.net/browse/TRANSLATE-4747): TM Maintenance - TM Maintenance: text from columns cannot be marked (and copied)** <br>
Text values in segments grid columns are now selectable

**[TRANSLATE-4734](https://jira.translate5.net/browse/TRANSLATE-4734): Export, LanguageResources, TermPortal - API test for TermCollection excel export** <br>
added missing API tests

**[TRANSLATE-4714](https://jira.translate5.net/browse/TRANSLATE-4714): Auto-QA, InstantTranslate, LanguageResources - Assign all language resources on sending to human revision** <br>
All language resource used for file translation are now assigned to a task after sending to human revision.

**[TRANSLATE-4699](https://jira.translate5.net/browse/TRANSLATE-4699): ConnectWorldserver - Plugin ConnectWorldserver: Attribut “translate5_translation_tmx” optional** <br>
Plugin ConnectWorldserver:
providing a TM in Worldserver projects is now optional and not mandatory any more.

**[TRANSLATE-4302](https://jira.translate5.net/browse/TRANSLATE-4302): Okapi integration - Add new grids/windows missing in the Okapi Plugin (idml, openxml, xliff)** <br>
Added filter options missing in the Okapi Plugin (idml, openxml, xliff)


### Bugfixes
**[TRANSLATE-4795](https://jira.translate5.net/browse/TRANSLATE-4795): Export - Implement clean up of the data/Export folder to save disk space** <br>
Sometimes data generated for export is not properly cleaned up, what might lead to unneeded hard disk usage. An automatic clean up for such data is generated.

**[TRANSLATE-4738](https://jira.translate5.net/browse/TRANSLATE-4738): Auto-QA - RootCause: Cannot read properties of null (reading 'style')** <br>
FIXED: problem with repeated sources/targets backgound color set up

**[TRANSLATE-4728](https://jira.translate5.net/browse/TRANSLATE-4728): Workflows - Avoid duplicate workflow step labels in job's workflow steps list** <br>
Avoid duplicate optional workflow step labels in job's workflow steps list

**[TRANSLATE-4727](https://jira.translate5.net/browse/TRANSLATE-4727): InstantTranslate, t5memory - Use client's segmentation rules in InstantTranslate text field and for further segmentation of tmx on tmx import** <br>
Use client's segmentation rules for InstantTranslate text field instead of hard-coded srx-rules

**[TRANSLATE-4726](https://jira.translate5.net/browse/TRANSLATE-4726): InstantTranslate - DeepL problem with & character in Chinese** <br>
7.26.0: Additional languages fixed
7.25.1: FIXED: DeepL problem with '&' character in Chinese

**[TRANSLATE-4134](https://jira.translate5.net/browse/TRANSLATE-4134): LanguageResources, t5memory - Clean-up CLI command for find and cleaning orphaned TMs and LanguageResources** <br>
It may happen that Language Resources are deleted in translate5 but the files remain in t5memory and vice versa. There is now a CLI tool to find that fragments and clean them up.


## [7.25.3] - 2025-07-16

### Important Notes:
 


### Changed
**[TRANSLATE-4758](https://jira.translate5.net/browse/TRANSLATE-4758): ConnectWorldserver - Plugin ConnectWorldserver: Flexible language mapping** <br>
Add configurable language mappings between Worldserver languages and translate5 languages

**[TRANSLATE-4710](https://jira.translate5.net/browse/TRANSLATE-4710): LanguageResources - Remove xlf_repair tag repair** <br>
xlf_repair tag repair is removed.


### Bugfixes
**[TRANSLATE-4799](https://jira.translate5.net/browse/TRANSLATE-4799): Workflows - Extend project description to 1000 characters** <br>
Extended max project description length to 1000 characters

**[TRANSLATE-4791](https://jira.translate5.net/browse/TRANSLATE-4791): Editor general, sso - Missing auto_set_role for new taskOverview role** <br>
Added missing automatic role set for the new taskOverview role which might have caused problems on SSO login

**[TRANSLATE-4788](https://jira.translate5.net/browse/TRANSLATE-4788): Export - HOTFIX: Wrong export-exported worker-name in DB** <br>
FIX: Wrong worker-name for export-exported worker in worker-dependency table

**[TRANSLATE-4787](https://jira.translate5.net/browse/TRANSLATE-4787): Editor general - RootCause: can't access property "getStyle" of null** <br>
DEBUG: Added suppressing this problem in more cases to see if this help

**[TRANSLATE-4786](https://jira.translate5.net/browse/TRANSLATE-4786): Editor general - RootCause: Invalid JSON - answer seems not to be from translate5** <br>
Added pre-loading of a possibly missing script to solve 'Not found' error


## [7.25.2] - 2025-07-15

### Important Notes:
 


### Changed
**[TRANSLATE-4779](https://jira.translate5.net/browse/TRANSLATE-4779): t5memory - Add t5memory version 0.7 support** <br>
Added basic support of t5memory version 0.7

**[TRANSLATE-4761](https://jira.translate5.net/browse/TRANSLATE-4761): InstantTranslate - Disable editing file translations by config** <br>
Added new config which disallows opening task for edit from Instant Translate

**[TRANSLATE-4760](https://jira.translate5.net/browse/TRANSLATE-4760): Content Protection - Content Protection: content protection rule label in mouseover** <br>
Show used rule on hover over content protection tag

**[TRANSLATE-4756](https://jira.translate5.net/browse/TRANSLATE-4756): InstantTranslate, MatchAnalysis & Pretranslation - Improve speed for file translations** <br>
Fixed bug which caused scheduling Match analysis twice for all file translations in case runtimeOptions.plugins.MatchAnalysis.autoPretranslateOnTaskImport config is activated

**[TRANSLATE-3827](https://jira.translate5.net/browse/TRANSLATE-3827): Authentication - IP-based Authentication should still allow to log in as a user** <br>
7.25.2: added tests, log out the IP based user when access to other applets are allowed for non IP users on accessing them, change available applets on customer level
7.25.1: Introduced a new config to control for which applets (editor,instanttranslate,termportal etc) the ip based authentication should be applied or the normal login page should be shown.


### Bugfixes
**[TRANSLATE-4792](https://jira.translate5.net/browse/TRANSLATE-4792): Auto-QA - Terminology QA check fails when homonyms have no translations** <br>
error on terminology QA check when homonyms have no translations

**[TRANSLATE-4783](https://jira.translate5.net/browse/TRANSLATE-4783): t5memory - Error 8009 is not handled properly** <br>
Fixed handling t5memory error '8009'

**[TRANSLATE-4782](https://jira.translate5.net/browse/TRANSLATE-4782): Import/Export - Task archiving failure for tasks with long taskNames** <br>
Fixed task archiving for tasks with long task names

**[TRANSLATE-4780](https://jira.translate5.net/browse/TRANSLATE-4780): Export - Okapi error on task:export command** <br>
Added missing Okapi worker dependency for t5 task:export command

**[TRANSLATE-4776](https://jira.translate5.net/browse/TRANSLATE-4776): LanguageResources - Special data field in language resource table is too small** <br>
Expand max size of Language Resources specificData field in DB

**[TRANSLATE-4770](https://jira.translate5.net/browse/TRANSLATE-4770): job coordinator - Job Coordinator can't edit segments without user job** <br>
Allow Job coordinator to edit segments in task where coordinator does not have user job

**[TRANSLATE-4768](https://jira.translate5.net/browse/TRANSLATE-4768): TBX-Import - Not all temporary TBX files are cleaned up** <br>
Not all tempory TBX files are removed from disk after import, so disk space is wasted here. 

**[TRANSLATE-4765](https://jira.translate5.net/browse/TRANSLATE-4765): job coordinator - Project wizard: workflow user assignment error message** <br>
Fix check for task in coordinator list call

**[TRANSLATE-4763](https://jira.translate5.net/browse/TRANSLATE-4763): Import/Export - Task Export may fails for old tasks due to non-set BCONF in ZIP** <br>
Old tasks may fail to export because historically  bconfInZip & bconfId are not set in task-meta

**[TRANSLATE-4759](https://jira.translate5.net/browse/TRANSLATE-4759): Editor general, TrackChanges - Error in editor with trackchanges** <br>
Fixed bug which prevented editor to be opened in some cases if there are trackchanges without usertracking id

**[TRANSLATE-4757](https://jira.translate5.net/browse/TRANSLATE-4757): User Management - pre-select "enable task overview" for creating new users** <br>
Made role "taskOverview" always preselected when creating a new user

**[TRANSLATE-4754](https://jira.translate5.net/browse/TRANSLATE-4754): TermPortal - RootCause: f is null** <br>
problem with term search result selection by non-existing id

**[TRANSLATE-4752](https://jira.translate5.net/browse/TRANSLATE-4752): Okapi integration - Okapi file import: uppercase document names produces error on import** <br>
Fix for uppercase file extensions producing import errors.

**[TRANSLATE-4750](https://jira.translate5.net/browse/TRANSLATE-4750): Import/Export - Placeables: May be created with empty content leading to UI glitches** <br>
FIX: Placeables may have empty content leading to glitches in the UI

**[TRANSLATE-4749](https://jira.translate5.net/browse/TRANSLATE-4749): openai - OpenAI model can not be trained more than 2 times in Azure cloud** <br>
Fixed bug which prevented OpenAI model to be trained more than 2 times in Azure cloud

**[TRANSLATE-4748](https://jira.translate5.net/browse/TRANSLATE-4748): Content Protection - Content protected incorrectly for some xlf segments** <br>
Fix content protection for XLF import

**[TRANSLATE-4746](https://jira.translate5.net/browse/TRANSLATE-4746): Main back-end mechanisms (Worker, Logging, etc.) - No logs about e-mailing available** <br>
A simple log file (data/logs/mail.log) about which emails are sended when is added.

**[TRANSLATE-4745](https://jira.translate5.net/browse/TRANSLATE-4745): TermPortal - Tooltips missing for active filters tags** <br>
FIXED: tooltips missing for active filters tags when browser tab opened with URL having search params

**[TRANSLATE-4740](https://jira.translate5.net/browse/TRANSLATE-4740): Editor general - RootCause: Cannot read properties of undefined (reading 'errorCode')** <br>
FIXED: added a check for aborted request

**[TRANSLATE-4724](https://jira.translate5.net/browse/TRANSLATE-4724): InstantTranslate - Task TMs should not be used for pre-translation in InstantTranslate** <br>
Now Task TMs are not assigned for file pretranslation in InstantTranslate

**[TRANSLATE-4697](https://jira.translate5.net/browse/TRANSLATE-4697): Workflows - new workflow "Review and Print approval" should not have auto-assigned jobs** <br>
Removed default jobs autocreation for "Review and Print approval" workflow (can be configured individually)


## [7.25.1] - 2025-06-27

### Important Notes:
#### [TRANSLATE-3567](https://jira.translate5.net/browse/TRANSLATE-3567)
Important for SSO / OpenID users: The editor role is since 7.25.0 NOT containing anymore the task overview. Therefore a new role taskOverview is added. So if your editor users should also access the task overview, that new role taskOverview must be added in your IDP to be transferred also on user creation / updating!
 


### Added
**[TRANSLATE-3567](https://jira.translate5.net/browse/TRANSLATE-3567): Editor general - Open a task in translate5's editor from InstantTranslate** <br>
7.25.1: Terminology fixes; Add missing new default role taskOverview to allowed roles in OpenID config of clients<br>
7.25.0: Added possibility to open task for editing from instant translate


### Changed
**[TRANSLATE-4744](https://jira.translate5.net/browse/TRANSLATE-4744): Editor general - workflowStep filter leads to invalid filter SQL** <br>
FIX: numeric or date filters in filtered grids lead to SQL errors when values are empty

**[TRANSLATE-4736](https://jira.translate5.net/browse/TRANSLATE-4736): Editor general - Add new special characters** <br>
New special characters registered in the editor.

**[TRANSLATE-3827](https://jira.translate5.net/browse/TRANSLATE-3827): Authentication - IP-based Authentication should still allow to log in as a user** <br>
Introduced a new config to control for which applets (editor,instanttranslate,termportal etc) the ip based authentication should be applied or the normal login page should be shown.


### Bugfixes
**[TRANSLATE-4742](https://jira.translate5.net/browse/TRANSLATE-4742): t5memory - Reorganise of memory in internal fuzzy leads to memory deletion** <br>
Fix reorganise logic in internal fuzzy analysis scope

**[TRANSLATE-4741](https://jira.translate5.net/browse/TRANSLATE-4741): Editor general - RootCause: You're trying to decode an invalid JSON String** <br>
FIXED: error on languageresource checkbox doubleclick in 3rd step of task import wizard 

**[TRANSLATE-4737](https://jira.translate5.net/browse/TRANSLATE-4737): OpenId Connect - New role taskOverview is not set in allowed roles of OpenID Connect** <br>
New role taskOverview is not added to allowed roles of OpenID Configuration

**[TRANSLATE-4735](https://jira.translate5.net/browse/TRANSLATE-4735): Import/Export - HOTFIX: Import of comments leads to deadlock** <br>
HOTFIX: Import of resname-comments had bugs leading to extremely slow imports and may resulting in Deadlocks

**[TRANSLATE-4733](https://jira.translate5.net/browse/TRANSLATE-4733): MatchAnalysis & Pretranslation - No analysis entries saved for term collection repetitions** <br>
Analysis entries are added for term collection repetitions.

**[TRANSLATE-4732](https://jira.translate5.net/browse/TRANSLATE-4732): MatchAnalysis & Pretranslation - RootCause: Cannot read properties of undefined (reading 'dataSource')** <br>
FIXED: Row-editor problem in 'MatchRanges and Pricing' tab

**[TRANSLATE-4731](https://jira.translate5.net/browse/TRANSLATE-4731): Authentication - Allow session delete API endpoint** <br>
According to the documentation the sessions are deletable via API, this is currently not possible.
For the deletion via internal Unique ID the prefix internal- must be added to the given ID in the DELETE URL.
Since the feature was anyway broken we consider this not as an incompatible API change.

**[TRANSLATE-4730](https://jira.translate5.net/browse/TRANSLATE-4730): Content Protection - Fix CP rules** <br>
Fix some rules

**[TRANSLATE-4726](https://jira.translate5.net/browse/TRANSLATE-4726): InstantTranslate - DeepL problem with & character in Chinese** <br>
FIXED: DeepL problem with '&' character in Chinese

**[TRANSLATE-2373](https://jira.translate5.net/browse/TRANSLATE-2373): TermTagger integration - Prevent termtagger usage if source and target language are equal** <br>
7.25.1: introduce a config to disable this behaviour<br>
5.1.0: Prevent termtagger hanging when source and target language of a task are identical. Now in these cases the terms are not tagged anymore


## [7.25.0] - 2025-06-20

### Important Notes:
 


### Added
**[TRANSLATE-3567](https://jira.translate5.net/browse/TRANSLATE-3567): Editor general - Open a task in translate5's editor from InstantTranslate** <br>
Added possibility to open task for editing from instant translate


### Changed
**[TRANSLATE-4721](https://jira.translate5.net/browse/TRANSLATE-4721): InstantTranslate - Update German UI text in InstantTranslate** <br>
Use "Hochladen" in "Drag and Drop oder anklicken zum hochladen einer Datei" text

**[TRANSLATE-4717](https://jira.translate5.net/browse/TRANSLATE-4717): Content Protection - Rules for complex integers need some improvements** <br>
Improvement for complex integer rules

**[TRANSLATE-4686](https://jira.translate5.net/browse/TRANSLATE-4686): TermPortal - Add support for non-base64-encoded params hash** <br>
Term search params specified after #termportal/search/... can now be given as query string values, i.e. param1=value1&param2=value2 instead of their base64-encoded version

**[TRANSLATE-4675](https://jira.translate5.net/browse/TRANSLATE-4675): LanguageResources - Improve glossary usage** <br>
Use more wide range of terms as source for pre-translation with variety of language resources 

**[TRANSLATE-4672](https://jira.translate5.net/browse/TRANSLATE-4672): Workflows - reduce print approval job finish dialogue** <br>
Improve leaving print approval job dialog

**[TRANSLATE-4653](https://jira.translate5.net/browse/TRANSLATE-4653): t5memory - Daily logging of t5memory specificData** <br>
The specificData field for t5memory language resources is logged daily separately for easier backup usage of the TMs.


### Bugfixes
**[TRANSLATE-4723](https://jira.translate5.net/browse/TRANSLATE-4723): Content Protection, Import/Export - content protection tag short tag numbers are wrong in target for review task** <br>
Fixed bug which may cause short tag number for content protection tags to be different in target comparing to source for review tasks

**[TRANSLATE-4722](https://jira.translate5.net/browse/TRANSLATE-4722): Editor general - RootCause: Invalid JSON - answer seems not to be from translate5** <br>
DEBUG: added logging for further investigation once this error pops again

**[TRANSLATE-4719](https://jira.translate5.net/browse/TRANSLATE-4719): Editor general - RootCause: Unresolved Cannot read properties of null (reading 'style')** <br>
DEBUG: suppressed ExtJS core javascript error and added logging if this would still lead to any follow-up error, for further investigation

**[TRANSLATE-4718](https://jira.translate5.net/browse/TRANSLATE-4718): Editor general - RootCause: d is undefined** <br>
added debug code for further investigation if this error pop next time

**[TRANSLATE-4715](https://jira.translate5.net/browse/TRANSLATE-4715): Repetition editor - Fix Message bus segment workflow** <br>
Fix Message bus segment workflow

**[TRANSLATE-4702](https://jira.translate5.net/browse/TRANSLATE-4702): Task Management - ERROR in core: E0000 - Export folder not found or not write able** <br>
Sometimes task deletions lead to errors resulting in defect tasks. 

**[TRANSLATE-4694](https://jira.translate5.net/browse/TRANSLATE-4694): Workflows - Rename "Visual approve" workflow** <br>
Renamed "Visual approve" workflow to "Review and Print approval"

**[TRANSLATE-4646](https://jira.translate5.net/browse/TRANSLATE-4646): Hotfolder Import - "Missing files" Okapi errors in T5 multi-target project** <br>
Fix file handling in hotfolder processing

**[TRANSLATE-4560](https://jira.translate5.net/browse/TRANSLATE-4560): Auto-QA - Check for normal space at start or end of segment missing in AutoQA** <br>
Added AutoQA check for a normal space at the start/end of a segment

**[TRANSLATE-4353](https://jira.translate5.net/browse/TRANSLATE-4353): Search & Replace (editor) - Timeout when Searching/Replacing in Segments** <br>
Make Search and Replace editor feature to work asynchronously to improve user experience


## [7.24.2] - 2025-06-13

### Important Notes:
 


### Changed
**[TRANSLATE-4705](https://jira.translate5.net/browse/TRANSLATE-4705): Import/Export - Inability to export task with a special chars sequence in source segment** <br>
Fix inability to export tasks with some chars sequences in source segments

**[TRANSLATE-4703](https://jira.translate5.net/browse/TRANSLATE-4703): InstantTranslate - Buttons "Zur menschlichen Revision senden/ In menschlicher Revision"** <br>
* InstantTranslate: Improve visibility of buttons

**[TRANSLATE-4689](https://jira.translate5.net/browse/TRANSLATE-4689): t5memory - Change batch deletion to one-by-one for up to 5000 segments** <br>
TMMaintenance: Increased amount of segments that are deleted one-by-one in batch deletion to 5000.

**[TRANSLATE-4660](https://jira.translate5.net/browse/TRANSLATE-4660): InstantTranslate - Send to Human Revision: Doesn't show client user** <br>
Added user who send file translation to human revision to PM's email notification


### Bugfixes
**[TRANSLATE-4716](https://jira.translate5.net/browse/TRANSLATE-4716): Task Management - Job sorter is not applied when adding new job in task user association panel** <br>
Job sorting by workflow now will be applied when new job is added or removed from the task jobs list.

**[TRANSLATE-4711](https://jira.translate5.net/browse/TRANSLATE-4711): Client management - ClientPM's attempt to assign client to language resource result in in invalid client list** <br>
Fix Client PM management of clients in language resource

**[TRANSLATE-4707](https://jira.translate5.net/browse/TRANSLATE-4707): TM Maintenance - Tags validation works in TMMaintenance** <br>
Fixed tags validation in TM Maintenance

**[TRANSLATE-4690](https://jira.translate5.net/browse/TRANSLATE-4690): VisualReview / VisualTranslation - JavaScript Error in Visual TextReflow-Converter** <br>
Fixed JavaScript-error in Visual's text-Reflow converter


## [7.24.1] - 2025-06-12

### Important Notes:
 


### Bugfixes
**[TRANSLATE-4713](https://jira.translate5.net/browse/TRANSLATE-4713): Content Protection - Conversion of TM result in deletion of TM on t5memory side** <br>
Fix TM conversion

**[TRANSLATE-4712](https://jira.translate5.net/browse/TRANSLATE-4712): t5memory - TMX splitting in import process produces error** <br>
Fix TMX splitting on import

**[TRANSLATE-4706](https://jira.translate5.net/browse/TRANSLATE-4706): openai - Trained model can not be trained again if using Azure cloud** <br>
Fixed bug, which may prevent OpenAI model to be trained more than 1 time.

**[TRANSLATE-4698](https://jira.translate5.net/browse/TRANSLATE-4698): Editor general - hide fuzzy match panel in new "review visual view"** <br>
Fuzzy match panel is hidden in the new "Review visual view" mode


## [7.24.0] - 2025-06-04

### Important Notes:
#### [TRANSLATE-4644](https://jira.translate5.net/browse/TRANSLATE-4644)
The visualconverter container is required to be updated to 0.14
 


### Added
**[TRANSLATE-4212](https://jira.translate5.net/browse/TRANSLATE-4212): Hotfolder Import, Import/Export - COTI-Level 2 Support for translate5** <br>
COTI-Level 2 Support for translate5


### Changed
**[TRANSLATE-4681](https://jira.translate5.net/browse/TRANSLATE-4681): LanguageResources - ClientPM user gets misleading popup on attempt to change client list in language resource** <br>
Fix change of client list in language resource by Client PM

**[TRANSLATE-4679](https://jira.translate5.net/browse/TRANSLATE-4679): openai - Make capacity be configurable for Azure integration** <br>
Added new configuration value capacity for Azure cloud integration

**[TRANSLATE-4654](https://jira.translate5.net/browse/TRANSLATE-4654): t5memory, TM Maintenance - Change batch deletion behavior in TM Maintenance** <br>
7.24.0: Changes needed for feature release
7.23.3: Improved batch deletion in TM Maintenace for small batches

**[TRANSLATE-4644](https://jira.translate5.net/browse/TRANSLATE-4644): VisualReview / VisualTranslation - Improve Visual: Better Segmentation, better handling of linebreaks in the WYSIWYG** <br>
Visual improvement: Improve segmentation by finding repetitions immediately after a segment, improve the WYSIWYG by removing all linebreaks but headline-seperatory when exchanging texts
FIX cloning of tasks: Task-Meta was not cloned
REDUCE level of termtagger-warnings about tagging-errors to info

**[TRANSLATE-4639](https://jira.translate5.net/browse/TRANSLATE-4639): InstantTranslate - InstantTranslate changeFuzzy-Matches color scheme** <br>
Fuzzy matches are now styled with orange instead of red color to stop misleading the users

**[TRANSLATE-4635](https://jira.translate5.net/browse/TRANSLATE-4635): t5memory - Add triggering worker in case there are reimport failed segments** <br>
In case there are segments that are failed to reimport due to t5memory overload - new worker is scheduled for another try. The worker is started after 15 minutes delay.

**[TRANSLATE-4634](https://jira.translate5.net/browse/TRANSLATE-4634): Import/Export - Improve error-handling / message for XLIFF2 import** <br>
Improved error message when importing a xliff2-file without okapi

**[TRANSLATE-4619](https://jira.translate5.net/browse/TRANSLATE-4619): openai - add link to LLM fine-tuning** <br>
GPT model props window: added info-icons with links to docs page

**[TRANSLATE-4358](https://jira.translate5.net/browse/TRANSLATE-4358): Hotfolder Import - Add functional test for Hotfolder** <br>
New tests for Hotfolder plugin

**[TRANSLATE-4085](https://jira.translate5.net/browse/TRANSLATE-4085): Auto-QA - tooltip to ignore QA error too small, error count and quality loading** <br>
Solved Firefox-specific problem with appearance of qualities in the right panel and in toolip shown on right-click

**[TRANSLATE-4076](https://jira.translate5.net/browse/TRANSLATE-4076): usability language resources, usability task overview - Improve filtering** <br>
Improved toolbar items order and added active filters toolbar in all major tabs

**[TRANSLATE-4061](https://jira.translate5.net/browse/TRANSLATE-4061): Auto-QA - AutoQA: no content for spelling error** <br>
FIXED: appearance problem for qualities grid in the right side panel

**[TRANSLATE-4042](https://jira.translate5.net/browse/TRANSLATE-4042): Auto-QA - QA filter for solved segments can not be removed.** <br>
FIXED: An auto-QA filter can not be removed if all problems were solved.

**[TRANSLATE-3712](https://jira.translate5.net/browse/TRANSLATE-3712): usability editor - Enhance usability of consistency check** <br>
added sorting and background highlighting for inconsistent segments when one of corresponding AutoQA filters is in use


### Bugfixes
**[TRANSLATE-4695](https://jira.translate5.net/browse/TRANSLATE-4695): WebSocket Server - Error: Class "editor_Models_task" does not exist** <br>
Fixed typo in class name leading to fatal error

**[TRANSLATE-4692](https://jira.translate5.net/browse/TRANSLATE-4692): Workflows - Make KPI calculation and advanced filtering as fast as possible** <br>
- Reduced task view refresh delay on certain filters change (match rate range, language resource type, language resource)
- Increased KPI window load timeout to 60s
- Optimized MariaDb/SQLite bulk write queries
- Added optional usage of DuckDb CLI  to directly query KPI-related data from a SQLite database file

**[TRANSLATE-4688](https://jira.translate5.net/browse/TRANSLATE-4688): TBX-Import - Across TBX import problems with SSL URLs** <br>
Fixed the access to across instances with self signed certificates.

**[TRANSLATE-4687](https://jira.translate5.net/browse/TRANSLATE-4687): User Management - Allow Client PM to create clients** <br>
Allow Client PM to create clients

**[TRANSLATE-4682](https://jira.translate5.net/browse/TRANSLATE-4682): API - Fix percentage filter** <br>
Fix general DB error when using percentage filters (like finished column) as client PM.

**[TRANSLATE-4678](https://jira.translate5.net/browse/TRANSLATE-4678): Configuration - Correct several config default values** <br>
Corrected the default value of several configuration values, which is used to determine if a value is considered as changed or not.

**[TRANSLATE-4670](https://jira.translate5.net/browse/TRANSLATE-4670): Workflows - Optimize excessive data load in kpiAction** <br>
7.24.0: Additional fixes regarding statistics performance
7.23.3: Reduced KPI window loading time - further improvements will follow

**[TRANSLATE-4661](https://jira.translate5.net/browse/TRANSLATE-4661): I10N - Improve internal translation toolset** <br>
Improve the toolset to handle internal translations of the application

**[TRANSLATE-4657](https://jira.translate5.net/browse/TRANSLATE-4657): VisualReview / VisualTranslation - Visual: SVG backround for empty PDFs optionally** <br>
Visual Ennhancement: Optionally detect empty imported or exchanged PDFs and render them as vector-grapghics

**[TRANSLATE-4652](https://jira.translate5.net/browse/TRANSLATE-4652): Main back-end mechanisms (Worker, Logging, etc.) - Add missing languages** <br>
Adds additional language: sr-Latn-SP

**[TRANSLATE-4651](https://jira.translate5.net/browse/TRANSLATE-4651): VisualReview / VisualTranslation - Fix hint for font-imports** <br>
Visual: Fix hint in import wizard about font-upload

**[TRANSLATE-4598](https://jira.translate5.net/browse/TRANSLATE-4598): t5memory - t5memory reboot not handled in import** <br>
Handle t5memory reboot in process of import

**[TRANSLATE-4524](https://jira.translate5.net/browse/TRANSLATE-4524): Editor general - CTRL + INS/. should always use source for reference** <br>
CTRL + INS (CTRL + .) shortcut now inserts source field content instead of reference field content.

**[TRANSLATE-4432](https://jira.translate5.net/browse/TRANSLATE-4432): Auto-QA - QA filter "Empty Segments" not persistent** <br>
FIXED: Empty Segments QA filter unintended unchecking problem

**[TRANSLATE-4389](https://jira.translate5.net/browse/TRANSLATE-4389): Search & Replace (editor) - Timeouts and delays for user when use repetition editor** <br>
Repetition editor: process repetitions asynchronously if Frontend Message Bus plugin is active


## [7.23.3] - 2025-05-27

### Important Notes:
 


### Changed
**[TRANSLATE-4677](https://jira.translate5.net/browse/TRANSLATE-4677): t5memory - Add new code to reorganize** <br>
Added new code to reorganize memory codes

**[TRANSLATE-4664](https://jira.translate5.net/browse/TRANSLATE-4664): TBX-Import - TBX import: unexpected elements changed to expected - should be logged** <br>
distinct unexpected element names (if any) are now logged during tbx import

**[TRANSLATE-4654](https://jira.translate5.net/browse/TRANSLATE-4654): t5memory, TM Maintenance - Change batch deletion behavior in TM Maintenance** <br>
Improved batch deletion in TM Maintenace for small batches

**[TRANSLATE-4649](https://jira.translate5.net/browse/TRANSLATE-4649): GroupShare integration - GroupShare: The request produced an error in the queried service** <br>
Fixed problem with concordance search in plugin.

**[TRANSLATE-4513](https://jira.translate5.net/browse/TRANSLATE-4513): TermTagger integration - Send TBX ID as part of the URL to the termTagger** <br>
7:23.3: Fix log entries produced when termtagger is not properly answering
7.23.2: Fix implementation as specified, TBX loading problems in termtagger lead now to delay instead termtagger disabling
7.22.0: TBX ID is sent as part of the request/header to the termTagger


### Bugfixes
**[TRANSLATE-4674](https://jira.translate5.net/browse/TRANSLATE-4674): VisualReview / VisualTranslation - Visual: mappingType is initialized wrongly when not given** <br>
Visual mappingType was initialized wrongly for Hotfolder & ConnectWorldserver Tasks

**[TRANSLATE-4670](https://jira.translate5.net/browse/TRANSLATE-4670): Workflows - Optimize excessive data load in kpiAction** <br>
7.23.3: Reduced KPI window loading time - further improvements will follow

**[TRANSLATE-4665](https://jira.translate5.net/browse/TRANSLATE-4665): Export - Export tries to get worker that no longer in DB** <br>
Fix export worker in seldom case where worker was deleted before other depending calls were done


**[TRANSLATE-4662](https://jira.translate5.net/browse/TRANSLATE-4662): AI - RootCause: rec.getMajor is not a function** <br>
FIXED: server-side error behind a crash on attempt to add a pre-configured prompt to a training

**[TRANSLATE-4650](https://jira.translate5.net/browse/TRANSLATE-4650): InstantTranslate - Newlines are sent to DeepL as individual segments** <br>
FIXED: newlines are now not sent to DeepL as indivudual segments

**[TRANSLATE-4618](https://jira.translate5.net/browse/TRANSLATE-4618): Workflows - Restrict possible backup filename length** <br>
7.23.3: Remove all non ascii characters from file name
7.23.2: Added max possible backup filename length limit to make sure backup files can be created and uploaded

**[TRANSLATE-4252](https://jira.translate5.net/browse/TRANSLATE-4252): Import/Export, MatchAnalysis & Pretranslation - Task: word total in task counts "blocked" segments** <br>
FIXED: blocked segments are now excluded from word count calculation; to re-calculate the wordcount check/uncheck the edit 100% match checkbox


## [7.23.2] - 2025-05-16

### Changed
**[TRANSLATE-4638](https://jira.translate5.net/browse/TRANSLATE-4638): Import/Export - Support MRK tags x-generic in XLF import** <br>
The XLF import can now import MRK tags of mtype x-generic - mostly introduced by XLF2 files converted to XLF by Okapi

**[TRANSLATE-4636](https://jira.translate5.net/browse/TRANSLATE-4636): Content Protection - Improve "default simple" regex** <br>
Improve default rules for content protection

**[TRANSLATE-4632](https://jira.translate5.net/browse/TRANSLATE-4632): t5memory, TM Maintenance - Disable delete all button in case language filter is set** <br>
Added disabling "Delete all" button if language filter is selected in TM Maintenance

**[TRANSLATE-4605](https://jira.translate5.net/browse/TRANSLATE-4605): TM Maintenance - Case-Sensitive Search in TM-Maintenance** <br>
Added capability to make search case-sensitive in TM Maintenance

**[TRANSLATE-4594](https://jira.translate5.net/browse/TRANSLATE-4594): PlunetConnector - PlunetConnector should handle character-based reports** <br>
PlunetConnector should handle character-based reports
- analysis report is based on pricing-unit which is defined in task (not fixed to "word")
- bugfix: pricing presets are not set properly if customer is not submitted in meta on task-creation
- bugfix: Import of Plunt-Items which do not have a language information (e.g. file-preparation, meeting, ...)


**[TRANSLATE-4513](https://jira.translate5.net/browse/TRANSLATE-4513): TermTagger integration - Send TBX ID as part of the URL to the termTagger** <br>
7.23.2: Fix implementation as specified, TBX loading problems in termtagger lead now to delay instead termtagger disabling
7.22.0: TBX ID is sent as part of the request/header to the termTagger

**[TRANSLATE-4511](https://jira.translate5.net/browse/TRANSLATE-4511): Workflows - Add custom dialogs on task finishing** <br>
7.23.2: Fix a problem preventing opening the waiting for PDF step again
7.22.0: For customized workflows the possibility to add custom actions on workflow finish was added


### Bugfixes
**[TRANSLATE-4658](https://jira.translate5.net/browse/TRANSLATE-4658): LanguageResources, MatchAnalysis & Pretranslation - Tag repair tag handler uses wrong segment reference when repair is applied** <br>
Fix for tag repair problem in xliff_paired_tags tag handler where wrong segment reference was used to recreate broken tags in batch pre-translation.

**[TRANSLATE-4648](https://jira.translate5.net/browse/TRANSLATE-4648): Content Protection - Content Protection: string converted in task but not TM** <br>
Fix protection of float numbers

**[TRANSLATE-4647](https://jira.translate5.net/browse/TRANSLATE-4647): Import/Export - Internal Tag Numeration is wrong in sdlxliff** <br>
Fix internal tag number assignment for sdlfliff files

**[TRANSLATE-4642](https://jira.translate5.net/browse/TRANSLATE-4642): Main back-end mechanisms (Worker, Logging, etc.) - Change logging table db engine to innodb** <br>
The logging table DB type was changed to remove performance problems in log table usage.

**[TRANSLATE-4618](https://jira.translate5.net/browse/TRANSLATE-4618): Workflows - Restrict possible backup filename length** <br>
Added max possible backup filename length limit to make sure backup files can be created and uploaded

**[TRANSLATE-4611](https://jira.translate5.net/browse/TRANSLATE-4611): t5memory, TM Maintenance - T5Memory segment ids are 0 for some reason** <br>
Added automatic memory reorganizing if not all segments have generated IDs in t5memory


## [7.23.1] - 2025-05-02

### Important Notes:
#### [TRANSLATE-4410](https://jira.translate5.net/browse/TRANSLATE-4410)
Before language resources with mismatching sublanguage were NOT assigned at all to tasks by default read/write assignment, now they will be assigned with READ access. This means they could be used for pretranslation if you changed the sublanguage penalty below a value where matches can be found.
 


### Changed
**[TRANSLATE-3740](https://jira.translate5.net/browse/TRANSLATE-3740): Editor general, usability editor - Right QA panel of editor too small** <br>
FIXED:  German keyboard layout problem with Ctrl+Alt+2 and Ctrl+Alt+3 combinations


### Bugfixes
**[TRANSLATE-4633](https://jira.translate5.net/browse/TRANSLATE-4633): Content Protection, t5memory - Number protection tags are removed in fuzzy requests** <br>
Fixed bug which caused content protection tags to be removed when calling t5memory for matches

**[TRANSLATE-4631](https://jira.translate5.net/browse/TRANSLATE-4631): Client management - delete client button missing** <br>
Fix delete client button

**[TRANSLATE-4629](https://jira.translate5.net/browse/TRANSLATE-4629): Import/Export - XLF tags with ctype content replacement fixed for paired tags** <br>
Fix for native XLF dialect that the content of placeholder tags is either shown or not properly.

**[TRANSLATE-4617](https://jira.translate5.net/browse/TRANSLATE-4617): InstantTranslate - Human Revision projects via Instanttranslate only visible for Sysadmin User** <br>
Fixed visibility of InstantTranslate projects for PM users

**[TRANSLATE-4499](https://jira.translate5.net/browse/TRANSLATE-4499): TM Maintenance - Missing German in TM Maintenance** <br>
FIXED: grid columns menu items do now support German locale

**[TRANSLATE-4445](https://jira.translate5.net/browse/TRANSLATE-4445): Editor general - Language resource did not respond in a reasonable time (termtagger?)** <br>
Increased timeout for matchpanel requests to 3 minutes

**[TRANSLATE-4410](https://jira.translate5.net/browse/TRANSLATE-4410): LanguageResources - Add default assignment possibility for wrong sublanguage TMs (penalty feature)** <br>
translate5 - 7.23.0: If a TM has default read/write assignment for a client but task sublanguage mismatches - only use read assignment
translate5 - 7.23.1: Revoked matching logic


## [7.23.0] - 2025-04-28

### Important Notes:
#### [TRANSLATE-4410](https://jira.translate5.net/browse/TRANSLATE-4410)
Before language resources with mismatching sublanguage were NOT assigned at all to tasks by default read/write assignment, now they will be assigned with READ access. This means they could be used for pretranslation if you changed the sublanguage penalty below a value where matches can be found.
 


### Changed
**[TRANSLATE-4616](https://jira.translate5.net/browse/TRANSLATE-4616): VisualReview / VisualTranslation - Add Test for Visual Exchange** <br>
Added API-test for Visual Exchange

**[TRANSLATE-4614](https://jira.translate5.net/browse/TRANSLATE-4614): TM Maintenance - Load by 2000 segments until scroll up** <br>
Segments are loaded one by one until 2000 are loaded or until scroll up

**[TRANSLATE-4577](https://jira.translate5.net/browse/TRANSLATE-4577): Editor general - New database query command** <br>
New cli tool database query

**[TRANSLATE-4490](https://jira.translate5.net/browse/TRANSLATE-4490): openai - Check GPT tag handling** <br>
Chat GPT resource now uses xliff paired tag handler with option to repair broken tags.


### Bugfixes
**[TRANSLATE-4620](https://jira.translate5.net/browse/TRANSLATE-4620): job coordinator - PM Light have empty user select in job assignment** <br>
Fix job assignment creation for PM light user role

**[TRANSLATE-4615](https://jira.translate5.net/browse/TRANSLATE-4615): LanguageResources - Inconsistency of t5memory language resources** <br>
Fix of status rendering. Improve logging of t5memory resource

**[TRANSLATE-4612](https://jira.translate5.net/browse/TRANSLATE-4612): Content Protection - Content Protection: Rule intended to protect whole segment applied for chunk of it** <br>
Fix usage of whole segment rules

**[TRANSLATE-4591](https://jira.translate5.net/browse/TRANSLATE-4591): LanguageResources, t5memory - Some segments are fail to reimport** <br>
Added reimporting segments that fail to reimport in previous reimport attempt.

**[TRANSLATE-4410](https://jira.translate5.net/browse/TRANSLATE-4410): LanguageResources - Add default assignment possibility for wrong sublanguage TMs (penalty feature)** <br>
If a TM has default read/write assignment for a client but task sublanguage mismatches - only use read assignment

**[TRANSLATE-4295](https://jira.translate5.net/browse/TRANSLATE-4295): LanguageResources - Resource tag handling** <br>
Enable tag handling configuration for each resource. Introducing new xml tag handler with tag repair functionality.


## [7.22.0] - 2025-04-17

### Important Notes:
#### [TRANSLATE-3785](https://jira.translate5.net/browse/TRANSLATE-3785)
For this feature to work properly, the following docker-containers need to be on the "latest" release:
* frontendmessagebus
* visualconverter
* visualbrowser
 


### Added
**[TRANSLATE-4506](https://jira.translate5.net/browse/TRANSLATE-4506): Workflows - Workflow action to create Workflow Jobs** <br>
Introduction of a in workflow triggerable action to create additional jobs for tasks.

**[TRANSLATE-4489](https://jira.translate5.net/browse/TRANSLATE-4489): Task Management - show task deadline in task overview** <br>
Added new column "Task deadline" in the task overview

**[TRANSLATE-3785](https://jira.translate5.net/browse/TRANSLATE-3785): VisualReview / VisualTranslation - Exchange Visual PDF in ongoing project** <br>
Visual: Added Capabilities to exchange the visual or to import it, after the task was imported. The visual can be provided as individual files or with a ZIP having the exact same file-layout as used in task-import. A video-visual or a XML/XSLT based visual can not be exchanged or imported at a later point.

**[TRANSLATE-3565](https://jira.translate5.net/browse/TRANSLATE-3565): InstantTranslate - Send to human revision button for instant translate** <br>
New functionality in InstantTranslate - Send to human revision button. By pressing the button a task is created out of file translation for revision by translators, reviewrs etc. 


### Changed
**[TRANSLATE-4601](https://jira.translate5.net/browse/TRANSLATE-4601): VisualReview / VisualTranslation - Improve Batch PDF Exchange Frontend** <br>
Improve Frontend of PDF batch-exchange

**[TRANSLATE-4538](https://jira.translate5.net/browse/TRANSLATE-4538): AI, openai - Make fine tuning in Azure cloud work** <br>
OpenAI model are now tunable in Azure cloud
In case Azure cloud is used in OpenAI plugin need to add more configs. Please read the corresponding doc page for details https://confluence.translate5.net/display/BUS/Azure

**[TRANSLATE-4518](https://jira.translate5.net/browse/TRANSLATE-4518): VisualReview / VisualTranslation - Visual Webpage Download: Get rid of browserless** <br>
Visual: Get rid of browserless in the visual container to be able to catch JS-Errors

**[TRANSLATE-4513](https://jira.translate5.net/browse/TRANSLATE-4513): TermTagger integration - Send TBX ID as part of the URL to the termTagger** <br>
TBX ID is sent as part of the request/header to the termTagger

**[TRANSLATE-4511](https://jira.translate5.net/browse/TRANSLATE-4511): Workflows - Add custom dialogs on task finishing** <br>
For customized workflows the possibility to add custom actions on workflow finish was added

**[TRANSLATE-4510](https://jira.translate5.net/browse/TRANSLATE-4510): VisualReview / VisualTranslation - Implement a review visual view** <br>
For visual related workflow a new view mode review visual only is introduce, focusing the user on the visual window only.

**[TRANSLATE-4509](https://jira.translate5.net/browse/TRANSLATE-4509): VisualReview / VisualTranslation - Make PDF exchange batchable** <br>
Added Exchange Visual Review PDF interface

**[TRANSLATE-4508](https://jira.translate5.net/browse/TRANSLATE-4508): VisualReview / VisualTranslation, Workflows - Interact with workflow on dedicated events triggered by visual review** <br>
Added some new workflow interactions to modify the tasks workflow on events produced by visual review.

**[TRANSLATE-4482](https://jira.translate5.net/browse/TRANSLATE-4482): Import/Export - Add own Endpoint for t5-connect, add API-test for t5-connect Endpoint** <br>
Add API-test & own endpoints for t5connect

**[TRANSLATE-4203](https://jira.translate5.net/browse/TRANSLATE-4203): LanguageResources - DeepL: Switch tag-handling to be able to send tags as xliff tags** <br>
Switch deepl tag handler to xliff.


### Bugfixes
**[TRANSLATE-4592](https://jira.translate5.net/browse/TRANSLATE-4592): TM Maintenance - search for (f) shows multiple segments but results in only 2** <br>
duplicate

**[TRANSLATE-4543](https://jira.translate5.net/browse/TRANSLATE-4543): TermTagger integration - BUG: TermTagger produces Invalid Markup (ins/del in term-tags)** <br>
FIX: TermTagger may created invalid Markup in conjunction with TrackChanges


## [7.21.5] - 2025-04-17

### Important Notes:
 


### Changed
**[TRANSLATE-4587](https://jira.translate5.net/browse/TRANSLATE-4587): Main back-end mechanisms (Worker, Logging, etc.) - Define customer specific templates** <br>
Enable customer based templates(requires creation of separate template per client).

**[TRANSLATE-4452](https://jira.translate5.net/browse/TRANSLATE-4452): t5memory, TM Maintenance - Improve user experience in TM Maintenance** <br>
Rework error messages in TM Maintenance to be more clear for the end user.


### Bugfixes
**[TRANSLATE-4613](https://jira.translate5.net/browse/TRANSLATE-4613): Editor general - Deprecation error** <br>
FIXED: deprecation error flooding the php log

**[TRANSLATE-4610](https://jira.translate5.net/browse/TRANSLATE-4610): LanguageResources - Results for match table are not rendered** <br>
Fix match table rendering

**[TRANSLATE-4609](https://jira.translate5.net/browse/TRANSLATE-4609): TM Maintenance - Uncaught Error: Top-most item should be ...** <br>
FIXED: problems with distinction between automatic and user scrolling

**[TRANSLATE-4608](https://jira.translate5.net/browse/TRANSLATE-4608): t5memory, TM Maintenance - Amount of segments calculated and in the grid are different** <br>
Fixed bug which might prevent all segments to load into the list in TMMaintenance panel after search

**[TRANSLATE-4606](https://jira.translate5.net/browse/TRANSLATE-4606): Content Protection - Content protection: Not same tag count in source and target after conversion** <br>
Fix tag filtering in TM conversion process

**[TRANSLATE-4596](https://jira.translate5.net/browse/TRANSLATE-4596): Import/Export - Save resname comments** <br>
Fix resname comments saving

**[TRANSLATE-4595](https://jira.translate5.net/browse/TRANSLATE-4595): Content Protection - Content protection: Apply current rules for updated segments in TM Maintenance** <br>
Apply current rules for updated segments in TM Maintenance

**[TRANSLATE-4540](https://jira.translate5.net/browse/TRANSLATE-4540): Content Protection - Content Protection: Change logic of LR availability on TM Conversion** <br>
Content Protection: Language resource will be available for fuzzy searches when it is only scheduled for conversion and completely locked when conversion in progress


## [7.21.4] - 2025-04-11

### Important Notes:
 


### Bugfixes
**[TRANSLATE-4604](https://jira.translate5.net/browse/TRANSLATE-4604): Editor general - Patch code in plugins core** <br>
Fix some internal references 


## [7.21.3] - 2025-04-10

### Important Notes:
#### [TRANSLATE-3202](https://jira.translate5.net/browse/TRANSLATE-3202)
Excel Worksheet-Options configuration will not be transferred to the new version. If it used, you should take notes/screenshots of your settings. The new GUI for them will be adopted in a later release
 


### Added
**[TRANSLATE-3647](https://jira.translate5.net/browse/TRANSLATE-3647): Okapi integration - Okapi integration: Enable down- and upload of fprm and pln files and pre-parsing of xliff by Okapi** <br>
translate5 - 7.21.0: Added down- and upload of any FPRM and Pipeline files. Added optional pre-parsing of xliff with OKAPI. The pre-parsing will be only possible with file-format-settings created from the date of the release on. With this release, the translate5-default settings do not have XLIFF-extensions mapped anymore and if such extension-mapping is added to a file-format, the pre-parsing of XLIFF will be active.
translate5 - 7.21.3: Add versioning to pipeline files

**[TRANSLATE-2971](https://jira.translate5.net/browse/TRANSLATE-2971): Task Management, Workflows - Set job deadlines for multiple projects or tasks at the same time** <br>
7.21.3: Fix: not working when all tasks selected manually
7.21.0: Fix: no task selected alert if tasks are selected
7.15.0: Added ability to set job deadlines for multiple projects or tasks at the same time


### Changed
**[TRANSLATE-4582](https://jira.translate5.net/browse/TRANSLATE-4582): Workflows - Auto-close jobs with task deadline date as reference** <br>
New option added: detect potential auto-close jobs from task deadline date as reference. Can be configured only as workflow action parameter.

**[TRANSLATE-4561](https://jira.translate5.net/browse/TRANSLATE-4561): Content Protection - Content Protection: improve "default simple" regex** <br>
Improve "default simple" regex.
This update will also set language resources that use "default simple" integer rule for protection as un-converted and one need to manually start conversion of such language resources

**[TRANSLATE-4558](https://jira.translate5.net/browse/TRANSLATE-4558): Workflows - Tests for batch set properties** <br>
Covered batch set properties with tests

**[TRANSLATE-4553](https://jira.translate5.net/browse/TRANSLATE-4553): t5memory - Add prefix to segmentNr when request t5memory to distinguish segmentNr and numeral resname** <br>
t5memory: Add prefix to segmentNr when request t5memory to distinguish segmentNr and numeral resname

**[TRANSLATE-4521](https://jira.translate5.net/browse/TRANSLATE-4521): Task Management - Introduce config for time of daily auto-close check** <br>
Enables time config at which time of the day the auto-close jobs will be checked and closed.

**[TRANSLATE-4501](https://jira.translate5.net/browse/TRANSLATE-4501): Hotfolder Import - Hotfolder: Add import folder info to error mail** <br>
7.21.3: Fix: better formatting of errors in e-mail
7.20.5: Hotfolder: Add import folder info to error mail

**[TRANSLATE-4426](https://jira.translate5.net/browse/TRANSLATE-4426): Task Management - change sorting of user tab grid** <br>
Jobs are now sorted by workflow position in the task user association panel.

**[TRANSLATE-3202](https://jira.translate5.net/browse/TRANSLATE-3202): file format settings - Adopt File Format Settings for OpenXML to Okapi version 1.4.7** <br>
translate5 - 7.19.0: Adopted changes in FPRM structure for Okapi version 1.4.7
translate5 - 7.21.3: Fix okapi version fetching



### Bugfixes
**[TRANSLATE-4603](https://jira.translate5.net/browse/TRANSLATE-4603): Configuration - PMs are set as possible values for random config values if filter applied** <br>
Fix possible values for configs

**[TRANSLATE-4599](https://jira.translate5.net/browse/TRANSLATE-4599): Okapi integration - Disallow okapi pipeline step "External command"** <br>
Disallow okapi pipeline step "External command" as part of uploaded bconfs/pipelines

**[TRANSLATE-4597](https://jira.translate5.net/browse/TRANSLATE-4597): Okapi integration - Test latest Okapi 1.48-snapshot build and update translate5 with next release** <br>
Added latest Okapi 1.48-snapshot support

**[TRANSLATE-4593](https://jira.translate5.net/browse/TRANSLATE-4593): t5memory - t5memory: Check Language resource status based on last writable TM** <br>
Check Language resource status based on last writable TM

**[TRANSLATE-4588](https://jira.translate5.net/browse/TRANSLATE-4588): Import/Export - HTML number entities are not properly imported** <br>
Whitespace encoded as XML numbered entities is not properly decoded and recognized as whitespace

**[TRANSLATE-4585](https://jira.translate5.net/browse/TRANSLATE-4585): LanguageResources - Reimport task doesn't work for properly with special characters** <br>
Fixed bug which may prevent task reimport to TM if task contains segments with \ (back slash) symbol at the end of the segment.

**[TRANSLATE-4584](https://jira.translate5.net/browse/TRANSLATE-4584): file format settings - make usage of resname selectable in file format settings** <br>
Make usage of resname selectable in file format settings

**[TRANSLATE-4583](https://jira.translate5.net/browse/TRANSLATE-4583): Repetition editor - repetitions editor not working** <br>
Fix fetch of alike segment. Fix resname comment saving (activate xliff comment import)

**[TRANSLATE-4580](https://jira.translate5.net/browse/TRANSLATE-4580): Content Protection - Bug in format applying on number protection** <br>
Fix symbol duplication on number format applying

**[TRANSLATE-4579](https://jira.translate5.net/browse/TRANSLATE-4579): Main back-end mechanisms (Worker, Logging, etc.) - Worker queue is called frequently and chained** <br>
Performance improvement for the workers, prevention of system overload when scheduling thousands of workers.

**[TRANSLATE-4578](https://jira.translate5.net/browse/TRANSLATE-4578): Editor general, LanguageResources, Task Management - Missing mayor language leads to errors on resources-task association detection** <br>
Fix for error when detecting language alias for task-resources associations

**[TRANSLATE-4568](https://jira.translate5.net/browse/TRANSLATE-4568): Content Protection - apply current content protection rules on saving task to Master TM** <br>
On saving task into master TM re-apply current protection rules to segments of task

**[TRANSLATE-4547](https://jira.translate5.net/browse/TRANSLATE-4547): t5memory - Make processes with t5memory resistant for t5memory restart** <br>
Make processes with t5memory resistant for t5memory restart

**[TRANSLATE-4539](https://jira.translate5.net/browse/TRANSLATE-4539): Content Protection - Content Protection: Protection look alike rules and t5memory response formatter is faulty** <br>
Fix converted tags ids, fix representation of matches in UI, don't process language resources with empty memories


**[TRANSLATE-4522](https://jira.translate5.net/browse/TRANSLATE-4522): Configuration - description of runtimeOptions.import.projectDeadline.jobDeadlineFraction misleading** <br>
Update config description

**[TRANSLATE-4494](https://jira.translate5.net/browse/TRANSLATE-4494): Client management, Export, LanguageResources - Resource log export leads to out of memory** <br>
Resource log export re-implemented to be memory-efficient


## [7.21.2] - 2025-03-28

### Important Notes:
#### [TRANSLATE-3535](https://jira.translate5.net/browse/TRANSLATE-3535)
This feature is deactivated by default until we have experiences in production with some selected clients. Please contact us in case you would like to do this together with us.
In our hosting we will enable it successive the next days / one - two weeks.

If postediting time and levenshtein distance KPIs are needed for legacy data then the following commands should be triggered:
t5 statistics:levenshtein (to calculate missing levenshtein values in segments history)
t5 statistics:aggregate (to aggregate segments history data into statistics DB)
 


### Added
**[TRANSLATE-3535](https://jira.translate5.net/browse/TRANSLATE-3535): Task Management - Evaluate postediting time and levenshtein distance** <br>
translate5 - 7.21.0: Added segments editing history data aggregation to calculate and display KPIs related to levenshtein distances and post-editing time
translate5 - 7.21.2: Automated test fixes


### Changed
**[TRANSLATE-4575](https://jira.translate5.net/browse/TRANSLATE-4575): openai - Training window broken in certain cases** <br>
FIXED: training window UI broken if at least one unsuccesful training present


**[TRANSLATE-4309](https://jira.translate5.net/browse/TRANSLATE-4309): file format settings - Add proper Pipeline management & Validation** <br>
Pipeline validation & management by steps and step-properties


## [7.21.1] - 2025-03-26

### Important Notes:
 


### Added
**[TRANSLATE-4361](https://jira.translate5.net/browse/TRANSLATE-4361): Import/Export - Add filters to html-report** <br>
7.21.1: Making the default configurations work
7.21.0: Task HTML Export: JS UI filters implemented


### Changed
**[TRANSLATE-4567](https://jira.translate5.net/browse/TRANSLATE-4567): LanguageResources - add tooltipp for penalties in fuzzy match panel** <br>
Improved tooltip for matchrate in editors' matches panel

**[TRANSLATE-4535](https://jira.translate5.net/browse/TRANSLATE-4535): Visual: Add WGET as Fallback for Headless Download** <br>
Add WGET as fallback for the Headless website-download, add configuration to always use WGET optionally


### Bugfixes
**[TRANSLATE-4571](https://jira.translate5.net/browse/TRANSLATE-4571): Package Ex and Re-Import - Translator package can not be re-imported on older tasks** <br>
Translator package could sometimes not be re-imported in older tasks.

**[TRANSLATE-4570](https://jira.translate5.net/browse/TRANSLATE-4570): openai - Prevent OpenAI-specific CSS styles from affecting event log** <br>
FIXED: OpenAI-specific styles are not affecting other parts of application anymore

**[TRANSLATE-4566](https://jira.translate5.net/browse/TRANSLATE-4566): Authentication, Task Management - Opening tasks via URL as read-only user produces an error** <br>
Opening read-only tasks via URL leads to a no access exception.

**[TRANSLATE-4563](https://jira.translate5.net/browse/TRANSLATE-4563): job coordinator - job coordinator cannot open (in edit mode) job assigned to job coordinator colleage** <br>
Job Coordinator: allow not assigned coordinator enter a task for edit

**[TRANSLATE-4562](https://jira.translate5.net/browse/TRANSLATE-4562): job coordinator - not all available Job Coordinators selectable in Job assignment dropdown** <br>
Job assignments: Fix Coordinator list in existing job

**[TRANSLATE-4559](https://jira.translate5.net/browse/TRANSLATE-4559): Editor general - Create CLI command for optional sqlite initialisation** <br>
Change how optional sqlite DB is initialised in order to prevent problems.

**[TRANSLATE-4556](https://jira.translate5.net/browse/TRANSLATE-4556): t5memory - TM-Maintenance serverside issue: Total of found segments higher than actually displayed number of segments** <br>
Fix loading segments in TM Mainteenance for split memories

**[TRANSLATE-4541](https://jira.translate5.net/browse/TRANSLATE-4541): t5memory - t5memory: create next memory if getting error that current filename already exists** <br>
t5memory: create next memory if getting error that current filename already exists


## [7.21.0] - 2025-03-20

### Important Notes:
#### [TRANSLATE-3535](https://jira.translate5.net/browse/TRANSLATE-3535)
This feature is deactivated by default until we have experiences in production with some selected clients. Please contact us in case you would like to do this together with us.
In our hosting we will enable it successive the next days / one - two weeks.

If postediting time and levenshtein distance KPIs are needed for legacy data then the following commands should be triggered:
t5 statistics:levenshtein (to calculate missing levenshtein values in segments history)
t5 statistics:aggregate (to aggregate segments history data into statistics DB)
 


### Added
**[TRANSLATE-4369](https://jira.translate5.net/browse/TRANSLATE-4369): openai - OpenAI GPT Training Improvements** <br>
OpenAI Plugin: Improve the UI & introduce prompt management

**[TRANSLATE-4361](https://jira.translate5.net/browse/TRANSLATE-4361): Import/Export - Add filters to html-report** <br>
Task HTML Export: JS UI filters implemented

**[TRANSLATE-3647](https://jira.translate5.net/browse/TRANSLATE-3647): Okapi integration - Okapi integration: Enable down- and upload of fprm and pln files and pre-parsing of xliff by Okapi** <br>
Added down- and upload of any FPRM and Pipeline files. Added optional pre-parsing of xliff with OKAPI. The pre-parsing will be only possible with file-format-settings created from the date of the release on. With this release, the translate5-default settings do not have XLIFF-extensions mapped anymore and if such extension-mapping is added to a file-format, the pre-parsing of XLIFF will be active.

**[TRANSLATE-3535](https://jira.translate5.net/browse/TRANSLATE-3535): Task Management - Evaluate postediting time and levenshtein distance** <br>
Added segments editing history data aggregation to calculate and display KPIs related to levenshtein distances and post-editing time

**[TRANSLATE-2971](https://jira.translate5.net/browse/TRANSLATE-2971): Task Management, Workflows - Set job deadlines for multiple projects or tasks at the same time** <br>
7.21.0: Fix: no task selected alert if tasks are selected
7.15.0: Added ability to set job deadlines for multiple projects or tasks at the same time


### Changed
**[TRANSLATE-4492](https://jira.translate5.net/browse/TRANSLATE-4492): InstantTranslate - Speed test for synchronous file translation end-point** <br>
Optimized synchronous file translation end-point response time and added speed test for it

**[TRANSLATE-4459](https://jira.translate5.net/browse/TRANSLATE-4459): Client management - Improve okapi commands (and others) for single instances and for the cloud** <br>
7.21.0: CLI t5 okapi:purge command got option --server-name
Improve Client management Commands for Okapi and cloud instances

**[TRANSLATE-4010](https://jira.translate5.net/browse/TRANSLATE-4010): Okapi integration - BCONF: Add XSLT step to pipeline** <br>
Make Okapi integration more resilient regarding the usage of not supported features in the bconf


### Bugfixes
**[TRANSLATE-4545](https://jira.translate5.net/browse/TRANSLATE-4545): TM Maintenance - Scrolling problem** <br>
FIXED: new segments weren't shown into grid despite loaded

**[TRANSLATE-4544](https://jira.translate5.net/browse/TRANSLATE-4544): InstantTranslate - Tooltip over source and target language remains hanging after language change** <br>
When changing the source or target language the tooltip did remain over the select and the textfields below till the user clicks somewhere else.

**[TRANSLATE-4516](https://jira.translate5.net/browse/TRANSLATE-4516): Import/Export - Okapi CLI repair tool** <br>
Added "t5 patch:okapi146whitespace" CLI command to detect and add back missing whitespace characters caused by Okapi 1.46 segmenting issue

**[TRANSLATE-4488](https://jira.translate5.net/browse/TRANSLATE-4488): Workflows - Batch set properties - date is applied also to unselected workflow steps** <br>
Batch set properties - fix incorrect behavior when filtering by customer is applied

**[TRANSLATE-4286](https://jira.translate5.net/browse/TRANSLATE-4286): Task Management - Average processing time KPIs - add calculation for workflow steps** <br>
Average processing time KPIs: corrected UI texts and added calculation for workflow steps taking into account filters selected

**[TRANSLATE-4230](https://jira.translate5.net/browse/TRANSLATE-4230): Export - tag-check broken for excel re-import** <br>
Excel Re-Import:
- escaping fixed for unwanted < and > brackets


## [7.20.8] - 2025-03-19

### Important Notes:


### Changed
**[TRANSLATE-4536](https://jira.translate5.net/browse/TRANSLATE-4536): Import/Export - Plugin PlunetConnector JS Injection after Update to Plunet 10** <br>
TRANSLATE-4536: Plugin PlunetConnector JS Injection after Update to Plunet 10
- added header "Cross-Origin-Resource-Policy" and "Referrer-Policy" for JS injection;
- new JS selector for T5-icon clone-original;
- improved logging;
- update T5 import-worker trigger;

**[TRANSLATE-4093](https://jira.translate5.net/browse/TRANSLATE-4093): file format settings - OKAPI integration: Compatibility with 1.47, clean up Pipelines** <br>
7.20.8: Fix loosing of Json codefinder rules on Fprm upgrade
7.19.0: File Format Settings: General compatibility with Okapi 1.47, improved Pipeline handling


### Bugfixes
**[TRANSLATE-4555](https://jira.translate5.net/browse/TRANSLATE-4555): MatchAnalysis & Pretranslation - Segment can not be saved due TM usage log errors** <br>
The usage of TMs with penalties led to non savable segments in some circumstances.

**[TRANSLATE-4551](https://jira.translate5.net/browse/TRANSLATE-4551): t5memory - Segments are saved to not writable task tms** <br>
Now segments are saved only to task TMs associated to a task with writable checkbox enabled

**[TRANSLATE-4546](https://jira.translate5.net/browse/TRANSLATE-4546): GroupShare integration - GroupShare TMs can not by synchronized** <br>
GroupShare synchronisation was not working any more if some TMs have to be deleted.

**[TRANSLATE-4537](https://jira.translate5.net/browse/TRANSLATE-4537): InstantTranslate - Misleading error message when opening file translation** <br>
Choosing detect language in InstantTranslate text translation tab, then changing to file translation shows an unnecessary and misleading error message.


## [7.20.7] - 2025-03-13

### Important Notes:
 


### Changed
**[TRANSLATE-4531](https://jira.translate5.net/browse/TRANSLATE-4531): Export, Translate5 CLI - Implement a CLI task export command** <br>
A CLI task:export command was added.


### Bugfixes
**[TRANSLATE-4534](https://jira.translate5.net/browse/TRANSLATE-4534): User Management - New admin users are not editable due wrong role combination** <br>
New admin users are created with a invalid role combination and are not editable therefore.

**[TRANSLATE-4533](https://jira.translate5.net/browse/TRANSLATE-4533): job coordinator - coordinator goup dropdown and job coordinator role checkbox will dissapear after creation of job coordinator** <br>
User update: Fix roles render in User edit window

**[TRANSLATE-4532](https://jira.translate5.net/browse/TRANSLATE-4532): job coordinator - coordinator group users with additional roles will not be editable for job coordinators** <br>
User edit: Fix Coordinator permissions to edit users with additional roles provided by admin

**[TRANSLATE-4529](https://jira.translate5.net/browse/TRANSLATE-4529): LanguageResources - Language resource is not exported if it contains special characters** <br>
Fixed bug which may caused language resource assigned to a task to be not exported if its name contains some special characters

**[TRANSLATE-4527](https://jira.translate5.net/browse/TRANSLATE-4527): Task Management - Tasks overview API end point returns duplicates for tasks** <br>
Task overview: fix duplicates in task list

**[TRANSLATE-4520](https://jira.translate5.net/browse/TRANSLATE-4520): Import/Export - Type error in repetition update** <br>
Fix: Type error in repetition update fixed

**[TRANSLATE-4471](https://jira.translate5.net/browse/TRANSLATE-4471): Import/Export - Worker-queue may stuck on import due to MatchAnalysis** <br>
translate5 - 7.20.7: FIX: Import stuck was still possible with lesser probability, fixed now
translate5 - 7.20.4: FIX: additional improvements
translate5 - 7.20.3: FIX: Import may stuck due to MatchAnalysis being queued too late


## [7.20.6] - 2025-03-07

### Important Notes:
 


### Bugfixes
**[TRANSLATE-4504](https://jira.translate5.net/browse/TRANSLATE-4504): Import/Export - Task defaults are evaluated at the wrong place in import process** <br>
translate5 - 7.20.5: FIX: Event-Handling on import may leads to import-options not being processed or being processed to late
translate5 - 7.20.6: Fix for problem when plugin is not active


## [7.20.5] - 2025-03-06

### Important Notes:
 


### Changed
**[TRANSLATE-4525](https://jira.translate5.net/browse/TRANSLATE-4525): ModelFront - Disable default usage of ModelFront plug-in and mark as deprecated** <br>
Modelfront API did change, so therefore the plugin is not working anymore and is disabled now.

**[TRANSLATE-4502](https://jira.translate5.net/browse/TRANSLATE-4502): Import/Export - Xliff Import: Use resname from group tag as segment description** <br>
Xliff Import: Use resname grom group tag as sement descriptot

**[TRANSLATE-4501](https://jira.translate5.net/browse/TRANSLATE-4501): Hotfolder Import - Hotfolder: Add import folder info to error mail** <br>
Hotfolder: Add import folder info to error mail

**[TRANSLATE-4462](https://jira.translate5.net/browse/TRANSLATE-4462): LanguageResources, t5memory - Add writing taskGuid to UpdateLanguageResourcesWorker** <br>
Added task GUID to UpdateLanguageResourcesWorker scheduling, so now if task is deleted dependent UpdateLanguageResourcesWorker are also deleted


### Bugfixes
**[TRANSLATE-4526](https://jira.translate5.net/browse/TRANSLATE-4526): LanguageResources - Auto language detection in resource creation** <br>
Fix a problem when uploading tm/tmx file containing language shortcuts.

**[TRANSLATE-4517](https://jira.translate5.net/browse/TRANSLATE-4517): TM Maintenance - TM Maintenance TU count incorrect + error message** <br>
FIXED: wrong total count was shown in various states

**[TRANSLATE-4507](https://jira.translate5.net/browse/TRANSLATE-4507): TM Maintenance - Typo and column menu unneeded items** <br>
typo fixed and made sorting and grouping unused column menu items to be hidden

**[TRANSLATE-4505](https://jira.translate5.net/browse/TRANSLATE-4505): API - Job controller events are not hydrated correctly** <br>
Fix: hydrate user job controller events with entity

**[TRANSLATE-4504](https://jira.translate5.net/browse/TRANSLATE-4504): Import/Export - Task defaults are evaluated at the wrong place in import process** <br>
FIX: Event-Handling on import may leads to import-options not being processed or being processed to late

**[TRANSLATE-4503](https://jira.translate5.net/browse/TRANSLATE-4503): Workflows - Workflow: Next job in workflow has invalid status** <br>
Workflow: Add logging of meta info for edge case of workflow set next job

**[TRANSLATE-4500](https://jira.translate5.net/browse/TRANSLATE-4500): Editor general - Repetition editor: res-name is not used to look for repetitions** <br>
Repetition editor: Use res-name to look for repetitions

**[TRANSLATE-4498](https://jira.translate5.net/browse/TRANSLATE-4498): Content Protection - Conversion of TMs produces corrupt xml where html entities are present in segments** <br>
Content protection: Fix html entity handling

**[TRANSLATE-4480](https://jira.translate5.net/browse/TRANSLATE-4480): Import/Export - Match analysis worker not queued** <br>
 translate5 - 7.20.4: Fix: Queue Match analysis worker on import
 translate5 - 7.20.5: Changed another place with the same problem, and fixes needed in Terminologie handling due a follow up error.


## [7.20.4] - 2025-02-25

### Important Notes:
 


### Changed
**[TRANSLATE-4486](https://jira.translate5.net/browse/TRANSLATE-4486): TermTagger integration - Further Improvements for TermTagger being overloaded** <br>
Enhancement: Improve behaviour a TermTagger-Worker/Looper reacts on overloaded Termtaggers

**[TRANSLATE-4468](https://jira.translate5.net/browse/TRANSLATE-4468): MatchAnalysis & Pretranslation - Use TM matches prior to repetitions** <br>
XLF with given resname information: same segments are only repetitions if the given resname information is the same. If resname is different TM matches are used then.

**[TRANSLATE-4463](https://jira.translate5.net/browse/TRANSLATE-4463): Workflows - set job type "editor" as default in two places** <br>
Use job type Editor as default in job assignment form

**[TRANSLATE-3963](https://jira.translate5.net/browse/TRANSLATE-3963): Task Management - Implement CTRL-G shortcut for project / task overview** <br>
The CTRL-g shortcut is now also implemented in the task and projectoverview.


### Bugfixes
**[TRANSLATE-4495](https://jira.translate5.net/browse/TRANSLATE-4495): Hotfolder Import - Hotfolder: Proceed process folders on error in one of them** <br>
Hotfolder: If error happens on import of one of projects remaining will proceed

**[TRANSLATE-4493](https://jira.translate5.net/browse/TRANSLATE-4493): Authentication - Wrong check for password existence** <br>
Fix check for password in payload

**[TRANSLATE-4480](https://jira.translate5.net/browse/TRANSLATE-4480): Import/Export - Match analysis worker not queued** <br>
Fix: Queue Match analysis worker on import

**[TRANSLATE-4471](https://jira.translate5.net/browse/TRANSLATE-4471): Import/Export - Worker-queue may stuck on import due to MatchAnalysis** <br>
translate5 - 7.20.3: FIX: Import may stuck due to MatchAnalysis being queued too late
translate5 - 7.20.4: FIX: additional improvements

**[TRANSLATE-4467](https://jira.translate5.net/browse/TRANSLATE-4467): InstantTranslate, t5memory - Task TM is created for instant translate task** <br>
Skip creating a task TM for instant translate tasks even if there are language resources with checked "Write access by default"

**[TRANSLATE-4466](https://jira.translate5.net/browse/TRANSLATE-4466): TermPortal - Wrong browser tab title in TermPortal** <br>
FIXED: incorrect browser tab title in TermPortal's attributes management screen

**[TRANSLATE-4448](https://jira.translate5.net/browse/TRANSLATE-4448): VisualReview / VisualTranslation - Headless download does not respect proxy** <br>
FIX: Visual Download of URLs did not use configurable outboud Proxy anymore

**[TRANSLATE-4423](https://jira.translate5.net/browse/TRANSLATE-4423): InstantTranslate - Copy button in InstantTranslate produces entities** <br>
Decode html entities on copy clipboard

**[TRANSLATE-4420](https://jira.translate5.net/browse/TRANSLATE-4420): InstantTranslate - InstantTranslate: Default File-Format is not applied for File-translation bound to a certain customer** <br>
FIX: InstantTranslate file-translations did not use the default File-Format-Settings of the assigned Customer with added file-extensions

**[TRANSLATE-4413](https://jira.translate5.net/browse/TRANSLATE-4413): Okapi integration - Files with file extensions partly or fully in uppercase are not accepted** <br>
File extensions in uppercase are accepted by InstantTranslate

**[TRANSLATE-4072](https://jira.translate5.net/browse/TRANSLATE-4072): Import/Export, Workflows - notify users not working if previously unchecked in import wizard** <br>
"Notify users" button is working now if "Notify users after import" was unchecked in import wizard


## [7.20.3] - 2025-02-18

### Important Notes:
 


### Changed
**[TRANSLATE-4464](https://jira.translate5.net/browse/TRANSLATE-4464): Editor general - Make Dummy pseudo translator plugin to be activated by default** <br>
Dummy pseudo translator plugin is now activated by default


### Bugfixes
**[TRANSLATE-4472](https://jira.translate5.net/browse/TRANSLATE-4472): Editor general - UI error: loading jobs rarely reads to an error** <br>
Fix for UI error where loading of a jobs in project overview can crash the UI.

**[TRANSLATE-4471](https://jira.translate5.net/browse/TRANSLATE-4471): Import/Export - Worker-queue may stuck on import due to MatchAnalysis** <br>
FIX: Import may stuck due to MatchAnalysis being queued too late

**[TRANSLATE-4470](https://jira.translate5.net/browse/TRANSLATE-4470): Auto-QA - Exception when loading task-tbx leads to blocked task-operation** <br>
FIX: Exception in TBX-loading for a task may leads to a stuck AutoQA-operation

**[TRANSLATE-4465](https://jira.translate5.net/browse/TRANSLATE-4465): TM Maintenance - Delete all button in TM Maintenance** <br>
TM Maintenance "Delete all" UI wording changed to be more clear. Fixed behavior of Yes - No buttons in German localization. 

**[TRANSLATE-4421](https://jira.translate5.net/browse/TRANSLATE-4421): Import/Export - Quick insert sdlxliff tags do not get incremented short tag number** <br>
SDLXLIFF Import: Fix tag duplicating issue for segments with Quick insert tags


## [7.20.2] - 2025-02-13

### Important Notes:
 


### Changed
**[TRANSLATE-4454](https://jira.translate5.net/browse/TRANSLATE-4454): MatchAnalysis & Pretranslation, t5memory - Add waiting for t5memory to be available before starting match analysis** <br>
Add waiting for t5memory to become available before match analysis and pretranslation


### Bugfixes
**[TRANSLATE-4461](https://jira.translate5.net/browse/TRANSLATE-4461): job coordinator - Jobcoordinators don't see any tasks** <br>
Job Coordinator: fix project overview

**[TRANSLATE-4460](https://jira.translate5.net/browse/TRANSLATE-4460): Workflows - PM Light permissions issue** <br>
PM Light: Fix permissions issue

**[TRANSLATE-4457](https://jira.translate5.net/browse/TRANSLATE-4457): Editor general - Fatal error in TaskViewDataProvider** <br>
Fixed fatal error in TaskViewDataProvider

**[TRANSLATE-4456](https://jira.translate5.net/browse/TRANSLATE-4456): Editor general - FIX: Unbookmarking watched segments creates invalid SQL** <br>
FIX: Unbookmarking watched segments creates invalid SQL

**[TRANSLATE-4455](https://jira.translate5.net/browse/TRANSLATE-4455): Editor general, job coordinator - Position action returns different on same request** <br>
Fix: Fix blinking project overview 

**[TRANSLATE-4453](https://jira.translate5.net/browse/TRANSLATE-4453): Editor general - Filters in language resource assoc panel are not working anymore** <br>
Fixed filtering in task to language resource association panel

**[TRANSLATE-4451](https://jira.translate5.net/browse/TRANSLATE-4451): t5memory - When memory is overflown during fuzzy its name is overwritten** <br>
Fixed bug which might cause t5memory language resource to get fuzzy name in case memory is overflown during match analysis

**[TRANSLATE-4449](https://jira.translate5.net/browse/TRANSLATE-4449): API - Revert back incompatible changes** <br>
Rollback API entries type changes changes

**[TRANSLATE-4434](https://jira.translate5.net/browse/TRANSLATE-4434): InstantTranslate - Instanttranslate: Waiting error on now action** <br>
Instanttranslate: Fix stalling instant translation tasks

**[TRANSLATE-4433](https://jira.translate5.net/browse/TRANSLATE-4433): MatchAnalysis & Pretranslation - FIX: MatchAnalysis is queued with state "scheduled" for import** <br>
FIX: MatchAnalysis was queued with wrong state causing stuck imports in rare cases

**[TRANSLATE-4023](https://jira.translate5.net/browse/TRANSLATE-4023): Auto-QA - AutoQA portlet should dissappear with no active checks** <br>
7.20.2: UI Error caused by the original fix.
7.7.0: Editor's AutoQA leftside portlet is now hidden if no autoQA enabled for the task


## [7.20.1] - 2025-02-10

### Bugfixes
**[TRANSLATE-4447](https://jira.translate5.net/browse/TRANSLATE-4447): Main back-end mechanisms (Worker, Logging, etc.) - Clean up error message handling** <br>
Critical server errors won't produce errors in the UI anymore but are shown now. Getting such errors on application load redirects to the status page after some seconds if configured.

**[TRANSLATE-4446](https://jira.translate5.net/browse/TRANSLATE-4446): Task Management - JobCoordinator Task Overview SQL faulty** <br>
FIX: JobCoordinator Task Overview SQL faulty


## [7.20.0] - 2025-02-08

### Added
**[TRANSLATE-3676](https://jira.translate5.net/browse/TRANSLATE-3676): service provider, User Management, Workflows - Introduce service providers and job coordinators** <br>
Introduce Coordinator Groups.
Route `/editor/taskuserassoc` deprecated, use `/editor/task/:taskId/job` instead
Route `/editor/taskuserassoc/project` deprecated, use `editor/project/:projectId/jobs/:workflow` instead
Route `/editor/userassocdefault` deprecated, use `editor/customer/:customerId/workflow/:workflow/default-job` instead


## [7.19.0] - 2025-02-07

### Important Notes:
#### [TRANSLATE-4093](https://jira.translate5.net/browse/TRANSLATE-4093)
For the OKAPI 1.47 compatibility, all File-Format Settings will be migrated to this version. They cannot be used for older OKAPI-Versions afterwards; The Older Versions are only still in the system to support the export of existing tasks. Older OKAPI versions can only be used for Import with a pre-1.47 BCONFs in the import ZIP. For this Feature to be installed, an OKAPI 1.47 docker container must be running and the endpoint must be configured as service in the installation with the server-key "okapi-longhorn-147". If it is nt present, the update-script will stop and generate an error.


### Added
**[TRANSLATE-4425](https://jira.translate5.net/browse/TRANSLATE-4425): Editor general - Dummy Pseudo translator: New plugin for testing to be translated files** <br>
Added new plugin which purpose is to visualize which text can be translated in complext projects (documents etc.) in translate5


### Changed
**[TRANSLATE-4437](https://jira.translate5.net/browse/TRANSLATE-4437): TermTagger integration - Tweaks to use threaded termtagger** <br>
Improvement: Tweaks for the use of a threaded Termtagger in the cloud

**[TRANSLATE-4419](https://jira.translate5.net/browse/TRANSLATE-4419): textshuttle - Change TextShuttle API URL** <br>
TextShuttle api URL changed

**[TRANSLATE-4417](https://jira.translate5.net/browse/TRANSLATE-4417): TrackChanges - Add predefined languages to as target-languages deactivating TrackChanges** <br>
Enhancement: Add predefined target languages deactivating TrackChanges

**[TRANSLATE-4414](https://jira.translate5.net/browse/TRANSLATE-4414): Hotfolder Import - Hotfolder: Don't process project folders recursively** <br>
Hotfloder: Don't process project folders recursively

**[TRANSLATE-4380](https://jira.translate5.net/browse/TRANSLATE-4380): Editor general - Hide error task and project error columns by default** <br>
Events column in project and task overview is hidden by default.

**[TRANSLATE-4202](https://jira.translate5.net/browse/TRANSLATE-4202): VisualReview / VisualTranslation - Visual: Download of Websites/Webapps with Headless Browser Instead of WGET** <br>
Improvement: Websites / Webapps are now downloaded with a Headless Browser and an optional configuration

**[TRANSLATE-4093](https://jira.translate5.net/browse/TRANSLATE-4093): file format settings - OKAPI integration: Compatibility with 1.47, clean up Pipelines** <br>
File Format Settings: General compatibility with Okapi 1.47, improved Pipeline handling


### Bugfixes
**[TRANSLATE-4436](https://jira.translate5.net/browse/TRANSLATE-4436): openai - OpenAI: Service-Check does not work anymore** <br>
FIX: Service-Check for OpenAI did not work anymore

**[TRANSLATE-4427](https://jira.translate5.net/browse/TRANSLATE-4427): Import/Export - SDLXLIFF: Export segment draft state** <br>
SDLXLIFF: fix export of draft state

**[TRANSLATE-4418](https://jira.translate5.net/browse/TRANSLATE-4418): Okapi integration - Windows-based srx path within pipeline step causes error on bconf upload** <br>
Added proper handling of Windows-based srx paths within uploaded bconfs

**[TRANSLATE-4416](https://jira.translate5.net/browse/TRANSLATE-4416): Editor general, TrackChanges - Switch how differences in fuzzy matches are shown** <br>
FIXED: misleding styles for differences between segment and match

**[TRANSLATE-4299](https://jira.translate5.net/browse/TRANSLATE-4299): User Management - Client-PM assignment for task as translator does NOT work for job, where he is NOT PM** <br>
Solved in the frame of job coordinator feature


## [7.18.1] - 2025-01-28

### Changed
**[TRANSLATE-4415](https://jira.translate5.net/browse/TRANSLATE-4415): Authentication - fixes for Plugin PlunetConnector** <br>
Plugin PlunetConnector: Login does not work for users with existing (old) App token


## [7.18.0] - 2025-01-27

### Added
**[TRANSLATE-4404](https://jira.translate5.net/browse/TRANSLATE-4404): Task Management - translate5 Plunet Connector** <br>
Integrates translate5 with Plunet for project creation, user assignments to tasks, job status, workflow and transfer of files back and forth.

**[TRANSLATE-4321](https://jira.translate5.net/browse/TRANSLATE-4321): openai - Use GPT in Azure Cloud with OpenAI Plug-in** <br>
OpenAI plugin now supports Azure OpenAI cloud


### Changed
**[TRANSLATE-4375](https://jira.translate5.net/browse/TRANSLATE-4375): Workflows - Remove changes.xlf creation** <br>
h1. problem

The feature of creating changes.xlf is outdated in code (producing errors sometime, especially the differ). Also the feature is disabled by default.
h1. solution

The feature will be removed. Removing means: 
 * removing the configs related to that
 * removing the Action / Notification code creating the changes.xlf with Xliff1.2
 * Keep the Xliff2 stuff if TrackChanges based differ is used
 * Keeping the XlfConverter and the CLI itself
 * check usage of the related differs, may be removed too
 * SUMMARY TO ANSWER missing questions above: goal is to remove the non TrackChanges based differs used for above file creation. Changes.xlf in Notifications is probably nowhere used anymore

**[TRANSLATE-4077](https://jira.translate5.net/browse/TRANSLATE-4077): usability language resources, usability task overview - Possibilty to save filter sets** <br>
Added ability to save filters sets for further reuse


### Bugfixes
**[TRANSLATE-4409](https://jira.translate5.net/browse/TRANSLATE-4409): t5memory - t5memory: On TMX import process if error happens code reacts incorrectly** <br>
t5memory: fix import error handling

**[TRANSLATE-4324](https://jira.translate5.net/browse/TRANSLATE-4324): Import/Export - Self closing mrk in sdlxliff gets always same tag number** <br>
Fix for a problem where tag check will complain about duplicate tags in segment with multiple self closing mrks.


## [7.17.1] - 2025-01-24

### Changed
**[TRANSLATE-4407](https://jira.translate5.net/browse/TRANSLATE-4407): TrackChanges - Update text differ** <br>
Update text differ package

**[TRANSLATE-4393](https://jira.translate5.net/browse/TRANSLATE-4393): usability task overview - Add number of tasks affected in batch set warning** <br>
Added number of tasks affected for filter-based selection in batch set warning

**[TRANSLATE-4390](https://jira.translate5.net/browse/TRANSLATE-4390): t5memory - Change reimport segments behaviour** <br>
Automatic task to t5memory reimport now saves all segments, but not only edited by user.

**[TRANSLATE-4105](https://jira.translate5.net/browse/TRANSLATE-4105): VisualReview / VisualTranslation - FIX several smaller quirks** <br>
IMPROVEMENT Visual: Fix several smaller quirks in the reflow-detection


### Bugfixes
**[TRANSLATE-4394](https://jira.translate5.net/browse/TRANSLATE-4394): Content Protection - Fix TM Conversion** <br>
Fix html entities preserving on content protection; Suppress warnings for t5memory specific tags; Tune up TM conversion process

**[TRANSLATE-4396](https://jira.translate5.net/browse/TRANSLATE-4396): LanguageResources - Language resource import status check problem** <br>
FIXED: un-triggered import status check for added languageresources

**[TRANSLATE-4395](https://jira.translate5.net/browse/TRANSLATE-4395): TM Maintenance - Missing check for field existence in TM Maintenance** <br>
TM Maintenance: Fix PHP Warning: Undefined array key "additionalInfo"

**[TRANSLATE-4391](https://jira.translate5.net/browse/TRANSLATE-4391): t5memory - Error occures if no segments for reimport** <br>
Fixed error that was occurring if there were no segments for reimport after task workflow is ended

**[TRANSLATE-4388](https://jira.translate5.net/browse/TRANSLATE-4388): openai - OpenAI: Retrieving Terminology for OpenAI may crashes Termtagger** <br>
FIX: Retrieving segment terminology in OpenAI pretranslation may crashes termtagger

**[TRANSLATE-4387](https://jira.translate5.net/browse/TRANSLATE-4387): LanguageResources - Rights problem for language resources to customers associations** <br>
FIXED: whole app contantly reloading for Editor-only users

**[TRANSLATE-4385](https://jira.translate5.net/browse/TRANSLATE-4385): LanguageResources - DeepL plugin: Attempt to use glossary with language pair that not supports them** <br>
DeepL plugin: validate language pairs to ability to use glossaries

**[TRANSLATE-4384](https://jira.translate5.net/browse/TRANSLATE-4384): Content Protection - wrong warning with TM conversion** <br>
Content protection: adjust warning message

**[TRANSLATE-4383](https://jira.translate5.net/browse/TRANSLATE-4383): Hotfolder Import - Hotfolder will import projects from wrong folder** <br>
Hotfolder: download files from Import folder only

**[TRANSLATE-4381](https://jira.translate5.net/browse/TRANSLATE-4381): TM Maintenance - Scrolling problem** <br>
FIXED: error popping on loading 2nd page of TMMaintenance search results


## [7.17.0] - 2025-01-17

### Added
**[TRANSLATE-3952](https://jira.translate5.net/browse/TRANSLATE-3952): Import/Export - Use resname from xliff and if not set segment id from xliff in task as context for t5memory** <br>
XLF: Use resname from trans-unit attributes as segment descriptor and context for t5memory queries


### Changed
**[TRANSLATE-4377](https://jira.translate5.net/browse/TRANSLATE-4377): Import/Export - Placeables: Replaced content is not escaped leading to truncated segments** <br>
FIX: Placeables detection may leads to truncated segments

**[TRANSLATE-4367](https://jira.translate5.net/browse/TRANSLATE-4367): Editor general - Enable the rootcause feedback button for specific users** <br>
A feedback button (same system as the error logging in the UI) can be enabled for specific users so that they can send detailed informations about problems in the UI even without real error occurrence.

**[TRANSLATE-4363](https://jira.translate5.net/browse/TRANSLATE-4363): Hotfolder Import - Hotfolder: import not working** <br>
Hotfolder: Fix import

**[TRANSLATE-4355](https://jira.translate5.net/browse/TRANSLATE-4355): Task Management - Tooltips for "batch set properties"** <br>
Added tooltip and info panel for the batch set properties feature

**[TRANSLATE-4349](https://jira.translate5.net/browse/TRANSLATE-4349): t5memory - Add new error code for memory overflow** <br>
Added new error code that is handled as memory overflow

**[TRANSLATE-4340](https://jira.translate5.net/browse/TRANSLATE-4340): Import/Export, MatchAnalysis & Pretranslation - Left overs of "Define penalties for matches"** <br>
Improved sublanguages mismatch delection logic and fixed Language Resources tab in Clients overview for ClientPM-only users

**[TRANSLATE-4328](https://jira.translate5.net/browse/TRANSLATE-4328): SpellCheck (LanguageTool integration) - Introduce task level config for setting the LanguageTool config value level** <br>
Introduce a a way to pass additional configuration parameters to SpellCheck Languagetool and added the rule level parameter.


### Bugfixes
**[TRANSLATE-4379](https://jira.translate5.net/browse/TRANSLATE-4379): Hotfolder Import, TBX-Import - Allow empty TBX files and fix in ini structure** <br>
Merge-related configs in instruction.ini files are now also recognized if they're not in the root but in the custom section within that ini file. Also the import of TBX files with no terms (for example for automated processes) is now allowed.

**[TRANSLATE-4356](https://jira.translate5.net/browse/TRANSLATE-4356): Editor general - Find next prev segment in workflow calculation was done wrong on server** <br>
translate5 - 7.15.2: The prev / next segment in workflow calculation was producing wrong results.
translate5 - 7.17.0: Additional UI fixes regarding this problem

**[TRANSLATE-4298](https://jira.translate5.net/browse/TRANSLATE-4298): Auto-QA - AutoQA: Ignoring multiple errors not working** <br>
FIXED: problem in logic of spreading false positivity flag on similar qualities 

**[TRANSLATE-4294](https://jira.translate5.net/browse/TRANSLATE-4294): Task Management - Fix custom fields handling on metadata export** <br>
Fixed custom fields handling on metadata export


## [7.15.3] - 2025-01-14

### Changed
**[TRANSLATE-4368](https://jira.translate5.net/browse/TRANSLATE-4368): t5memory - Create a command for manual fixing t5memory issues** <br>
Added new temporary command for fixing t5memory issues

**[TRANSLATE-4366](https://jira.translate5.net/browse/TRANSLATE-4366): TermTagger integration - Increase TermTagger delayed waiting-time** <br>
FIX Problem with Delay-Processing: Delays have been erroneously reported as being too long ...


### Bugfixes
**[TRANSLATE-4364](https://jira.translate5.net/browse/TRANSLATE-4364): InstantTranslate - Instant-translate tasks are getting default user assignments** <br>
Fix for a problem with instant translate tasks and default user assignment.


## [7.15.2] - 2025-01-09

### Important Notes:
 


### Changed
**[TRANSLATE-4362](https://jira.translate5.net/browse/TRANSLATE-4362): TM Maintenance - Error message when deleting a segment should be changed** <br>
Error message when deleting a segment in TM Maintenace changed to be more accurate

**[TRANSLATE-4357](https://jira.translate5.net/browse/TRANSLATE-4357): t5memory - Splitted TMs: Save segments in part with lowest number and still space** <br>
Add support of block overflow error from t5memory, now memory part stays writable in case block overflow error occurs.

**[TRANSLATE-4349](https://jira.translate5.net/browse/TRANSLATE-4349): t5memory - Add new error code for memory overflow** <br>
Added new error code that is handled as memory overflow

**[TRANSLATE-4347](https://jira.translate5.net/browse/TRANSLATE-4347): t5memory - Add flushing memory if overflow error occurres** <br>
Added saving memory to the disk in case overflown error occurs

**[TRANSLATE-4328](https://jira.translate5.net/browse/TRANSLATE-4328): SpellCheck (LanguageTool integration) - Introduce task level config for setting the LanguageTool config value level** <br>
Introduce a a way to pass additional configuration parameters to SpellCheck Languagetool and added the rule level parameter.


### Bugfixes
**[TRANSLATE-4356](https://jira.translate5.net/browse/TRANSLATE-4356): Editor general - Find next prev segment in workflow calculation was done wrong on server** <br>
The prev / next segment in workflow calculation was producing wrong results.

**[TRANSLATE-4354](https://jira.translate5.net/browse/TRANSLATE-4354): Export - Transit plugin: error on export because of not matching segment it** <br>
Fix export problem in transit plugin.

**[TRANSLATE-4350](https://jira.translate5.net/browse/TRANSLATE-4350): t5memory - Wrong data sent to t5memory and sometimes re-import of failed tasks did not work** <br>
Added migration script for fixing broken segments in t5memory

**[TRANSLATE-4348](https://jira.translate5.net/browse/TRANSLATE-4348): Hotfolder Import - Wrong namespace in Hotfolder plugin.** <br>
Fix namespaces.

**[TRANSLATE-4331](https://jira.translate5.net/browse/TRANSLATE-4331): Editor general - Wrong workflow rendered in taskGrid** <br>
translate5 - 7.15.0: Fix workflow column value rendered wrong.
translate5 - 7.15.2: Wrong data used in renderer.

**[TRANSLATE-4294](https://jira.translate5.net/browse/TRANSLATE-4294): Task Management - Fix custom fields handling on metadata export** <br>
Fixed custom fields handling on metadata export


## [7.15.1] - 2024-12-31

### Important Notes:
 


### Bugfixes
**[TRANSLATE-4284](https://jira.translate5.net/browse/TRANSLATE-4284): LanguageResources, t5memory - task not saved to TM after finishing workflow due to locked task state** <br>
translate5 - 7.15.0: Task into TM reimport mechanism is changed so now it works in two steps: take a snapshot of a task and actual reimport
translate5 - 7.15.1: Migration fix


## [7.15.0] - 2024-12-27

### Important Notes:
#### [TRANSLATE-4304](https://jira.translate5.net/browse/TRANSLATE-4304)
Until now, when collecting jobs to auto-close, the task deadline date was mandatory condition even if it did not have any effect on the process. Now this condition is removed and will not matter.
 


### Added
**[TRANSLATE-4312](https://jira.translate5.net/browse/TRANSLATE-4312): InstantTranslate - Introduce model type setting for DeepL API calls** <br>
Introduce model_type setting for DeepL API calls

**[TRANSLATE-4273](https://jira.translate5.net/browse/TRANSLATE-4273): InstantTranslate - New API endpoint for synchronous file translation** <br>
Added new endpoint for synchronous file translation:
editor/instanttranslateapi/filepretranslatenow

**[TRANSLATE-4221](https://jira.translate5.net/browse/TRANSLATE-4221): Import/Export - Save analysis from xliff** <br>
- Added analysis generation out of segment matchrate from the imported segments (if enabled by Task-import specific "readImportAnalysis" config and if matchrates are detected on import)
- Added new client specific config: hideWordCount column

**[TRANSLATE-3198](https://jira.translate5.net/browse/TRANSLATE-3198): LanguageResources, Task Management - Define a penalty for matches** <br>
Added ability to define customer- and task-specific penalties for matchrates per languareresources, to be applied in general and for sublanguages mismatches

**[TRANSLATE-2971](https://jira.translate5.net/browse/TRANSLATE-2971): Task Management, Workflows - Set job deadlines for multiple projects or tasks at the same time** <br>
Added ability to set job deadlines for multiple projects or tasks at the same time


### Changed
**[TRANSLATE-4329](https://jira.translate5.net/browse/TRANSLATE-4329): t5memory - Create a command for creating language resource duplicates** <br>
Added a new command for creating Language resource duplicates 

**[TRANSLATE-4326](https://jira.translate5.net/browse/TRANSLATE-4326): VisualReview / VisualTranslation - "Go-To page" functionality for visual pages** <br>
Enhancement Visual: Improve functionality of pager for multipage-reviews, which is now a dropdown with select-by-typeing

**[TRANSLATE-4317](https://jira.translate5.net/browse/TRANSLATE-4317): InstantTranslate - SysAdmins see now InstantTranslate tasks** <br>
SysAdmins see now InstantTranslate tasks in project and task list for support reasons.

**[TRANSLATE-4307](https://jira.translate5.net/browse/TRANSLATE-4307): Configuration - Make index column editable in newly added "mapping values" rows in config** <br>
Added ability to define index(key/name) values in "Edit mapping values" modal popup windows

**[TRANSLATE-4306](https://jira.translate5.net/browse/TRANSLATE-4306): LanguageResources - Allow option strip framing tags for zipped files** <br>
The "Strip framing tags" option is now allowed for .zip files

**[TRANSLATE-4287](https://jira.translate5.net/browse/TRANSLATE-4287): Workflows - Replace whitespace and brackets in export backup filename** <br>
When creating backup zips of translate5 task whites space square and normal brackets are now also replaced in the filename to a hyphen character. Multiple hyphens are condensed to a single hyphen.

**[TRANSLATE-4281](https://jira.translate5.net/browse/TRANSLATE-4281): MatchAnalysis & Pretranslation - Pricing presets: REST API and UI fix** <br>
Adjustments for API usage.

**[TRANSLATE-4277](https://jira.translate5.net/browse/TRANSLATE-4277): Import/Export - SFTP TermImport: dirs should be kept despite files moved between them** <br>
All dirs on remote sftp directory can now be permanent, so only their contents are moved between those dirs

**[TRANSLATE-4276](https://jira.translate5.net/browse/TRANSLATE-4276): t5memory - Add a command for exporting memories** <br>
Added CLI command for exporting memories from t5memory

**[TRANSLATE-4275](https://jira.translate5.net/browse/TRANSLATE-4275): Configuration - Clickable URLs in System config** <br>
URLs in descriptions of System config were made clickable

**[TRANSLATE-4274](https://jira.translate5.net/browse/TRANSLATE-4274): InstantTranslate - InstantTranslate: speedup by resources list browser-side caching** <br>
request for available resources list is not anymore done each time source text changed

**[TRANSLATE-4269](https://jira.translate5.net/browse/TRANSLATE-4269): t5memory - Add retry if creating empty memory request failed** <br>
Fixed error when t5memory failed to create an empty memory

**[TRANSLATE-4267](https://jira.translate5.net/browse/TRANSLATE-4267): Content Protection - Fix cache in Content Protection** <br>
Change cache for Content protection rule fetching

**[TRANSLATE-4262](https://jira.translate5.net/browse/TRANSLATE-4262): Workflows - Workflow clone: allow hyphens in the technical name of the target workflow** <br>
Fixed error when hyphens ("-") were part of the technical name of the cloned workflow

**[TRANSLATE-4244](https://jira.translate5.net/browse/TRANSLATE-4244): LanguageResources - Fix reimport segments modal width** <br>
UI: Increased reimport segments modal window width

**[TRANSLATE-4133](https://jira.translate5.net/browse/TRANSLATE-4133): Hotfolder Import - Hotfolder: Notification email for failed task import** <br>
Send e-mail to PM if folder can not be processed

**[TRANSLATE-4106](https://jira.translate5.net/browse/TRANSLATE-4106): VisualReview / VisualTranslation - Further harmonize sequences of list-elements (lists / list-tables)** <br>
IMPROVEMENT Visual: Make sequences of list-elements having the same max. text-width inherited from the longest item

**[TRANSLATE-4104](https://jira.translate5.net/browse/TRANSLATE-4104): VisualReview / VisualTranslation - Reflow: DEV-App Enhancements** <br>
IMPROVEMENT Visual: Improve development-app for the Reflow

**[TRANSLATE-4102](https://jira.translate5.net/browse/TRANSLATE-4102): VisualReview / VisualTranslation - Improve detection of justified Text coming from MS Office** <br>
IMPROVEMENT Visual: Justified text (e.g. coming from MS Office formats) often was not properly detected

**[TRANSLATE-4078](https://jira.translate5.net/browse/TRANSLATE-4078): Import/Export, usability task overview - Show error and warning icon in new column in tasks and projects** <br>
New log info column is added which lists the number of the important task logs for projects and tasks.


### Bugfixes
**[TRANSLATE-4344](https://jira.translate5.net/browse/TRANSLATE-4344): MatchAnalysis & Pretranslation - Penalties: match-analysis error** <br>
Fix error when running match analyis.

**[TRANSLATE-4342](https://jira.translate5.net/browse/TRANSLATE-4342): Editor general - Segments are saved to TM with trackchanges** <br>
Fixed bug when segments were saved to TM with trackchanges during reimport

**[TRANSLATE-4334](https://jira.translate5.net/browse/TRANSLATE-4334): Import/Export - Import SDLXLIFF x-html c-type tags** <br>
SDLXLIFF: Add support for g tags with ctype "x-html-%"

**[TRANSLATE-4333](https://jira.translate5.net/browse/TRANSLATE-4333): Content Protection - Content protection produces corrupt TMX** <br>
Content protection: Fix full segment protection

**[TRANSLATE-4332](https://jira.translate5.net/browse/TRANSLATE-4332): t5memory - t5memory: memory split works wrong** <br>
t5memory: Fix memory split

**[TRANSLATE-4331](https://jira.translate5.net/browse/TRANSLATE-4331): Editor general - Wrong workflow rendered in taskGrid** <br>
Fix workflow column value rendered wrong.

**[TRANSLATE-4327](https://jira.translate5.net/browse/TRANSLATE-4327): usability task overview - Remove special workflow step filter values** <br>
Removed filtering options "No workflow", "PM check" and "Workflow finished" from the "Workflow step" drop-down in "Advanced Filters" window

**[TRANSLATE-4322](https://jira.translate5.net/browse/TRANSLATE-4322): MatchAnalysis & Pretranslation - When comparing full match timestamps exclude fuzzy TM matches** <br>
In some special cases internal fuzzy TM entries are considered as best match and therefore the segment is not pre-translated even if there is a 100% match in the normal TMs.

**[TRANSLATE-4319](https://jira.translate5.net/browse/TRANSLATE-4319): Auto-QA - AutoQA "Not-edited Fuzzy Match" does not work as it should** <br>
FIXED: gaps in logic for assign/remove of 'Unedited fuzzy match'-quality

**[TRANSLATE-4318](https://jira.translate5.net/browse/TRANSLATE-4318): GroupShare integration - GroupShare: error on empty search text in segmented search in instant-translate** <br>
Fix for an error where if segmented search in instant translate contains empty text in between.

**[TRANSLATE-4316](https://jira.translate5.net/browse/TRANSLATE-4316): Editor general, TrackChanges - MQM tag can not be deleted** <br>
Fixed trackchanges behavior for MQM tags

**[TRANSLATE-4315](https://jira.translate5.net/browse/TRANSLATE-4315): VisualReview / VisualTranslation - Task Config not respected in Visual** <br>
In the Visual the Task specific Configuration values may have not been respected during import

**[TRANSLATE-4314](https://jira.translate5.net/browse/TRANSLATE-4314): LanguageResources - DeepL glossaries not in sync** <br>
DeepL: Add logging for glossary related manipulations

**[TRANSLATE-4310](https://jira.translate5.net/browse/TRANSLATE-4310): LanguageResources - Handle HTML entities on language resources result processing** <br>
New option to encode html entities for resources which are using the html tag handler.

**[TRANSLATE-4304](https://jira.translate5.net/browse/TRANSLATE-4304): Editor general - Remove task deadline date as job autoclose condition** <br>
Task deadline date is removed as mandatory condition when collecting jobs to auto-close.

**[TRANSLATE-4303](https://jira.translate5.net/browse/TRANSLATE-4303): Hotfolder Import - across hotfolder should handle all visual file formats** <br>
Hotfolder: Import all visual files and not only pdf

**[TRANSLATE-4284](https://jira.translate5.net/browse/TRANSLATE-4284): LanguageResources, t5memory - task not saved to TM after finishing workflow due to locked task state** <br>
Task into TM reimport mechanism is changed so now it works in two steps: take a snapshot of a task and actual reimport

**[TRANSLATE-4282](https://jira.translate5.net/browse/TRANSLATE-4282): LanguageResources - Sort roles in term export to fix failing tests** <br>
Sort role attribute in tbx export is needed for test cases.

**[TRANSLATE-4279](https://jira.translate5.net/browse/TRANSLATE-4279): Editor general - UI error: Cannot read properties of undefined (reading 'getSelection')** <br>
Fix for UI error when leaving the task with save segment in process.

**[TRANSLATE-4272](https://jira.translate5.net/browse/TRANSLATE-4272): VisualReview / VisualTranslation - Add User-Agent to Visual URL-checks & WGET downloads** <br>
FIX: Add common user-agent to CURL & WGET when checking/downloading webpages

**[TRANSLATE-4271](https://jira.translate5.net/browse/TRANSLATE-4271): InstantTranslate - InstantTranslate doing nothing when t5memory URL points to non responding server** <br>
When t5memory server config points to a non reachable URL, InstantTranslate is not working properly even if there is no TM used.

**[TRANSLATE-4265](https://jira.translate5.net/browse/TRANSLATE-4265): Task Management - Task properties check-box "edit unchanged 100 % TM matches" faulty** <br>
TermCollection pre-translations can not be re-protected again after enabling edit100%matches

**[TRANSLATE-4264](https://jira.translate5.net/browse/TRANSLATE-4264): Editor general - UI error: go to task action produces error when state filter is active** <br>
Fix for UI error produced by "go to task" action. 

**[TRANSLATE-4263](https://jira.translate5.net/browse/TRANSLATE-4263): Import/Export - Self closing target in alt-trans matchrate crashes the import** <br>
Fix for crashing import when importing match-rate from alt-trans element.

**[TRANSLATE-4261](https://jira.translate5.net/browse/TRANSLATE-4261): Main back-end mechanisms (Worker, Logging, etc.) - sleep looping workers instead delay for smaller tasks** <br>
IMPROVEMENT: instead of being delayed blocked segment-loopers will be paused for smaller tasks

**[TRANSLATE-4259](https://jira.translate5.net/browse/TRANSLATE-4259): Import/Export - List only errors in Info error summary email** <br>
Error summary email on import will only send errors with log level fatal and error.

**[TRANSLATE-4258](https://jira.translate5.net/browse/TRANSLATE-4258): LanguageResources - Terminology Integration into OpenAI is incomplete** <br>
FIX: Terminology for OpenAI worked only for Batches, not for single segments

**[TRANSLATE-4253](https://jira.translate5.net/browse/TRANSLATE-4253): VisualReview / VisualTranslation - VTT import does not work via GUI** <br>
FIX: *vtt files could not be used via the GUI to create visual video-translations

**[TRANSLATE-4249](https://jira.translate5.net/browse/TRANSLATE-4249): TM Maintenance - TMMaintenance detects changes for segments with special characters** <br>
FIXED: special characters encoding by itself is not treated as segment change anymore leading to unwated segment save-request

**[TRANSLATE-4248](https://jira.translate5.net/browse/TRANSLATE-4248): TM Maintenance - TMMaintenance showing nothin when no results found for filter** <br>
FIXED: results grid header misleading behaviour when zero results found

**[TRANSLATE-4245](https://jira.translate5.net/browse/TRANSLATE-4245): Workflows - Email notifications on auto-close** <br>
When a job is auto-closed the associated users and the PM get now an e-mail notification about the auto close.

**[TRANSLATE-4224](https://jira.translate5.net/browse/TRANSLATE-4224): Import/Export - Usage of "target at import time" as source for tags: wrong evaluation of pretrans flag** <br>
Evaluate match-rate type for the column used for tag check compare.

**[TRANSLATE-4144](https://jira.translate5.net/browse/TRANSLATE-4144): Import/Export - SDLXLIFF tags imported as InternalReference tags without unique ID** <br>
SDLXLIFF: Handle multi mid tags with uuid


## [7.14.0] - 2024-11-01

### Important Notes:
 


### Changed
**[TRANSLATE-4246](https://jira.translate5.net/browse/TRANSLATE-4246): LanguageResources - Adding Terminology to OpenAI translation Requests when importing tasks or do a pretranslation in the Analysis** <br>
Improvement: OpenAI Plugin uses assigned Terminology when translating

**[TRANSLATE-4243](https://jira.translate5.net/browse/TRANSLATE-4243): t5memory - Wait until reorganization is finished in background tasks** <br>
Background running tasks now wait until t5memory reorganization is finished.

**[TRANSLATE-4240](https://jira.translate5.net/browse/TRANSLATE-4240): file format settings - Remove warning when using a custom BCONF in the zip** <br>
Remove warning when using a custom BCONF in the import-ZIP

**[TRANSLATE-4213](https://jira.translate5.net/browse/TRANSLATE-4213): Configuration - Define Callback in config client-overwritable** <br>
triggerCallbackAction URLs are configurable through the config now, with the ability to override it at the client level. Users can define or modify the callback URLs without need for manual database changes.


### Bugfixes
**[TRANSLATE-4254](https://jira.translate5.net/browse/TRANSLATE-4254): LanguageResources - Client-PM can only filebased LR-types** <br>
FIX: a client-PM could add only filebased LR-types, added non-filebased

**[TRANSLATE-4250](https://jira.translate5.net/browse/TRANSLATE-4250): Main back-end mechanisms (Worker, Logging, etc.) - Small tasks hang on import due to delayed workers with no cronjobs enabled Edit Add comment Assign More Waiting for support  Share this issue Export** <br>
FIX: A bug in the worker scheduler lead to hanging import on small tasks in conjuction with worker-delay

**[TRANSLATE-4238](https://jira.translate5.net/browse/TRANSLATE-4238): Editor general - Only my project button produces UI error when clicked from menu** <br>
Fix for UI problem when filtering out "Only my projects" from menu item in project grid.


## [7.13.0] - 2024-10-27

### Important Notes:
#### [TRANSLATE-4067](https://jira.translate5.net/browse/TRANSLATE-4067)
For tasks, that are assigned with "write" rights to a TM, if a user saves segments to the task from now on segments are not immediately saved to the TM anymore. So far this was the case and lead to unreviewed segments and segments that even were about to be changed within the current work of a single translator could already appear in pre-translations of other tasks.
This can be seen as a major bug.
Now as a new feature a task TM is introduced, that makes sure, those segments are only saved into the TM with write access for the task, when the whole workflow is finished.
So this is an important downwards incompatible change, that at the same time is a bug fix in the way of how translate5 works and therefore is rolled out to everyone.
 


### Added
**[TRANSLATE-4067](https://jira.translate5.net/browse/TRANSLATE-4067): LanguageResources, Task Management - Introduce Task TM in translate5** <br>
Introduced Task TM concept for t5memory


### Bugfixes
**[TRANSLATE-4181](https://jira.translate5.net/browse/TRANSLATE-4181): Task Management, Workflows - Add missing workflow select field  and workflow steps from all existing workflows to task overview "advanced filters"** <br>
Added filter by Workflow in task overview

**[TRANSLATE-3987](https://jira.translate5.net/browse/TRANSLATE-3987): file format settings - wrong segmentation** <br>
So far in certain cases it was segmented after a full stop (.), even if no whitespace followed. This is removed (the rule 
<rule break="yes">
<beforebreak>[\.!?…]['"\u00BB\u2019\u201D\u203A\p{Pe}\u0002]*</beforebreak>
<afterbreak>\p{Lu}[^\p{Lu}]</afterbreak>
</rule>
got removed from srx)


## [7.12.0] - 2024-10-23

### Important Notes:
 


### Changed
**[TRANSLATE-4239](https://jira.translate5.net/browse/TRANSLATE-4239): TM Maintenance - Increase request timeouts for TMMaintenance** <br>
Timeout for requests in TM Maintenance increased to 15 minutes

**[TRANSLATE-4228](https://jira.translate5.net/browse/TRANSLATE-4228): TM Maintenance - Change limit for the first request in TM Maintenance** <br>
First 20 segments are now loaded one by one via separate requests instead of via single request

**[TRANSLATE-4215](https://jira.translate5.net/browse/TRANSLATE-4215): t5memory - Implement new t5memory statuses processing** <br>
Add support for new t5memory statuses and support of requests timeout with retry

**[TRANSLATE-4136](https://jira.translate5.net/browse/TRANSLATE-4136): Hotfolder Import - Hotfolder: PM client override doesn't work** <br>
Get PM from customer default if customer provided and specific PM not provided in instructions.xml

**[TRANSLATE-4008](https://jira.translate5.net/browse/TRANSLATE-4008): Configuration - Use noreply address as default sender** <br>
Now a noreply address is used as sender in default installations instead the support address.

**[TRANSLATE-4005](https://jira.translate5.net/browse/TRANSLATE-4005): Test framework - Create enum containing all test user logins as constants** <br>
Code clean-up: replace hard coded usernames in the tests.

**[TRANSLATE-3941](https://jira.translate5.net/browse/TRANSLATE-3941): t5memory - Handle t5memory TM splitting in connection with size** <br>
Added new code to handle t5memory overflow error


### Bugfixes
**[TRANSLATE-4237](https://jira.translate5.net/browse/TRANSLATE-4237): InstantTranslate - Text translations stay visible after switch to Translate file** <br>
FIXED: text translations do not stay visible anymore when user switched to 'Translate file' mode

**[TRANSLATE-4235](https://jira.translate5.net/browse/TRANSLATE-4235): Hotfolder Import, TBX-Import - SFTP TermImport: tbx import via zip with images inside is not working** <br>
FIXED: tbx import via zip with images inside is now working via SFTP TermImport

**[TRANSLATE-4234](https://jira.translate5.net/browse/TRANSLATE-4234): MatchAnalysis & Pretranslation - MatchAnalysis may lead to hanging delayed workers** <br>
Using the match analysis after the import may lead to hanging workers in status delayed.

**[TRANSLATE-4188](https://jira.translate5.net/browse/TRANSLATE-4188): Content Protection - Content Protection for InstantTranslate** <br>
Fix content unprotect logic.

**[TRANSLATE-4187](https://jira.translate5.net/browse/TRANSLATE-4187): Editor general, Workflows - CTRL+ENTER does not correctly work in complex workflow's multiple review steps** <br>
Fix CTRL+ENTER behavior for segments editing within complex workflows: use current workflow step instead of autostates map

**[TRANSLATE-4127](https://jira.translate5.net/browse/TRANSLATE-4127): Auto-QA - RootCause: this.getView() is null** <br>
translate - 7.8.0 : added logging for further investigation of a problem with AutoQA filters
translate - 7.12.0: bug fixed

**[TRANSLATE-4112](https://jira.translate5.net/browse/TRANSLATE-4112): InstantTranslate - InstantTranslate target text should not be bold** <br>
FIXED: styles are stripped from translation result when copied to clipboard


## [7.11.3] - 2024-10-16

### Important Notes:
#### [TRANSLATE-4229](https://jira.translate5.net/browse/TRANSLATE-4229)
Please note, that before being able to use TM maintenance for a TM, the TM needs to be reorganized because of changes in its data structures. translate5 will do that automatically for a TM as soon as you start to try to use it in TM maintenance, yet with big TMs that will take some time and the UI might run into timeouts then.
You can also migrate all TMs first on the CMD to the new format by using the command line interface. Go to the document-root of your translate5 installation dir in your php-docker-container and call there:
t5 t5memory:reorganize

The command has the following parameters

--tmName=TMNAME If no UUID was given this will filter the list of all TMs if provided
--batchSize=BATCHSIZE Number of memories to reorganize at once. Works only if no UUID and tmName was given
--startFromId=STARTFROMID

The IDs of the TMs you see when showing the “id” column in the language resource management in the UI.
 


### Changed
**[TRANSLATE-4229](https://jira.translate5.net/browse/TRANSLATE-4229): TM Maintenance - Make TM Maintenance plugin to be enabled by default** <br>
TM Maintenance plugin is now enabled by default


### Bugfixes
**[TRANSLATE-4236](https://jira.translate5.net/browse/TRANSLATE-4236): MatchAnalysis & Pretranslation - Deadlocks in segment processing leads to follow up error** <br>
Fixed error about already active transactions in auto QA segment processing.

**[TRANSLATE-4225](https://jira.translate5.net/browse/TRANSLATE-4225): GroupShare integration - GroupShare TMs should not be deletable via translate5** <br>
Since the list of GroupShare TMs is synchronized from GroupShare itself, there should be no way to delete such TMs in translate5.

**[TRANSLATE-4223](https://jira.translate5.net/browse/TRANSLATE-4223): Import/Export - Fix mxliff (Phrase) internal Tags (very strange, non xliff-standard format)** <br>
Converts the mxliff custom markup({b>, {i> etc...) to ph (placeholder) tags and restore the markup on export.

**[TRANSLATE-4222](https://jira.translate5.net/browse/TRANSLATE-4222): Editor general - CTRL+f in editor should not remember last search** <br>
FIXED: search field's text is now empty on first search/replace window open, and pre-selected on further opens for easy overwriting with Ctrl+V 


## [7.11.2] - 2024-10-06

### Important Notes:
 


### Bugfixes
**[TRANSLATE-4220](https://jira.translate5.net/browse/TRANSLATE-4220): InstantTranslate - Instant translate: segmentation search does not clean the results list correctly** <br>
Fix for not correctly cleaned instant translate results blocks.


## [7.11.1] - 2024-10-04

### Important Notes:
 


## [7.11.0] - 2024-10-04

### Important Notes:
#### [TRANSLATE-4198](https://jira.translate5.net/browse/TRANSLATE-4198)
We need to make TM Maintenance available for all deployments
See https://jira.translate5.net/browse/TRANSLATE-4198 for formatted instructions.

Needed steps:
- update PHP and t5memory (t5memory tag should be :latest) container, recreate
- docker compose pull php t5memory
- docker compose up --force-recreate -d php t5memory 
- activate plugin - go to the document-root of your translate5 installation dir in your php-docker-container and call there
t5 plugin:enable TMMaintenance
- the needed access roles are added automatically to all sysadmin and admin users
- admins and PM users can set the needed roles to each user in the UIs user administration panel
- log in with such user and you are able to use TM Maintenance with that user.

Please note, that before being able to use TM maintenance for a TM, the TM needs to be reorganized because of changes in its data structures. translate5 will do that automatically for a TM as soon as you start to try to use it in TM maintenance, yet with big TMs that will take some time and the UI might run into timeouts then.
You can also migrate all TMs first on the CMD to the new format by using the command line interface. Go to the document-root of your translate5 installation dir in your php-docker-container and call there:
t5 t5memory:reorganize

The command has the following parameters

--tmName=TMNAME If no UUID was given this will filter the list of all TMs if provided
--batchSize=BATCHSIZE Number of memories to reorganize at once. Works only if no UUID and tmName was given
--startFromId=STARTFROMID

The IDs of the TMs you see when showing the “id” column in the language resource management in the UI.
 


### Changed
**[TRANSLATE-4206](https://jira.translate5.net/browse/TRANSLATE-4206): TM Maintenance - Add user name and timestamp to error modal in TMMaintenance** <br>
Added debug info to the error modal in TM Maintenance

**[TRANSLATE-4201](https://jira.translate5.net/browse/TRANSLATE-4201): InstantTranslate - InstantTranslate: If multi-segment: Highlight different resources in result** <br>
Multi-segment mode: best results from different language resources are highlighted and merged into single result block

**[TRANSLATE-4198](https://jira.translate5.net/browse/TRANSLATE-4198): t5memory - Instruction how to enable TM Maintenance** <br>
TM Maintenance is now enabled by default


### Bugfixes
**[TRANSLATE-4219](https://jira.translate5.net/browse/TRANSLATE-4219): LanguageResources - Unable to add or remove client from default read/write in language resources** <br>
Fix customer assignment meta data update

**[TRANSLATE-4216](https://jira.translate5.net/browse/TRANSLATE-4216): Import/Export - Across hotfolder: bconf causes import error** <br>
Fix bconf passing between plugins

**[TRANSLATE-4205](https://jira.translate5.net/browse/TRANSLATE-4205): Main back-end mechanisms (Worker, Logging, etc.) - Delayed worker leads to slow import for small tasks** <br>
Smaller tasks were running to long due delayed termtagger workers, this is fixed.

**[TRANSLATE-4199](https://jira.translate5.net/browse/TRANSLATE-4199): file format settings - Import of BCONFs with corrupt Extension-mapping is possible (and maybe editing also)** <br>
FIX: It was possible to import a BCONF with faulty extension-mapping (only "." as extension)

**[TRANSLATE-4194](https://jira.translate5.net/browse/TRANSLATE-4194): Configuration - make page number in system log readable** <br>
FIXED: page number was clipped if due to insufficient input field width within paging toolbar

**[TRANSLATE-4193](https://jira.translate5.net/browse/TRANSLATE-4193): OpenTM2 integration - T5Memory import memory split does not work** <br>
Fix large TMX files import into t5memory

**[TRANSLATE-4189](https://jira.translate5.net/browse/TRANSLATE-4189): Content Protection - html escaped in UI** <br>
Updated addQTip in TaskGrid.js and contentRecognition's GridController to retain linebreak tags

**[TRANSLATE-4163](https://jira.translate5.net/browse/TRANSLATE-4163): Auto-QA - Terminology panel does not show the correct terminology when using "CTRL + ENTER" to save** <br>
FIX: wrong terminology shown when segment saved with "CTRL + ENTER"

**[TRANSLATE-4056](https://jira.translate5.net/browse/TRANSLATE-4056): TermTagger integration - Delayed Workers: Improve Termtagging & Spellchecking to not stop when Containers are busy** <br>
7.10.0: Enhancement: When a single Segment have a TermTagger error in the Import, a warning is reported to the task-events instead of an exception rendering the task erroneous
7.11.0: Fix performance problem with smaller task


## [7.10.0] - 2024-09-19

### Important Notes:
 


### Changed
**[TRANSLATE-4173](https://jira.translate5.net/browse/TRANSLATE-4173): InstantTranslate - InstantTranslate: Move automatically triggered "manual translate" button on resource level** <br>
manual translation button is now shown for each resource, if it's slow

**[TRANSLATE-4149](https://jira.translate5.net/browse/TRANSLATE-4149): SpellCheck (LanguageTool integration), TermTagger integration - Segment processing may processes segments simultaneously** <br>
FIX: Auto-QA processing may had bugs processing segments simultaneously and overwriting results

**[TRANSLATE-4039](https://jira.translate5.net/browse/TRANSLATE-4039): InstantTranslate - Request assigned languageResources in InstantTranslate in the Frontend** <br>
IMPROVEMENT: InstantTranslate requests the attached Resources individually from the Frontend to bring request-times down


### Bugfixes
**[TRANSLATE-4192](https://jira.translate5.net/browse/TRANSLATE-4192): Workflows - job status "autoclose" preselected when assigning users** <br>
Fix default pre-selected job state.

**[TRANSLATE-4180](https://jira.translate5.net/browse/TRANSLATE-4180): Installation & Update - Prevent default plugin activation for updates** <br>
Since 7.8.0 default plugins were activated by default. This was also done on updates, so by purposes deactivated default plugins were reactivated automatically. This is fixed, so that default plug-ins are only activated on installations.

**[TRANSLATE-4179](https://jira.translate5.net/browse/TRANSLATE-4179): Editor general - Fix html escaping in concordance search** <br>
Remove unneeded html escaping in concordance search grid result

**[TRANSLATE-4178](https://jira.translate5.net/browse/TRANSLATE-4178): Editor general - comments to a segment starting with < will be empty** <br>
Fix saving segment comments containing special characters

**[TRANSLATE-4174](https://jira.translate5.net/browse/TRANSLATE-4174): Editor general - Language resource name wrongly escaped in Match rate grid** <br>
Fix Language resource name escaping in Match rate grid

**[TRANSLATE-4056](https://jira.translate5.net/browse/TRANSLATE-4056): TermTagger integration - Delayed Workers: Improve Termtagging & Spellchecking to not stop when Containers are busy** <br>
Enhancement: When a single Segment have a TermTagger error in the Import, a warning is reported to the task-events instead of an exception rendering the task erroneous


## [7.9.2] - 2024-09-05

### Important Notes:
 


### Changed
**[TRANSLATE-4168](https://jira.translate5.net/browse/TRANSLATE-4168): t5memory - Enable stripping framing tags by default** <br>
Config value runtimeOptions.LanguageResources.t5memory.stripFramingTagsEnabled is now 1 by default

**[TRANSLATE-4167](https://jira.translate5.net/browse/TRANSLATE-4167): t5memory, TM Maintenance - TMMaintenance search fails for big memories** <br>
Fix TM Maintenance search for big memories

**[TRANSLATE-4164](https://jira.translate5.net/browse/TRANSLATE-4164): LanguageResources - DeepL: Improve tag-repair to handle new tag-problems in DeepL** <br>
FIX: DeepL at times "clusters" all sent internal tags in the front of the segment. In these cases the automatic tag-repair now also kicks in


### Bugfixes
**[TRANSLATE-4169](https://jira.translate5.net/browse/TRANSLATE-4169): t5memory - Match results in Editor rendered in escaped format** <br>
Remove segment escaping in FE


## [7.9.1] - 2024-09-04

### Important Notes:
 


### Bugfixes
**[TRANSLATE-4162](https://jira.translate5.net/browse/TRANSLATE-4162): Editor general - Error in html escape in match grid template** <br>
Fix for UI error with wrong html escape.

**[TRANSLATE-4160](https://jira.translate5.net/browse/TRANSLATE-4160): Client management, OpenId Connect - Client pm sub roles not available in openid roles configuration** <br>
FIX: Make clientPM subroles accessible in the OpenID client configuration


## [7.9.0] - 2024-08-30

### Important Notes:
#### [TRANSLATE-4109](https://jira.translate5.net/browse/TRANSLATE-4109)
Update Visual docker containers to get that change
 


### Added
**[TRANSLATE-3938](https://jira.translate5.net/browse/TRANSLATE-3938): Import/Export - Export segments as html** <br>
Introduce HTML Task export feature


### Changed
**[TRANSLATE-4109](https://jira.translate5.net/browse/TRANSLATE-4109): VisualReview / VisualTranslation - Add PDF Version check to pdfconverter container** <br>
IMPROVEMENT Visual: warn, when imported PDF is of X-4 subtype (which frequently create problems when converting)

**[TRANSLATE-3960](https://jira.translate5.net/browse/TRANSLATE-3960): Editor general - Test PXSS in all input fields of the application** <br>
Security: fixed remaining PXSS issues by adding frontend-sanitization

**[TRANSLATE-3518](https://jira.translate5.net/browse/TRANSLATE-3518): LanguageResources - Infrastructure for using "translate5 language resources" as training resources for MT** <br>
Cross Language Resource synchronisation mechanism and abstraction layer introduced into application.
From now on we have mechanic to connect different Language Resource types (like t5memory, Term Collection, etc) for data synchronisation if it is possible


### Bugfixes
**[TRANSLATE-4161](https://jira.translate5.net/browse/TRANSLATE-4161): TM Maintenance - Segments batch deletion no longer works** <br>
Fix segments batch deletion in TM Maintenance

**[TRANSLATE-4159](https://jira.translate5.net/browse/TRANSLATE-4159): t5memory - Html entities are not escaped in TMX export** <br>
Escape tag like enties for t5memory

**[TRANSLATE-4157](https://jira.translate5.net/browse/TRANSLATE-4157): TermPortal, TM Maintenance - Uncaught TypeError: Ext.scrollbar._size is null** <br>
FIXED: problem with production builds of TermPortal and TMMaintenance

**[TRANSLATE-4152](https://jira.translate5.net/browse/TRANSLATE-4152): LanguageResources - reenable usage of sub-languages in as source of lang synch with major languages as target of lang synch** <br>
Changed language resource synchronisation makes it possible to connect source language resource with a sub-language to a target language resource with a major language

**[TRANSLATE-3452](https://jira.translate5.net/browse/TRANSLATE-3452): Auto-QA - Automatic tag correction completes to many tags on Excel re-import** <br>
Excel Re-import: taglike placeholders are now escaped to prevent errors in the UI

**[TRANSLATE-3079](https://jira.translate5.net/browse/TRANSLATE-3079): Editor general, Security Related - Self-XSS is still possible** <br>
Security: fixed PXSS issuesin grids in the frontend


## [7.8.2] - 2024-08-23

### Important Notes:
 


### Added
**[TRANSLATE-4132](https://jira.translate5.net/browse/TRANSLATE-4132): Main back-end mechanisms (Worker, Logging, etc.) - Auto-close jobs by task deadline** <br>
 translate5 - 7.8.0: New date field project deadline date available for task.
 translate5 - 7.8.2: Auto-close jobs can be turned on and off by config. By default it is off.


## [7.8.1] - 2024-08-22

### Important Notes:
#### [TRANSLATE-4151](https://jira.translate5.net/browse/TRANSLATE-4151)
IMPORTANT: Deprecated target languages "en" and "pt" in DeepL language-resources were converted to "en-GB" and "pt-PT". In case other variants are wanted, please create a new resource or contact our support to change it in the database.

#### [TRANSLATE-4109](https://jira.translate5.net/browse/TRANSLATE-4109)
Update Visual docker containers to get that change
 


### Changed
**[TRANSLATE-4109](https://jira.translate5.net/browse/TRANSLATE-4109): VisualReview / VisualTranslation - Add PDF Version check to pdfconverter container** <br>
IMPROVEMENT Visual: warn, when imported PDF is of X-4 subtype (which frequently create problems when converting)


### Bugfixes
**[TRANSLATE-4158](https://jira.translate5.net/browse/TRANSLATE-4158): LanguageResources - Add explanation text in empty language resource sync window** <br>
Add explanation text for empty language resource sync window

**[TRANSLATE-4154](https://jira.translate5.net/browse/TRANSLATE-4154): InstantTranslate - Instant translate produces error for user with no assigned customers** <br>
FIX: instant translate crashes when accessed by user with no assigned customers

**[TRANSLATE-4153](https://jira.translate5.net/browse/TRANSLATE-4153): Editor general - Bookmark filter in editor does not work** <br>
FIXED: bookmark filter is now working again

**[TRANSLATE-4151](https://jira.translate5.net/browse/TRANSLATE-4151): LanguageResources - Use EN-GB instead of simple EN and PT as target for DeepL resources** <br>
For DeepL language resources target languages "en" and "pt" changed to "en-GB" and "pt-PT" respectively.

**[TRANSLATE-4118](https://jira.translate5.net/browse/TRANSLATE-4118): TermPortal - Search results scrolling problem in Firefox** <br>
translate5 - 7.8.0: FIXED: scrollbar not available for search results grid in Firefox
translate5 - 7.8.1: Fix for UI error in instant-translate


## [7.8.0] - 2024-08-20

### Important Notes:
#### [TRANSLATE-2270](https://jira.translate5.net/browse/TRANSLATE-2270)
To make plugin work properly it is needed to add an alias in apache config inside the PHP container:
edit /etc/apache2/sites-enabled/translate5.conf and add the following line
Alias /editor/plugins/resources/TMMaintenance/ext /var/www/translate5/application/modules/editor/Plugins/TMMaintenance/public/resources/ext
 


### Added
**[TRANSLATE-4132](https://jira.translate5.net/browse/TRANSLATE-4132): Main back-end mechanisms (Worker, Logging, etc.) - Auto-close jobs by task deadline** <br>
New date field project deadline date available for task.

**[TRANSLATE-3898](https://jira.translate5.net/browse/TRANSLATE-3898): LanguageResources - Change tmx import to be able to use html multipart fileupload** <br>
Change TMX import to be able to use multipart file-upload

**[TRANSLATE-2270](https://jira.translate5.net/browse/TRANSLATE-2270): LanguageResources - Translation Memory Maintenance** <br>
translate5 - 7.7.0 : New plugin TMMaintenance for managing segments in t5memory
translate5 - 7.8.0 : Improved UI error handling and display


### Changed
**[TRANSLATE-3518](https://jira.translate5.net/browse/TRANSLATE-3518): LanguageResources - Infrastructure for using "translate5 language resources" as training resources for MT** <br>
Cross Language Resource synchronisation mechanism and abstraction layer introduced into application.
From now on we have mechanic to connect different Language Resource types (like t5memory, Term Collection, etc) for data synchronisation if it is possible

**[TRANSLATE-4137](https://jira.translate5.net/browse/TRANSLATE-4137): t5memory, Translate5 CLI - Improve t5memory reorganize command** <br>
Added capability to process language resources in batches to t5memory:reorganize command

**[TRANSLATE-4135](https://jira.translate5.net/browse/TRANSLATE-4135): TM Maintenance - TMMaintenance: segments loading usability** <br>
Added 'Loading...'-row to the bottom of the results grid and amended grid title so loading progress is shown

**[TRANSLATE-4123](https://jira.translate5.net/browse/TRANSLATE-4123): ConnectWorldserver - Plugin ConnectWorldserver: add reviewer to entry in task-history** <br>
Sample:
assigned person(s):
- User1 MittagQI [User1@translate5.net] (reviewing: finished)
- User2 MittagQI [User2@translate5.net] (reviewing: finished)

**[TRANSLATE-4094](https://jira.translate5.net/browse/TRANSLATE-4094): VisualReview / VisualTranslation - Use VTT files for Video Imports** <br>
Visual: Enable the import of .vtt-files as workfile for a video-based visual

**[TRANSLATE-4062](https://jira.translate5.net/browse/TRANSLATE-4062): Workflows - Add archive config to use import date instead task modified date** <br>
translate5 - 7.7.0: Extend task archiving functionality to filter for created timestamp also, instead only modified timestamp. Configurable in Workflow configuration.
translate5 - 7.8.0: add ftps support

**[TRANSLATE-4057](https://jira.translate5.net/browse/TRANSLATE-4057): Auto-QA - Wrong error count in autoQA after collapsing and re-expanding autoQA panel** <br>
Qualities filter type is now preserved on collapse/expand of filter panel

**[TRANSLATE-4022](https://jira.translate5.net/browse/TRANSLATE-4022): Auto-QA, SNC - SNC: add new error previously unknown to translate5** <br>
"(Possibly erroneous) separator from SRC found unchanged in TRG" reported by SNC-lib is now added to the list of known by Translate5 and is now counted as AutoQA-quality under Numbers category group

**[TRANSLATE-3936](https://jira.translate5.net/browse/TRANSLATE-3936): Editor general - Ensure that default plug-ins without config produce no errors** <br>
Ensure that plug-ins enabled by default are not producing errors when no configuration is given

**[TRANSLATE-3883](https://jira.translate5.net/browse/TRANSLATE-3883): Import/Export - Make TMX export run as stream** <br>
Fix issues with export of large TMs


### Bugfixes
**[TRANSLATE-4150](https://jira.translate5.net/browse/TRANSLATE-4150): Installation & Update - General error: 1270 Illegal mix of collations** <br>
Fixing an older DB change file not compatible to latest DB system

**[TRANSLATE-4147](https://jira.translate5.net/browse/TRANSLATE-4147): Content Protection - Content protection: Tag alike render, meta-info in tag** <br>
Fix render of tag like protected entities
Store meta info into tag itself for state independency.

**[TRANSLATE-4146](https://jira.translate5.net/browse/TRANSLATE-4146): t5memory, TM Maintenance - Special characters are not treated properly in TM Maintenance** <br>
Fixed special characters processing in search fields and in editor

**[TRANSLATE-4145](https://jira.translate5.net/browse/TRANSLATE-4145): InstantTranslate - Enable aborting InstantTranslate Requests independently from maxRequestDuration** <br>
Min time a ranslation-request can be aboted to trigger the next one is now independant from maxRequestDuration

**[TRANSLATE-4143](https://jira.translate5.net/browse/TRANSLATE-4143): Auto-QA - AutoQA Filter is not correctly updated when segment-interdependent qualities change** <br>
Fix AutoQA filter-panel is not updated when certain segment qualities change

**[TRANSLATE-4140](https://jira.translate5.net/browse/TRANSLATE-4140): t5memory, TM Maintenance - Reorganize is triggered when memory not loaded to RAM** <br>
Fixed triggering reorganization on the memory which is not loaded into RAM yet

**[TRANSLATE-4139](https://jira.translate5.net/browse/TRANSLATE-4139): t5memory - wrong timestamp in matches saved with option "time of segment saving"** <br>
Fix segment timestamp when reimporting task to TM and "Time of segment saving" is chosen as an option

**[TRANSLATE-4131](https://jira.translate5.net/browse/TRANSLATE-4131): LanguageResources - Language resource data is not updated when edit form is opened** <br>
Fix bug when language resource becomes not editable

**[TRANSLATE-4127](https://jira.translate5.net/browse/TRANSLATE-4127): Auto-QA - RootCause: this.getView() is null** <br>
translate - 7.8.0 : added logging for further investigation of a problem with AutoQA filters

**[TRANSLATE-4122](https://jira.translate5.net/browse/TRANSLATE-4122): Import/Export - Import wizard default assignment: source language not selectable** <br>
Fix for a problem where target language is not selectable in the user assignment panel in the import wizard.

**[TRANSLATE-4120](https://jira.translate5.net/browse/TRANSLATE-4120): Content Protection - improve content protection rules float generic comma and float generic dot** <br>
Content protection for floats and integers will try to protect + and - sign before number as default behaviour.

**[TRANSLATE-4118](https://jira.translate5.net/browse/TRANSLATE-4118): TermPortal - Search results scrolling problem in Firefox** <br>
FIXED: scrollbar not available for search results grid in Firefox

**[TRANSLATE-4117](https://jira.translate5.net/browse/TRANSLATE-4117): MatchAnalysis & Pretranslation - Race condition in Segment Processing functionality** <br>
Fix race condition in segment processing

**[TRANSLATE-4083](https://jira.translate5.net/browse/TRANSLATE-4083): Content Protection - Content Protection: Rule not working** <br>
Fixed tag attribute parsing in XmlParser.

**[TRANSLATE-4082](https://jira.translate5.net/browse/TRANSLATE-4082): Content Protection - Content Protection: duplicate key error and priority value not taken over** <br>
Fix issue with Content protection rule creation.
Change the way validation error delivered to end user.

**[TRANSLATE-4063](https://jira.translate5.net/browse/TRANSLATE-4063): Editor general - UI error in pricing pre-set grid** <br>
FIXED: error popping due to incorrect tooltip render for checkbox-column in pricing preset grid

**[TRANSLATE-4051](https://jira.translate5.net/browse/TRANSLATE-4051): InstantTranslate - Instant translate help window does not remember close state** <br>
Fix for a problem where the visibility state of help button in Instant-Translate  is not remembered.

**[TRANSLATE-4050](https://jira.translate5.net/browse/TRANSLATE-4050): TermTagger integration - correct target term not recognized** <br>
FIXED: several problems and logic gaps with terminology recognition

**[TRANSLATE-4019](https://jira.translate5.net/browse/TRANSLATE-4019): Editor general - Error in UI filters** <br>
Fix error when using string filters with special characters in grids.

**[TRANSLATE-3946](https://jira.translate5.net/browse/TRANSLATE-3946): Repetition editor - Repetition's first occurrence should keep its initial match rate** <br>
First occurrence of repetition is now kept untouched, while others are set 102 or higher

**[TRANSLATE-3899](https://jira.translate5.net/browse/TRANSLATE-3899): LanguageResources - Overwritten DeepL API key produces error with related Term Collection** <br>
 DeepL API key provided on customer lvl now applied as for DeepL Language Resource as to Term Collection related to it

**[TRANSLATE-3602](https://jira.translate5.net/browse/TRANSLATE-3602): Globalese integration - CSRF-protection causes Globalese plug-in to fail** <br>
Fixed Plugin auth handling


## [7.7.0] - 2024-07-31

### Important Notes:
#### [TRANSLATE-4029](https://jira.translate5.net/browse/TRANSLATE-4029)
added theme-name as CSS-class inside editor body to be more flexible in client-specific skins.

#### [TRANSLATE-2270](https://jira.translate5.net/browse/TRANSLATE-2270)
To make plugin work properly it is needed to add an alias in apache config inside the PHP container:
edit /etc/apache2/sites-enabled/translate5.conf and add the following line
Alias /editor/plugins/resources/TMMaintenance/ext /var/www/translate5/application/modules/editor/Plugins/TMMaintenance/public/resources/ext
 


### Added
**[TRANSLATE-2270](https://jira.translate5.net/browse/TRANSLATE-2270): LanguageResources - Translation Memory Maintenance** <br>
New plugin TMMaintenance for managing segments in t5memory


### Changed
**[TRANSLATE-4092](https://jira.translate5.net/browse/TRANSLATE-4092): Translate5 CLI - CLI tool for testing SFTP and task archiving config** <br>
Implement filesystem:external:check and task:archive commands for testing and manual usage of external file systems and the task archiving stuff.

**[TRANSLATE-4079](https://jira.translate5.net/browse/TRANSLATE-4079): LanguageResources - Only one request per concordance search** <br>
TM-records are now loaded one-by-one until 20 loaded or nothing left

**[TRANSLATE-4069](https://jira.translate5.net/browse/TRANSLATE-4069): t5memory - Add comparing sent and received data during update request to t5memory** <br>
translate5 - 7.6.6: When updating the segment it is now checked if the received data equals what we expect
translate5 - 7.7.0: Disable t5memory data check because of to many logs

**[TRANSLATE-4065](https://jira.translate5.net/browse/TRANSLATE-4065): MatchAnalysis & Pretranslation - Use empty TM for internal fuzzy** <br>
translate5 - 7.6.6: Use empty TM to save internal fuzzy results instead cloning the current one
translate5 - 7.7.0: Improve logging for removed memory.

**[TRANSLATE-4062](https://jira.translate5.net/browse/TRANSLATE-4062): Workflows - Add archive config to use import date instead task modified date** <br>
Extend task archiving functionality to filter for created timestamp also, instead only modified timestamp. Configurable in Workflow configuration.

**[TRANSLATE-4011](https://jira.translate5.net/browse/TRANSLATE-4011): Export - Plugin ConnectWorldserver: no state error on task export for re-transfer to Worldserver** <br>
task is not set to state error on export


### Bugfixes
**[TRANSLATE-4115](https://jira.translate5.net/browse/TRANSLATE-4115): InstantTranslate - InstantTranslate: switch to manual-mode only if several requests took too long** <br>
FIX: InstantTranslate now switches to manual-mode (not "instant" anymore) only when several requests in a row took longer than the configured threshold




**[TRANSLATE-4113](https://jira.translate5.net/browse/TRANSLATE-4113): Editor general - Improve Logging of Invalid Markup for Sanitization** <br>
FIX: Improved logging of invalid markup sent from segment editing - not leading to security error anymore

**[TRANSLATE-4097](https://jira.translate5.net/browse/TRANSLATE-4097): Editor general - RootCause: response.getAllResponseHeaders is not a function** <br>
FIXED: fixed problem popping when maintenance mode is going to be enabled

**[TRANSLATE-4095](https://jira.translate5.net/browse/TRANSLATE-4095): Main back-end mechanisms (Worker, Logging, etc.) - Log cron job calls and add system check** <br>
Add log entries for each cron job call and a check to the system check if crons are triggered or not.

**[TRANSLATE-4088](https://jira.translate5.net/browse/TRANSLATE-4088): Configuration - In-Context fonts - search by task name throws error** <br>
FIX: searching in In-Context fonts may lead to exception

**[TRANSLATE-4086](https://jira.translate5.net/browse/TRANSLATE-4086): OpenId Connect - OpenID connect: wrong error handling with empty user info** <br>
Error handling fix in OpenID connect

**[TRANSLATE-4084](https://jira.translate5.net/browse/TRANSLATE-4084): Editor general - Change level of branding config** <br>
Branding config can be adjusted via the UI.

**[TRANSLATE-4080](https://jira.translate5.net/browse/TRANSLATE-4080): Okapi integration - FIX: Okapi fails exporting custom subfilters** <br>
FIX: OKAPI failed to export Files processed with a Filter using a customized Subfilter. This is only a temporary fix until the issue is solved within OKAPI

**[TRANSLATE-4074](https://jira.translate5.net/browse/TRANSLATE-4074): VisualReview / VisualTranslation - Visual does not reflect Pivot language in case target segments are empty** <br>
FIX: Visual did not show pivot language in case the target segments were empty

**[TRANSLATE-4066](https://jira.translate5.net/browse/TRANSLATE-4066): t5memory - Change save2disk behavior when reimporting task to t5memory** <br>
TM is now flushed to disk only when reimport is finished

**[TRANSLATE-4048](https://jira.translate5.net/browse/TRANSLATE-4048): LanguageResources - It is possible to create language resource for down server** <br>
It is now not possible to create a Language resource when the corresponding server is unreachable

**[TRANSLATE-4029](https://jira.translate5.net/browse/TRANSLATE-4029): Editor general - Customer specific theme overwrite is not working** <br>
Theme name as CSS class in body tag.

**[TRANSLATE-4024](https://jira.translate5.net/browse/TRANSLATE-4024): Configuration - Missing config-type** <br>
If the type of a certain config can not be detected, "string" will be set as default.

**[TRANSLATE-4023](https://jira.translate5.net/browse/TRANSLATE-4023): Auto-QA - AutoQA portlet should dissappear with no active checks** <br>
Editor's AutoQA leftside portlet is now hidden if no autoQA enabled for the task

**[TRANSLATE-4020](https://jira.translate5.net/browse/TRANSLATE-4020): VisualReview / VisualTranslation - PDF converter fails to cleanup JOB and thus does not respond with a proper log** <br>
FIX visual: pdf converter did not write a proper log & failed to clean up the workfiles in the converter container


## [7.6.6] - 2024-07-11

### Important Notes:
#### [TRANSLATE-4053](https://jira.translate5.net/browse/TRANSLATE-4053)
Strict escaping of all XML-based Imports is now the default. This also means, that exports are strictly escaped!
 


### Added
**[TRANSLATE-3850](https://jira.translate5.net/browse/TRANSLATE-3850): OpenId Connect - SSO via OpenID: Define if IDP should be able to remove rights** <br>
translate5 - 7.6.6: Customer will be updated or not based on this config
translate5 - 7.6.0: New client flag added for OpenId configured IDP. It can enable or disable updating of user roles, gender and locale from the IDP user claims.

**[TRANSLATE-3494](https://jira.translate5.net/browse/TRANSLATE-3494): TermPortal - Check for duplicates in same language when saving new term** <br>
Confirmation prompt is now shown on attempt to add a target term (via text selection within opened segment editor) that already exists in the destination TermCollection


### Changed
**[TRANSLATE-4070](https://jira.translate5.net/browse/TRANSLATE-4070): ConnectWorldserver - Plugin Connect WorldServer: disable TM-Update on re-import** <br>
Worldserver TM will not be updated on tasks re-import.

**[TRANSLATE-4069](https://jira.translate5.net/browse/TRANSLATE-4069): t5memory - Add comparing sent and received data during update request to t5memory** <br>
When updating the segment it is now checked if the received data equals what we expect

**[TRANSLATE-4065](https://jira.translate5.net/browse/TRANSLATE-4065): MatchAnalysis & Pretranslation - Use empty TM for internal fuzzy** <br>
Use empty TM to save internal fuzzy results instead cloning the current one


**[TRANSLATE-3975](https://jira.translate5.net/browse/TRANSLATE-3975): t5memory - Improve concordance search tags recognition** <br>
Tags recognition in concordance search panel changed to reflect actual tags ordering


### Bugfixes
**[TRANSLATE-4059](https://jira.translate5.net/browse/TRANSLATE-4059): Editor general - Remove character duplicates from special characters** <br>
Fixes duplicate buttons in special character list.

**[TRANSLATE-4055](https://jira.translate5.net/browse/TRANSLATE-4055): LanguageResources - OpenAI Plugin: Exception not reported to the Frontend** <br>
FIX: Errors in TMs may not be reported to the Frontend when used within OpenAI training

**[TRANSLATE-4053](https://jira.translate5.net/browse/TRANSLATE-4053): Import/Export - Switch to strict escaping for XML formats** <br>
Switch to strict escaping for all XML-based import formats (XLF, XLIFF, SDLXLIFF). This can be turned off by configuration if neccessary. Strict escaping means, that ">" generally is escaped in any textual content.

**[TRANSLATE-4047](https://jira.translate5.net/browse/TRANSLATE-4047): Editor general - Stored SegmentGrid sort on sourceEdit column leads to errors in task without editable source** <br>
Fix problem where filtering and sorting with invalid column names leads to UI error.

**[TRANSLATE-4044](https://jira.translate5.net/browse/TRANSLATE-4044): Import/Export - typo in error message for file upload** <br>
FIXED: small typo in VisualReview file upload error message

**[TRANSLATE-4034](https://jira.translate5.net/browse/TRANSLATE-4034): VisualReview / VisualTranslation - Improve visual symlink creation for very rare cases of parallel access** <br>
Suppress error-msg for visual symlink creation in the very rare case of paralell access

**[TRANSLATE-3997](https://jira.translate5.net/browse/TRANSLATE-3997): file format settings - segmentation improvements in default srx** <br>
FIX: File Format Settings: Rule to break after a Colon followed by a Uppercase word worked only in German in the translate5 default SRX

**[TRANSLATE-3991](https://jira.translate5.net/browse/TRANSLATE-3991): Task Management - FIX Table Archiever, FIX worker-trigger "Process" for Tests and reduce warnings** <br>
FIX: Table Archiever may ran into errors when plugins not installed/active

**[TRANSLATE-3720](https://jira.translate5.net/browse/TRANSLATE-3720): TermPortal, usability termportal - Enhance termportal attribute display usability** <br>
Improve term portal UI for attribute

**[TRANSLATE-2979](https://jira.translate5.net/browse/TRANSLATE-2979): LanguageResources - Concordance search highlighting may destroy rendered tags.** <br>
FIX When using the concordance search the content of tags can also be searched - not leading to defect tags in the rendered output anymore.


## [7.6.5] - 2024-07-02

### Important Notes:
 


### Added
**[TRANSLATE-3593](https://jira.translate5.net/browse/TRANSLATE-3593): Auto-QA, TermTagger integration - Split 'Terminology > Not found in target' AutoQA-category into 4 categories** <br>
translate5 - 7.4.0: 'Terminology > Not found in target' quality is now split into 4 sub-categories
translate5 - 7.6.5:  Additional improvements 


### Changed
**[TRANSLATE-4037](https://jira.translate5.net/browse/TRANSLATE-4037): LanguageResources, t5memory - On resaving segments to TM: Log segmentnumber in task** <br>
On reimporting segments to the t5memory failed segment ids are now added to the log record.

**[TRANSLATE-4035](https://jira.translate5.net/browse/TRANSLATE-4035): ConnectWorldserver - Plugin ConnectWorldserver: Cache for expensive function getAllUsers()** <br>
To speed things up, the result of a once loaded list is cached inside Translate5. Default timeout for this cache is 1 hour (60 minutes) and is be configurable by a Translate5 config.

!!! a once given timeout can not be shortend. This means: if cache is stored with timeout 60 it will be used for 60 minutes. !!!

**[TRANSLATE-4033](https://jira.translate5.net/browse/TRANSLATE-4033): InstantTranslate - InstantTranslate:TM minimum match rate overwritable on client level** <br>
Enables clients overwrite for match.rate border config in instant translate.

**[TRANSLATE-4027](https://jira.translate5.net/browse/TRANSLATE-4027): Auto-QA, TermTagger integration - Restore client-side termtagging for old tasks** <br>
TermTagging ability on client-side is now restored in order to be able to work with old tasks and to provide some transition period of time needed for the end users

**[TRANSLATE-3995](https://jira.translate5.net/browse/TRANSLATE-3995): file format settings - Remove not so useful rule from t5 default SRX** <br>
Enhancement: Remove Rule from t5 default file-format settings that tried to segment malformed sentences "A sentence.The next sentence." but did more harm than good


### Bugfixes
**[TRANSLATE-4049](https://jira.translate5.net/browse/TRANSLATE-4049): Export - Html entities not escaped on sdlxliff export** <br>
Fix: Escape html entities on sdlxliff export

**[TRANSLATE-4038](https://jira.translate5.net/browse/TRANSLATE-4038): InstantTranslate - HOTFIX: InstantTranslate GUI may leads to request-buildup on the backend** <br>
FIX: InstantTranslate may cause request-buildups in the backend degrading performance significantly. The fix changes the way InstantTranslate works:
* An instant translation request is only sent after the request before returned.
* If the system is too slow for "instant" translation (or too many Languageresources are assigned to the current customer) Instant translate will switch back to manual mode with a "translate" button

**[TRANSLATE-4021](https://jira.translate5.net/browse/TRANSLATE-4021): VisualReview / VisualTranslation - Visual does not reflect changes in the WYSIWYG with freshly imported translation tasks** <br>
FIX: Visual does not reflect changes in the WYSIWYG with freshly imported translation tasks

**[TRANSLATE-3971](https://jira.translate5.net/browse/TRANSLATE-3971): Import/Export - SDLXLIFF internal tags with "textual" IDs** <br>
SDLXLIFF: Fixed processing of format tags from QuickInsertsList

**[TRANSLATE-3714](https://jira.translate5.net/browse/TRANSLATE-3714): Editor general, usability editor - Summarize diffs in fuzzy match results** <br>
FIXED: problem with diff appearance in fuzzy match panel


## [7.6.4] - 2024-06-19

### Important Notes:
 


### Changed
**[TRANSLATE-4015](https://jira.translate5.net/browse/TRANSLATE-4015): Export - Error on export of SDLXLIFF with inserted tag** <br>
Fix: SDLXLIFF track-changes export of inserted tag

**[TRANSLATE-4003](https://jira.translate5.net/browse/TRANSLATE-4003): Okapi integration - Okapi server config only on system level** <br>
The Okapi server config is changed to system level, so that it can only be changed via CLI interface and not anymore over the UI config.


### Bugfixes
**[TRANSLATE-4012](https://jira.translate5.net/browse/TRANSLATE-4012): Editor general - RootCause: Cannot read properties of undefined (reading 'replace')** <br>
translate-7.6.4: Implement logging to better trace this problem.

**[TRANSLATE-4004](https://jira.translate5.net/browse/TRANSLATE-4004): Installation & Update - switching http https context on using sessionTokens** <br>
When accessing /editor instead /editor/ a redirect to http was made also in https context which might break translate5 integration scenarios 

**[TRANSLATE-4001](https://jira.translate5.net/browse/TRANSLATE-4001): Workflows - ArchiveTaskActions may be stuck on old tasks and loose data** <br>
ArchiveTaskActions does not archive tasks if there are old tasks in state error and workflowstep filter is used.

**[TRANSLATE-3999](https://jira.translate5.net/browse/TRANSLATE-3999): Auto-QA - Line length evaluation in Length check fires warnings** <br>
Fix: Line length evaluation in Length check fires warnings

**[TRANSLATE-3968](https://jira.translate5.net/browse/TRANSLATE-3968): API, Authentication - Internal API not usable with application tokens** <br>
7.6.4: Fix for sessions created via API token
7.6.2: Functionality which is using the Internal API is not usable with application tokens.

**[TRANSLATE-3924](https://jira.translate5.net/browse/TRANSLATE-3924): TermPortal - TermTranslation terms do not appear in TermCollection** <br>
FIXED: problem with reimport translated term back to termcollection


## [7.6.3] - 2024-06-10

### Important Notes:
 


### Added
**[TRANSLATE-4000](https://jira.translate5.net/browse/TRANSLATE-4000): Editor general - Simple json editor for UI configs** <br>
New simple json editor in the UI for map configs.


### Changed
**[TRANSLATE-3923](https://jira.translate5.net/browse/TRANSLATE-3923): Auto-QA - "Not found in target" category according to target term** <br>
translate5 - 7.5.0: Quality errors in 'Not found in target' category group now count cases when best possible translations of source terms are not found in segment target
translate5 - 7.6.3: Improve tests


### Bugfixes
**[TRANSLATE-3998](https://jira.translate5.net/browse/TRANSLATE-3998): Export - Wrong date values in excel export** <br>
Fixed wrong dates in excel export when the date time is 00:00:00

**[TRANSLATE-2500](https://jira.translate5.net/browse/TRANSLATE-2500): Main back-end mechanisms (Worker, Logging, etc.) - Worker Architecture: Solving Problems with Deadlocks and related Locking/Mutex Quirks** <br>
5.2.2 Improved the internal worker handling regarding DB dead locks and a small opportunity that workers run twice.
7.5.0 Improved the setRunning condition to reduce duplicated worker runs
7.6.3 Improved worker queue for large project imports



## [7.6.2] - 2024-06-07

### Important Notes:
#### [TRANSLATE-3983](https://jira.translate5.net/browse/TRANSLATE-3983)
The workers are now called as individual process instead http requests by default.
 


### Changed
**[TRANSLATE-3985](https://jira.translate5.net/browse/TRANSLATE-3985): t5memory - Add check for language resource status before migration** <br>
Added checking language resource status before starting migration.

**[TRANSLATE-3983](https://jira.translate5.net/browse/TRANSLATE-3983): Main back-end mechanisms (Worker, Logging, etc.) - Use process based workers by default** <br>
The config runtimeOptions.worker.triggerType is changed now from http to process by default.

**[TRANSLATE-3981](https://jira.translate5.net/browse/TRANSLATE-3981): Installation & Update - Installation is not working anymore** <br>
FIXED: problem with installation

**[TRANSLATE-3978](https://jira.translate5.net/browse/TRANSLATE-3978): InstantTranslate - Change font in InstantTranslate help window** <br>
Set up font name, size and color in InstanstTranslate and TermPortal help windows


### Bugfixes
**[TRANSLATE-3993](https://jira.translate5.net/browse/TRANSLATE-3993): Main back-end mechanisms (Worker, Logging, etc.) - Final task import workers are initialized with the wrong status** <br>
In seldom circumstances the import produces tasks with no segments imported due wrong order called workers.

**[TRANSLATE-3992](https://jira.translate5.net/browse/TRANSLATE-3992): Test framework - wait for worker instead task status** <br>
Improvements Test-API: functionality to wait for workers to be finished

**[TRANSLATE-3989](https://jira.translate5.net/browse/TRANSLATE-3989): MatchAnalysis & Pretranslation - OpenAI: Non-trained Models cannot be used for batch-translation** <br>
FIX: Non-trained OpenAI Models failed when used for batch-translation (task-import)

**[TRANSLATE-3988](https://jira.translate5.net/browse/TRANSLATE-3988): TrackChanges - UI Crash on opening or saving a segment with track changes** <br>
Some weird cascading track-changes tags lead to a crash of the segment editor on startup / segment save.

**[TRANSLATE-3986](https://jira.translate5.net/browse/TRANSLATE-3986): Import/Export - Export not possible when okapi import had errors** <br>
Fix an issue which prevents task export when some files of the task could not be imported with Okapi.

**[TRANSLATE-3982](https://jira.translate5.net/browse/TRANSLATE-3982): Editor general - Transtilde may seep into internal tags** <br>
FIX: Special string may ends up in the segments content in the Richtext-Editor with Placeables

**[TRANSLATE-3979](https://jira.translate5.net/browse/TRANSLATE-3979): Editor general - Users with no roles can not be deleted via UI** <br>
Fixes problem where users with no roles cannot be removed via UI.

**[TRANSLATE-3977](https://jira.translate5.net/browse/TRANSLATE-3977): Main back-end mechanisms (Worker, Logging, etc.) - Error: Typed property ZfExtended_Logger_Writer_Database::$insertedData must not be accessed before initialization** <br>
FIXED: flooding the log due to unhandled duplicates

**[TRANSLATE-3976](https://jira.translate5.net/browse/TRANSLATE-3976): Export - Multi segment target in SDLXLIFF handled incorrectly on export** <br>
Fix export of sdlxliff: provide draft config field, matchrate and related fields in multi-segment target

**[TRANSLATE-3972](https://jira.translate5.net/browse/TRANSLATE-3972): Import/Export - XLIFF import: tags paired by RID are not paired anymore: TESTS** <br>
Added tests to check pairing of ept/bpt by RID on import of xliff

**[TRANSLATE-3968](https://jira.translate5.net/browse/TRANSLATE-3968): API, Authentication - Internal API not usable with application tokens** <br>
Functionality which is using the Internal API is not usable with application tokens.

**[TRANSLATE-3966](https://jira.translate5.net/browse/TRANSLATE-3966): Import/Export - Ensure that SDLXLIFF changemarks and locked segments are working well together** <br>
The SDLXLIFF export of changemarks applied to locked tags may lead to invalid SDLXLIFF.


## [7.6.1] - 2024-05-29

### Important Notes:
 


### Bugfixes
**[TRANSLATE-3970](https://jira.translate5.net/browse/TRANSLATE-3970): Import/Export - XLIFF import: tags paired by RID are not paired anymore FIX-script** <br>
Added CLI command to fix TRANSLATE-3967

**[TRANSLATE-3969](https://jira.translate5.net/browse/TRANSLATE-3969): Editor general - comments in task are shown as {content:nl2br:htmlEncode}** <br>
Fix comment escaping in task view

**[TRANSLATE-3967](https://jira.translate5.net/browse/TRANSLATE-3967): Import/Export - XLIFF import: tags paired by RID are not paired anymore** <br>
FIX: pbt/ept tag pairs connected by RID may could not be paired anymore in T5 when singular-tags with conflicting namespaced id's are present

**[TRANSLATE-3957](https://jira.translate5.net/browse/TRANSLATE-3957): Import/Export - SDLXLIFF diff export struggles when there are entities in the raw content** <br>
SDLXLIFF diff export does not export XML entities correctly


## [7.6.0] - 2024-05-24

### Important Notes:
#### [TRANSLATE-3852](https://jira.translate5.net/browse/TRANSLATE-3852)
Complex workflow step 2nd revision changed: when entering this step all locked 100% matches are opened for editing and auto QA is re-triggered.
 


### Added
**[TRANSLATE-3852](https://jira.translate5.net/browse/TRANSLATE-3852): Workflows - Workflow step "Revision language with editable 100% matches"** <br>
Complex workflow step 2nd revision renamed to "2nd revision language with editable 100% matches" and action added to unlock 100% matches for editing and trigger auto QA in this step.

**[TRANSLATE-3850](https://jira.translate5.net/browse/TRANSLATE-3850): OpenId Connect - SSO via OpenID: Define if IDP should be able to remove rights** <br>
New client flag added for OpenId configured IDP. It can enable or disable updating of user roles, gender and locale from the IDP user claims.


### Changed
**[TRANSLATE-3964](https://jira.translate5.net/browse/TRANSLATE-3964): Import/Export - Prevent PXSS in filenames** <br>
Fixed XSS issues in filenames

**[TRANSLATE-3960](https://jira.translate5.net/browse/TRANSLATE-3960): Editor general - Test PXSS in all input fields of the application** <br>
Security: fixed some remaining PXSS issues.


### Bugfixes
**[TRANSLATE-3965](https://jira.translate5.net/browse/TRANSLATE-3965): Package Ex and Re-Import - Missing dot in TMX file names in translator package** <br>
In translator packages the TMX files are generated with the dot before the TMX file extension. This is fixed now.

**[TRANSLATE-3959](https://jira.translate5.net/browse/TRANSLATE-3959): Editor general - Languages filters: search with no value leads to an error** <br>
Fixes problem when filtering languages with no value in language resources overview 

**[TRANSLATE-3956](https://jira.translate5.net/browse/TRANSLATE-3956): TermTagger integration - Backend error on recalculation of the transFound transNotFound and transNotDefined** <br>
FIXED: problem popping when only translations are found but that's homonym ones

**[TRANSLATE-3955](https://jira.translate5.net/browse/TRANSLATE-3955): Content Protection - Task creation fails on sublanguage if main languages was deleted** <br>
Fix: Task creation fails on sublanguage if main languages was deleted

**[TRANSLATE-3954](https://jira.translate5.net/browse/TRANSLATE-3954): Editor general - Missing instant translate auto set role for admins** <br>
Added missing auto-set roles for admin users.

**[TRANSLATE-3951](https://jira.translate5.net/browse/TRANSLATE-3951): Editor general - Missing userGuid in user tracking table** <br>
Fix for error when empty user entire exist in user tracking table.

**[TRANSLATE-3950](https://jira.translate5.net/browse/TRANSLATE-3950): ConnectWorldserver, Import/Export - Add missing tests to TRANSLATE-3931** <br>
Add missing tests to TRANSLATE-3931

**[TRANSLATE-3683](https://jira.translate5.net/browse/TRANSLATE-3683): VisualReview / VisualTranslation - when source segment is edited it will be shown in target visual** <br>
FIX: The WYSYWIG Visual now only reflects changes on the (first) target and not e.g. an editable source

**[TRANSLATE-3621](https://jira.translate5.net/browse/TRANSLATE-3621): VisualReview / VisualTranslation - If first repetition is selected, all repetitions are highlightes green** <br>
Improvement: When the Visual has more repetitions of a certain segment then the grid, these additional repetitions (on the end of the visual) are nowassociated with the last repetition in the grid instead of the first


## [7.5.0] - 2024-05-17

### Important Notes:
#### [TRANSLATE-3896](https://jira.translate5.net/browse/TRANSLATE-3896)
OKAPI now is the default CSV-parser
 


### Added
**[TRANSLATE-3534](https://jira.translate5.net/browse/TRANSLATE-3534): Import/Export, TrackChanges - TrackChanges sdlxliff round-trip** <br>
Accept track changes sdlxliff markup on import and transform it to translate5 syntax.
Propagate translate5 track changes to sdlxliff file on export


### Changed
**[TRANSLATE-3931](https://jira.translate5.net/browse/TRANSLATE-3931): ConnectWorldserver, Import/Export - Optionally remove content from sdlxliff target segments, that contain only tags and/or whitespace** <br>
7.5.0: Add possibility to optionally remove content from sdlxliff target segments, that contain only tags and/or whitespace 

**[TRANSLATE-3923](https://jira.translate5.net/browse/TRANSLATE-3923): Auto-QA - "Not found in target" category according to target term** <br>
Quality errors in 'Not found in target' category group now count cases when best possible translations of source terms are not found in segment target

**[TRANSLATE-3914](https://jira.translate5.net/browse/TRANSLATE-3914): VisualReview / VisualTranslation - Change visual wget test data location** <br>
Change internas of the wget test.

**[TRANSLATE-3905](https://jira.translate5.net/browse/TRANSLATE-3905): InstantTranslate - Improve API usage to provide file content as normal POST parameter** <br>
Improve the instanttranslate API to enable filepretranslations also via plain POST requests.

**[TRANSLATE-3896](https://jira.translate5.net/browse/TRANSLATE-3896): Import/Export - Use Okapi for CSV files by default** <br>
OKAPI now is the default Parser for CSV files and the translate5 internal parser has to be enabled in the config if it shall be used instead

**[TRANSLATE-3537](https://jira.translate5.net/browse/TRANSLATE-3537): Import/Export - Process comments from xliff 1.2 files** <br>
7.5.0: Change export config label and description
6.8.0: XLF comments placed in note tags are now also imported and exported as task comments. The behavior is configurable.


### Bugfixes
**[TRANSLATE-3949](https://jira.translate5.net/browse/TRANSLATE-3949): t5memory - Reimport segments does not work as expected** <br>
Fix reimport task into t5memory

**[TRANSLATE-3948](https://jira.translate5.net/browse/TRANSLATE-3948): Import/Export - FIX: pmlight cannot import tasks** <br>
FIX: pm-light role could not import tasks due to insufficient rights

**[TRANSLATE-3937](https://jira.translate5.net/browse/TRANSLATE-3937): Import/Export - Matchrate calculated wrong on import** <br>
Fixed match rate calculation on importing xlf files containing alt-trans nodes

**[TRANSLATE-3935](https://jira.translate5.net/browse/TRANSLATE-3935): Import/Export - SQL query runs into timeout with large file with many repetitions** <br>
Fix for deadlock problem when syncing repetitions.

**[TRANSLATE-3934](https://jira.translate5.net/browse/TRANSLATE-3934): Import/Export - hotfolder project export: warning for empty segments** <br>
The warning E1150 if okapi export had empty targets is now logged only if there was an error on exporting via Okapi.

**[TRANSLATE-3930](https://jira.translate5.net/browse/TRANSLATE-3930): t5memory - Fix stripFramingTags parameter in request to t5memory** <br>
Fixed passing "strip framing tags" value to t5memory

**[TRANSLATE-3926](https://jira.translate5.net/browse/TRANSLATE-3926): GroupShare integration - Fix GroupShare connector in order to work with translate5 7.4.0 and 7.4.1** <br>
GroupShare plug-in was not compatible to latest version 7.4.0 and 7.4.1

**[TRANSLATE-3921](https://jira.translate5.net/browse/TRANSLATE-3921): t5memory - Disable direct t5memory TM download due data disclosure** <br>
Disabled t5memory download TM functionality due a data disclosure - the TM file did contain the filenames of other opened TM files at the same time.

**[TRANSLATE-3920](https://jira.translate5.net/browse/TRANSLATE-3920): User Management - Hotfolder projects make Client PM selectable as default** <br>
Hotfolder plugin: Add clientPm role to PM list in settings

**[TRANSLATE-3911](https://jira.translate5.net/browse/TRANSLATE-3911): Configuration - Hotfolder settings passwort and DeepL API key readable when write protected** <br>
Configs visibility can be restricted based on a user roles.

**[TRANSLATE-3907](https://jira.translate5.net/browse/TRANSLATE-3907): Hotfolder Import - Hotfolder Bug fixes** <br>
Hotfolder plugin: use PM over-written on client level

**[TRANSLATE-3882](https://jira.translate5.net/browse/TRANSLATE-3882): Export - Export of Project Fails due to XML Parser Problems** <br>
FIX: BUG with XML-Parser during Export

**[TRANSLATE-3869](https://jira.translate5.net/browse/TRANSLATE-3869): Import/Export - trackChanges for sdlxliff should only be contained in Changes-Export** <br>
Fix: Export sdlxliff without track changes no longer produce revision tags

**[TRANSLATE-3749](https://jira.translate5.net/browse/TRANSLATE-3749): Auto-QA - QA consistency wrong results** <br>
FIX: Evaluation of QA errors/problems did not respect locked segments. Now locked segments will not count for QA problems

**[TRANSLATE-3713](https://jira.translate5.net/browse/TRANSLATE-3713): TermTagger integration, usability editor - Wrong target term high-lighted in right column of the editor** <br>
Improved target terms usage highlighting in right-side Termportlet

**[TRANSLATE-2500](https://jira.translate5.net/browse/TRANSLATE-2500): Main back-end mechanisms (Worker, Logging, etc.) - Worker Architecture: Solving Problems with Deadlocks and related Locking/Mutex Quirks** <br>
7.5.0 Improved the setRunning condition to reduce duplicated worker runs
5.2.2 Improved the internal worker handling regarding DB dead locks and a small opportunity that workers run twice.


## [7.4.1] - 2024-05-03

### Important Notes:
 


### Bugfixes
**[TRANSLATE-3917](https://jira.translate5.net/browse/TRANSLATE-3917): Editor general - UI error when confirming task** <br>
Fix for UI error when user confirms job.


## [7.4.0] - 2024-04-30

### Important Notes:
#### [TRANSLATE-3857](https://jira.translate5.net/browse/TRANSLATE-3857)
for on premise docker users: healthcheck for languagetool changed, including automatic restart on failure!

#### [TRANSLATE-3784](https://jira.translate5.net/browse/TRANSLATE-3784)
New settings possible described with this change
https://confluence.translate5.net/x/TgET#:~:text=Use%20MicroSoft%20OAuth2%20routing%20to%20send%20mail%3A
 


### Added
**[TRANSLATE-3853](https://jira.translate5.net/browse/TRANSLATE-3853): Package Ex and Re-Import - Possibility to disallow the export of translator offline packages** <br>
Based on a ACL, enable or disable the package export for user roles.

**[TRANSLATE-3851](https://jira.translate5.net/browse/TRANSLATE-3851): MatchAnalysis & Pretranslation - Add language combination to Excel export of analysis** <br>
The task language codes are added in the analysis excel export.

**[TRANSLATE-3593](https://jira.translate5.net/browse/TRANSLATE-3593): Auto-QA, TermTagger integration - Split 'Terminology > Not found in target' AutoQA-category into 4 categories** <br>
'Terminology > Not found in target' quality is now split into 4 sub-categories

**[TRANSLATE-3566](https://jira.translate5.net/browse/TRANSLATE-3566): ConnectWorldserver - Plugin ConnectWorldServer: Use Translate5 for Pretranslation** <br>
Added automatic Pretranslation to existing Plugin ConnectWorldserver

**[TRANSLATE-3206](https://jira.translate5.net/browse/TRANSLATE-3206): Configuration, Import/Export - Protect and auto-convert numbers and general patterns during translation** <br>
Numbers are protected with tags for all translations jobs. Custom patterns for number protections can be defined in separate UI.


### Changed
**[TRANSLATE-3910](https://jira.translate5.net/browse/TRANSLATE-3910): t5memory - Add log record when t5memory memory is split into pieces** <br>
When memory is split into pieces due to error - log record is added

**[TRANSLATE-3857](https://jira.translate5.net/browse/TRANSLATE-3857): Installation & Update - docker on premise: languagetool healthcheck changed** <br>
docker compose pull to get the latest containers. For languagetool there is now a health check which forces the languagetool to restart when either the process crashed or it does not respond on HTTP requests

**[TRANSLATE-3856](https://jira.translate5.net/browse/TRANSLATE-3856): t5memory - Fix t5memory export if file is deleted** <br>
t5memory migration command error output is improved to be more descriptive

**[TRANSLATE-3843](https://jira.translate5.net/browse/TRANSLATE-3843): VisualReview / VisualTranslation - Detected Numbered lists may not actually be numbered lists leading to faulty/shifted layouts** <br>
FIX Visual Reflow: Detected Numbered lists-items may not actually be numbered lists leading to broken layouts.

**[TRANSLATE-3822](https://jira.translate5.net/browse/TRANSLATE-3822): InstantTranslate - Add InstantTranslate-Video to help button in translate5** <br>
Added ability to hide InstantTranslate help button or load contents of help window from custom URL

**[TRANSLATE-3784](https://jira.translate5.net/browse/TRANSLATE-3784): Installation & Update - Add SMTP OAuth 2.0 integration** <br>
New mail transport: ZfExtended_Zend_Mail_Transport_MSGraph.
Provides possibility to send mail using MicroSoft cloud services with OAuth2 authorisation protocol.
https://confluence.translate5.net/display/CON/Installation+specific+options

**[TRANSLATE-3774](https://jira.translate5.net/browse/TRANSLATE-3774): LanguageResources - Content Protection: Alter Language Resource conversion state logic** <br>
Alter Language Resource conversion state logic to respond on rules changes

**[TRANSLATE-3585](https://jira.translate5.net/browse/TRANSLATE-3585): LanguageResources - Content protection: Translation Memory Conversion** <br>
Content protection in translation memory conversion


### Bugfixes
**[TRANSLATE-3909](https://jira.translate5.net/browse/TRANSLATE-3909): OpenId Connect - OpenAI: set model parameters max/min** <br>
Fix problem where OpenAI model parameters are not settable to 0.

**[TRANSLATE-3901](https://jira.translate5.net/browse/TRANSLATE-3901): Editor general - Add LCIDs 2816 (zh-TW), 3082 (es-ES)** <br>
Added additional lcids for languages.

**[TRANSLATE-3897](https://jira.translate5.net/browse/TRANSLATE-3897): Main back-end mechanisms (Worker, Logging, etc.) - Operation workers: missing dependencies** <br>
Added missing worker dependency for task operation workers.

**[TRANSLATE-3890](https://jira.translate5.net/browse/TRANSLATE-3890): Workflows - Competing assignment for complex workflow** <br>
When using more complex workflows as just the default workflow with competing user assignment did delete all users with the same role (translators or reviewers or second reviewers) regardless of the workflow step. Now only the users of the same workflow step as the current user are deleted.

**[TRANSLATE-3879](https://jira.translate5.net/browse/TRANSLATE-3879): MatchAnalysis & Pretranslation - Batch result cleanup problem** <br>
Fix for a problem with conflicting data when multiple batch pre-translations are running at once.

**[TRANSLATE-3878](https://jira.translate5.net/browse/TRANSLATE-3878): LanguageResources - LanguageResource specificId column is to short** <br>
The specificId field for languageresources was too short, cutting data for some specific LanguageResources using long language combinations.

**[TRANSLATE-3872](https://jira.translate5.net/browse/TRANSLATE-3872): Editor general, Import/Export - Processing single tags works wrong if they are differ in source and target** <br>
Fixed bug which caused inappropriate single tags parsing when id of tags are not the same in source and target 

**[TRANSLATE-3871](https://jira.translate5.net/browse/TRANSLATE-3871): Okapi integration - Fix Okapi maintenance commands** <br>
Fix okapi maintenance commands.

**[TRANSLATE-3870](https://jira.translate5.net/browse/TRANSLATE-3870): InstantTranslate - InstantTranslate linebreaks** <br>
Fix for a problem where line breaks are not copied to clipboard.

**[TRANSLATE-3833](https://jira.translate5.net/browse/TRANSLATE-3833): Repetition editor - repetitions of blocked segments should not be treated as repetitions** <br>
Blocked segments will not be evaluated as repeated segments and also not as repetition master segment.

**[TRANSLATE-3770](https://jira.translate5.net/browse/TRANSLATE-3770): Editor general - Fix phpstan findings** <br>
Fix several coding problems found by static analysis.

**[TRANSLATE-3766](https://jira.translate5.net/browse/TRANSLATE-3766): Configuration - make runtimeOptions.frontend.importTask.edit100PercentMatch config not only for UI** <br>
The config which enables edition of 100% matches will affect the API to.

**[TRANSLATE-3700](https://jira.translate5.net/browse/TRANSLATE-3700): TermPortal - Term portal: help button always visible** <br>
Added ability to hide TermPortal help button or load contents of help window from custom URL

**[TRANSLATE-3600](https://jira.translate5.net/browse/TRANSLATE-3600): Auto-QA - Change Qualities using the ToSort column to evaluate their contents** <br>
Changed qualities to use a different data column as base of evaluation, improve number-check for number protection

**[TRANSLATE-2753](https://jira.translate5.net/browse/TRANSLATE-2753): Editor general, usability editor - Change task progress calculation by excluding blocked segments** <br>
(B)locked segments are now excluded from progress calculation, which is now in addition divided into task overall progress and user-specific progress when user have segments range defined

**[TRANSLATE-514](https://jira.translate5.net/browse/TRANSLATE-514): Main back-end mechanisms (Worker, Logging, etc.) - Improve Worker garbage clean up and implement a dead worker recognition** <br>
Due problems with the worker system the logging of the workers had to be changed / improved. A delay for the startup of workers which could not be started was also introduced to reduce the risk of internal endless loops.


## [7.4.0] - 2024-04-30

### Important Notes:
#### [TRANSLATE-3857](https://jira.translate5.net/browse/TRANSLATE-3857)
for on premise docker users: healthcheck for languagetool changed, including automatic restart on failure!

#### [TRANSLATE-3784](https://jira.translate5.net/browse/TRANSLATE-3784)
New settings possible described with this change
https://confluence.translate5.net/x/TgET#:~:text=Use%20MicroSoft%20OAuth2%20routing%20to%20send%20mail%3A
 


### Added
**[TRANSLATE-3858](https://jira.translate5.net/browse/TRANSLATE-3858): t5connect - test** <br>


**[TRANSLATE-3853](https://jira.translate5.net/browse/TRANSLATE-3853): Package Ex and Re-Import - Possibility to disallow the export of translator offline packages** <br>
Based on a ACL, enable or disable the package export for user roles.

**[TRANSLATE-3851](https://jira.translate5.net/browse/TRANSLATE-3851): MatchAnalysis & Pretranslation - Add language combination to Excel export of analysis** <br>
The task language codes are added in the analysis excel export.

**[TRANSLATE-3593](https://jira.translate5.net/browse/TRANSLATE-3593): Auto-QA, TermTagger integration - Split 'Terminology > Not found in target' AutoQA-category into 4 categories** <br>
'Terminology > Not found in target' quality is now split into 4 sub-categories

**[TRANSLATE-3566](https://jira.translate5.net/browse/TRANSLATE-3566): ConnectWorldserver - Plugin ConnectWorldServer: Use Translate5 for Pretranslation** <br>
Added automatic Pretranslation to existing Plugin ConnectWorldserver

**[TRANSLATE-3206](https://jira.translate5.net/browse/TRANSLATE-3206): Configuration, Import/Export - Protect and auto-convert numbers and general patterns during translation** <br>
Numbers are protected with tags for all translations jobs. Custom patterns for number protections can be defined in separate UI.


### Changed
**[TRANSLATE-3910](https://jira.translate5.net/browse/TRANSLATE-3910): t5memory - Add log record when t5memory memory is split into pieces** <br>
When memory is split into pieces due to error - log record is added

**[TRANSLATE-3875](https://jira.translate5.net/browse/TRANSLATE-3875): Workflows - Sasha test improvement 1** <br>
d;

**[TRANSLATE-3874](https://jira.translate5.net/browse/TRANSLATE-3874): Auto-QA, Workflows - Sasha test 2** <br>
fj

**[TRANSLATE-3867](https://jira.translate5.net/browse/TRANSLATE-3867): API - Sasha test improvement** <br>
r

**[TRANSLATE-3857](https://jira.translate5.net/browse/TRANSLATE-3857): Installation & Update - docker on premise: languagetool healthcheck changed** <br>
docker compose pull to get the latest containers. For languagetool there is now a health check which forces the languagetool to restart when either the process crashed or it does not respond on HTTP requests

**[TRANSLATE-3856](https://jira.translate5.net/browse/TRANSLATE-3856): t5memory - Fix t5memory export if file is deleted** <br>
t5memory migration command error output is improved to be more descriptive

**[TRANSLATE-3843](https://jira.translate5.net/browse/TRANSLATE-3843): VisualReview / VisualTranslation - Detected Numbered lists may not actually be numbered lists leading to faulty/shifted layouts** <br>
FIX Visual Reflow: Detected Numbered lists-items may not actually be numbered lists leading to broken layouts.

**[TRANSLATE-3822](https://jira.translate5.net/browse/TRANSLATE-3822): InstantTranslate - Add InstantTranslate-Video to help button in translate5** <br>
Added ability to hide InstantTranslate help button or load contents of help window from custom URL

**[TRANSLATE-3784](https://jira.translate5.net/browse/TRANSLATE-3784): Installation & Update - Add SMTP OAuth 2.0 integration** <br>
New mail transport: ZfExtended_Zend_Mail_Transport_MSGraph.
Provides possibility to send mail using MicroSoft cloud services with OAuth2 authorisation protocol.
https://confluence.translate5.net/display/CON/Installation+specific+options

**[TRANSLATE-3774](https://jira.translate5.net/browse/TRANSLATE-3774): LanguageResources - Content Protection: Alter Language Resource conversion state logic** <br>
Alter Language Resource conversion state logic to respond on rules changes

**[TRANSLATE-3585](https://jira.translate5.net/browse/TRANSLATE-3585): LanguageResources - Content protection: Translation Memory Conversion** <br>
Content protection in translation memory conversion


### Bugfixes
**[TRANSLATE-3909](https://jira.translate5.net/browse/TRANSLATE-3909): OpenId Connect - OpenAI: set model parameters max/min** <br>
Fix problem where OpenAI model parameters are not settable to 0.

**[TRANSLATE-3901](https://jira.translate5.net/browse/TRANSLATE-3901): Editor general - Add LCIDs 2816 (zh-TW), 3082 (es-ES)** <br>
Added additional lcids for languages.

**[TRANSLATE-3897](https://jira.translate5.net/browse/TRANSLATE-3897): Main back-end mechanisms (Worker, Logging, etc.) - Operation workers: missing dependencies** <br>
Added missing worker dependency for task operation workers.

**[TRANSLATE-3890](https://jira.translate5.net/browse/TRANSLATE-3890): Workflows - Competing assignment for complex workflow** <br>
When using more complex workflows as just the default workflow with competing user assignment did delete all users with the same role (translators or reviewers or second reviewers) regardless of the workflow step. Now only the users of the same workflow step as the current user are deleted.

**[TRANSLATE-3879](https://jira.translate5.net/browse/TRANSLATE-3879): MatchAnalysis & Pretranslation - Batch result cleanup problem** <br>
Fix for a problem with conflicting data when multiple batch pre-translations are running at once.

**[TRANSLATE-3878](https://jira.translate5.net/browse/TRANSLATE-3878): LanguageResources - LanguageResource specificId column is to short** <br>
The specificId field for languageresources was too short, cutting data for some specific LanguageResources using long language combinations.

**[TRANSLATE-3872](https://jira.translate5.net/browse/TRANSLATE-3872): Editor general, Import/Export - Processing single tags works wrong if they are differ in source and target** <br>
Fixed bug which caused inappropriate single tags parsing when id of tags are not the same in source and target 

**[TRANSLATE-3871](https://jira.translate5.net/browse/TRANSLATE-3871): Okapi integration - Fix Okapi maintenance commands** <br>
Fix okapi maintenance commands.

**[TRANSLATE-3870](https://jira.translate5.net/browse/TRANSLATE-3870): InstantTranslate - InstantTranslate linebreaks** <br>
Fix for a problem where line breaks are not copied to clipboard.

**[TRANSLATE-3833](https://jira.translate5.net/browse/TRANSLATE-3833): Repetition editor - repetitions of blocked segments should not be treated as repetitions** <br>
Blocked segments will not be evaluated as repeated segments and also not as repetition master segment.

**[TRANSLATE-3770](https://jira.translate5.net/browse/TRANSLATE-3770): Editor general - Fix phpstan findings** <br>
Fix several coding problems found by static analysis.

**[TRANSLATE-3766](https://jira.translate5.net/browse/TRANSLATE-3766): Configuration - make runtimeOptions.frontend.importTask.edit100PercentMatch config not only for UI** <br>
The config which enables edition of 100% matches will affect the API to.

**[TRANSLATE-3700](https://jira.translate5.net/browse/TRANSLATE-3700): TermPortal - Term portal: help button always visible** <br>
Added ability to hide TermPortal help button or load contents of help window from custom URL

**[TRANSLATE-3600](https://jira.translate5.net/browse/TRANSLATE-3600): Auto-QA - Change Qualities using the ToSort column to evaluate their contents** <br>
Changed qualities to use a different data column as base of evaluation, improve number-check for number protection

**[TRANSLATE-2753](https://jira.translate5.net/browse/TRANSLATE-2753): Editor general, usability editor - Change task progress calculation by excluding blocked segments** <br>
(B)locked segments are now excluded from progress calculation, which is now in addition divided into task overall progress and user-specific progress when user have segments range defined

**[TRANSLATE-514](https://jira.translate5.net/browse/TRANSLATE-514): Main back-end mechanisms (Worker, Logging, etc.) - Improve Worker garbage clean up and implement a dead worker recognition** <br>
Due problems with the worker system the logging of the workers had to be changed / improved. A delay for the startup of workers which could not be started was also introduced to reduce the risk of internal endless loops.


## [7.3.2] - 2024-04-16

### Important Notes:
 


### Changed
**[TRANSLATE-3877](https://jira.translate5.net/browse/TRANSLATE-3877): Hotfolder Import - Change importing user to system user** <br>
Changed the importing user to system user instead the associated PM. This ensures that the PM gets an E-Mail when the task was created.

**[TRANSLATE-3866](https://jira.translate5.net/browse/TRANSLATE-3866): Editor general - Improve logging of invalid markup on segment PUT** <br>
FIX: Improve logging of invalid markup sent on segment PUT


### Bugfixes
**[TRANSLATE-3891](https://jira.translate5.net/browse/TRANSLATE-3891): Import/Export - Disable sdlxliff track changes  export** <br>
Disable of sdlxliff track changes on export because of a problem in the segment data structure.

**[TRANSLATE-3885](https://jira.translate5.net/browse/TRANSLATE-3885): Auto-QA, usability editor - Change wording for "false positives"** <br>
Improved wordings for false positives in the auto-QA


## [7.3.1] - 2024-04-09

### Important Notes:
 


### Changed
**[TRANSLATE-3860](https://jira.translate5.net/browse/TRANSLATE-3860): VisualReview / VisualTranslation - FIX: Bugs of Visual Enhancements Milestone I** <br>
FIX Visual: Segments may be duplicated in the reflow / WYSIWYG and appear multiple times overlapping other segments


### Bugfixes
**[TRANSLATE-3865](https://jira.translate5.net/browse/TRANSLATE-3865): LanguageResources, User Management - Error on language resources for admins with no assigned users** <br>
Fix for a problem in language resources overview for users with 0 assigned customers.

**[TRANSLATE-3864](https://jira.translate5.net/browse/TRANSLATE-3864): Import/Export - Problem with sdlxliff export and track changes** <br>
Fix for sdlxliff export and track changes.


## [7.3.0] - 2024-04-05

### Important Notes:
#### [TRANSLATE-3534](https://jira.translate5.net/browse/TRANSLATE-3534)
From this version on MariaDB 10.11 or higher is needed, MySQL support is dropped. If you are using the dockerized setup nothing must be done.

#### [TRANSLATE-3655](https://jira.translate5.net/browse/TRANSLATE-3655)
Needs at least t5memory >= 0.5.58, versions prior 0.5 must be migrated with the CLI t5memory:migration command!
This feature is disabled by default and can be enabled by the translate5 team on hosted instances. On self-hosted instances, it can be enabled via the translate5 command-line tool by setting runtimeOptions.LanguageResources.t5memory.stripFramingTagsEnabled to 1.
 


### Added
**[TRANSLATE-3790](https://jira.translate5.net/browse/TRANSLATE-3790): LanguageResources - Overwrite DeepL API key per client** <br>
Allow rewrite DeepL API key on customer config level

**[TRANSLATE-3534](https://jira.translate5.net/browse/TRANSLATE-3534): Import/Export, TrackChanges - TrackChanges sdlxliff round-trip** <br>
Accept track changes sdlxliff markup on import and transform it to translate5 syntax.
Propagate translate5 track changes to sdlxliff file on export


### Changed
**[TRANSLATE-3842](https://jira.translate5.net/browse/TRANSLATE-3842): VisualReview / VisualTranslation - Newlines from segments (internal whitespace tags) do often "destroy" the layout, especially in the new paragraph layouts** <br>
ENHANCEMENT: 
* Configurable option to strip newlines from the segments when translating the WYSIWYG
* always strip newlines from segments for pragraph-fields in the WYSIWYG

**[TRANSLATE-3841](https://jira.translate5.net/browse/TRANSLATE-3841): Main back-end mechanisms (Worker, Logging, etc.) - TextShuttle available for clients with support contract** <br>
TextShuttle plugin is now available with support contract.

**[TRANSLATE-3839](https://jira.translate5.net/browse/TRANSLATE-3839): LanguageResources - Add possibility to UI to use timestamp of last segment save, when re-importing a task to the TM** <br>
Add new option to reimport task UI which purpose is to specify which time should be used for updating segment in translation memory.

**[TRANSLATE-3733](https://jira.translate5.net/browse/TRANSLATE-3733): LanguageResources - Introduce new language resource identifier specificId** <br>
Introduce a new ID field for language resources in available also via ID. 
It should contain an ID generated / coming from the originating data system - if any.

**[TRANSLATE-3655](https://jira.translate5.net/browse/TRANSLATE-3655): LanguageResources - implement new switch to deal with framing tags on TMX import** <br>
Added new option "Strip framing tags at import" for TMX import which influences the behavior of t5memory regarding segment framing tags on import.


### Bugfixes
**[TRANSLATE-3845](https://jira.translate5.net/browse/TRANSLATE-3845): Editor general - RootCause error: null is not an object (evaluating 'd.mask')** <br>
Fix problem for UI error when message bus re-sync is triggered.

**[TRANSLATE-3840](https://jira.translate5.net/browse/TRANSLATE-3840): Hotfolder Import - Hotfolder import deadline format is too strict** <br>
The deadline timeformats were to strict

**[TRANSLATE-3834](https://jira.translate5.net/browse/TRANSLATE-3834): Import/Export - runtimeOptions.project.defaultPivotLanguage not working for hotfolder projects** <br>
FIX: Apply runtimeOptions.project.defaultPivotLanguage setting on Project creation with Hotfolder plugin

**[TRANSLATE-3799](https://jira.translate5.net/browse/TRANSLATE-3799): t5memory - Segment check after update in t5memory doesn't work properly with escaped symbols** <br>
translate5 - 7.4.0: Remove tab replacement again
translate5 - 7.3.0: Additional code improvement
translate5 - 7.2.2: Fixed check if segment was updated properly in t5memory 

**[TRANSLATE-3795](https://jira.translate5.net/browse/TRANSLATE-3795): Client management - clientPM should not be able to give himself term PM rights** <br>
FIX: Remove right for "PM selected clients" to make himself a "Term PM all clients"

**[TRANSLATE-3731](https://jira.translate5.net/browse/TRANSLATE-3731): Task Management - Empty projects shows tasks of previous project** <br>
If due errors only a project is created but no tasks belonging to it, then the task list of such project behaves strange.

**[TRANSLATE-3699](https://jira.translate5.net/browse/TRANSLATE-3699): User Management - Client PM can choose user with role Light PM as PM** <br>
FIX: PM for selected clients was able to select PMs not being assigned to his clients

**[TRANSLATE-3630](https://jira.translate5.net/browse/TRANSLATE-3630): User Management - clientPM should be able to see all client configs** <br>
FIX: The PM selected clients now has access to "File format settings" and "pricing presets" for his selected clients


## [7.2.4] - 2024-03-28

### Important Notes:
#### [TRANSLATE-3837](https://jira.translate5.net/browse/TRANSLATE-3837)
for on premise docker users: healthcheck for termtagger changed
 


### Changed
**[TRANSLATE-3837](https://jira.translate5.net/browse/TRANSLATE-3837): Installation & Update - docker on premise: termtagger and languagetool healthcheck changed** <br>
docker compose pull to get the latest containers. For termtagger there is now a health check which forces the termtagger to restart when it consumes to much memory.

**[TRANSLATE-3824](https://jira.translate5.net/browse/TRANSLATE-3824): Installation & Update - Show hosting status in UI and create separate monitoring endpoint** <br>
Add a separate monitoring endpoint, add in hosting some information about the hosting status.

**[TRANSLATE-3820](https://jira.translate5.net/browse/TRANSLATE-3820): Task Management - Add tk-TM (Turkmen (Turkmenistan)) to translate5 languages** <br>
Add tk-TM (Turkmen (Turkmenistan)) to language list

**[TRANSLATE-3815](https://jira.translate5.net/browse/TRANSLATE-3815): MatchAnalysis & Pretranslation - Fix MatchAnalysisTest** <br>
Fixed test

**[TRANSLATE-3814](https://jira.translate5.net/browse/TRANSLATE-3814): Import/Export - FIX: Enable use of TMX zip archive in TM creation process** <br>
Fix translations and zip usage on TM creation process


### Bugfixes
**[TRANSLATE-3832](https://jira.translate5.net/browse/TRANSLATE-3832): Editor general - RootCause error: Cannot read properties of null (reading 'expand')** <br>
UI fixing a problem expanding the quality tree.

**[TRANSLATE-3826](https://jira.translate5.net/browse/TRANSLATE-3826): Editor general - RootCause error: me.selectedCustomersConfigStore is null** <br>
Fix for a problem when opening the task creation window and closing it immediately.

**[TRANSLATE-3825](https://jira.translate5.net/browse/TRANSLATE-3825): Editor general - No access exception: reopen locked task** <br>
Fix for a problem where task was unlocked by the inactive-cleanup component, but the user has still the translate5 task-editing UI open.

**[TRANSLATE-3823](https://jira.translate5.net/browse/TRANSLATE-3823): TermPortal - Remove non breaking spaces from terms** <br>
Remove non breaking spaces and non regular white-spaces on term import and from all existing terms in the database.

**[TRANSLATE-3821](https://jira.translate5.net/browse/TRANSLATE-3821): Export - Across Hotfoler: Export worker does not wait for Okapi worker** <br>
Fix Across Hotfolder tasks export

**[TRANSLATE-3817](https://jira.translate5.net/browse/TRANSLATE-3817): InstantTranslate - translate5 sends unescaped xml special char via InstantTranslate to t5memory** <br>
Escape potentially unescaped content sent to t5memory since this may crashes t5memory

**[TRANSLATE-3811](https://jira.translate5.net/browse/TRANSLATE-3811): VisualReview / VisualTranslation - Visual: Font may be mis-selected when one font's name is containing the other** <br>
FIX: Some visual fonts have been mis-identified as being identical

**[TRANSLATE-3769](https://jira.translate5.net/browse/TRANSLATE-3769): Editor general - Cancel import unlocks exporting task** <br>
Fix for a problem with task cancel import logic.

**[TRANSLATE-3643](https://jira.translate5.net/browse/TRANSLATE-3643): User Management - enable PM role to create MT resources** <br>
PM's are allowed to create MT resources.


## [7.2.2] - 2024-03-15

### Important Notes:
#### [TRANSLATE-3812](https://jira.translate5.net/browse/TRANSLATE-3812)
The config runtimeOptions.frontend.importTask.edit100PercentMatch is renamed to runtimeOptions.import.edit100PercentMatch and affects now API imports too. Previously this was always false for API imports.

#### [TRANSLATE-3796](https://jira.translate5.net/browse/TRANSLATE-3796)
t5memory / OpenTM2 URL configuration is now only possible from CLI, not any more from UI. See issue for reason.
 


### Added
**[TRANSLATE-3794](https://jira.translate5.net/browse/TRANSLATE-3794): t5memory - Improve reimport tasks mechanism** <br>
New command is added for reimport task segments to TM
Added new button to the language resources UI for reimporting only updated segments

**[TRANSLATE-3748](https://jira.translate5.net/browse/TRANSLATE-3748): LanguageResources - TMX zip-import** <br>
Added support for zip uploads in t5memory resources.


### Changed
**[TRANSLATE-3812](https://jira.translate5.net/browse/TRANSLATE-3812): Import/Export - Make runtimeOptions.frontend.importTask.edit100PercentMatch affect the server side** <br>
The config runtimeOptions.frontend.importTask.edit100PercentMatch is renamed to runtimeOptions.import.edit100PercentMatch and affects now API imports too. Previously this was always false for API imports.


### Bugfixes
**[TRANSLATE-3810](https://jira.translate5.net/browse/TRANSLATE-3810): Editor general - Reorganize tm can save status of internal fuzzy memory** <br>
FIx for a problem with the memory name for t5memory language resources.

**[TRANSLATE-3805](https://jira.translate5.net/browse/TRANSLATE-3805): Editor general - RootCause error: Cannot read properties of null (reading 'NEXTeditable')** <br>
Fix for UI error when saving segment and there are no available next segments in the workflow.

**[TRANSLATE-3804](https://jira.translate5.net/browse/TRANSLATE-3804): Editor general - RootCause: Cannot read properties of null (reading 'items')** <br>
DEBUG: more info about the problem will be captured for further investigation once it happen next time

**[TRANSLATE-3799](https://jira.translate5.net/browse/TRANSLATE-3799): t5memory - Segment check after update in t5memory doesn't work properly with escaped symbols** <br>
Fixed check if segment was updated properly in t5memory

**[TRANSLATE-3798](https://jira.translate5.net/browse/TRANSLATE-3798): Editor general - RootCause: Failed to execute 'setAttribute' on 'Element': 'vorlage,' is not a valid attribute name.** <br>
Added more detailed logging of such cases for further investigation

**[TRANSLATE-3797](https://jira.translate5.net/browse/TRANSLATE-3797): Editor general - Do not run CLI cron jobs with active maintenance** <br>
Scheduled cron jobs via CLI may not run when maintenance is enabled.

**[TRANSLATE-3796](https://jira.translate5.net/browse/TRANSLATE-3796): t5memory - Fix t5memory migration command** <br>
Fix cleaning config value in t5memory:migrate command

**[TRANSLATE-3793](https://jira.translate5.net/browse/TRANSLATE-3793): LanguageResources - change date format in file name of resource usage export** <br>
Fix date-format in excel-export zip-file-names to become the standard "Y-m-d"

**[TRANSLATE-3789](https://jira.translate5.net/browse/TRANSLATE-3789): VisualReview / VisualTranslation - Remove "Max number of layout errors" from visual, just "warn" from a certain thresh on, that errors happened** <br>
Visual: Tasks are imported, even if the thresh of layout-errors is exceeded; Only a warning will be added in such cases

**[TRANSLATE-3782](https://jira.translate5.net/browse/TRANSLATE-3782): Repetition editor - repetions editor target text not shown** <br>
FIXED: target tests were not visible in repetitions editor

**[TRANSLATE-3758](https://jira.translate5.net/browse/TRANSLATE-3758): Configuration - move config edit100PercentMatch to client level** <br>
Attention: See als TRANSLATE-3812! The config runtimeOptions.frontend.importTask.edit100PercentMatch is renamed to runtimeOptions.import.edit100PercentMatch and affects now API imports too, and can be set on client level.

**[TRANSLATE-3755](https://jira.translate5.net/browse/TRANSLATE-3755): Main back-end mechanisms (Worker, Logging, etc.) - PHP E_ERROR: Uncaught TypeError: gzdeflate(): Argument #1 ($data) must be of type string, bool given** <br>
FIXED: if error happens on json-encoding events to be logged - is now POSTed to logger instead

**[TRANSLATE-3741](https://jira.translate5.net/browse/TRANSLATE-3741): Import/Export - Pricing scheme selected on client level is not respected for projects coming over the hotfolder** <br>
Fix Task creation process. Provide pricing preset from Client config

**[TRANSLATE-3670](https://jira.translate5.net/browse/TRANSLATE-3670): Editor general - Task custom fields label should be required** <br>
Label field is not required when creating new custom field.


## [7.2.1] - 2024-03-07

### Important Notes:
 


### Added
**[TRANSLATE-3752](https://jira.translate5.net/browse/TRANSLATE-3752): Editor general - Only display TM matches above a minimum match rate** <br>
Added new config for translation memory matches below the configured match rate will not be shown in the fuzzy match panel.


### Changed
**[TRANSLATE-3771](https://jira.translate5.net/browse/TRANSLATE-3771): Editor general, usability editor - Highlight better the actual error in the right panel** <br>
UI improvements in the QA overview of an opened segment in the editor.


### Bugfixes
**[TRANSLATE-3788](https://jira.translate5.net/browse/TRANSLATE-3788): User Management - change Mrs. to Ms. in user salutation** <br>
fix wrong English translation in the UI

**[TRANSLATE-3783](https://jira.translate5.net/browse/TRANSLATE-3783): t5memory - Fix sending save2disk parameter to t5memory** <br>
t5memory did not properly store saved segments on disk due a wrong flag send by translate5.

**[TRANSLATE-3779](https://jira.translate5.net/browse/TRANSLATE-3779): TermPortal - RootCause: [PromiseRejectionEvent] Ext.route.Router.onRouteRejection()** <br>
FIXED: javascript error popping when no default languages are configured for TermPortal

**[TRANSLATE-3778](https://jira.translate5.net/browse/TRANSLATE-3778): TermPortal - RootCause: Cannot read properties of null (reading 'setAttribute')** <br>
FIXED: UI problem with tooltips

**[TRANSLATE-3777](https://jira.translate5.net/browse/TRANSLATE-3777): Task Management - RootCause: Cannot read properties of undefined (reading 'taskCustomField')** <br>
FIXED: tooltip problem for custom field roles checkboxes group

**[TRANSLATE-3763](https://jira.translate5.net/browse/TRANSLATE-3763): Editor general - RootCause: Cannot read properties of null (reading 'style')** <br>
Fix a UI problem in the task/project add window.

**[TRANSLATE-3744](https://jira.translate5.net/browse/TRANSLATE-3744): Editor general - Task events entity load** <br>
Fix for entity loading in the task events API endpoint.

**[TRANSLATE-3663](https://jira.translate5.net/browse/TRANSLATE-3663): Editor general - Make custom fields editable** <br>
Defined custom field values for a task, can be edited.

**[TRANSLATE-3420](https://jira.translate5.net/browse/TRANSLATE-3420): Import/Export - SDLxliff corrupt after export, if imported untranslated into translate5 and containing internal tags of type locked** <br>
Exported files with locked tags producing errors on re-import.


## [7.2.0] - 2024-03-04

### Important Notes:
#### [TRANSLATE-3780](https://jira.translate5.net/browse/TRANSLATE-3780)
In addition to changing the default instance level value to disabled for the "runtimeOptions.editor.frontend.reviewTask.useSourceForReference" config, also the customer specific overwrites for this config will be set to disabled.

#### [TRANSLATE-3554](https://jira.translate5.net/browse/TRANSLATE-3554)
The visual enhancements works only with the latest visualconverter image (translate5/visualconverter:0.6). Using an older converter will lead to constant failure!
 


### Changed
**[TRANSLATE-3764](https://jira.translate5.net/browse/TRANSLATE-3764): InstantTranslate - make runtimeOptions.InstantTranslate.user.defaultLanguages possible in UI** <br>
Default selected languages for instant translate are configurable.

**[TRANSLATE-3759](https://jira.translate5.net/browse/TRANSLATE-3759): ConnectWorldserver - Failing Test MittagQI\Translate5\Plugins\ConnectWorldserver\tests\ExternalOnlineReviewTest::testCreateTaskFromWorldserverTestdata** <br>
Bugfix failing test

**[TRANSLATE-3757](https://jira.translate5.net/browse/TRANSLATE-3757): Editor general - New documentation links** <br>
Add new documentation links.

**[TRANSLATE-3554](https://jira.translate5.net/browse/TRANSLATE-3554): VisualReview / VisualTranslation - Enhancements for visual as ordered by translate5 Consortium** <br>
Visual: Improved the Text-Reflow of the WYSIWYG Visual (right frame) to:
* detect sequences of text as justified, right/left aligned and centered paragraphs
* avoid lost segments due to changed text-order
* improve detection & rendering of lists
* avoid overlapping elements in the frontend
* improve handling of superflous whitespace from the segments


### Bugfixes
**[TRANSLATE-3780](https://jira.translate5.net/browse/TRANSLATE-3780): Trados integration - Change default of runtimeOptions.editor.frontend.reviewTask.useSourceForReference back to "Disabled"** <br>
Revoke the default value for the "runtimeOptions.editor.frontend.reviewTask.useSourceForReference" config back to disabled.

**[TRANSLATE-3773](https://jira.translate5.net/browse/TRANSLATE-3773): Editor general - Task action menu error** <br>
Fix for UI error where the task action menu was not up to date with the task.

**[TRANSLATE-3767](https://jira.translate5.net/browse/TRANSLATE-3767): Editor general - UI error when Tag-Checking** <br>
Fix improper use of ExtJS-API

**[TRANSLATE-3762](https://jira.translate5.net/browse/TRANSLATE-3762): Task Management - RootCause: Cannot read properties of null (reading 'items')** <br>
FIXED: error popping on frequent subsequent clicks on task menu icon

**[TRANSLATE-3755](https://jira.translate5.net/browse/TRANSLATE-3755): Main back-end mechanisms (Worker, Logging, etc.) - PHP E_ERROR: Uncaught TypeError: gzdeflate(): Argument #1 ($data) must be of type string, bool given** <br>
FIXED: if error happens on json-encoding events to be logged - is now POSTed to logger instead

**[TRANSLATE-3754](https://jira.translate5.net/browse/TRANSLATE-3754): LanguageResources - Fix tag handling in taking over matches from matchresource panel** <br>
When taking over matches from the matchpanel tag order of the source is applied to the target.

**[TRANSLATE-3751](https://jira.translate5.net/browse/TRANSLATE-3751): Editor general - Reduce log level for not found errors** <br>
Reduce log level of multiple errors.

**[TRANSLATE-3745](https://jira.translate5.net/browse/TRANSLATE-3745): t5memory - Querying segments with flipped tags between source and target does not work** <br>
When dealing with segments where the tag order has changed between source and target, the order of tags was saved wrong and restored wrong from t5memory when re-using such a segment. 

**[TRANSLATE-3735](https://jira.translate5.net/browse/TRANSLATE-3735): Editor general - Manual QA complete segment not editable, if segment is opened for editing** <br>
FIXED: Manual QA was disabled when segment opened

**[TRANSLATE-3697](https://jira.translate5.net/browse/TRANSLATE-3697): InstantTranslate - Missing whitespaces in InstantTranslate** <br>
Fix wrong newline conversion


## [7.1.4] - 2024-02-23

### Important Notes:
#### [TRANSLATE-3736](https://jira.translate5.net/browse/TRANSLATE-3736)
Fix or UI error when displaying tag errors.

#### [TRANSLATE-3716](https://jira.translate5.net/browse/TRANSLATE-3716)
By default single tags on the start and end of a segment will now be imported. See runtimeOptions.import.xlf.ignoreFramingTags

#### [TRANSLATE-3591](https://jira.translate5.net/browse/TRANSLATE-3591)
This is a backwards incompatible feature. If you need the old behavior, change the config value of the option runtimeOptions.LanguageResources.enableMtForNonUntranslatedSegments.
Please note: If you turn this option on again in the config, again for each segment opening costs at the MT will be generated.
 


### Bugfixes
**[TRANSLATE-3750](https://jira.translate5.net/browse/TRANSLATE-3750): t5memory - Fix deletion of TMs on fuzzy TM errors** <br>
In very rare cases TMs in t5memory get deleted.

**[TRANSLATE-3747](https://jira.translate5.net/browse/TRANSLATE-3747): Import/Export - Extend Placeables to also inspect contents of <ph> & <it> tags** <br>
Improve Placeables: scan the contents of <ph> and <it> tags instead of the tags

**[TRANSLATE-3743](https://jira.translate5.net/browse/TRANSLATE-3743): LanguageResources - Changes in the OpenAI API lead to errors when training a model** <br>
Updating OpenAI lib

**[TRANSLATE-3742](https://jira.translate5.net/browse/TRANSLATE-3742): t5memory - Fix resetting reorganize attempts** <br>
Fix error while saving segment to t5memory

**[TRANSLATE-3737](https://jira.translate5.net/browse/TRANSLATE-3737): SpellCheck (LanguageTool integration) - Warning instead of error when the target language is not supported by the spell checker** <br>
Warning instead of error when the target language is not supported by the spell checker.

**[TRANSLATE-3736](https://jira.translate5.net/browse/TRANSLATE-3736): Editor general - RootCause error: tagData is undefined** <br>
Fix for a problem when displaying tag errors popup.

**[TRANSLATE-3734](https://jira.translate5.net/browse/TRANSLATE-3734): Editor general - Reconnect and closed websocket connections** <br>
Fix for message bus reconnecting when connection is lost.

**[TRANSLATE-3732](https://jira.translate5.net/browse/TRANSLATE-3732): MatchAnalysis & Pretranslation - RootCause: Cannot read properties of null (reading 'getMetadata')** <br>
Fix for UI error when analysis load returns not results

**[TRANSLATE-3730](https://jira.translate5.net/browse/TRANSLATE-3730): Import/Export - across hotfolder bug fixing** <br>
Several smaller fixes in instruction.xml evaluation regarding the PM to be used.

**[TRANSLATE-3716](https://jira.translate5.net/browse/TRANSLATE-3716): Import/Export - Change default for runtimeOptions.import.xlf.ignoreFramingTags to "paired"** <br>
It often leads to problems for users, who do not know translate5 well enough, that the default setting for runtimeOptions.import.xlf.ignoreFramingTags is "all".
Because in some import formats there are stand-alone tags, that stand for words, and with "all" they would be excluded from the segment and miss as info for the translator and can not be moved with the text inside the segment.
Therefore the default is changed to runtimeOptions.import.xlf.ignoreFramingTags = "paired"

**[TRANSLATE-3690](https://jira.translate5.net/browse/TRANSLATE-3690): Workflows - workflow starts with "view only"** <br>
Fix for a problem where the initial task workflow step is set to a wrong value when we have default assigned user with workflow role "view only".

**[TRANSLATE-3679](https://jira.translate5.net/browse/TRANSLATE-3679): LanguageResources, Task Management - deselecting language resources in task creation wizard not saved** <br>
Fix for a problem where the resources association grid was not updated after task creating in the project overview.

**[TRANSLATE-3591](https://jira.translate5.net/browse/TRANSLATE-3591): Editor general - Only query MT in fuzzy panel of editor, if segment untranslated** <br>
So far with each opening of a segment, all match resources are queried.

In the future this should only happen for MT resources, if the segment is in the segment status "untranslated".

The old behavior can be turned on again by a new config options, overwritable on client, import and task level. It's name needs to be specified in the important release notes of this issue.


## [7.1.3] - 2024-02-14

### Important Notes:
#### [TRANSLATE-3404](https://jira.translate5.net/browse/TRANSLATE-3404)
t5memory v0.5 requires version >0.5.59
 


### Changed
**[TRANSLATE-3692](https://jira.translate5.net/browse/TRANSLATE-3692): TermPortal - Log deleted terms** <br>
Implement logging when term is deleted from a term collection.

**[TRANSLATE-3404](https://jira.translate5.net/browse/TRANSLATE-3404): t5memory - Change t5memory reorganize call to async** <br>
translate5 - 7.1.2: Added support of t5memory v0.5.x 
translate5 - 7.1.3: Provide fixes for migration command


### Bugfixes
**[TRANSLATE-3726](https://jira.translate5.net/browse/TRANSLATE-3726): Editor general - Commenting on segment does not update the progress** <br>
Fix for a problem when no workflow progress was registered when commenting on a segment.

**[TRANSLATE-3704](https://jira.translate5.net/browse/TRANSLATE-3704): LanguageResources - Increase timeout for requests to TildeMT to 1 min** <br>
Request timeout for TildeMT increased to 60 seconds


## [7.1.2] - 2024-02-09

### Important Notes:
#### [TRANSLATE-3404](https://jira.translate5.net/browse/TRANSLATE-3404)
t5memory v0.5 requires version >0.5.59
 


### Changed
**[TRANSLATE-3692](https://jira.translate5.net/browse/TRANSLATE-3692): TermPortal - Log deleted terms** <br>
Implement logging when term is deleted from a term collection.

**[TRANSLATE-3404](https://jira.translate5.net/browse/TRANSLATE-3404): t5memory - Change t5memory reorganize call to async** <br>
Added support of t5memory v0.5.x 

**[TRANSLATE-3332](https://jira.translate5.net/browse/TRANSLATE-3332): SpellCheck (LanguageTool integration) - New error type for languageTool** <br>
'Numbers'-category errors detected by SpellCheck's LanguageTool are now counted and shown in the left AutoQA panel


### Bugfixes
**[TRANSLATE-3706](https://jira.translate5.net/browse/TRANSLATE-3706): MatchAnalysis & Pretranslation - Pretranslation choses match with same matchrate independent of age** <br>
Use the newer TM match-rate in case there are more than 100% or greater match-rates.

**[TRANSLATE-3703](https://jira.translate5.net/browse/TRANSLATE-3703): file format settings - custom file extension for file filter not recognized and no UI error message** <br>
FIXED: Backend rejected file-type although matching file-format was set in the frontend

**[TRANSLATE-3698](https://jira.translate5.net/browse/TRANSLATE-3698): Editor general - User info command line tool error** <br>
Fix for user info command line tool.

**[TRANSLATE-3696](https://jira.translate5.net/browse/TRANSLATE-3696): Task Management - RootCause: Cannot read properties of null (reading 'get')** <br>
FIXED: task user special properties were not addable

**[TRANSLATE-3693](https://jira.translate5.net/browse/TRANSLATE-3693): Configuration - Custom field with regex UI validation stops project creation wizard** <br>
Fix for a custom field validations in project creation wizard

**[TRANSLATE-3689](https://jira.translate5.net/browse/TRANSLATE-3689): Editor general - No record in task action menu** <br>
Improve the task detection when action menu is created.

**[TRANSLATE-3688](https://jira.translate5.net/browse/TRANSLATE-3688): Client management - Advanced filters in task overview are not saved** <br>
FIXED: advanced filters are now saved as well

**[TRANSLATE-3687](https://jira.translate5.net/browse/TRANSLATE-3687): Editor general - RootCause error: record is undefined** <br>
Fix for UI error when trying to update edited segments in visual review layout.

**[TRANSLATE-3656](https://jira.translate5.net/browse/TRANSLATE-3656): Import/Export - Buttons do not work in project wizard, if moved to "burger" menu** <br>
FIXED: overflow-menu buttons not working in the 'User assignment defaults' step of project wizard

**[TRANSLATE-3613](https://jira.translate5.net/browse/TRANSLATE-3613): Editor general - Message on "no more segments in workflow" misleading** <br>
FIXED: misleading messages when editing inside filtered segments grid is reached top or bottom

**[TRANSLATE-3604](https://jira.translate5.net/browse/TRANSLATE-3604): Auto-QA - Consistency quality** <br>
FIXED: wrong translation for 'Inconsistent target' AutoQA label

**[TRANSLATE-3587](https://jira.translate5.net/browse/TRANSLATE-3587): Import/Export - navigation through fields in task creation wizard** <br>
FIXED: tabbable fields problem while mask is shown in project wizard

**[TRANSLATE-3568](https://jira.translate5.net/browse/TRANSLATE-3568): InstantTranslate - DeepL swallos full stop between sentences** <br>
Text was re-segmented if source language had to be auto-detected

**[TRANSLATE-3466](https://jira.translate5.net/browse/TRANSLATE-3466): Import/Export - TBX-import: reduce log data during import** <br>
Reduced logs for E1472 and E1446 so that total quantity of occurrences happened during import is logged once per event type, instead of logging each occurrence individually


## [7.1.1] - 2024-02-02

### Important Notes:
 


### Changed
**[TRANSLATE-3654](https://jira.translate5.net/browse/TRANSLATE-3654): t5memory - Improve t5memory status response handling** <br>
Improve t5memory status response handling

**[TRANSLATE-3586](https://jira.translate5.net/browse/TRANSLATE-3586): Editor general - Always show info icon in match rate panel** <br>
Info icon in the first column of a match-rate panel - is now always shown


### Bugfixes
**[TRANSLATE-3686](https://jira.translate5.net/browse/TRANSLATE-3686): Editor general - RootCause: Cannot read properties of null (reading 'forEach')** <br>
Fix for UI when loading qualities.

**[TRANSLATE-3685](https://jira.translate5.net/browse/TRANSLATE-3685): Auto-QA, Editor general - RootCause error: Cannot read properties of undefined (reading 'floating')** <br>
Fix for UI error when saving false positive with slow requests.

**[TRANSLATE-3684](https://jira.translate5.net/browse/TRANSLATE-3684): Editor general - RootCause error: resourceType is null** <br>
Fix for UI error when creating Language resources and selecting resource from the dropdown.

**[TRANSLATE-3682](https://jira.translate5.net/browse/TRANSLATE-3682): Editor general - RootCause error: Cannot read properties of null (reading 'get')** <br>
Fix for problem when selecting customer in task add wizard

**[TRANSLATE-3681](https://jira.translate5.net/browse/TRANSLATE-3681): Editor general - RootCause: Cannot read properties of null (reading 'getHtml')** <br>
Fix for UI error when filtering for qualities by clicking on the three. 

**[TRANSLATE-3680](https://jira.translate5.net/browse/TRANSLATE-3680): Client management - Action column in clients grid not resizeable** <br>
Fix for clients action column not resizable.

**[TRANSLATE-3678](https://jira.translate5.net/browse/TRANSLATE-3678): GroupShare integration, InstantTranslate - InstantTranslate does not use Groupshare TMs** <br>
Fix for a problem where group share results where not listed in instant translate.

**[TRANSLATE-3677](https://jira.translate5.net/browse/TRANSLATE-3677): Editor general - RootCause error: this.getMarkupImage is not a function** <br>
Fix for UI error when changing editor view modes.

**[TRANSLATE-3674](https://jira.translate5.net/browse/TRANSLATE-3674): Editor general - RootCause error: Cannot read properties of null (reading 'dom')** <br>
Fix for UI error when displaying tooltip in editor.

**[TRANSLATE-3673](https://jira.translate5.net/browse/TRANSLATE-3673): Editor general - FIX "Cannot read properties of undefined" from markup-decoration lib / Placeables** <br>
FIX potential JavaScript Error when decorating segments for SpellCheck

**[TRANSLATE-3671](https://jira.translate5.net/browse/TRANSLATE-3671): Client management - Dropdown "Client" does not work anymore after TRANSLATE-2276** <br>
Fix for global customer filter not working for tasks and resources.

**[TRANSLATE-3651](https://jira.translate5.net/browse/TRANSLATE-3651): MatchAnalysis & Pretranslation - Some segments are not pre-translated, although 100% matches exist in the TM** <br>
Fix pretranslation for repetitions

**[TRANSLATE-3642](https://jira.translate5.net/browse/TRANSLATE-3642): Auto-QA, Editor general - change default for tag check reference field to source** <br>
Changed default value for useSourceForReference config to 'Activated'

**[TRANSLATE-3641](https://jira.translate5.net/browse/TRANSLATE-3641): Repetition editor - Repetitions editor: Activate/deactivate target repetitions** <br>
Added ability to define whether target-only repetitions should be excluded from the default pre-selection in repetition editor

**[TRANSLATE-3623](https://jira.translate5.net/browse/TRANSLATE-3623): TermPortal - batch edit in term collection will lead to error value in termID is invalid** <br>
Fix for a problem when batch editing in term portal.

**[TRANSLATE-3217](https://jira.translate5.net/browse/TRANSLATE-3217): Editor general - RootCause: Invalid JSON - answer seems not to be from translate5 - x-translate5-version header is missing** <br>
5.9.0: added some debug code.
7.1.1: additional debugging code


## [7.1.0] - 2024-01-19

### Important Notes:
#### [TRANSLATE-3483](https://jira.translate5.net/browse/TRANSLATE-3483)
Defining and changing field can be high resource usage. Please do it with coordination with the translate5 support team.
 


### Added
**[TRANSLATE-3650](https://jira.translate5.net/browse/TRANSLATE-3650): Editor general - Special characters listed for all languages** <br>
Can be defined special characters in the editor to be available for all languages.

**[TRANSLATE-3533](https://jira.translate5.net/browse/TRANSLATE-3533): Import/Export, VisualReview / VisualTranslation - Placeables in translate5** <br>
Added capabilities to identify Placeables in xliff-tags. Placeables are single internal tags that will be shown with their text-content instead as tag. For identification XPaths have to be defined in the configuration.

**[TRANSLATE-3483](https://jira.translate5.net/browse/TRANSLATE-3483): Task Management - Custom project/task meta data fields** <br>
New feature where custom fields can be defined for a task.

**[TRANSLATE-2276](https://jira.translate5.net/browse/TRANSLATE-2276): Client management, LanguageResources, Task Management, User Management - Save customization of project, task, language resource, user and client management** <br>
Columns in main grids do now remember their order, visibility, sorting and filtering


### Changed
**[TRANSLATE-3636](https://jira.translate5.net/browse/TRANSLATE-3636): Auto-QA - FIX Quality Decorations in Segment Grid** <br>
FIX: Spellcheck decorations may have wrong positions and/or wrong Segment-Text in right-click layer in the segment-grid

**[TRANSLATE-3622](https://jira.translate5.net/browse/TRANSLATE-3622): Main back-end mechanisms (Worker, Logging, etc.) - Zip and upload data-directory to Indi Engine logger after pipeline completion** <br>
Translate5 instance logger improvements.


### Bugfixes
**[TRANSLATE-3669](https://jira.translate5.net/browse/TRANSLATE-3669): TBX-Import - Cross API connector was not working on php 8.1 due class loading problems** <br>
The Across TBX Import was not working anymore with php 8.1

**[TRANSLATE-3664](https://jira.translate5.net/browse/TRANSLATE-3664): sso - Missing header in proxy config** <br>
For https request the http host was set with wrong value leading SSO customers to be not detected based on the domain.

**[TRANSLATE-3662](https://jira.translate5.net/browse/TRANSLATE-3662): LanguageResources - Dictionary search language support** <br>
Check for dictionary supported languages before searching for result.

**[TRANSLATE-3661](https://jira.translate5.net/browse/TRANSLATE-3661): Okapi integration - Okapi config allows deletion of okapi instances even if in use** <br>
Okapi servers being in use by several tasks could be deleted over the UI, this is prevented now.

**[TRANSLATE-3658](https://jira.translate5.net/browse/TRANSLATE-3658): file format settings - File formats: Make format-check in the import-wizard dynamic** <br>
FIX: Check of added workfiles did not respect the extension-mapping of the selected bconf

**[TRANSLATE-3653](https://jira.translate5.net/browse/TRANSLATE-3653): t5memory - t5memory TMX Upload does not work anymore** <br>
The TMX upload was not working anymore in hosted environments

**[TRANSLATE-3652](https://jira.translate5.net/browse/TRANSLATE-3652): Import/Export - Remove wrong SRX rule from all languages** <br>
Remove erroneus SRX-rule from translate5 default File-format settings (BCONF)

**[TRANSLATE-3640](https://jira.translate5.net/browse/TRANSLATE-3640): Client management - email link to task not working for clients with own domain** <br>
Fix for translate5 url in email templates.

**[TRANSLATE-3635](https://jira.translate5.net/browse/TRANSLATE-3635): Auto-QA, Editor general - Usage of "target at import time" as source for tags: Only for bilingual tasks** <br>
Target at import time is considered to be a reference field for checking tags only for files where we did directly get the bilingual files in the import

**[TRANSLATE-3633](https://jira.translate5.net/browse/TRANSLATE-3633): VisualReview / VisualTranslation - Visual: Order of merged PDFs random** <br>
FIX: When merging PDFs for a Visual, the order of Files is now sorted by name

**[TRANSLATE-3617](https://jira.translate5.net/browse/TRANSLATE-3617): Editor general - Help button is not visible in editor** <br>
Fix for help button not visible in editor overview.



## [7.0.1] - 2024-01-08

### Important Notes:


### Changed
**[TRANSLATE-3632](https://jira.translate5.net/browse/TRANSLATE-3632): t5memory - Log if segment is not saved  to TM** <br>
Add check if a segment was updated properly in t5memory and if not - log that for debug purposes

**[TRANSLATE-3629](https://jira.translate5.net/browse/TRANSLATE-3629): Package Ex and Re-Import - Translator package import: Move checkbox for "save to TM" from upload window to sysconfig** <br>
Write segments to TM on package re-import is now configurable on customer and task level and is not available any more as separate checkbox on re-import dialogue.


### Bugfixes
**[TRANSLATE-3639](https://jira.translate5.net/browse/TRANSLATE-3639): Auto-QA, MatchAnalysis & Pretranslation - Inserted fuzzy should not write into "target at import time" field** <br>
Target text (at time of import / pretranslation) is now not updated anymore when applying match from translation memory match (was erroneously introduced in 7.0.0)

**[TRANSLATE-3638](https://jira.translate5.net/browse/TRANSLATE-3638): Auto-QA, TrackChanges - Tags checker doesn't ignore deleted tags** <br>
Fix bug when deleted tags weren't ignored during tags validation

**[TRANSLATE-3614](https://jira.translate5.net/browse/TRANSLATE-3614): InstantTranslate - TM match in instant translate ignored** <br>
Fix for translating segmented text in instant-translate so that more results come from TMs if assigned.


## [7.0.0] - 2023-12-19

### Important Notes:
#### [TRANSLATE-3436](https://jira.translate5.net/browse/TRANSLATE-3436)
To update to this version PHP 8.1.23 is required.
 


### Added
**[TRANSLATE-3436](https://jira.translate5.net/browse/TRANSLATE-3436): LanguageResources - Integrate GPT-4 with translate5 as translation engine** <br>
New Private Plugin "OpenAI" to use OpenAI-Models as language-resource and base functionality to fine-tune these models


### Bugfixes
**[TRANSLATE-3627](https://jira.translate5.net/browse/TRANSLATE-3627): Main back-end mechanisms (Worker, Logging, etc.) - HOTFIX: Progress reporting of Looped Segment Processing Workers does not work** <br>
FIX: progress of termtagger and spellcheck workers was not properly reported to GUI

**[TRANSLATE-3624](https://jira.translate5.net/browse/TRANSLATE-3624): InstantTranslate - Instant Translate will find no en-us terms** <br>
Fix: list all regional language results from term collections when searching with the main language code 

**[TRANSLATE-3590](https://jira.translate5.net/browse/TRANSLATE-3590): Main back-end mechanisms (Worker, Logging, etc.) - Create Globally usable API-request to replace usage of InstantTranslate in various places** <br>
Code cleanup: Centralize API-request from InsrtantTranslate as base-code


## [6.9.1] - 2023-12-18

### Important Notes:
 


### Added
**[TRANSLATE-3553](https://jira.translate5.net/browse/TRANSLATE-3553): TermPortal - Extend folder-based term import to work via sftp** <br>
translate5 - 6.9.0: Added support for terminology import from remote SFTP directory
translate5 - 6.9.1: Added additional config value check


### Bugfixes
**[TRANSLATE-3626](https://jira.translate5.net/browse/TRANSLATE-3626): t5memory - Write to instant translate t5memory memory** <br>
Fix for writing to instant-translate memory.

**[TRANSLATE-3619](https://jira.translate5.net/browse/TRANSLATE-3619): Editor general - SQL error when filtering repetitions with bookmarks** <br>
FIXED: sql-error when both bookbarks and repetiions filters are used

**[TRANSLATE-3419](https://jira.translate5.net/browse/TRANSLATE-3419): Task Management - Click on PM name in project overview opens mail with undefined address - and logs out user in certain cases** <br>
translate5 - 6.7.0: FIXED: 'mailto:undefined' links in PM names in Project overview
translate5 - 6.9.1: project task grid fix


## [6.9.0] - 2023-12-14

### Important Notes:
#### [TRANSLATE-3561](https://jira.translate5.net/browse/TRANSLATE-3561)
These changes will work properly only with t5memory after version 0.4.1056
 


### Added
**[TRANSLATE-3553](https://jira.translate5.net/browse/TRANSLATE-3553): TermPortal - Extend folder-based term import to work via sftp** <br>
Added support for terminology import from remote SFTP directory

**[TRANSLATE-3550](https://jira.translate5.net/browse/TRANSLATE-3550): sso - Add client field for IdP and SSO** <br>
Added new config to define customer number field in SSO claims.


### Changed
**[TRANSLATE-3582](https://jira.translate5.net/browse/TRANSLATE-3582): Editor general - Change behavior of reference field in editor** <br>
Reference field for tags validation is now considered to be "target at import time" not only if task is a review task, but also if "target at import time" contains some data.

**[TRANSLATE-3580](https://jira.translate5.net/browse/TRANSLATE-3580): LanguageResources - Remove NecTm plugin** <br>
NecTm plugin removed as deprecated

**[TRANSLATE-3561](https://jira.translate5.net/browse/TRANSLATE-3561): t5memory - Enable t5memory connector to load balance big TMs** <br>
translate5 - 6.8.0: Fix overflow error when importing very big files into t5memory by splitting the TM internally.
translate5 - 6.8.2: Fix for data tooltip


### Bugfixes
**[TRANSLATE-3612](https://jira.translate5.net/browse/TRANSLATE-3612): Main back-end mechanisms (Worker, Logging, etc.) - Password reset does not work** <br>
Fix for password reset

**[TRANSLATE-3609](https://jira.translate5.net/browse/TRANSLATE-3609): SpellCheck (LanguageTool integration), TermTagger integration - Detect horizonal scaling also behind single pool URL for a pooled service** <br>
Ebnable better horizonlal scaling for singular pool URLs for TermTagger & LanguageTool

**[TRANSLATE-3607](https://jira.translate5.net/browse/TRANSLATE-3607): t5memory - Non ASCII characters in document name leads to an error in t5memory** <br>
Fix for problem when segments are updated in t5memory and the response did contains non ASCII characters.

**[TRANSLATE-3598](https://jira.translate5.net/browse/TRANSLATE-3598): Editor general - Fix PHP 8.1 warnings** <br>
Fix several PHP 8.1 warnings

**[TRANSLATE-3597](https://jira.translate5.net/browse/TRANSLATE-3597): Editor general - Fix PHP 8.1 warnings** <br>
Fix several PHP 8.1 warnings

**[TRANSLATE-3596](https://jira.translate5.net/browse/TRANSLATE-3596): Editor general - Fix PHP 8.1 warnings** <br>
Fix several PHP 8.1 warnings

**[TRANSLATE-3595](https://jira.translate5.net/browse/TRANSLATE-3595): User Management - client PM can change password for admin users** <br>
FIX: client restricted PMs could edit user's with elevated roles

**[TRANSLATE-3584](https://jira.translate5.net/browse/TRANSLATE-3584): Configuration - Implement a outbound proxy config** <br>
In hosted environments it might be necessary to route the outgoing traffic (visual downloads or similar) over a configurable proxy.

**[TRANSLATE-3576](https://jira.translate5.net/browse/TRANSLATE-3576): LanguageResources - Microsoft and google language mapper problem** <br>
Fix for a problem with wrong language codes in google and microsoft resource.

**[TRANSLATE-3414](https://jira.translate5.net/browse/TRANSLATE-3414): Import/Export - sdlxliff comments produce several problems** <br>
Fix problem where sdlxliff comment are not correctly processed on import and export.

**[TRANSLATE-3284](https://jira.translate5.net/browse/TRANSLATE-3284): Task Management - Tasks in "competetive mode" get accepted automatically** <br>
FIXED: tasks are now not being auto-accepted when auto-opened after login


## [6.8.1] - 2023-12-07

### Important Notes:
 


### Changed
**[TRANSLATE-3608](https://jira.translate5.net/browse/TRANSLATE-3608): Configuration - Improve edit 100% matches config desciption** <br>
Improvement in 100% matches config (runtimeOptions.frontend.importTask.edit100PercentMatch) description.


### Bugfixes
**[TRANSLATE-3610](https://jira.translate5.net/browse/TRANSLATE-3610): Main back-end mechanisms (Worker, Logging, etc.) - FIX bug in Sanitization with empty params** <br>
FIX: Possible unneccessary exception when sanitizing params

**[TRANSLATE-3606](https://jira.translate5.net/browse/TRANSLATE-3606): Main back-end mechanisms (Worker, Logging, etc.), User Management - Session API authentication combined with apptokens leads to beeing the wrong user** <br>
FIX authentication via POST on the session-controller, where elevated credentials were delivered when called with an App-Token

**[TRANSLATE-3605](https://jira.translate5.net/browse/TRANSLATE-3605): LanguageResources - TM button for associated tasks missing** <br>
Fix problem where the TM button for associated tasks was not visible in resources overview.


## [6.8.0] - 2023-12-05

### Important Notes:
#### [TRANSLATE-3561](https://jira.translate5.net/browse/TRANSLATE-3561)
These changes will work properly only with t5memory after version 0.4.1056
 


### Changed
**[TRANSLATE-3561](https://jira.translate5.net/browse/TRANSLATE-3561): t5memory - Enable t5memory connector to load balance big TMs** <br>
Fix overflow error when importing very big files into t5memory by splitting the TM internally.

**[TRANSLATE-3537](https://jira.translate5.net/browse/TRANSLATE-3537): Import/Export - Process comments from xliff 1.2 files** <br>
XLF comments placed in note tags are now also imported and exported as task comments. The behavior is configurable.


### Bugfixes
**[TRANSLATE-3601](https://jira.translate5.net/browse/TRANSLATE-3601): VisualReview / VisualTranslation - Change default for processing of invisible texts in PDF converter in Visual** <br>
Changed default for processing of invisible text in the visual (Text visibility correction) to fix only fully occluded text


## [6.7.3] - 2023-12-01

### Important Notes:
 


### Added
**[TRANSLATE-3548](https://jira.translate5.net/browse/TRANSLATE-3548): Okapi integration - Show xml-tags configured as 'translate="no"' in format conversion as protected segments in translate5** <br>
Main bulk of this feature is Okapi development and to use it Okapi 1.46 is needed. It allows to configure xml tags in Okapi as 'translate="no"', but still show them as locked segments in translate5.


### Bugfixes
**[TRANSLATE-3588](https://jira.translate5.net/browse/TRANSLATE-3588): Editor general, VisualReview / VisualTranslation - Cleaning up the visual public symlinks does not work** <br>
FIX: cleanup for visual public URL symbolic links


## [6.7.2] - 2023-11-28

### Important Notes:
#### [TRANSLATE-3571](https://jira.translate5.net/browse/TRANSLATE-3571)
The import and task finish callbacks are now sending the proper content-type application/json; charset=utf-8 - what must be supported by your endpoint if using that feature.
 


### Changed
**[TRANSLATE-3562](https://jira.translate5.net/browse/TRANSLATE-3562): LanguageResources - Make name of TildeMT configurable in system configuration** <br>
TildeMT service name now can be configured

**[TRANSLATE-3547](https://jira.translate5.net/browse/TRANSLATE-3547): LanguageResources, t5memory - Change direct saving to tm to queue** <br>
If enabled segments in TMs will be updated asynchronously via queued worker (runtimeOptions.LanguageResources.tmQueuedUpdate)

**[TRANSLATE-3542](https://jira.translate5.net/browse/TRANSLATE-3542): Editor general - Enhance translate5 with more tooltips for better usability** <br>
Enhanced Translate5 and TermPortal tooltips

**[TRANSLATE-3421](https://jira.translate5.net/browse/TRANSLATE-3421): Main back-end mechanisms (Worker, Logging, etc.) - Organize test output and php errors from live instances based on Indi Engine** <br>
Internal improvements for automatic testing in development cycle


### Bugfixes
**[TRANSLATE-3583](https://jira.translate5.net/browse/TRANSLATE-3583): VisualReview / VisualTranslation - FIX Visual Image Test** <br>
Update Google libraries to solve API-test problems

**[TRANSLATE-3577](https://jira.translate5.net/browse/TRANSLATE-3577): Auto-QA - Missing DB indizes are leading to long running analysis** <br>
Due a missing DB index the analysis and pre-translation was taking to much time.

**[TRANSLATE-3573](https://jira.translate5.net/browse/TRANSLATE-3573): Main back-end mechanisms (Worker, Logging, etc.) - Fix start of task operations in case of exceptions** <br>
FIX: QA operation workers stay in database if start of task operation failed

**[TRANSLATE-3571](https://jira.translate5.net/browse/TRANSLATE-3571): API - Add missing content-type header in task import callback** <br>
The import callback was not sending a content-type, some callback implementations were not able to handle that.

**[TRANSLATE-3559](https://jira.translate5.net/browse/TRANSLATE-3559): Configuration, Test framework - Remove method \ZfExtended_Models_Config::loadListByNamePart** <br>
Remove a internal function using the system configuration in an incomplete way.

**[TRANSLATE-3496](https://jira.translate5.net/browse/TRANSLATE-3496): Main back-end mechanisms (Worker, Logging, etc.) - session code cleanup and performance improvement** <br>
translate5 - 6.7.0 
 * Loading performance of session data improved. (Step 1)
translate5 - 6.7.2
 * Storing session improved. (Step 2)



## [6.7.1] - 2023-11-08

### Important Notes:
 


### Bugfixes
**[TRANSLATE-3563](https://jira.translate5.net/browse/TRANSLATE-3563): Editor general - Fix plugin localized strings** <br>
Fix a problem in the plugin localizations preventing translate5 to be loaded after login.

**[TRANSLATE-3558](https://jira.translate5.net/browse/TRANSLATE-3558): InstantTranslate - InstantTranslate missing white space between 2 sentences in target** <br>
FIXED: Multiple sentences are now concatenated with whitespaces in-between.

**[TRANSLATE-3546](https://jira.translate5.net/browse/TRANSLATE-3546): Editor general, VisualReview / VisualTranslation - Editor user preferences not persistent, when task left in simple mode** <br>
FIXED: user preferences persistence on view mode change

**[TRANSLATE-1068](https://jira.translate5.net/browse/TRANSLATE-1068): API - Improve REST API on wrong usage** <br>
6.7.1: fix for special use case when authenticating against API session endpoint
6.7.0: API requests (expect file uploading requests) can now understand JSON in raw body, additionally to the encapsulated JSON in a data form field. Also a proper HTTP error code is sent when providing invalid JSON.


## [6.7.0] - 2023-11-03

### Important Notes:
#### [TRANSLATE-3526](https://jira.translate5.net/browse/TRANSLATE-3526)
Reminder Thomas: remove workaround in elasticcloud after deployment!

#### [TRANSLATE-3521](https://jira.translate5.net/browse/TRANSLATE-3521)
All config levels are resetted to there desired original value. So customizations as needed for example on demo installations are reset.

#### [TRANSLATE-1068](https://jira.translate5.net/browse/TRANSLATE-1068)
Update API documentation on release.
 


### Added
**[TRANSLATE-3549](https://jira.translate5.net/browse/TRANSLATE-3549): User Management - Delete users from list after set time** <br>
New feature that allows to automatically delete SSO users that have not logged in for a set period of time

**[TRANSLATE-3544](https://jira.translate5.net/browse/TRANSLATE-3544): InstantTranslate - add keyboard shortcut for "translate" in instant translate** <br>
If auto-translate is disabled in instant translate, users now can run translations with a keyboard shortcut (alt + enter).

**[TRANSLATE-3407](https://jira.translate5.net/browse/TRANSLATE-3407): Editor general, Repetition editor - Filter only repetitions except first** <br>
It's now possible to show repetitions excluding first occurrences of each repetition group


### Changed
**[TRANSLATE-3557](https://jira.translate5.net/browse/TRANSLATE-3557): t5memory - Improve fuzzy analysis speed** <br>
Internal fuzzy speeded up by omitting flushing memory on each segment update in t5memory

**[TRANSLATE-3555](https://jira.translate5.net/browse/TRANSLATE-3555): Task Management - Flexibilize task deletion and archiving trigger** <br>
Add flexibility to task auto-deletion. Now user can provide workflow statuses at which task will be archived and deleted from task list 

**[TRANSLATE-3531](https://jira.translate5.net/browse/TRANSLATE-3531): t5memory - Improve memory:migrate CLI command** <br>
For not exportable memories a create-empty option is added to the memory:migrate CLI command

**[TRANSLATE-3530](https://jira.translate5.net/browse/TRANSLATE-3530): ConnectWorldserver - Plugin ConnectWorldserver: add DueDate** <br>
Added DueDate for tasks created by plugin ConnectWorldserver

**[TRANSLATE-3520](https://jira.translate5.net/browse/TRANSLATE-3520): Translate5 CLI - Improve internal translation package creation** <br>
Implemented a CLI command to import the internal translations as translate5 task.

**[TRANSLATE-3418](https://jira.translate5.net/browse/TRANSLATE-3418): Main back-end mechanisms (Worker, Logging, etc.) - Make toast messages closeable, when clicking somewhere** <br>
Toast messages are now closeable

**[TRANSLATE-3364](https://jira.translate5.net/browse/TRANSLATE-3364): Editor general, SpellCheck (LanguageTool integration) - Show and take over correction proposals of spellcheck also by keyboard** <br>
Added CTRL+R shortcut for showing replacement suggestions when the cursor is inside an spellcheck-highlighted word in an open segment editor

**[TRANSLATE-3363](https://jira.translate5.net/browse/TRANSLATE-3363): Auto-QA, Editor general, SpellCheck (LanguageTool integration) - Keyboard short-cuts to set false positives** <br>
Added ability to use CTRL + ALT + DIGIT keyboard shortcut to toggle false positive flag on selected segment's qualities

**[TRANSLATE-3315](https://jira.translate5.net/browse/TRANSLATE-3315): Auto-QA - Enhance false positive pop-up, that appears on right-click on error** <br>
Enhanced the way of how false-positives  flag can be spreaded across similar AutoQA errors

**[TRANSLATE-3314](https://jira.translate5.net/browse/TRANSLATE-3314): Auto-QA - "Only errors" in AutoQA in the editor should be default setting** <br>
Default option in AutoQA dropdown at the top left is changed from 'Show all' to 'Only errors'


### Bugfixes
**[TRANSLATE-3556](https://jira.translate5.net/browse/TRANSLATE-3556): MatchAnalysis & Pretranslation - Timeout on segment view creation on large imports** <br>
Fixing a problem with the initializing of matchanalysis workers producing strange materialized view timeouts on larger imports.

**[TRANSLATE-3540](https://jira.translate5.net/browse/TRANSLATE-3540): Export - problems with excel ex and re import** <br>
Fixed that the task menu is updated directly after exporting a task as excel so that re-import button is shown without reloading the task overview.

**[TRANSLATE-3529](https://jira.translate5.net/browse/TRANSLATE-3529): InstantTranslate - writetm - Call to a member function getId() on null** <br>
Made the /instanttranslateapi/writetm endpoint more robust against missing or wrong data in request.

**[TRANSLATE-3527](https://jira.translate5.net/browse/TRANSLATE-3527): TermPortal - TermPortal batch edit "select all" leads to error: param "termid" is not given** <br>
Fixed batch-editing problem popping when all-terms-except-certain selection have no except-certain terms

**[TRANSLATE-3526](https://jira.translate5.net/browse/TRANSLATE-3526): Import/Export, VisualReview / VisualTranslation - Export not possible after server movement** <br>
Some specific file formats did store an absolute file path which prevents server movements.

**[TRANSLATE-3525](https://jira.translate5.net/browse/TRANSLATE-3525): VisualReview / VisualTranslation - Video-Pathes in visual not ready for use in docker cloud** <br>
FIX: Pathes of linked videos in Visual contained absolute paths on server, making problems on changing server location

**[TRANSLATE-3523](https://jira.translate5.net/browse/TRANSLATE-3523): Auto-QA - Allow tag error if error already exists in reference** <br>
Change the way how duplicated tags are parsed during import if they are already duplicated in the imported content.

**[TRANSLATE-3522](https://jira.translate5.net/browse/TRANSLATE-3522): Editor general - Project focus route in URL does not work** <br>
Fix problem where project or task was not being focused when clicking on a link containing a direct task route.

**[TRANSLATE-3521](https://jira.translate5.net/browse/TRANSLATE-3521): Configuration, Translate5 CLI - Config CLI command was resetting the config level to 1** <br>
Due a bug on the CLI config command the config level of changed values was reset to system level, so the config was not changeable in the UI anymore.

**[TRANSLATE-3514](https://jira.translate5.net/browse/TRANSLATE-3514): Editor general - Fix several invalid class references** <br>
Several invalid class references and other coding problems are fixed.

**[TRANSLATE-3513](https://jira.translate5.net/browse/TRANSLATE-3513): Comments - Blocked segments can be commented and then are unblocked** <br>
Blocked and locked segments no longer can be commented in translate5 if not explicitly allowed by ACL.

**[TRANSLATE-3512](https://jira.translate5.net/browse/TRANSLATE-3512): Auto-QA - Missing tags cannot be inserted in the editor** <br>
New config useSourceForReference whose purpose is to choose the reference field for review tasks.
Fixed some error message to make it more obvious which field tags are compared to
Shortcuts like ctrl+insert, ctrl+comma+digit are now working based on reference field tags, but not source

**[TRANSLATE-3509](https://jira.translate5.net/browse/TRANSLATE-3509): Task Management - project ID filter closes after inserting first character** <br>
Fixed filter for ID-column in projects view where the filter dialogue was closing to fast.

**[TRANSLATE-3508](https://jira.translate5.net/browse/TRANSLATE-3508): Editor general - changed error message when long segments cannot be saved to TM** <br>
Improved error message on saving large segments to t5memory TM.

**[TRANSLATE-3496](https://jira.translate5.net/browse/TRANSLATE-3496): Main back-end mechanisms (Worker, Logging, etc.) - session code cleanup and performance improvement** <br>
Loading performance of session data improved. (Step 1)

**[TRANSLATE-3485](https://jira.translate5.net/browse/TRANSLATE-3485): LanguageResources, OpenTM2 integration - T5memory: add Export-call to clone & reorganize, log invalid segments** <br>
FIXES t5memory: 
* add import-call before clone & reorganize calls to fix updated segments missing
* add logging on reorganize for invalid segments when cloning

**[TRANSLATE-3463](https://jira.translate5.net/browse/TRANSLATE-3463): Auto-QA - Deactivation AutoQA for Import queues the AutoQA-Workers nevertheless** <br>
FIX: AutoQA-Workers have been queued even when the AutoQA was completely disabled for the Import

**[TRANSLATE-3456](https://jira.translate5.net/browse/TRANSLATE-3456): t5memory - Error-Message that a segment could not be saved back to TM not shown** <br>
FIX: Error-Message that a segment could not be saved back to TM was not shown in the frontend

**[TRANSLATE-3427](https://jira.translate5.net/browse/TRANSLATE-3427): Import/Export - Reference files from import zip package are not imported** <br>
Fix problem where reference files where not imported from zip packages.

**[TRANSLATE-3419](https://jira.translate5.net/browse/TRANSLATE-3419): Task Management - Click on PM name in project overview opens mail with undefined address - and logs out user in certain cases** <br>
FIXED: 'mailto:undefined' links in PM names in Project overview

**[TRANSLATE-3390](https://jira.translate5.net/browse/TRANSLATE-3390): Auto-QA - Filter is reset, if autoqa error is marked as false positive** <br>
AutoQA filter does now keep selection on False Positive change for qualities

**[TRANSLATE-3316](https://jira.translate5.net/browse/TRANSLATE-3316): Editor general, Search & Replace (editor) - Mysql wildcards not escaped when using search and replace and grid filters** <br>
Mysql wildcards (% and _  ) are now escaped when searching with search and replace and with the grid filters.

**[TRANSLATE-3300](https://jira.translate5.net/browse/TRANSLATE-3300): TermTagger integration - Terms that contain xml special chars are not tagged** <br>
Replaced non-breaking spaces with ordinary spaces before feeding tbx-data to TermTagger

**[TRANSLATE-3291](https://jira.translate5.net/browse/TRANSLATE-3291): Editor general - Sort terms in TermPortlet of the editor according to their order in the segment** <br>
Terms in the right-side Terminology-panel are now sorted in the order they appear in segment source

**[TRANSLATE-1068](https://jira.translate5.net/browse/TRANSLATE-1068): API - Improve REST API on wrong usage** <br>
API requests (expect file uploading requests) can now understand JSON in raw body, additionally to the encapsulated JSON in a data form field. Also a proper HTTP error code is sent when providing invalid JSON.


## [6.6.1] - 2023-10-04

### Important Notes:
 


### Added
**[TRANSLATE-3504](https://jira.translate5.net/browse/TRANSLATE-3504): VisualReview / VisualTranslation - Improve t5memory cli management** <br>
Added a new command for deleting t5memory language resource

**[TRANSLATE-1436](https://jira.translate5.net/browse/TRANSLATE-1436): TermPortal - Add or propose terminology directly from translate5 task** <br>
translate5 - 6.6.0: Added ability to propose terminology right from the opened segment in the editor
translate5 - 6.6.1: Additional UI improvements


### Bugfixes
**[TRANSLATE-3510](https://jira.translate5.net/browse/TRANSLATE-3510): Main back-end mechanisms (Worker, Logging, etc.) - Remove error log summary mail** <br>
The error log summary e-mail is removed in favour of the error log available in the UI.

**[TRANSLATE-3497](https://jira.translate5.net/browse/TRANSLATE-3497): Editor general, Search & Replace (editor) - "replace all" disabled** <br>
'Replace all' button is now disabled if task is really opened by more than one user

**[TRANSLATE-3487](https://jira.translate5.net/browse/TRANSLATE-3487): Editor general - Taking over fuzzy matches in the UI may lead to corrupted internal tags** <br>
6.5.4: FIX: Segments with more then 9 tags were producing errors in the UI
6.5.3: Taking over fuzzy matches in the UI was producing corrupted internal tags. In the Editor the tags were looking correctly, but on database level they did contain the wrong content. 
6.5.5: Fix problem with locked segment tag
6.6.1: Fix problem in old safari browsers


## [6.6.0] - 2023-09-29

### Important Notes:
 


### Added
**[TRANSLATE-3403](https://jira.translate5.net/browse/TRANSLATE-3403): TermPortal - Show history of term or attribute in TermPortal** <br>
Added ability to show editing history for terms and attributes

**[TRANSLATE-1436](https://jira.translate5.net/browse/TRANSLATE-1436): TermPortal - Add or propose terminology directly from translate5 task** <br>
Added ability to propose terminology right from the opened segment in the editor


### Changed
**[TRANSLATE-3500](https://jira.translate5.net/browse/TRANSLATE-3500): ConnectWorldserver - Plugin ConnectWorldserver: finished task will (sometimes) not be transfered back to Worldserver** <br>
If connection to Worldserver does not exist, transfer back to Worldserver does not happen, but the task in Translate5 was finished nevertheless.
Now there is a check so its not possible to finish the task any more and a "connection-error" is shown to the user.

**[TRANSLATE-3408](https://jira.translate5.net/browse/TRANSLATE-3408): InstantTranslate - Implement proper segmentation for InstantTranslate** <br>
Improved segmentation for InstantTranslate to work like the  target segmentation of Okapi


### Bugfixes
**[TRANSLATE-3503](https://jira.translate5.net/browse/TRANSLATE-3503): VisualReview / VisualTranslation - If pdf file contains brackets import fails** <br>
Fixed bug which caused task containing PDF files with square brackets in name fail to import

**[TRANSLATE-3477](https://jira.translate5.net/browse/TRANSLATE-3477): User Management - Add missing ACL right and role documentation** <br>
Added ACL rights and role documentation.


## [6.5.5] - 2023-09-27

### Important Notes:
 


### Bugfixes
**[TRANSLATE-3499](https://jira.translate5.net/browse/TRANSLATE-3499): VisualReview / VisualTranslation - Set --correct-text-visibility for pdfconverter via GUI** <br>
Added new config option runtimeOptions.plugins.VisualReview.pdfcorrectTextVisibility which changes text visibility in PDF which contains for example image overlays / watersigns like "draft" or similar things hiding the real text.

**[TRANSLATE-3487](https://jira.translate5.net/browse/TRANSLATE-3487): Editor general - Taking over fuzzy matches in the UI may lead to corrupted internal tags** <br>
6.5.4: FIX: Segments with more then 9 tags were producing errors in the UI
6.5.3: Taking over fuzzy matches in the UI was producing corrupted internal tags. In the Editor the tags were looking correctly, but on database level they did contain the wrong content. 
6.5.5: Fix problem with locked segment tag

**[TRANSLATE-3289](https://jira.translate5.net/browse/TRANSLATE-3289): TermPortal - Login deletes hash of TermPortal URL** <br>
Addressbar location hash is now preserved on login, if applicable


## [6.5.4] - 2023-09-26
### Bugfixes
**[TRANSLATE-3487](https://jira.translate5.net/browse/TRANSLATE-3487): Editor general - Taking over fuzzy matches in the UI may lead to corrupted internal tags** <br>
FIX: Segments with more then 9 tags were producing errors in the UI

## [6.5.3] - 2023-09-22
### Important Notes:

### Added
**[TRANSLATE-3489](https://jira.translate5.net/browse/TRANSLATE-3489): Okapi integration - Enhance figma default xml conversion settings** <br>
ENHANCEMENT: Fix FIGMA file-format settings regarding whitespace


### Changed
**[TRANSLATE-3474](https://jira.translate5.net/browse/TRANSLATE-3474): TermPortal - Show explaining text, when no filters are set.** <br>
Added explaining text for active filters field when none are in use

**[TRANSLATE-3473](https://jira.translate5.net/browse/TRANSLATE-3473): TermPortal - Make info about TermCollection and Client bold in Termportal middle column** <br>
Font for Client and TermCollection names in Siblings-panel is now bolder and bigger

**[TRANSLATE-3472](https://jira.translate5.net/browse/TRANSLATE-3472): Editor general - Show match resource name in match panel of translate5 editor** <br>
LanguageResource name is now shown in addition to match rate value in 'Match Rate' column within Match panel

**[TRANSLATE-3241](https://jira.translate5.net/browse/TRANSLATE-3241): OpenTM2 integration - T5memory automatic reorganize and via CLI** <br>
translate - 5.9.4
Added two new commands: 
  - t5memory:reorganize for manually triggering translation memory reorganizing
  - t5memory:list - for listing all translation memories with their statuses
Add new config for setting up error codes from t5memory that should trigger automatic reorganizing
Added automatic translation memory reorganizing if appropriate error appears in response from t5memory engine

translate - 6.2.0
 -  Fix the status check for GroupShare language resources

translate - 6.5.3
-   CLI improvement


### Bugfixes
**[TRANSLATE-3495](https://jira.translate5.net/browse/TRANSLATE-3495): Editor general - FIX whitespace tag-check to cope with frontend does not correctly number whitespace-tags** <br>
FIX: Numbering of whitespace-tags may be faulty due to frontend-errors leading to incorrect  tag-errors

**[TRANSLATE-3490](https://jira.translate5.net/browse/TRANSLATE-3490): Auto-QA - AutoQA: Internal Tag-Check does not detect tags with incorrect order on the same index** <br>
FIX: AutoQA did not detect overlapping/interleaving tags when they are on the same index

**[TRANSLATE-3487](https://jira.translate5.net/browse/TRANSLATE-3487): Editor general - Taking over fuzzy matches in the UI may lead to corrupted internal tags** <br>
Taking over fuzzy matches in the UI was producing corrupted internal tags. In the Editor the tags were looking correctly, but on database level they did contain the wrong content. 

**[TRANSLATE-3484](https://jira.translate5.net/browse/TRANSLATE-3484): API - Low full task listing on large instances** <br>
The full listing of tasks via API is reduced to the task data, no additional sub data like quality stats etc per task is added any more to improve loading speed of such a request. 

**[TRANSLATE-3478](https://jira.translate5.net/browse/TRANSLATE-3478): OpenId Connect - Open task for editing with SSO enabled** <br>
Fix: start task editing from a link with SSO authentication does not work

**[TRANSLATE-3461](https://jira.translate5.net/browse/TRANSLATE-3461): Authentication, Editor general - Use http header fields only lowercase** <br>
FIX: evaluation of sent request headers is case-insensitive now

**[TRANSLATE-3454](https://jira.translate5.net/browse/TRANSLATE-3454): t5memory - Analysis runs through although t5memories are in state of reorganisation** <br>
All connection errors are logged now while match analysis, if match analysis is incomplete due such problems an error message is shown on the analysis page.

**[TRANSLATE-3444](https://jira.translate5.net/browse/TRANSLATE-3444): Main back-end mechanisms (Worker, Logging, etc.) - ERROR in core: E9999 - Cannot refresh row as parent is missing** <br>
Fix for back-end error when authentication an user.

**[TRANSLATE-3292](https://jira.translate5.net/browse/TRANSLATE-3292): Editor general - List all homonyms in right-side TermPortlet of the editor** <br>
Now the other homonyms are shown in the right-side Terminology-panel as well


## [6.5.2] - 2023-09-05

### Important Notes:
#### [TRANSLATE-3451](https://jira.translate5.net/browse/TRANSLATE-3451)
This fix cleans inconsistent entries in the user default associations - if there are any. The deleted entries are listed in the system log. Please check the log and readd them if necessary. The inconsistency was due invalid workflow and workflowStep combination, which can only happen due manual changes in the DB.

#### [TRANSLATE-3048](https://jira.translate5.net/browse/TRANSLATE-3048)
This Feature changes the way the T5-API can be accessed: An App-Token MUST be used from now on to request the API
externally. t5connect must be setup to use App-Tokens !!
 


### Added
**[TRANSLATE-3376](https://jira.translate5.net/browse/TRANSLATE-3376): Editor general - Select a term anywhere and hit F3 to search the Concordance** <br>
Concordance search now works for source/target-columns even if editor is not opened


### Changed
**[TRANSLATE-3470](https://jira.translate5.net/browse/TRANSLATE-3470): Test framework - Add option to skip certain tests to test:runall command** <br>
ENHANCEMENT: add option to skip certain tests in test-commands

**[TRANSLATE-3467](https://jira.translate5.net/browse/TRANSLATE-3467): Installation & Update - Implement a instance specific notification facility** <br>
In the optional file client-specific/instance-notes.md specific notes for updating and downtime can be noted. The file is printed on each usage of the maintenance and status command so that admin is remembered to that important notes regarding update and downtime.


### Bugfixes
**[TRANSLATE-3468](https://jira.translate5.net/browse/TRANSLATE-3468): Main back-end mechanisms (Worker, Logging, etc.) - Fix Hotfolder faulty namespaces in the SQL files** <br>
FIX: Wrong SQL in Across Hotfolder plugin

**[TRANSLATE-3464](https://jira.translate5.net/browse/TRANSLATE-3464): Main back-end mechanisms (Worker, Logging, etc.) - Awkward Code in base Entity-class may leads to memory buildup** <br>
FIX: inappropriate code in entity-base-class may leads to high memory-consumption

**[TRANSLATE-3457](https://jira.translate5.net/browse/TRANSLATE-3457): User Management - Client-PM / User Manegment: Roles "No rights" & "Basic" appear mistakenly in the user-form** <br>
FIX: roles "no rights" & "basic" mistakenly appeared in the user-editor form

**[TRANSLATE-3451](https://jira.translate5.net/browse/TRANSLATE-3451): Client management, Workflows - Fix wrong foreign key usage and introduce simple workflow management CLI commands** <br>
This fix cleans inconsistent entries in the user default associations - if there are any and adds proper foreign keys. The deleted entries are listed in the system log. Please check the log and readd them if necessary. The inconsistency was due invalid workflow and workflowStep combination, which can only happen due manual changes in the DB.

**[TRANSLATE-3450](https://jira.translate5.net/browse/TRANSLATE-3450): Import/Export - XLF x tags with non unique IDs lead to duplicated tags after import** <br>
XLF with duplicated x tag ids in the same segment were producing wrong tag numbers on import.

**[TRANSLATE-3449](https://jira.translate5.net/browse/TRANSLATE-3449): Editor general - Taking matches with tags ignores the tag numbers** <br>
Fixed calculating tag numbers when setting TM match to segment editor

**[TRANSLATE-3448](https://jira.translate5.net/browse/TRANSLATE-3448): Main back-end mechanisms (Worker, Logging, etc.) - Missing worker dependencies** <br>
FIX: Task Operations may unexpectedly terminated before doing anything since the workers have been queued in state "scheduled"
FIX: Quality Operation queued workers even if completely deactivated
CARE: checked worker dependencies, added commandline-tool to visualize the dependencies

**[TRANSLATE-3445](https://jira.translate5.net/browse/TRANSLATE-3445): LanguageResources - Google connector: wrong language compare** <br>
Fix for wrong language compare in google connector.

**[TRANSLATE-3440](https://jira.translate5.net/browse/TRANSLATE-3440): TermPortal - Misunderstandable message, if no Default-PM for term-translations is defined** <br>
Improved message shown if no Default-PM for term-translations is defined

**[TRANSLATE-3236](https://jira.translate5.net/browse/TRANSLATE-3236): TermPortal - Some attribute values need to change in the term translation workflow** <br>
Improved import logic for 'Created/Updated At/By' and 'Gender' tbx attributes

**[TRANSLATE-3138](https://jira.translate5.net/browse/TRANSLATE-3138): Client management - Set filter in project and Clients grids does not reselect the row** <br>
Improved auto-selection logic for Projects/Clients grids when filters are used

**[TRANSLATE-3048](https://jira.translate5.net/browse/TRANSLATE-3048): Editor general - CSRF Protection for translate5** <br>
translate5 - 6.0.0
- CSRF (Cross Site Request Forgery) Protection for translate5 with a CSRF-token. Important info for translate5 API users: externally the translate5 - API can only be accessed with an App-Token from now on.
translate5 - 6.0.2
- remove CSRF protection for automated cron calls
translate5 - 6.5.2
- additional action protected


## [6.5.1] - 2023-08-04

### Important Notes:
 


### Bugfixes
**[TRANSLATE-3442](https://jira.translate5.net/browse/TRANSLATE-3442): Client management - Role Client-PM must have Customer-management enabled to have customers available in other views** <br>
FIX: Role "PM selected Clients" must have Customer management enabled to have accessible Customers in other management-views

**[TRANSLATE-3441](https://jira.translate5.net/browse/TRANSLATE-3441): Editor general - Translate5 UI errors** <br>
Multiple fixes for UI errors.

**[TRANSLATE-3433](https://jira.translate5.net/browse/TRANSLATE-3433): VisualReview / VisualTranslation - Segment selection/scrolling may leads to wrong "segment not found" toasts** <br>
translate5 - 6.5.0: BUG: segment selection/scrolling may leads to wrong "segment not found" toasts
translate5 - 6.5.1: Additional improvement

**[TRANSLATE-3422](https://jira.translate5.net/browse/TRANSLATE-3422): TBX-Import - Language mapping does not work correctly for TBX, that are imported in a zip** <br>
Language matching is improved when importing TBX file in import zip package.


## [6.5.0] - 2023-07-28

### Important Notes:
 


### Added
**[TRANSLATE-3207](https://jira.translate5.net/browse/TRANSLATE-3207): LanguageResources, TermPortal - Extend TBX import with images from zip folder** <br>
Added support for terminology images to be imported/exported in zip-archive

**[TRANSLATE-3164](https://jira.translate5.net/browse/TRANSLATE-3164): VisualReview / VisualTranslation - Pivot language preview in the visual layout** <br>
Plugin Visual: In the (left) source layout for tasks with available pivot now a toggle button exists, that will switch between source and pivot language. Please note, that the pivot-view will use the reflown Wysiwyg-layout with all known limitations.

**[TRANSLATE-3031](https://jira.translate5.net/browse/TRANSLATE-3031): Client management, LanguageResources, Task Management, User Management - Multitenancy of management interfaces** <br>
Add role "PM selected clients" which enables to create PMs which are restricted to certain clients (multitenancy)


### Changed
**[TRANSLATE-3432](https://jira.translate5.net/browse/TRANSLATE-3432): Main back-end mechanisms (Worker, Logging, etc.) - Logger to catch more info about no access exception** <br>
Added special logging improvement for certain backend error.

**[TRANSLATE-3398](https://jira.translate5.net/browse/TRANSLATE-3398): Workflows - Extend translate5 mail on task status change** <br>
ENHANCEMENT: It can be configured if the changed segments email contains the commented segments and if the "Target text(at time of import)" is shown.

**[TRANSLATE-3396](https://jira.translate5.net/browse/TRANSLATE-3396): VisualReview / VisualTranslation - Visual WYSIWYG: Pages of the visual remain untranslated when database is very slow** <br>
FIX: When the database is very slow, the visual Wysiwyg may remain untranslated in sections

**[TRANSLATE-3378](https://jira.translate5.net/browse/TRANSLATE-3378): Test framework - Add tests for TildeMT plugin** <br>
Added API test for TildeMT plugin using a fake-API

**[TRANSLATE-3109](https://jira.translate5.net/browse/TRANSLATE-3109): User Management - UI for appTokens** <br>
For API users: Implemented a administration for application auth tokens in the UI. Improved according CLI commands to list, delete app tokens and set expires date with CLI.



### Bugfixes
**[TRANSLATE-3439](https://jira.translate5.net/browse/TRANSLATE-3439): VisualReview / VisualTranslation - Visual: FIX Image-Import for monochrome or transparent images** <br>
FIX: When images as review-source in the Visual are completely transparent or  monochrome the color-processing fails with an unhandled exception

**[TRANSLATE-3438](https://jira.translate5.net/browse/TRANSLATE-3438): TermPortal, TermTagger integration - TermPortal: Custom attribute names are not reflected in translate5s editor** <br>
FIXED: Term-portlet attributes labels problem 

**[TRANSLATE-3437](https://jira.translate5.net/browse/TRANSLATE-3437): Editor general - No way to save segment with MQM tags** <br>
Fixed bug which caused an error on saving segment with MQM tag

**[TRANSLATE-3435](https://jira.translate5.net/browse/TRANSLATE-3435): Authentication - Sessions are not cleaned up in DB, Logins frequently fail (mayby due to faulty db-session-data)** <br>
FIX: expired sessions were not cleaned anymore leading to potential problems with the login. Other quirks also could lead to multiple entries for the unique-id

**[TRANSLATE-3433](https://jira.translate5.net/browse/TRANSLATE-3433): VisualReview / VisualTranslation - Segment selection/scrolling may leads to wrong "segment not found" toasts** <br>
BUG: segment selection/scrolling may leads to wrong "segment not found" toasts

**[TRANSLATE-3431](https://jira.translate5.net/browse/TRANSLATE-3431): Editor general - Pasting content when segments editor is closed** <br>
FIX: solve potential problem when pasting content in the segment-editor very fast

**[TRANSLATE-3430](https://jira.translate5.net/browse/TRANSLATE-3430): MatchAnalysis & Pretranslation - Match Ranges & Pricing: changing preset should be possible for PM only** <br>
Pricing preset now can be changed by PM only

**[TRANSLATE-3402](https://jira.translate5.net/browse/TRANSLATE-3402): Okapi integration - Hotfix: delete deepl glossary on deleting termcollection** <br>
translate - 6.4.3: When deleting a termcollection the corresponding DeepL glossary was not deleted. This is fixed now.
translate - 6.5.0: Change wrong title in change-log

**[TRANSLATE-3304](https://jira.translate5.net/browse/TRANSLATE-3304): Package Ex and Re-Import - Improve re-import segment alignment** <br>
Different segment alignment will be used base on the task version. All tasks older then translate5 - 6.5.0 will use different segment alignment.

**[TRANSLATE-3303](https://jira.translate5.net/browse/TRANSLATE-3303): Import/Export - Generated mid is not unique enough** <br>
The XLF re-import had problems if in a package segments had the same segment ID. Now the generation of the ID is changed to be really unique.

**[TRANSLATE-2831](https://jira.translate5.net/browse/TRANSLATE-2831): Configuration - Repetition editor options do not appear in client overwrites** <br>
Fix config level of Repetition editor options


## [6.4.3] - 2023-07-13

### Important Notes:
 


### Bugfixes
**[TRANSLATE-3426](https://jira.translate5.net/browse/TRANSLATE-3426): Editor general - Error while trying to set content to editor from matches** <br>
Fix for problem when taking over language resources suggested translations can lead to UI error

**[TRANSLATE-3425](https://jira.translate5.net/browse/TRANSLATE-3425): Import/Export - Tags imported from across get wrong id** <br>
In across xliff the tags may use a custom unique id instead the default id attribute which leads to problems with duplicated tags which had to be repaired manually in the past. Now the across ID is used instead.

**[TRANSLATE-3424](https://jira.translate5.net/browse/TRANSLATE-3424): OpenTM2 integration - Tag mismatch in t5memory results due nonnumeric rids** <br>
Tags from segments may get removed when taking over from t5memory due mismatching tag ids.

**[TRANSLATE-3402](https://jira.translate5.net/browse/TRANSLATE-3402): DeepL integration - Hotfix: delete deepl glossary on deleting termcollection** <br>
When deleting a termcollection the corresponding DeepL glossary was not deleted. This is fixed now.


## [6.4.2] - 2023-07-11

### Important Notes:
#### [TRANSLATE-3417](https://jira.translate5.net/browse/TRANSLATE-3417)
pdfconverter docker image update is required
 


### Changed
**[TRANSLATE-3417](https://jira.translate5.net/browse/TRANSLATE-3417): VisualReview / VisualTranslation - Skip optimization step in pdfconverter** <br>
PDF converter now doesn't optimize pdf files before conversion by default, but does that as a fallback if conversion failed. Behavior can be changed by enabling runtimeOptions.plugins.VisualReview.optimizeBeforeConversion config option.


### Bugfixes
**[TRANSLATE-3423](https://jira.translate5.net/browse/TRANSLATE-3423): VisualReview / VisualTranslation - Error focusing segment alias in split-frame sidbar** <br>
Fix for a front-end problem when trying to focus segment in visual split-frame.

**[TRANSLATE-3416](https://jira.translate5.net/browse/TRANSLATE-3416): LanguageResources - DeepL languages request missing languages** <br>
Fix for a problem where regional languages where not listed as available target option for DeepL language resource

**[TRANSLATE-3412](https://jira.translate5.net/browse/TRANSLATE-3412): LanguageResources - Missing class include in Glossary events** <br>
Fix for a problem where term collection was not able to be assigned as glossary source

**[TRANSLATE-3399](https://jira.translate5.net/browse/TRANSLATE-3399): InstantTranslate, LanguageResources - Unescaped special chars returned by DeepL** <br>
It seems like the DeepL API has changed its default behaviour regarding the tag handling. Now we force HTML usage if not explicitly XML is given to fix some encoding problems


## [6.4.1] - 2023-07-03

### Important Notes:
 


### Bugfixes
**[TRANSLATE-3411](https://jira.translate5.net/browse/TRANSLATE-3411): Auto-QA, Main back-end mechanisms (Worker, Logging, etc.) - UI JS error and to much php log data** <br>
Fixing some UI JS errors coming from TRANSLATE-3360 and remove some unnecessary log entries flooding the php.log file (resulting from TRANSLATE-2101)

**[TRANSLATE-3410](https://jira.translate5.net/browse/TRANSLATE-3410): I10N - Missing locale logic for login page** <br>
FIXED: wrong/missing locale logic for login page

**[TRANSLATE-3405](https://jira.translate5.net/browse/TRANSLATE-3405): Auto-QA - Fix Quality Tests** <br>
Adjust Quality-tests for current features, fix small file-handling quirk


## [6.4.0] - 2023-06-28

### Important Notes:
#### [TRANSLATE-3397](https://jira.translate5.net/browse/TRANSLATE-3397)
The languatetool live check on editing is enabled now by default - also on instances where it was disabled with purpose. If you don't want the live check please disable it again: configuration SpellCheck.liveCheckOnEditing

#### [TRANSLATE-3375](https://jira.translate5.net/browse/TRANSLATE-3375)
The warning for the translator about "editing an 100% matches" in the editor GUI is disabled by default with this release on system level. Client level settings will stay. If you want to have this enabled on system level in the future, you will need to reactivate it.
 


### Added
**[TRANSLATE-3360](https://jira.translate5.net/browse/TRANSLATE-3360): Auto-QA, Editor general - AutoQA must be 0 errors to finish task** <br>
It is now configurable for the PM to create a list of qualities on system, client, import and task level, for which AutoQA check 0 errors is required to finish the task. Errors that are set to false positive are allowed and do not count.

**[TRANSLATE-3321](https://jira.translate5.net/browse/TRANSLATE-3321): InstantTranslate - InstantTranslate with DeepL: Detect source language automatically** <br>
ENHANCEMENT: InstantTranslate now supports auto-detection of the source language

**[TRANSLATE-3218](https://jira.translate5.net/browse/TRANSLATE-3218): API - Hotfolder-based connector solution, that mimics Across hotfolder** <br>
6.4.0: Several fixes, introducing an API endpoint to trigger the hotfolder check manually
6.3.1: New Hotfolder plugin that watches hotfolders for tasks, that should be created in translate5 - and re-exported to the hotfolder, once they are ready


### Changed
**[TRANSLATE-3393](https://jira.translate5.net/browse/TRANSLATE-3393): Editor general - Include new German editor documentation in translate5** <br>
The new German documentation about the translate5 editor has been linked in the help section of the editor

**[TRANSLATE-3391](https://jira.translate5.net/browse/TRANSLATE-3391): t5memory - Add 500 status code to automatically trigger reorganize TM** <br>
Add t5memory 500 error to trigger TM reorganization automatically.

**[TRANSLATE-3381](https://jira.translate5.net/browse/TRANSLATE-3381): Main back-end mechanisms (Worker, Logging, etc.) - Start workers as plain processes instead using HTTP requests** <br>
6.4.0: The current approach of triggering workers via HTTP is hard to debug and has a big overhead due the HTTP connections. Now the worker invocation can be switched to use raw processes - which is still under development and disabled by default but can be enabled for testing purposes in production.

**[TRANSLATE-3377](https://jira.translate5.net/browse/TRANSLATE-3377): Editor general, Repetition editor - Repetition editor window is annoying** <br>
New info message how to disable the repetition editor is added to the repetition editor pop-up.

**[TRANSLATE-3375](https://jira.translate5.net/browse/TRANSLATE-3375): Configuration, Editor general - Warning about editing a 100%-Match: Disable it by default** <br>
The warning about editing 100% matches will be disabled by default on system level.


### Bugfixes
**[TRANSLATE-3397](https://jira.translate5.net/browse/TRANSLATE-3397): Configuration - Correct configuration default values** <br>
The default value of some configurations was changed in the past, but the comparator (for the is changed check) in the DB was not updated. This is fixed now.

**[TRANSLATE-3394](https://jira.translate5.net/browse/TRANSLATE-3394): Main back-end mechanisms (Worker, Logging, etc.) - Bug in exception handling in looped workers leads to exceptions that should have been retried** <br>
FIX: Looped processing workers may threw exceptions when the request should have been retried 

**[TRANSLATE-2101](https://jira.translate5.net/browse/TRANSLATE-2101): Main back-end mechanisms (Worker, Logging, etc.) - Disable automated translation xliff creation from notFountTranslation xliff in production instances** <br>
translate5 - 6.4.0: Disabling the not found translation log writer for production instances.

translate5 - 5.0.3: Deactivating a logging facility for missing internal UI translations in production and clean the huge log files. Also enable caching for UI translations in production instances only.


## [6.3.1] - 2023-06-20

### Important Notes:
 


### Changed
**[TRANSLATE-3384](https://jira.translate5.net/browse/TRANSLATE-3384): ConnectWorldserver - Plugin ConnectWorldserver unusable due merge-conflicts** <br>
Repair ConnectWorldserver plug-in which was unusable since the code base was on the development state and not on a releasable state.

**[TRANSLATE-3382](https://jira.translate5.net/browse/TRANSLATE-3382): Editor general - Fix TextShuttle plugin** <br>
TextShuttle plugin structure fixed


**[TRANSLATE-3357](https://jira.translate5.net/browse/TRANSLATE-3357): LanguageResources - Make Tilde config data overwriteable on client level** <br>
TildeMT API configuration parameters can now be overwritten on client level

**[TRANSLATE-3354](https://jira.translate5.net/browse/TRANSLATE-3354): LanguageResources - API Keys for Textshuttle via GUI, overwritable on client level** <br>
Some API configurations for TextShuttle plugin can now be overwritten on client level


### Bugfixes
**[TRANSLATE-3388](https://jira.translate5.net/browse/TRANSLATE-3388): Editor general - Fix and improve architecture to evaluate the supported file formats** <br>
Improve evaluation of supported file types/formats, fix wrong filetype-evalution in frontend when task specific file filters were set.

**[TRANSLATE-3387](https://jira.translate5.net/browse/TRANSLATE-3387): Editor general - Unable to change UI langauge** <br>
Fix problem where the UI language was unable to be changed

**[TRANSLATE-3383](https://jira.translate5.net/browse/TRANSLATE-3383): Editor general - Newline visualization in internal-tags / segments** <br>
FIX: Newlines in tags may appear as newlines in translate5 internal tags leading to defect tags in the frontend. Now they are converted to visual newlines instead.

**[TRANSLATE-3379](https://jira.translate5.net/browse/TRANSLATE-3379): Import/Export - Missing workflow user preferences leads to errors in the UI** <br>
Error in the UI when the task has no workflow preferences entries which can happen if the task can not be imported.

**[TRANSLATE-3343](https://jira.translate5.net/browse/TRANSLATE-3343): Main back-end mechanisms (Worker, Logging, etc.) - Stop PdfToHtmlWorker if pdfconverter failed to create a job** <br>
PdfToHtmlWorker now finishes immediately if the conversion job failed to create or there is an error occurred while retrieving the conversion job result. So now the error on task import appears faster without waiting for the maximum pdfconverter timeout to exceed.

**[TRANSLATE-3186](https://jira.translate5.net/browse/TRANSLATE-3186): Import/Export - Import is interrupted because of files with no segments** <br>
If an import contains some files containing no translatable content will no longer set the whole task to status error.


## [6.3.0] - 2023-06-15

### Important Notes:
#### [TRANSLATE-2551](https://jira.translate5.net/browse/TRANSLATE-2551)
Changements in "/editor/file" API endpoint - normally there was no practical use case to access it via external API - though we want to mention here that the API endpoint file was renamed to /editor/filetree.
 


### Added
**[TRANSLATE-3218](https://jira.translate5.net/browse/TRANSLATE-3218): API - Hotfolder-based connector solution, that mimics Across hotfolder** <br>
New Hotfolder plugin that watches hotfolders for tasks, that should be created in translate5 - and re-exported to the hotfolder, once they are ready

**[TRANSLATE-2551](https://jira.translate5.net/browse/TRANSLATE-2551): Import/Export - Update Task with xliff** <br>
5.7.14
Enable existing file to be replaced and with this the segments will be updated in the task.
6.3.0
Fix for getting the correct export class when changed segments are collected for e-mail.


### Changed
**[TRANSLATE-3372](https://jira.translate5.net/browse/TRANSLATE-3372): Client management - Prevent TEST calls with root-rights** <br>
ENHANCEMENT: prevent calling the API-test CLI-command to be used with root-rights

**[TRANSLATE-3346](https://jira.translate5.net/browse/TRANSLATE-3346): file format settings - Add cleanup command for invalid BCONF entries** <br>
ENHANCEMENT: Add CLI command to clean and fix invalid BCONF entries

**[TRANSLATE-3331](https://jira.translate5.net/browse/TRANSLATE-3331): Test framework - Base-architecture to provide test-configs from plugins (especially private plugins), Improved Service Architecture** <br>
ENHANCEMENT: add test-config provider from plugins and plugin-services


### Bugfixes
**[TRANSLATE-3368](https://jira.translate5.net/browse/TRANSLATE-3368): VisualReview / VisualTranslation - Pdfconverter fail to process pdf** <br>
  - PDFconverter command was changed to be run by watchman for immediate conversion and by cron for periodical
  - PDFconverter command now has capability to be run miltiple times, max amount of parallel runs is configurable via MAX_PARALLEL_PROCESSES environment variable of the pdfconverter container

**[TRANSLATE-3366](https://jira.translate5.net/browse/TRANSLATE-3366): file format settings - Add the internal tag "hyper" to the figma file format settings** <br>
Improved FIGMA file-format settings to support "hyper" attributes in figma-files

**[TRANSLATE-3355](https://jira.translate5.net/browse/TRANSLATE-3355): InstantTranslate - Auto-deletion of instant-translate pre-translated tasks is not correct** <br>
Replace order date with created date when fetching InstantTranslate pre-translated tasks to remove

**[TRANSLATE-3348](https://jira.translate5.net/browse/TRANSLATE-3348): Import/Export - Plugin-ConnectWorldserver error on import** <br>
6.2.2
improved download files from Worldserver and error-, notification-handling
6.3.0
Fix error on task import.

**[TRANSLATE-3345](https://jira.translate5.net/browse/TRANSLATE-3345): Configuration - Wrong or non existing config type class error** <br>
Not found config class for configuration will be logged as warnings

**[TRANSLATE-3336](https://jira.translate5.net/browse/TRANSLATE-3336): Auto-QA - False positive pop-up and tooltip need readjustment for grey theme** <br>
FIXED: false positives style problem in Gray and Neptune themes

**[TRANSLATE-3312](https://jira.translate5.net/browse/TRANSLATE-3312): Editor general - Active project grid filter leads to an error in task add window** <br>
Filtered tasks grid lead to an error when creating new project.

**[TRANSLATE-3311](https://jira.translate5.net/browse/TRANSLATE-3311): I10N - Add Bengali for Bangladesh and India to LEK_languages** <br>
- Bengali `bn` set as main language
- Added two sublanguages for Bengali: India and Bangladesh
- Added locale translations for sublanguage names

**[TRANSLATE-3309](https://jira.translate5.net/browse/TRANSLATE-3309): Main back-end mechanisms (Worker, Logging, etc.) - Consolidate session lifetime configuration** <br>
Consolidate session configuration and make it accessible over the UI.

**[TRANSLATE-3308](https://jira.translate5.net/browse/TRANSLATE-3308): TermTagger integration - Missing locale causes sql error** <br>
FIXED: error on missing user locale

**[TRANSLATE-2992](https://jira.translate5.net/browse/TRANSLATE-2992): Main back-end mechanisms (Worker, Logging, etc.) - PHP's setlocale has different default values** <br>
5.7.4
The PHP's system locale was not correctly set. This is due a strange behaviour setting the default locale randomly.
6.3.0
Some small code improvements

**[TRANSLATE-2190](https://jira.translate5.net/browse/TRANSLATE-2190): Main back-end mechanisms (Worker, Logging, etc.) - PHP ERROR in core: E9999 - Cannot refresh row as parent is missing - fixed in DbDeadLockHandling context** <br>
6.3.0
Fix for back-end workers error.


## [6.2.3] - 2023-06-09

### Important Notes:
 


### Changed
**[TRANSLATE-3365](https://jira.translate5.net/browse/TRANSLATE-3365): Test framework - Improvement on testing framework** <br>
Improvement in translate5 testing framework.

**[TRANSLATE-3349](https://jira.translate5.net/browse/TRANSLATE-3349): LanguageResources - HOTFIX: DeepL API changes regarding formality** <br>
HOTFIX: API-changes with DeepL (formality) lead to pretranslation/analysis fails for certain target languages

**[TRANSLATE-3329](https://jira.translate5.net/browse/TRANSLATE-3329): Test framework - Testing certain branch in the cloud accessible for developers** <br>
Cloud based testing Implementation.


### Bugfixes
**[TRANSLATE-3367](https://jira.translate5.net/browse/TRANSLATE-3367): VisualReview / VisualTranslation - Visual can not be created due to failing CSS processing** <br>
FIX: In very rare cases the CSS processing of the Visual Markup failed preventing the Visual to be created

**[TRANSLATE-3358](https://jira.translate5.net/browse/TRANSLATE-3358): LanguageResources - TildeMT update translation does not work** <br>
Updating translations was not possible because of wrong API parameter name.

**[TRANSLATE-3356](https://jira.translate5.net/browse/TRANSLATE-3356): file format settings - OKAPI import: Available extensions of used bconf not used for processing files** <br>
FIX: Added extensions in custom file-format-settings may have been rejected nevertheless when trying to import files with this extension
FIX: In the Client Panels freshly added file-filter-settings created an error when deleted immediately after creation

**[TRANSLATE-3353](https://jira.translate5.net/browse/TRANSLATE-3353): Translate5 CLI - HOTFIX: qautodiscovery-command does not work properly in self-hosted dockerized instances** <br>
FIX: improved service:autodiscovery command when used in self-hosted instances

**[TRANSLATE-3352](https://jira.translate5.net/browse/TRANSLATE-3352): VisualReview / VisualTranslation - Increase timeout for communication with visualconverter and pdfconverter** <br>
Communication timeouts between T5 and visualconverter/pdfconverter were increased to 30 seconds

**[TRANSLATE-3350](https://jira.translate5.net/browse/TRANSLATE-3350): Export - Error when task is exported multiple times** <br>
Exporting task multiple times lead to an error. Now the users will no longer be able to export a task if there is already running export for the same task.

**[TRANSLATE-3347](https://jira.translate5.net/browse/TRANSLATE-3347): Import/Export - Race condition in creating task meta data on import** <br>
When there is a longer time gap between steps in the import it may happen that the import crashes due race-conditions in saving the task meta table.

**[TRANSLATE-3341](https://jira.translate5.net/browse/TRANSLATE-3341): TBX-Import - TBX files are kept on disk on updating term-collections** <br>
On updating TermCollections all TBX files are kept on disk: this is reduced to 3 months in the past for debugging purposes.

**[TRANSLATE-3335](https://jira.translate5.net/browse/TRANSLATE-3335): t5memory - Reimport stops, if one segment can not be saved because of segment length** <br>
Fixed an error that might cause t5memory reorganizing when it was not actually needed

**[TRANSLATE-3320](https://jira.translate5.net/browse/TRANSLATE-3320): LanguageResources - FIX Tag check and tag handling for LanguageResource matches** <br>
FIX: Solve Problems with additional whitespace tags from accepted TM matches not being saved / stripped on saving

**[TRANSLATE-3319](https://jira.translate5.net/browse/TRANSLATE-3319): Import/Export - FIX tag-handling in Transit Plugin** <br>
Fixed bug with tag parsing in Transit plugin


## [6.2.2] - 2023-05-25

### Important Notes:
 


### Added
**[TRANSLATE-3172](https://jira.translate5.net/browse/TRANSLATE-3172): file format settings - XML File Filter Settings for Figma** <br>
Assigned "*.figma" file -extension for the figma file-filter setting


### Bugfixes
**[TRANSLATE-3344](https://jira.translate5.net/browse/TRANSLATE-3344): VisualReview / VisualTranslation - FIX symlink creation in visual for invalid symlinks** <br>
Symlink creation in visual might not refresh outdated symlinks

**[TRANSLATE-3339](https://jira.translate5.net/browse/TRANSLATE-3339): Editor general - HOTFIX: several smaller fixes** <br>
ENHANCEMENT: improved event-msg of the "too many segments per trans-unit" exception
FIX: increased max segments per transunit to 250
ENHANCEMENT: Add all OKAPI versions when using the autodiscovery for development

**[TRANSLATE-3338](https://jira.translate5.net/browse/TRANSLATE-3338): SNC - Clean SNC numbers check debug output** <br>
Clean the debug output in SNC numbers check library.

**[TRANSLATE-3337](https://jira.translate5.net/browse/TRANSLATE-3337): API - Plugin ConnectWorldserver: wrong attribut for Visual** <br>
Plugin ConnectWordserver: changed attribute for visual from "layout_source_translate5" to new name "translate5_layout_source"


## [6.2.1] - 2023-05-11

### Important Notes:
 


### Bugfixes
**[TRANSLATE-3327](https://jira.translate5.net/browse/TRANSLATE-3327): LanguageResources - Problem with unconfigured language resources** <br>
Removed configuration from language resource services leads to an error


## [6.2.0] - 2023-05-11

### Important Notes:
#### [TRANSLATE-3313](https://jira.translate5.net/browse/TRANSLATE-3313)
PHP error_log location moved to translate5 installation root folder /data/logs/ directory, with logs rotation enabled, if needed elsewhere overwrite the location in installation.ini
 


### Added
**[TRANSLATE-3322](https://jira.translate5.net/browse/TRANSLATE-3322): Editor general - Integrate Tilde MT in translate5** <br>
Added new plugin which integrates Tilde Machine Translation into Translate5.


### Changed
**[TRANSLATE-3317](https://jira.translate5.net/browse/TRANSLATE-3317): Editor general - Add port to be configurable** <br>
Custom database port can be set when installing new translate5 instance using the translate5 installer. This can be done with setting the new environment variable T5_INSTALL_DB_PORT while installing Translate5.

**[TRANSLATE-3313](https://jira.translate5.net/browse/TRANSLATE-3313): Main back-end mechanisms (Worker, Logging, etc.) - place php.log under data log and use log rotation** <br>
PHP error_log moved to translate5 installation root folder /data/logs/ directory, with logs rotation enabled, if needed elsewhere overwrite the location in installation.ini

**[TRANSLATE-3299](https://jira.translate5.net/browse/TRANSLATE-3299): Auto-QA - Enable Segment Batches in Spellchecker Request** <br>
Enabled batch-processing of segments in the Spellcheck during import.

**[TRANSLATE-3267](https://jira.translate5.net/browse/TRANSLATE-3267): LanguageResources - Improve automatic memory reorganization** <br>
translate5 - 6.0.0
    - Language resource while reorganizing TM is happening is now treated as importing to restrict any other operation on it.
    - Update now is also disabled while reorganizing TM is in progress.

translate5 - 6.2.0
    - Reformating of the error codes list

**[TRANSLATE-3241](https://jira.translate5.net/browse/TRANSLATE-3241): OpenTM2 integration - T5memory automatic reorganize and via CLI** <br>
translate - 5.9.4
Added two new commands: 
  - t5memory:reorganize for manually triggering translation memory reorganizing
  - t5memory:list - for listing all translation memories with their statuses
Add new config for setting up error codes from t5memory that should trigger automatic reorganizing
Added automatic translation memory reorganizing if appropriate error appears in response from t5memory engine

translate - 6.2.0
 -  Fix the status check for GroupShare language resources


### Bugfixes
**[TRANSLATE-3323](https://jira.translate5.net/browse/TRANSLATE-3323): InstantTranslate, t5memory - t5memory translations not available in instant translate** <br>
Fix for a problem where t5memory results where not listed in instant-translate.

**[TRANSLATE-3318](https://jira.translate5.net/browse/TRANSLATE-3318): MatchAnalysis & Pretranslation - Cloning of pricing template does not clone prices in no-matches column** <br>
FIXED: Price for 'No match' column not cloned during pricing preset cloning

**[TRANSLATE-3310](https://jira.translate5.net/browse/TRANSLATE-3310): Main back-end mechanisms (Worker, Logging, etc.) - Maintenance display text localization** <br>
Enable custom maintenance text and text localization.

**[TRANSLATE-3307](https://jira.translate5.net/browse/TRANSLATE-3307): Translate5 CLI - Cron events are not triggered on CLI usage** <br>
translate5 command line tool fix for cron commands. In details: cron did not trigger the cron related events.

**[TRANSLATE-3306](https://jira.translate5.net/browse/TRANSLATE-3306): Editor general - Error occurred when trying to assign language resource to task** <br>
The translate5 will no longer raise error in case for duplicate user assignment.

**[TRANSLATE-3280](https://jira.translate5.net/browse/TRANSLATE-3280): Editor general - Fixing UI errors** <br>
translate - 6.0.2
- Fix for error when switching customer in add task window and quickly closing the window with esc key. (me.selectedCustomersConfigStore is null)
- Fix for error when "segment qualities" are still loading but the user already left/close the task. (this.getMetaFalPosPanel() is undefined)
- Right clicking on disabled segment with spelling error leads to an error. (c is null_in_quality_context.json)
- Applying delayed quality styles to segment can lead to an error in case the user left the task before the callback/response is evaluated.

translate - 6.2.0
 - Fix for UI error : setRootNode is undefined

**[TRANSLATE-3262](https://jira.translate5.net/browse/TRANSLATE-3262): Import/Export - Protected non breaking spaces are not respected on reimport** <br>
On re-import, the protected tags (white spaces, line breaks etc)  from the incoming content will no longer be ignored.

**[TRANSLATE-3061](https://jira.translate5.net/browse/TRANSLATE-3061): Test framework - FIX API Tests** <br>
translate5 - 5.7.13
 - Code refactoring for the testing environment. Improvements and fixes for API test cases.
translate5 - 6.0.2
 - Fixed config loading level in testing environment 
translate5 - 6.2.0
 - general improvement in API test cases


## [6.1.0] - 2023-04-26

### Important Notes:
#### [TRANSLATE-2991](https://jira.translate5.net/browse/TRANSLATE-2991)
The "match rate boundaries" configuration in the system configuration and the clients overwrites is removed.
If you changed the default configuration on system level or for certain clients, you need to manually redo the configuration in the new "Pricing match rates" configuration on system and/or client level.
 


### Added
**[TRANSLATE-3182](https://jira.translate5.net/browse/TRANSLATE-3182): Editor general - Show optionally character count for current open segment** <br>
Added optional character counter for the segment-editor. By default it is invisible - unless the runtimeOptions.editor.toolbar.showHideCharCounter config is set to active. The counter can be activated by the user  in the segment grid settings menu

**[TRANSLATE-2991](https://jira.translate5.net/browse/TRANSLATE-2991): Configuration, MatchAnalysis & Pretranslation - Pricing & match rate presets** <br>
Sophisticated config options for calculating prices and defining custom match ranges are introduced.


### Changed
**[TRANSLATE-3246](https://jira.translate5.net/browse/TRANSLATE-3246): file format settings - Fixed naming scheme for OKAPI config entries** <br>
Fixed naming scheme for Okapi Service Configuration Entries. In the frontend, no name must be defined anymore

**[TRANSLATE-3225](https://jira.translate5.net/browse/TRANSLATE-3225): InstantTranslate - DeepL at times simply not answers requests leading to errors in T5 that suggest the app is malfunctioning** <br>
Instant translate UI now shows errors happening with language resources during translation


### Bugfixes
**[TRANSLATE-3302](https://jira.translate5.net/browse/TRANSLATE-3302): Translate5 CLI - Notification mails are not translated when starting cron via CLI** <br>
Internal translations were missing when calling cron via CLI.

**[TRANSLATE-3298](https://jira.translate5.net/browse/TRANSLATE-3298): Main back-end mechanisms (Worker, Logging, etc.) - Version conflict when using multiple tabs** <br>
Improve logging when translate5 is opened in multiple tabs and reduce log entries when a version conflict pops up.

**[TRANSLATE-3297](https://jira.translate5.net/browse/TRANSLATE-3297): Import/Export - Corrupt skeleton file on reimport** <br>
Fix for corrupted skeleton files after translator package was re-imported into a task.

**[TRANSLATE-3296](https://jira.translate5.net/browse/TRANSLATE-3296): SpellCheck (LanguageTool integration) - Add config to prevent spellchecking non-editable / locked segments on import** <br>
Enhancement: Add configuration to skip spellchecking for read-only segments on import

**[TRANSLATE-3295](https://jira.translate5.net/browse/TRANSLATE-3295): TermTagger integration - Terms in Source are not identified in target and therefore falsly are flagged "not found"** <br>
FIX: Terms in the segment source may have been falsely flagged as "not found in target"

**[TRANSLATE-3294](https://jira.translate5.net/browse/TRANSLATE-3294): Editor general - Increase systemstatus timeout** <br>
The system-check under preferences may run into a timeout if some services do not respond in a reasonable amount of time, therefore the timeout in the UI is increased and a proper error message is shown.


**[TRANSLATE-3293](https://jira.translate5.net/browse/TRANSLATE-3293): Editor general - Stop trimming leading/trailing whitespaces on segment save** <br>
Leading/trailing whitespaces will no longer be trimmed from the segment on save.

**[TRANSLATE-3287](https://jira.translate5.net/browse/TRANSLATE-3287): Editor general - Protected spaces are being removed automatically, when saving** <br>
FIX: protected spaces may be removed when saving a translated segment in the review

**[TRANSLATE-3286](https://jira.translate5.net/browse/TRANSLATE-3286): Editor general - Error on trying to insert duplicate entry to DB** <br>
Fixed throwing duplicate entry exception in ZfExtended/Models/Entity/Abstract

**[TRANSLATE-3283](https://jira.translate5.net/browse/TRANSLATE-3283): TermPortal - Set for rejected term automatically the term attribute normativeAuthorization "deprecatedTerm"** <br>
Fix for the problem where for a rejected term automatically the term attribute "normativeAuthorization" was not set to "deprecatedTerm".

**[TRANSLATE-3278](https://jira.translate5.net/browse/TRANSLATE-3278): VisualReview / VisualTranslation - VisualReview sym link clean up** <br>
Visual (code quality improvement): 
- symbolic links are created as relative paths to simplify moving the data or application directory
- improve cleanup of symbolic link

**[TRANSLATE-3250](https://jira.translate5.net/browse/TRANSLATE-3250): TermPortal - Term translation project creation fails silently** <br>
TermTranslation-project creation was just failing silently, if the PM user which was set as default PM for TermTranslation-projects was deleted before. 

**[TRANSLATE-3058](https://jira.translate5.net/browse/TRANSLATE-3058): Main back-end mechanisms (Worker, Logging, etc.), SpellCheck (LanguageTool integration), TermTagger integration - Simplify termtagger and spellcheck workers** <br>
translate5 - 6.0.0: 
Improvement: TermTagger Worker & SpellCheck Worker are not queued dynamically anymore but according to the configured slots & looping through segments. This reduces deadlocks & limits processes 
translate5 - 6.1.0:
Improve behavior of Processing-State queries regarding deadlocks

**[TRANSLATE-2063](https://jira.translate5.net/browse/TRANSLATE-2063): Import/Export - Enable parallele use of multiple okapi versions to fix Okapi bugs** <br>
NEXT: Fixed docker autodiscovery not to overwrite existing config.
5.9.0: Added dedicated CLI commands to maintain Okapi config.
5.7.6: Multiple okapi instances can be configured and used for task imports.
6.1.0: Enhancement: Fixed naming scheme for the keys of the Okapi Server Configuration entries


## [6.0.2] - 2023-04-20

### Important Notes:
#### [TRANSLATE-3048](https://jira.translate5.net/browse/TRANSLATE-3048)
This Feature changes the way the T5-API can be accessed: An App-Token MUST be used from now on to request the API
externally. t5connect must be setup to use App-Tokens !!
 


### Bugfixes
**[TRANSLATE-3285](https://jira.translate5.net/browse/TRANSLATE-3285): Export - Lock task on export translator package** <br>
Improve task locking when exporting translator package.

**[TRANSLATE-3282](https://jira.translate5.net/browse/TRANSLATE-3282): TermPortal - Terms are not marked on imports with termcollection auto association** <br>
Instances with default term collections associated it might happen that terms were not checked automatically after import.

**[TRANSLATE-3281](https://jira.translate5.net/browse/TRANSLATE-3281): LanguageResources - Wildcard escape in collection search** <br>
Mysql wildcards will be escaped when searching terms in term collection.

**[TRANSLATE-3280](https://jira.translate5.net/browse/TRANSLATE-3280): Editor general - Fixing UI errors** <br>
- Fix for error when switching customer in add task window and quickly closing the window with esc key. (me.selectedCustomersConfigStore is null)
- Fix for error when "segment qualities" are still loading but the user already left/close the task. (this.getMetaFalPosPanel() is undefined)
- Right clicking on disabled segment with spelling error leads to an error. (c is null_in_quality_context.json)
- Applying delayed quality styles to segment can lead to an error in case the user left the task before the callback/response is evaluated.

**[TRANSLATE-3279](https://jira.translate5.net/browse/TRANSLATE-3279): TermPortal - Logic of camelCase detection needs to be fixed** <br>
Fixed the way of how picklist values are shown in GUI

**[TRANSLATE-3277](https://jira.translate5.net/browse/TRANSLATE-3277): Main back-end mechanisms (Worker, Logging, etc.) - Division by zero error when calculating progress** <br>
Solves problem with workers crash when calculating progress.

**[TRANSLATE-3275](https://jira.translate5.net/browse/TRANSLATE-3275): Editor general - Improve logging for no access errors on opened tasks** <br>
The user will get sometimes no access error when task is being opened for editing.  For that reason, the front-end error logging is improved.

**[TRANSLATE-3256](https://jira.translate5.net/browse/TRANSLATE-3256): Editor general - False positive menu option stays visible on leaving the task** <br>
Fixed floating FalsePositives-panel problem

**[TRANSLATE-3227](https://jira.translate5.net/browse/TRANSLATE-3227): Task Management - Horizontal scrollbar in project wizard pop-up is missing** <br>
Overflow menu is now turned On for most toolbars and tab-bars, including project wizard

**[TRANSLATE-3061](https://jira.translate5.net/browse/TRANSLATE-3061): Test framework - FIX API Tests** <br>
translate5 - 5.7.13
 - Code refactoring for the testing environment. Improvements and fixes for API test cases.
translate5 - 6.0.2
 - Fixed config loading level in testing environment 


**[TRANSLATE-3048](https://jira.translate5.net/browse/TRANSLATE-3048): Editor general - CSRF Protection for translate5** <br>
translate5 - 6.0.0
- CSRF (Cross Site Request Forgery) Protection for translate5 with a CSRF-token. Important info for translate5 API users: externally the translate5 - API can only be accessed with an App-Token from now on.

translate5 - 6.0.2
- remove CSRF protection for automated cron calls

**[TRANSLATE-2993](https://jira.translate5.net/browse/TRANSLATE-2993): LanguageResources, TermPortal - Invalid TBX causes TermPortal to crash** <br>
Empty termEntry/language/term attribute-nodes are now skipped if found in TBX-files

**[TRANSLATE-2396](https://jira.translate5.net/browse/TRANSLATE-2396): Installation & Update - Diverged GUI and Backend version after update** <br>
translate5 - 5.1.1 - The user gets an error message if the version of the GUI is older as the backend - which may happen after an update in certain circumstances. Normally this is handled due the usage of the maintenance mode.

translate5 - 6.0.2 - Fixed missing version header on error handling. Additional fix: Return JSON on rest based exceptions instead just a string


## [6.0.1] - 2023-04-11

### Important Notes:
 


### Bugfixes
**[TRANSLATE-3274](https://jira.translate5.net/browse/TRANSLATE-3274): Authentication - Info that app token authentication was used is lost** <br>
In some circumstances the info that a request was authenticated via app token is lost and therefore CRSF protection is blocking requests.

**[TRANSLATE-3273](https://jira.translate5.net/browse/TRANSLATE-3273): Authentication - Security fixes against hacking translate5 for CSRF (Cross-site request forgery)** <br>
CSRF protection was unintentionally blocking some live communication between browser and translate5 server. In detail: session re-sync endpoint needed for re-sync to MessageBus socket server after network reconnect. 
An exception for that endpoint was added.


## [6.0.0] - 2023-04-10

### Important Notes:
#### [TRANSLATE-3268](https://jira.translate5.net/browse/TRANSLATE-3268)
The translate5 system log is now purged to 6 weeks in the past each night.

#### [TRANSLATE-3259](https://jira.translate5.net/browse/TRANSLATE-3259)
Please note that it will work properly only with the t5memory version >=0.4.36

#### [TRANSLATE-3233](https://jira.translate5.net/browse/TRANSLATE-3233)
IMPORTANT: update docker compose files to the new pdfconverter.

#### [TRANSLATE-3048](https://jira.translate5.net/browse/TRANSLATE-3048)
This Feature changes the way the T5-API can be accessed: An App-Token MUST be used from now on to request the API
externally. t5connect must be setup to use App-Tokens !!
 


### Added
**[TRANSLATE-3234](https://jira.translate5.net/browse/TRANSLATE-3234): API - API Improvements for Figma** <br>
The API endpoint for langauges (/language) now respects locale, targetLang can be sent as comma-separated array

**[TRANSLATE-3233](https://jira.translate5.net/browse/TRANSLATE-3233): VisualReview / VisualTranslation - Replace visualbrowser container with our own Dockerized Headless Browser** <br>
VisualReview plugin text reflow and text resize code moved to a separate repository. 
Visualbrowser is replaced by translate5/visualconverter image.
Config runtimeOptions.plugins.VisualReview.dockerizedHeadlessChromeUrl is now replaced by runtimeOptions.plugins.VisualReview.visualConverterUrl


### Changed
**[TRANSLATE-3252](https://jira.translate5.net/browse/TRANSLATE-3252): VisualReview / VisualTranslation - Add Info/Warning if Font's could not be parsed in a PDF based visual** <br>
Add info/warning for fonts that could not be properly evaluated in the conversion of a PDF as source of the visual


### Bugfixes
**[TRANSLATE-3270](https://jira.translate5.net/browse/TRANSLATE-3270): Editor general - Several rootcause fixes** <br>
Fixed: Frontend error "me.editor is null" in Qualities Filter-Panel
Fixed: Frontend error "Cannot read properties of null (reading 'filter')" in Qualities Filter-Panel
Fixed: Frontend error "Cannot read properties of undefined (reading 'down')" when right-clicking segments

**[TRANSLATE-3268](https://jira.translate5.net/browse/TRANSLATE-3268): Main back-end mechanisms (Worker, Logging, etc.) - Automatic system log purge to a configurable amount of weeks in the past** <br>
To reduce DB load the translate5 system log is now purged to 6 weeks in the past each night.

**[TRANSLATE-3265](https://jira.translate5.net/browse/TRANSLATE-3265): Import/Export - Folder evaluated as file in zip data provider** <br>
Fix a problem with Zip archive content validator.

**[TRANSLATE-3260](https://jira.translate5.net/browse/TRANSLATE-3260): TrackChanges - Disable TrackChanges for ja, ko, zh, vi completely to fix char input problems** <br>
Added option to completely disable TrackChanges per language ('ko', 'ja', ...) to solve problems with character input in these languages
- FIX config-level for deactivating target languages

**[TRANSLATE-3259](https://jira.translate5.net/browse/TRANSLATE-3259): MatchAnalysis & Pretranslation - Pivot pre-translation is not paused while tm is importing** <br>
Pivot worker now has the pause mechanism which waits until all related t5memory language resources are available.
This will work properly only with t5memory version greater then 0.4.36

**[TRANSLATE-3258](https://jira.translate5.net/browse/TRANSLATE-3258): file format settings - T5 Segmentation Rules: Add rules for  "z. B." in parallel with "z.B."** <br>
Added Segmentation rules to not break after "z. B." just like with "z.B."

**[TRANSLATE-3058](https://jira.translate5.net/browse/TRANSLATE-3058): Main back-end mechanisms (Worker, Logging, etc.), SpellCheck (LanguageTool integration), TermTagger integration - Simplify termtagger and spellcheck workers** <br>
Improvement: TermTagger Worker & SpellCheck Worker are not queued dynamically anymore but according to the configured slots & looping through segments. This reduces deadlocks & limits processes 

**[TRANSLATE-3048](https://jira.translate5.net/browse/TRANSLATE-3048): Editor general - CSRF Protection for translate5** <br>
CSRF (Cross Site Request Forgery) Protection for translate5 with a CSRF-token. Important info for translate5 API users: externally the translate5 - API can only be accessed with an App-Token from now on.

**[TRANSLATE-2592](https://jira.translate5.net/browse/TRANSLATE-2592): TrackChanges - Reduce and by default hide use of TrackChanges in the translation step** <br>
Regarding translation and track changes: changes are only recorded for pre-translated segments and changes are hidden by default for translators (and can be activated by the user in the view modes drop-down of the editor)




## [5.9.4] - 2023-04-03

### Important Notes:
 


### Changed
**[TRANSLATE-3249](https://jira.translate5.net/browse/TRANSLATE-3249): LanguageResources - Add documentation about t5memory status request processing in t5** <br>
Response from t5memory for the `status` API call was changed so t5memory connector has been modified to parse the status of the translation memory accordingly.
The documentation about the t5memory status processing is also added and can be found here:
https://confluence.translate5.net/display/TAD/Status+response+parsing


**[TRANSLATE-3241](https://jira.translate5.net/browse/TRANSLATE-3241): OpenTM2 integration - T5memory automatic reorganize and via CLI** <br>
Added two new commands: 
  - t5memory:reorganize for manually triggering translation memory reorganizing
  - t5memory:list - for listing all translation memories with their statuses
Add new config for setting up error codes from t5memory that should trigger automatic reorganizing
Added automatic translation memory reorganizing if appropriate error appears in response from t5memory engine



### Bugfixes
**[TRANSLATE-3260](https://jira.translate5.net/browse/TRANSLATE-3260): TrackChanges - Disable TrackChanges for ja, ko, zh, vi completely to fix char input problems** <br>
Added option to completely disable TrackChanges per language ('ko', 'ja', ...) to solve problems with character input in these languages

**[TRANSLATE-3257](https://jira.translate5.net/browse/TRANSLATE-3257): GroupShare integration - Segments are not saved back to GS** <br>
Segments could not be not saved back to GroupShare. Passing the optional configuration confirmationLevels: ['Unspecified'] did solve the problem.

**[TRANSLATE-3255](https://jira.translate5.net/browse/TRANSLATE-3255): GroupShare integration - Fix segment updating also if segment has not tags in source but in target** <br>
If the target text has tags but source not, the segment could not be saved to groupshare TM.

**[TRANSLATE-3231](https://jira.translate5.net/browse/TRANSLATE-3231): Export - No download progress is shown for translator packages** <br>
Waiting screen will be shown on package export.
Fix for package export and re-import API responses.

**[TRANSLATE-3111](https://jira.translate5.net/browse/TRANSLATE-3111): Editor general - Editor: matchrate filter search problem** <br>
Fixed problem that segment filter was not applied if a range was set too quickly on a MatchRate-column's filter.
Fix error produced by the filters when leaving the task.


## [5.9.3] - 2023-03-27

### Important Notes:
 


### Changed
**[TRANSLATE-3249](https://jira.translate5.net/browse/TRANSLATE-3249): LanguageResources - Add documentation about t5memory status request processing in t5** <br>
Response from t5memory for the `status` API call was changed so t5memory connector has been modified to parse the status of the translation memory accordingly


### Bugfixes
**[TRANSLATE-3254](https://jira.translate5.net/browse/TRANSLATE-3254): Editor general - Sort the target languages alphabetically on task creation** <br>
Sorting of the target languages will be only done when task is created via translate5 UI.

**[TRANSLATE-3231](https://jira.translate5.net/browse/TRANSLATE-3231): Export - No download progress is shown for translator packages** <br>
Waiting screen will be shown on package export.


## [5.9.2] - 2023-03-16

### Important Notes:
 


### Bugfixes
**[TRANSLATE-3248](https://jira.translate5.net/browse/TRANSLATE-3248): Authentication - Authentication for users with empty db password** <br>
Fix a problem when error is produced on authentication for users with empty database password.

**[TRANSLATE-3247](https://jira.translate5.net/browse/TRANSLATE-3247): TermPortal - Duplicated attributes cleanup problem** <br>
A script to cleanup duplicated term attributes did not run successfully in some circumstances and was blocking the whole DB update procedure.

**[TRANSLATE-3238](https://jira.translate5.net/browse/TRANSLATE-3238): Task Management - Not supported file format for translator package: Disable download button** <br>
Translator package export/import buttons will be disabled in case the task does not allow or support export this.


## [5.9.1] - 2023-03-14

### Changed
**[TRANSLATE-3245](https://jira.translate5.net/browse/TRANSLATE-3245): VisualReview / VisualTranslation - Replace webserver in pdfconverter to nginx** <br>
Fixed problem which caused pdfconverter container fail to start


 



### Bugfixes
**[TRANSLATE-3117](https://jira.translate5.net/browse/TRANSLATE-3117): Import/Export - translator package** <br>
5.9.0: Editor users are now able to download a zip package including everything needed to translate a job outside of translate5 and afterwards update the task with it.
5.9.1: Fix - enable reimport package for non pm users

**[TRANSLATE-3242](https://jira.translate5.net/browse/TRANSLATE-3242): MatchAnalysis & Pretranslation - Fix match analysis on API usage** <br>
- Task is now locked immediately after match analysis is scheduled.
- PauseMatchAnalysis worker now returns an error in case after maximum wait time language resource is still not available.
- Documentation updated

**[TRANSLATE-3240](https://jira.translate5.net/browse/TRANSLATE-3240): TBX-Import, TermPortal - Re-create term portal disk images on re-import** <br>
Images missing on disk are now recreated during tbx import

**[TRANSLATE-3239](https://jira.translate5.net/browse/TRANSLATE-3239): Authentication - Unify HTTPS checks for usage behind proxy with ssl offloaded** <br>
Fix that SSO and CLI auth:impersonate is working behind a proxy with SSL offloading.

**[TRANSLATE-3237](https://jira.translate5.net/browse/TRANSLATE-3237): Configuration, Editor general - UI: User config requested before loaded** <br>
Fixed bug popping sometimes if config store is not yet loaded

**[TRANSLATE-3235](https://jira.translate5.net/browse/TRANSLATE-3235): Okapi integration, TermPortal - Internal term translations should always use the system default bconf** <br>
System default bconf is now used for termtranslation-tasks


## [5.9.0] - 2023-03-07

### Important Notes:

#### [TRANSLATE-2185](https://jira.translate5.net/browse/TRANSLATE-2185) - SETUP
Before updating from a version < 5.8.0 see https://confluence.translate5.net/x/BYAIG

#### [TRANSLATE-3205](https://jira.translate5.net/browse/TRANSLATE-3205) - SETUP
On-premise docker Installations: Update the php container with docker compose pull php too.
On-premise legacy Installations: ensure that apache module mod_headers is enabled (s2enmod headers).

#### [TRANSLATE-3204](https://jira.translate5.net/browse/TRANSLATE-3204) - changed behaviour
PMs are now also allowed to download the import archive of the imported task.

#### [TRANSLATE-3192](https://jira.translate5.net/browse/TRANSLATE-3192) - changed behaviour
The system default of multi user mode for tasks changed to "Simultaneous" from "Cooperative".  If you want to keep it as it is, you need to set it back to its old value by hand. If it was set to "competitive" by you, the value will stay as it was before.

#### [TRANSLATE-3117](https://jira.translate5.net/browse/TRANSLATE-3117) - changed behaviour
IMPORTANT: This enables the translator and the reviewer, to download a translator package or the translated (or un-translated) bilingual file. This was not possible previously. It does not change something regarding confidentiality, because also previously (of course) all segments and TM entries were available to the translator. As they have to be (otherwise he can not translate). Yet it makes it more easy now, to get them on your desktop.

#### [TRANSLATE-3097](https://jira.translate5.net/browse/TRANSLATE-3097) - changed user interface
The usability of the editor was enhanced very much for translators and reviewers in the normal and details view mode of the editor.
The action icons to handle the currently open segment were moved to the top. Same for the special characters. Users can now select, what icons they want to have in the top toolbar and what in a drop-down list. The repetition editor settings were moved to the left into the "view modes" drop-down, which was renamed to "settings". 
In the right panel the terminology was moved to its own tab and the segment meta data tab was renamed to "Quality assurance".
As a result there is much more space for terminology and QA in the right panel.


### Added
**[TRANSLATE-3223](https://jira.translate5.net/browse/TRANSLATE-3223): Editor general - Create a new user role to force the editor only mode** <br>
In editor-only-mode (leave application button instead back to tasklist) admins are now allowed to switch back to task list. 
For other users an optional role (editor-only-override) is added. This enables a hybrid setup of editor only mode and default mode with task overview.

**[TRANSLATE-3205](https://jira.translate5.net/browse/TRANSLATE-3205): API - Make T5 API ready for use via Browser (full CORS support)** <br>
IMPROVEMENT: Full CORS support to enable API-usage via JS when authenticating with an App-Token 

**[TRANSLATE-3188](https://jira.translate5.net/browse/TRANSLATE-3188): LanguageResources, MatchAnalysis & Pretranslation - Speed up internal fuzzy analysis by copying binary files** <br>
Now during match analyzing translation memory is cloned using the new t5memory API endpoint instead of export/import, which significantly increases the speed of cloning.

**[TRANSLATE-3117](https://jira.translate5.net/browse/TRANSLATE-3117): Import/Export - translator package** <br>
Editor users are now able to download a zip package including everything needed to translate a job outside of translate5 and afterwards update the task with it.

**[TRANSLATE-3097](https://jira.translate5.net/browse/TRANSLATE-3097): Editor general - Enhance editor menu usability** <br>
Enhanced editor menu usability. For details please see "important release notes".

**[TRANSLATE-2994](https://jira.translate5.net/browse/TRANSLATE-2994): LanguageResources, OpenTM2 integration - t5memory roll-out** <br>
5.9.0: FIX: increase timeout
5.7.13: Added new cli command for migrating OpenTM2 to t5memory.
Check the usage of 
./translate5.sh help otm2:migrate

**[TRANSLATE-2185](https://jira.translate5.net/browse/TRANSLATE-2185): Installation & Update - Prepare translate5 for usage with docker** <br>
5.9.0: Introduce service checks if the configured services are working
5.8.1: Introducing the setup of translate5 and the used services as docker containers.


### Changed
**[TRANSLATE-3216](https://jira.translate5.net/browse/TRANSLATE-3216): VisualReview / VisualTranslation - Add Version Endpoint to PDF-Converter** <br>
Added new endpoint to pdfconverter API which returns list of libraries versions.

**[TRANSLATE-3204](https://jira.translate5.net/browse/TRANSLATE-3204): Export - PMs and PMlights should also be able to download the import archive** <br>
PMs should also be allowed to download the import archive of the imported task. Previously only admins were allowed to do that.

**[TRANSLATE-3192](https://jira.translate5.net/browse/TRANSLATE-3192): Task Management - Set default for multi usage mode to "Simultaneous"** <br>
Change default value for task initial usage mode from "Cooperative" to "Simultaneous".

**[TRANSLATE-3183](https://jira.translate5.net/browse/TRANSLATE-3183): API - Enable API-Usage via JS when using an App-Token** <br>
IMPROVEMENT: Sending Access-Control header to allow API-usage via JS when authenticating with an App-Token

**[TRANSLATE-3072](https://jira.translate5.net/browse/TRANSLATE-3072): file format settings - Usability enhancements for file format settings** <br>
ENHANCEMENT: Improved usability of File format and segmentation settings UI: better localization, more tooltips, some bugfixes


### Bugfixes
**[TRANSLATE-3228](https://jira.translate5.net/browse/TRANSLATE-3228): Export - Doubled language code in filename of translate5 export zip** <br>
Removed doubled language code in filename of translate5 export zip

**[TRANSLATE-3224](https://jira.translate5.net/browse/TRANSLATE-3224): Editor general, InstantTranslate - Column not found error when creating a project on fresh Docker install** <br>
Add missing column to LEK_languageresources table if installing without InstantTranslate.

**[TRANSLATE-3219](https://jira.translate5.net/browse/TRANSLATE-3219): Workflows - Workflow notification json decode problems** <br>
When using JSON based workflow notification parameters it might come to strange JSON syntax errors.

**[TRANSLATE-3217](https://jira.translate5.net/browse/TRANSLATE-3217): Editor general - RootCause: Invalid JSON - answer seems not to be from translate5 - x-translate5-version header is missing** <br>
In 5.9.0: added some debug code.

**[TRANSLATE-3215](https://jira.translate5.net/browse/TRANSLATE-3215): TermPortal - RootCause: filter window error** <br>
In 5.9.0: added some debug code.

**[TRANSLATE-3214](https://jira.translate5.net/browse/TRANSLATE-3214): TermPortal - RootCause: locale change in attributes management** <br>
FIXED: bug popping after GUI locale change in attributes management

**[TRANSLATE-3209](https://jira.translate5.net/browse/TRANSLATE-3209): Editor general - RootCause error: vm is null** <br>
Fix for UI error when task progress is refreshed but the user opens task for editing.

**[TRANSLATE-3208](https://jira.translate5.net/browse/TRANSLATE-3208): Editor general - RootCause error: Cannot read properties of undefined (reading 'removeAll')** <br>
Fix for UI error when removing project.

**[TRANSLATE-3203](https://jira.translate5.net/browse/TRANSLATE-3203): SpellCheck (LanguageTool integration) - RootCause error: Cannot read properties of undefined (reading 'message')** <br>
Fix for UI error when accepting or changing spell check recommendations

**[TRANSLATE-3199](https://jira.translate5.net/browse/TRANSLATE-3199): Task Management - RootCause-error: rendered block refreshed at 0 rows** <br>
FIXED: error unregularly/randomly popping on task import and/or initial projects grid load

**[TRANSLATE-3195](https://jira.translate5.net/browse/TRANSLATE-3195): Editor general - RootCause-error: PageMap asked for range which it does not have** <br>
Fixed segments grid error popping on attempt to scroll to some position while (re)loading is in process

**[TRANSLATE-3194](https://jira.translate5.net/browse/TRANSLATE-3194): Editor general, OpenTM2 integration - Front-end error on empty translate5 memory status response** <br>
Fix for front-end error on translate5 memory status check.

**[TRANSLATE-3189](https://jira.translate5.net/browse/TRANSLATE-3189): MatchAnalysis & Pretranslation, Test framework - Reduce Match analysis test complexity** <br>
Improve the Analysis and pre-translation tests.

**[TRANSLATE-3185](https://jira.translate5.net/browse/TRANSLATE-3185): User Management - Error message for duplicate user login** <br>
Improve failure error messages when creation or editing a user.

**[TRANSLATE-3181](https://jira.translate5.net/browse/TRANSLATE-3181): Editor general - Pasted content inside concordance search is not used for searching** <br>
Fix for a problem where concordance search was not triggered when pasting content in one of the search fields and then clicking on the search button.

**[TRANSLATE-3062](https://jira.translate5.net/browse/TRANSLATE-3062): Installation & Update, Test framework - Test DB reset and removement of mysql CLI dependency** <br>
5.9.0: database dump and cron invocation via CLI possible
5.7.13: Removed the mysql CLI tool as dependency from translate5 PHP code.

**[TRANSLATE-3052](https://jira.translate5.net/browse/TRANSLATE-3052): LanguageResources - Clean resource assignments after customer is removed** <br>
5.9.0: Bugfix
5.8.5: Removing customer from resource will be prevented in case this resource is used/assigned to a task.

**[TRANSLATE-2063](https://jira.translate5.net/browse/TRANSLATE-2063): Import/Export - Enable parallele use of multiple okapi versions to fix Okapi bugs** <br>
5.9.0: Added dedicated CLI commands to maintain Okapi config.
5.7.6: Multiple okapi instances can be configured and used for task imports.


## [5.8.6] - 2023-02-01

### Important Notes:
#### [TRANSLATE-3123](https://jira.translate5.net/browse/TRANSLATE-3123)
Users who already adjusted the checkboxes, indicating whether some attribute datatype is enabled for some TermCollection - have to redo this

#### [TRANSLATE-3039](https://jira.translate5.net/browse/TRANSLATE-3039)
The password rules were changed: The password length must be at least 12 characters and must have mixed content (lower / uppercase / numbers). 
This affects new users and when the password is changed!
 


### Changed
**[TRANSLATE-3039](https://jira.translate5.net/browse/TRANSLATE-3039): Editor general - Improve password rules (4.7)** <br>
The current password rule (just 8 characters) was to lax. The new user password roles requirements can be found in this link: https://confluence.translate5.net/x/AYBVG (released in 5.8.5, fixes in 5.8.6)



### Bugfixes
**[TRANSLATE-3180](https://jira.translate5.net/browse/TRANSLATE-3180): Main back-end mechanisms (Worker, Logging, etc.) - Changing user association in import wizard does not take effect** <br>
Fix for a problem when user association is modified in the import wizard.

**[TRANSLATE-3178](https://jira.translate5.net/browse/TRANSLATE-3178): VisualReview / VisualTranslation - Visual Video import: Blank Segments cause subtitle-number to sip into next segment and empty segment to be skipped** <br>
FIX: Video SRT Import: Subtitles with Timestamp but without Content caused Quirks in the Segmentation

**[TRANSLATE-3176](https://jira.translate5.net/browse/TRANSLATE-3176): Export, Main back-end mechanisms (Worker, Logging, etc.) - Filenames with quotes are truncated upon download** <br>
Quotes in the task name led to cut of filenames on export. Fixed in 5.8.6.

**[TRANSLATE-3175](https://jira.translate5.net/browse/TRANSLATE-3175): LanguageResources - Need to allow importing new file only after importing is finished** <br>
Language resource import and export buttons are disabled while importing is in progress

**[TRANSLATE-3123](https://jira.translate5.net/browse/TRANSLATE-3123): Import/Export - Tbx import: handling duplicated attributes** <br>
TBX import: removed term-level attributes duplicates


## [5.8.5] - 2023-01-24

### Important Notes:
#### [TRANSLATE-3039](https://jira.translate5.net/browse/TRANSLATE-3039)
The password rules were changed: The password length must be at least 12 characters and must have mixed content (lower / uppercase / numbers). 
This affects new users and when the password is changed!
 


### Added
**[TRANSLATE-3172](https://jira.translate5.net/browse/TRANSLATE-3172): file format settings - XML File Filter Settings for Figma** <br>
Added XML filter for Figma (collaborative software)

**[TRANSLATE-3136](https://jira.translate5.net/browse/TRANSLATE-3136): MatchAnalysis & Pretranslation - Show analysis results for editor users** <br>
Analysis results are available for all users with editor role.

**[TRANSLATE-3054](https://jira.translate5.net/browse/TRANSLATE-3054): Auto-QA - Batch-set multiple AutoQA errors of type LanguageTool or Terminology to false positive** <br>
It is now possible to batch-set false-positive for similar autoQA-qualities


### Changed
**[TRANSLATE-3170](https://jira.translate5.net/browse/TRANSLATE-3170): VisualReview / VisualTranslation - Improve error-logging for pdfconverter** <br>
Improve logging and data clean up in external service PDFconverter

**[TRANSLATE-3169](https://jira.translate5.net/browse/TRANSLATE-3169): SpellCheck (LanguageTool integration) - Make 'non-conformance' error to be counted** <br>
'non-conformance' errors detected by LanguageTool are now counted by AutoQA

**[TRANSLATE-3039](https://jira.translate5.net/browse/TRANSLATE-3039): Editor general - Improve password rules (4.7)** <br>
The current password rule (just 8 characters) was to lax. The new user password roles requirements can be found in this link: https://confluence.translate5.net/x/AYBVG

**[TRANSLATE-294](https://jira.translate5.net/browse/TRANSLATE-294): Editor general - Add the task guid in the task overview as hidden column for better debugging** <br>
Add the TaskGuid as by default hidden column to the task grid.


### Bugfixes
**[TRANSLATE-3174](https://jira.translate5.net/browse/TRANSLATE-3174): Auto-QA, Import/Export - Ignore protected character tags (mostly whitespace) from tagcheck** <br>
Several fixes in context of tag check of data coming from a language resource containing several tags and whitespaces converted to translate5 space tags.

**[TRANSLATE-3173](https://jira.translate5.net/browse/TRANSLATE-3173): file format settings - Change of file extension association does not refresh grid** <br>
FIX: Bconf-Grid "Extensions" column was not updated after custom filters have been added or removed

**[TRANSLATE-3171](https://jira.translate5.net/browse/TRANSLATE-3171): LanguageResources - Additional tags from manually taken over TM match is triggering tag check** <br>
Tagcheck was producing a false positive on saving a manually taken over segment from LanguageResource.

**[TRANSLATE-3168](https://jira.translate5.net/browse/TRANSLATE-3168): TermPortal - Terms transfer source language problem** <br>
Terms transfer sublanguage problem fixed

**[TRANSLATE-3167](https://jira.translate5.net/browse/TRANSLATE-3167): TBX-Import - Logger is missing in TbxBinaryDataImport class** <br>
Fix problem with tbx import logging in binary data.

**[TRANSLATE-3166](https://jira.translate5.net/browse/TRANSLATE-3166): TBX-Import - Missing support for TBX-standard tags on tbx-import** <br>
Not all descripGrp tags where imported by the TBX import.

**[TRANSLATE-3165](https://jira.translate5.net/browse/TRANSLATE-3165): TBX-Import - TBX import ignores custom attributes within descrip tags** <br>
term-level attributes using <descrip>-tags are now not ignored on tbx-import

**[TRANSLATE-3163](https://jira.translate5.net/browse/TRANSLATE-3163): Configuration - Typos system configuration texts** <br>
Fix typos and textual inconsistencies in configuration labels and descriptions.

**[TRANSLATE-3161](https://jira.translate5.net/browse/TRANSLATE-3161): InstantTranslate - languageId-problem on opening term in TermPortal** <br>
Fix 'Open term in TermPortal' when using sublanguages.

**[TRANSLATE-3160](https://jira.translate5.net/browse/TRANSLATE-3160): Editor general - Keyboard shortcut for concordance search not working as described** <br>
Fix the field to focus on F3 shortcut usage.

**[TRANSLATE-3159](https://jira.translate5.net/browse/TRANSLATE-3159): LanguageResources - Server Error 500 when filtering language resources** <br>
Fixed server error popping on filtering languageresources by name and customer

**[TRANSLATE-3158](https://jira.translate5.net/browse/TRANSLATE-3158): SpellCheck (LanguageTool integration), TermTagger integration - Task is unusable due status error caused by a recoverable error** <br>
Task is not unusable anymore in case of termtagger-worker exception

**[TRANSLATE-3155](https://jira.translate5.net/browse/TRANSLATE-3155): Task Management - Ending a task, that is currently in task state edit is possible** <br>
If task is opened for editing it's not possible to change its state to ended

**[TRANSLATE-3154](https://jira.translate5.net/browse/TRANSLATE-3154): Auto-QA - Consistency check should be case sensitive** <br>
Consistency check is now case-sensitive

**[TRANSLATE-3149](https://jira.translate5.net/browse/TRANSLATE-3149): Task Management, WebSocket Server - 403 Forbidden messages in opened task** <br>
Users are getting multiple 403 Forbidden error messages.
On instances with a lot of users not logging out, this might also happen often due a bug in removing such stalled sessions. This is fixed in 5.8.5.
For users with unstable internet connections this was fixed in 5.8.2.

**[TRANSLATE-3147](https://jira.translate5.net/browse/TRANSLATE-3147): InstantTranslate - Availability time in InstantTranslate makes no sense for IP-based Auth** <br>
Translated file download's 'available until' line is not shown for IP-based users

**[TRANSLATE-3142](https://jira.translate5.net/browse/TRANSLATE-3142): SpellCheck (LanguageTool integration) - Improve user feedback when spellchecker is overloaded** <br>
Improved error message if segment save runs into a timeout.

**[TRANSLATE-3140](https://jira.translate5.net/browse/TRANSLATE-3140): OpenTM2 integration - Evaluate t5memory status on usage** <br>
A new worker was introduced for pausing match analysis if t5memory is importing a file

**[TRANSLATE-3126](https://jira.translate5.net/browse/TRANSLATE-3126): InstantTranslate, TermPortal - Logout on window close also in instanttranslate and termportal** <br>
logoutOnWindowClose-config triggers now logout when last tab is closed not anymore already on first tab.

**[TRANSLATE-3052](https://jira.translate5.net/browse/TRANSLATE-3052): LanguageResources - Clean resource assignments after customer is removed** <br>
Removing customer from resource will be prevented in case this resource is used/assigned to a task.


## [5.8.4] - 2023-01-09

### Important Notes:
 


### Changed
**[TRANSLATE-3157](https://jira.translate5.net/browse/TRANSLATE-3157): SpellCheck (LanguageTool integration) - Summon new SNC-error with the one SpellCheck is already counting** <br>
SNC-error beginnig with  "Dubiose 'Zahl' ..." renamed to "Dubiose Zahl" for being counted as already known to Translate5


### Bugfixes
**[TRANSLATE-3146](https://jira.translate5.net/browse/TRANSLATE-3146): TermPortal - Attribute tooltip has annoying latency** <br>
Tooltips do now have no before-show delay

**[TRANSLATE-3095](https://jira.translate5.net/browse/TRANSLATE-3095): TermPortal - Not all available TermCollections visible in drop-down menu** <br>
Filter window's TermCollection dropdown problem not appearing anymore


## [5.8.3] - 2022-12-26

### Important Notes:
#### [TRANSLATE-3156](https://jira.translate5.net/browse/TRANSLATE-3156)
For API users creating languages via LCID only: 
We updated a bunch of LCIDs. Backup languages table and compare the content with the table after update.
 


### Changed
**[TRANSLATE-3156](https://jira.translate5.net/browse/TRANSLATE-3156): Import/Export - Add missing LCID values** <br>
Update and add missing LCIDs.


### Bugfixes
**[TRANSLATE-3152](https://jira.translate5.net/browse/TRANSLATE-3152): Editor general - Term portlet fix** <br>
5.8.3: Hotfixed the wrong encoding of image tags in the term portlet.

**[TRANSLATE-3151](https://jira.translate5.net/browse/TRANSLATE-3151): Import/Export - Import of xliff file fails because of > inside an attribute value of a ph tag** <br>
Introduce a xmlpreparse config which cleans and normalizes the XML structure of the imported XLF files.


## [5.8.2] - 2022-12-20

### Important Notes:
#### [TRANSLATE-3123](https://jira.translate5.net/browse/TRANSLATE-3123)
Users who already adjusted the checkboxes, indicating whether some attribute datatype is enabled for some TermCollection - have to redo this

#### [TRANSLATE-764](https://jira.translate5.net/browse/TRANSLATE-764)
UPDATE: The format of the export.zip is changing! 
Previously the export.zip was containing a folder named like the taskGuid.
This is removed and the content directories are now directly in export.zip root.
The legacy behaviour can be kept by setting in config runtimeOptions.editor.export.taskguiddirectory to 1
or completely controlled by using a GET parameter taskguiddirectory with 0 or 1 on export URL.
 


### Changed
**[TRANSLATE-764](https://jira.translate5.net/browse/TRANSLATE-764): Import/Export - Restructuring of export.zip** <br>
UPDATE: The content structure of the export zip changed. In the future it does NOT contain any more a folder with the task guid, but directly on the highest level of the zip all files of the task that were translated/reviewed.


### Bugfixes
**[TRANSLATE-3150](https://jira.translate5.net/browse/TRANSLATE-3150): TermPortal - TermPortal: term status tooltips old locale after locale changed** <br>
Search results icons tooltips language is now changed on GUI language change

**[TRANSLATE-3149](https://jira.translate5.net/browse/TRANSLATE-3149): Task Management, WebSocket Server - 403 Forbidden messages in opened task** <br>
Users with an unstable internet connection got multiple 403 Forbidden error messages.

**[TRANSLATE-3145](https://jira.translate5.net/browse/TRANSLATE-3145): TermPortal - TermPortal: problem on creating Chinese term** <br>
fixed problem popping on creating term in Chinese language

**[TRANSLATE-3144](https://jira.translate5.net/browse/TRANSLATE-3144): Export - Task export crashes with apache internal server error - no PHP error** <br>
If the tasks name contains non printable invalid UTF8 characters, the task was not exportable.

**[TRANSLATE-3130](https://jira.translate5.net/browse/TRANSLATE-3130): User Management - Login name with space or maybe other unusual characters causes problems** <br>
User validator was changed to prevent creating users with login name containing a space character

**[TRANSLATE-3123](https://jira.translate5.net/browse/TRANSLATE-3123): Import/Export - Tbx import: handling duplicated attributes** <br>
TBX import: removed term-level attributes duplicates


## [5.8.1] - 2022-12-16 and [5.8.0] - 2022-12-06

### Important Notes:
####  [TRANSLATE-3055](https://jira.translate5.net/browse/TRANSLATE-3055) [TRANSLATE-2185](https://jira.translate5.net/browse/TRANSLATE-2185)
<mark>Before updating see 
[translate5 5.8.0 - needed visualreview to docker migration](https://confluence.translate5.net/x/BYAIG)!</mark>


#### [TRANSLATE-3108](https://jira.translate5.net/browse/TRANSLATE-3108)
API Users should switch to appTokens instead plain password usage! 
This is mandatory with one of the next releases.
For usage see: https://confluence.translate5.net/x/AQAoG


#### [TRANSLATE-764](https://jira.translate5.net/browse/TRANSLATE-764)
The format of the export.zip is changing! 
Previously the export.zip was containing a folder named like the taskGuid.
This is removed and the content directories are now directly in export.zip root.
 


### Added
**[TRANSLATE-3108](https://jira.translate5.net/browse/TRANSLATE-3108): Main back-end mechanisms (Worker, Logging, etc.) - App tokens for API authentication** <br>
Via CLI tool appTokens can now be added to dedicated users. Such app tokens should be used then in the future for authentication via API.

**[TRANSLATE-3069](https://jira.translate5.net/browse/TRANSLATE-3069): LanguageResources - TM pre-translation match rate set to 80 as default** <br>
Enables the minimum value form pre-translate TM match-rate to be configurable for client.

**[TRANSLATE-2185](https://jira.translate5.net/browse/TRANSLATE-2185): Installation & Update - Prepare translate5 for usage with docker** <br>
Introducing the setup of translate5 and the used services as docker containers.

**[TRANSLATE-3055](https://jira.translate5.net/browse/TRANSLATE-3055): VisualReview / VisualTranslation - Connect visual reflow via HTTP to headless browser instance** <br>
* Changed usage of headless Browser for the visual to use a docker-image
* Added own Worker for the Text-Reflow Conversion
* Legacy Cleanup: Changed fallback-implementation for visuals, where the text-reflow fails to use the translate5 standard scroller & icon library. This fixes issues with missing annotation-icons in those cases

**[TRANSLATE-2185](https://jira.translate5.net/browse/TRANSLATE-2185): Installation & Update - Prepare translate5 for usage with docker** <br>
Introducing the setup of translate5 and the used services as docker containers.


### Changed
**[TRANSLATE-3143](https://jira.translate5.net/browse/TRANSLATE-3143): Editor Length Check - Change some default config values for pixel length check** <br>
The settings runtimeOptions.lengthRestriction.automaticNewLineAdding and 
runtimeOptions.lengthRestriction.newLineReplaceWhitespace are set now to off by default. 

**[TRANSLATE-3134](https://jira.translate5.net/browse/TRANSLATE-3134): OpenTM2 integration - Amend translate5 to send appropriate json terminator to t5memory** <br>
Request json sent to t5memory is now pretty printed

**[TRANSLATE-2925](https://jira.translate5.net/browse/TRANSLATE-2925): VisualReview / VisualTranslation - API tests for all types of visuals** <br>
Added API tests for all types of visuals

**[TRANSLATE-764](https://jira.translate5.net/browse/TRANSLATE-764): Import/Export - Restructuring of export.zip** <br>
The content structure of the export zip changed. In the future it does NOT contain any more a folder with the task guid, but directly on the highest level of the zip all files of the task that were translated/reviewed.

**[TRANSLATE-3127](https://jira.translate5.net/browse/TRANSLATE-3127): Editor general - Change the order of form components in "Manual QA inside segment" fieldset** <br>
MQM widget form fields ordering changed

**: VisualReview / VisualTranslation - Make pdf converter reachable via network** <br>
The previous local pdf converter is now reachable as a service via network.


### Bugfixes
**[TRANSLATE-3137](https://jira.translate5.net/browse/TRANSLATE-3137): TermPortal - TermPortal: missing ACL for pure termportal-users** <br>
added missing ACL rules for pure TermPortal users

**[TRANSLATE-3132](https://jira.translate5.net/browse/TRANSLATE-3132): TermPortal - TermPortal: duplicated users in 'Created by' filter** <br>
only distinct user names are now shown in 'Created by' and 'Updated by' filters

**[TRANSLATE-3131](https://jira.translate5.net/browse/TRANSLATE-3131): TermTagger integration - Termtagger not synchronized with Terminology** <br>
Task terminology is now refreshed prior Analyse/Re-check operations

**[TRANSLATE-3129](https://jira.translate5.net/browse/TRANSLATE-3129): Task Management - PM light can not choose different PM for a project** <br>
PmLight user is now allowed to change PM of a project

**[TRANSLATE-3128](https://jira.translate5.net/browse/TRANSLATE-3128): Task Management - PM of task can not be changed to PM light user** <br>
Task can be assigned to pmLight user now

**[TRANSLATE-3133](https://jira.translate5.net/browse/TRANSLATE-3133): TermPortal - TermPortal: sort filterwindow dropdowns alphabetically** <br>
Filter window Clients and TermCollection dropdowns are now sorted alphabetically

**[TRANSLATE-3123](https://jira.translate5.net/browse/TRANSLATE-3123): Import/Export - Tbx import: duplicated attributes should be deleted** <br>
TBX import: removed term-level attributes duplicates



## [5.7.15] - 2022-12-01

### Important Notes:
 


### Bugfixes
**[TRANSLATE-3122](https://jira.translate5.net/browse/TRANSLATE-3122): TermTagger integration - Termportlet in segment-meta-panel mixes all language level attributes up** <br>
The Termportlet in the segment-meta-panel was loading to much data and was mixing up attributes on language level.

**[TRANSLATE-3120](https://jira.translate5.net/browse/TRANSLATE-3120): Editor general - Workfiles not listed in editor** <br>
Fixes problem where the work-files where not listed in editor

**[TRANSLATE-3119](https://jira.translate5.net/browse/TRANSLATE-3119): TermPortal - TermPortal: error popping once attribute disabled** <br>
Fixed error popping on attempt to remove usages of disabled attributes from filter window in case if no filter window exists as no search yet done

**[TRANSLATE-3116](https://jira.translate5.net/browse/TRANSLATE-3116): SpellCheck (LanguageTool integration) - Editor: spellcheck styling breaks custom tags markup** <br>
Fixed spellcheck styles breaking custom tags markup

**[TRANSLATE-3115](https://jira.translate5.net/browse/TRANSLATE-3115): Import/Export - proofread deprecation message was not shown on a task** <br>
The warning that the foldername proofRead is deprecated and should not be used anymore was not logged to a task but only into the system log therefore the PMs did not notice that message.

**[TRANSLATE-3113](https://jira.translate5.net/browse/TRANSLATE-3113): Editor general - Adding MQM tags is not always working** <br>
Fixed adding MQM tags to the latest selected word in the segment editor

**[TRANSLATE-3112](https://jira.translate5.net/browse/TRANSLATE-3112): Editor general - MQM severity is not working properly** <br>
Fix MQM tag severity in tooltip in segments grid

**[TRANSLATE-3111](https://jira.translate5.net/browse/TRANSLATE-3111): Editor general - Editor: matchrate filter search problem** <br>
Fixed problem that segment filter was not applied if a range was set too quickly on a MatchRate-column's filter.

**[TRANSLATE-3110](https://jira.translate5.net/browse/TRANSLATE-3110): TermPortal - TermPortal: batch-editing should be available for termPM* roles only** <br>
BatchEdit-button is now shown for 'TermPM' and 'TermPM (all clients)' user roles only


## [5.7.14] - 2022-11-24

### Important Notes:
#### [TRANSLATE-2551](https://jira.translate5.net/browse/TRANSLATE-2551)
Changements in "/editor/file" API endpoint - normally there was no practical use case to access it via external API - though we want to mention here that the API endpoint file was renamed to /editor/filetree.
 


### Added
**[TRANSLATE-3013](https://jira.translate5.net/browse/TRANSLATE-3013): TermPortal - TermPortal: Define available attributes** <br>
TermPortal: added ability to define which attributes are available in which TermCollections

**[TRANSLATE-2551](https://jira.translate5.net/browse/TRANSLATE-2551): Import/Export - Update Task with xliff** <br>
Enable existing file to be replaced and with this the segments will be updated in the task.


### Changed
**[TRANSLATE-3101](https://jira.translate5.net/browse/TRANSLATE-3101): TermTagger integration - Change TermImportController to be accessible by cron** <br>
editor/plugins_termimport_termimport/filesystem and editor/plugins_termimport_termimport/crossapi actions are now protected based on the calling IP address (cronIP)

**[TRANSLATE-3100](https://jira.translate5.net/browse/TRANSLATE-3100): Editor general - CronIp improvement** <br>
Configuration runtimeOptions.cronIP now supports: 
  - multiple comma-separated values
  - IP with subnet (CIDR)
  - domain names

**[TRANSLATE-3099](https://jira.translate5.net/browse/TRANSLATE-3099): Editor general - IP-authentication is not working in docker environment** <br>
Add a new configuration value to enable the usage of IP authentication behind a local proxy.

**[TRANSLATE-3092](https://jira.translate5.net/browse/TRANSLATE-3092): Test framework - Test API: Implement status-check loop for tbx-reimport** <br>
Test API: Status-check loop for tbx reimport implemented

**[TRANSLATE-3086](https://jira.translate5.net/browse/TRANSLATE-3086): TermPortal - Termportal: add introduction window with embedded youtube video** <br>
TermPortal: introduction dialog with youtube video is now shown once TermPortal is opened


### Bugfixes
**[TRANSLATE-3107](https://jira.translate5.net/browse/TRANSLATE-3107): TermPortal, TermTagger integration - TBX import with huge image nodes fail** <br>
TBX files with huge images inside could crash the TBX import leading to incomplete term collections.

**[TRANSLATE-3106](https://jira.translate5.net/browse/TRANSLATE-3106): Editor general - Prevent Google automatic site translation** <br>
Added Metatag to prevent automatic page translation in Chrome & Firefox

**[TRANSLATE-3105](https://jira.translate5.net/browse/TRANSLATE-3105): Export - Export of OKAPI tasks may generate wrong warning about tag-errors** <br>
FIX: Exporting a task generated with OKAPI may caused falsely warnings about tag-errors

**[TRANSLATE-3104](https://jira.translate5.net/browse/TRANSLATE-3104): Configuration - Implement a simple key value config editor for map types** <br>
Added editor for configurations of type json map. Therefore changed `runtimeOptions.lengthRestriction.pixelMapping` to be visible and editable in UI

**[TRANSLATE-3098](https://jira.translate5.net/browse/TRANSLATE-3098): Editor general - Enable qm config is not respected in task meta panel** <br>
The config for disabling segment qm panel will be evaluated now.

**[TRANSLATE-3091](https://jira.translate5.net/browse/TRANSLATE-3091): TermPortal - TermPortal: RootCause error shown while browsing crossReference** <br>
Fixed bug, happening on attempt to navigate to crossReference

**[TRANSLATE-3090](https://jira.translate5.net/browse/TRANSLATE-3090): TermPortal - TermPortal: change DE-placeholder for noTermDefinedFor-field in filter-window** <br>
Some wordings improved for TermPortal GUI

**[TRANSLATE-3089](https://jira.translate5.net/browse/TRANSLATE-3089): TermPortal - TermPortal: nothing happens on attribute save in batch editing mode** <br>
Fixed termportal batch-editing bug

**[TRANSLATE-3088](https://jira.translate5.net/browse/TRANSLATE-3088): Repetition editor - Repetition editor: missing css class for context rows** <br>
Tags styling for context rows in repetition editor is now the same as for repetition rows

**[TRANSLATE-3087](https://jira.translate5.net/browse/TRANSLATE-3087): Editor general - Editor: term tooltip shows wrong attribute labels** <br>
TermPortlet attribute labels logic improved, Image-attribute preview shown, if exists

**[TRANSLATE-3085](https://jira.translate5.net/browse/TRANSLATE-3085): TermPortal - Termportal: solve bug happening on creating attribute in batch window** <br>
Made sure more debug info to be logged for case of next time occurence of a non-reproducable bug popping on attempt to save new attribute in batch editing dialog.

**[TRANSLATE-3084](https://jira.translate5.net/browse/TRANSLATE-3084): TermPortal - Termportal: use TextArea for Definition-attributes** <br>
TermPortal: textareas are now used for attributes of datatype noteText

**[TRANSLATE-3073](https://jira.translate5.net/browse/TRANSLATE-3073): InstantTranslate - Filetranslation must not use autoQA** <br>
Filetranslation-tasks do now skip AutoQA-step in the import process


## [5.7.13] - 2022-10-24

### Important Notes:
 


### Added
**[TRANSLATE-2994](https://jira.translate5.net/browse/TRANSLATE-2994): LanguageResources, OpenTM2 integration - t5memory roll-out** <br>
Added new cli command for migrating OpenTM2 to t5memory.
Check the usage of 
./translate5.sh help otm2:migrate


### Changed
**[TRANSLATE-3080](https://jira.translate5.net/browse/TRANSLATE-3080): LanguageResources - Language resources Help video** <br>
Integrate language resources video in Language-resources help page.


### Bugfixes
**[TRANSLATE-3082](https://jira.translate5.net/browse/TRANSLATE-3082): VisualReview / VisualTranslation - FIX alias-segments may not be translated in the live-editing when they are "far away" from each other** <br>
FIX: Repeated segments in the right visual layout, that were several pages "away" from each other may remained untranslated when scrolling to the rear occurances
FIX: Right WYSIWYG frame is partly untranslated in PDF-based visuals with lots of pages or when scrolling fast

**[TRANSLATE-3081](https://jira.translate5.net/browse/TRANSLATE-3081): TermPortal - Fix show sub languages config level in TermPortal** <br>
Correct the accessibility level for show sub-languages config in term portal.

**[TRANSLATE-3077](https://jira.translate5.net/browse/TRANSLATE-3077): LanguageResources - Auto-start pivot translation** <br>
Introduce a configuration to auto-start pivot pre-translation on API based task imports.

**[TRANSLATE-3062](https://jira.translate5.net/browse/TRANSLATE-3062): Installation & Update, Test framework - Test DB reset and removement of mysql CLI dependency** <br>
Removed the mysql CLI tool as dependency from translate5 PHP code.

**[TRANSLATE-3061](https://jira.translate5.net/browse/TRANSLATE-3061): Test framework - FIX API Tests** <br>
Fixed API tests, generalized test API

**[TRANSLATE-3053](https://jira.translate5.net/browse/TRANSLATE-3053): Editor general - Refactor direct role usages into usages via ACL rights** <br>
Direct role usages refactored with rights usages instead


## [5.7.12] - 2022-10-11

### Important Notes:
 


### Added
**[TRANSLATE-3067](https://jira.translate5.net/browse/TRANSLATE-3067): LanguageResources - Export glossary** <br>
Export of a DeepL glossary in language resources overview.

**[TRANSLATE-3016](https://jira.translate5.net/browse/TRANSLATE-3016): Configuration, Editor general, TermTagger integration - Show and use only terms of a certain process level in the editor** <br>
UPDATE: the defined term process status list will also be applied when creating new deepl glossary
Only the terms with a defined process status are used for term tagging and listed in the editor term-portlet. The configuration is runtimeOptions.termTagger.usedTermProcessStatus. 

**[TRANSLATE-2561](https://jira.translate5.net/browse/TRANSLATE-2561): Repetition editor - Enhancement of repetition editor** <br>
Added two new configs for automatic repetitions processing: "Repetition type" -radio buttons (source, target, source and target, source or target) and "Same content only"-checkbox


### Changed
**[TRANSLATE-3071](https://jira.translate5.net/browse/TRANSLATE-3071): Import/Export - Enable XLF namespace registration from plug-ins** <br>
Plug-ins can now register custom XLIFF namespace handlers to enable import of proprietary XLIFF dialects.

**[TRANSLATE-3066](https://jira.translate5.net/browse/TRANSLATE-3066): TBX-Import - Trim leading/trailing whitespaces from terms on import** <br>
leading/trailing whitespaces are now trimmed from terms on import


### Bugfixes
**[TRANSLATE-3068](https://jira.translate5.net/browse/TRANSLATE-3068): MatchAnalysis & Pretranslation - Fix repetition behaviour in pre-translation with MT only** <br>
On pre-translations with MTs only, repeated segments may get the wrong tags and produce therefore tag errors, especially a problem for instant translating files.

**[TRANSLATE-3049](https://jira.translate5.net/browse/TRANSLATE-3049): SpellCheck (LanguageTool integration) - Empty segments are send to SpellCheck on import** <br>
Empty segments are not sent for spellchecking to LanguageTool anymore

**[TRANSLATE-3044](https://jira.translate5.net/browse/TRANSLATE-3044): TermTagger integration - Cache terminology data on RecalcTransFound** <br>
Translation status assignment rewritten for terms tagged by TermTagger

**[TRANSLATE-283](https://jira.translate5.net/browse/TRANSLATE-283): Editor general - XSS Protection in translate5** <br>
ENHANCEMENT: Added general protection against CrossSiteScripting/XSS attacks


## [5.7.11] - 2022-09-22

### Important Notes:
 


### Changed
**[TRANSLATE-2988](https://jira.translate5.net/browse/TRANSLATE-2988): LanguageResources - Make translate5 fit for switch to t5memory** <br>
FIXED in 5.7.11: the language mapping to en-UK was used till 5.7.10 erroneously for saving and querying segments. To fix the affected languages are queried both in OpenTM2.
Add some fixes and data conversions when exporting a TMX from OpenTM2 so that it can be imported into t5memory.


## [5.7.10] - 2022-09-20

### Important Notes:
#### [TRANSLATE-3051](https://jira.translate5.net/browse/TRANSLATE-3051)
Ensure that a DB backup is done. All user passwords will get additionally encrypted with a random secret (pepper) created and stored in the installation.ini

#### [TRANSLATE-3016](https://jira.translate5.net/browse/TRANSLATE-3016)
Until our last release, terms with all kind of statuses were used for term tagging. From now on, only terms which are with status finalized (finalized is default value and additional statuses can be configured) are used for term tagging.
 


### Added
**[TRANSLATE-3038](https://jira.translate5.net/browse/TRANSLATE-3038): Editor general - Integrate anti virus software (4.6)** <br>
SECURITY ENHANCEMENT: Added blacklist to limit uploadable reference file types

**[TRANSLATE-3016](https://jira.translate5.net/browse/TRANSLATE-3016): Configuration, Editor general, TermTagger integration - Show and use only terms of a certain process level in the editor** <br>
Only the terms with a defined process status are used for term tagging and listed in the editor term-portlet. The configuration is runtimeOptions.termTagger.usedTermProcessStatus. 


### Changed
**[TRANSLATE-3057](https://jira.translate5.net/browse/TRANSLATE-3057): TermPortal - Extend term status map** <br>
Extend the term status mapping with additional types.

**[TRANSLATE-3040](https://jira.translate5.net/browse/TRANSLATE-3040): User Management - On password change the old one must be given (4.8)** <br>
If a user is changing his password, the old password must be given and validated too, to prevent taking over stolen user accounts.


### Bugfixes
**[TRANSLATE-3056](https://jira.translate5.net/browse/TRANSLATE-3056): Auto-QA - MQM Controller does not activate when changing task after deactivation** <br>
FIX: After deactivating MQM, it was not activated anymore when opening the next task

**[TRANSLATE-3051](https://jira.translate5.net/browse/TRANSLATE-3051): User Management - Add SALT to MD5 user password (4.4)** <br>
The user passwords are now stored in a more secure way.

**[TRANSLATE-3050](https://jira.translate5.net/browse/TRANSLATE-3050): Import/Export - Whitespace tag handling did encode internal tag placeholders on display text import filter** <br>
Fix for a proprietary import filter.

**[TRANSLATE-3041](https://jira.translate5.net/browse/TRANSLATE-3041): Auto-QA, Editor general - Wrong whitespace tag numbering leads to non working whitespace added QA check** <br>
The internal numbering of whitespace tags (newline, tab etc) was not consistent anymore between source and target, therefore the whitespace added auto QA is producing a lot of false positives.

**[TRANSLATE-3036](https://jira.translate5.net/browse/TRANSLATE-3036): VisualReview / VisualTranslation - Visual: Do not update blocked empty segments, fix multiple-variables segments in variable segmentation** <br>
FIX: Visual: Segments with several singular internal tags seen as variables were not detected
FIX: Visual: A hidden left iframe may prevented a proper update with the current segments in the right iframes layout
ENHANCEMENT: Visual: Empty blocked segments are not updated (=deleted) in the layout anymore

**[TRANSLATE-3035](https://jira.translate5.net/browse/TRANSLATE-3035): SpellCheck (LanguageTool integration) - UI spellcheck is not working after a task with disabled spellcheck was opened** <br>
Spellcheck remained disabled for other tasks after opening one task where spellcheck was explicitly disabled with liveCheckOnEditing config.

**[TRANSLATE-3026](https://jira.translate5.net/browse/TRANSLATE-3026): Editor general - Jump to task from task overview to project overview** <br>
Fix for the problem when clicking on jump to task action button in task overview, the project grid is stuck in endless reload loop.


## [5.7.9] - 2022-09-01

### Important Notes:
 


### Added
**[TRANSLATE-3019](https://jira.translate5.net/browse/TRANSLATE-3019): Configuration - Support Subnets in IP-based authentication** <br>
Change IpAuthentication plugin to support subnet masks, e.g. 192.168.0.1/24

**[TRANSLATE-3016](https://jira.translate5.net/browse/TRANSLATE-3016): Configuration, Editor general, TermTagger integration - Show and use only terms of a certain process level in the editor** <br>
What kind of process status the terms has, used for term tagging and listed in the editor term-portlet  can be configured as system, client and task level.

**[TRANSLATE-3015](https://jira.translate5.net/browse/TRANSLATE-3015): TBX-Import - Merge multiple attributes of the same type in TBX import** <br>
Two attributes will be merged into one if they are from the same type and appear on same level.

**[TRANSLATE-3014](https://jira.translate5.net/browse/TRANSLATE-3014): Editor general - Show color of TermCollection behind term in editors termportlet** <br>
Term collection color will be listed in the term portlet for each term.

**[TRANSLATE-3003](https://jira.translate5.net/browse/TRANSLATE-3003): Editor general - Show term attributes in term-portlet of translate5s editor** <br>
Tooltip with the term entry, language and term attributes will be show with mouse over the terms in the term portlet in editor.


### Bugfixes
**[TRANSLATE-3045](https://jira.translate5.net/browse/TRANSLATE-3045): TermTagger integration - Optimize terms_term indexes** <br>
Improve the DB indizes for the terms_term table.

**[TRANSLATE-3043](https://jira.translate5.net/browse/TRANSLATE-3043): SpellCheck (LanguageTool integration) - spellcheck markup is destroying internal tags** <br>
SpellCheck: Multi-whitespaces are now respected while applying spellcheck styles

**[TRANSLATE-3041](https://jira.translate5.net/browse/TRANSLATE-3041): Auto-QA, Editor general - Wrong whitespace tag numbering leads to non working whitespace added QA check** <br>
The internal numbering of whitespace tags (newline, tab etc) was not consistent anymore between source and target, therefore the whitespace added auto QA is producing a lot of false positives.

**[TRANSLATE-3030](https://jira.translate5.net/browse/TRANSLATE-3030): Auto-QA - Fixes Spellcheck-QA-Worker: Index for state-field, proper solution for logging / "last worker"** <br>
FIX: Spellcheck AutoQA-worker was lacking an database-Index, with the index spellchecking should be faster on import

**[TRANSLATE-3029](https://jira.translate5.net/browse/TRANSLATE-3029): file format settings - IDML FPRM Editor too heigh** <br>
FIX: Height of IDML FPRM Editor too big on smaller screens so that buttons are not visible

**[TRANSLATE-3028](https://jira.translate5.net/browse/TRANSLATE-3028): Main back-end mechanisms (Worker, Logging, etc.) - Reset password error** <br>
Fix for a problem where the user was not able to reset the password.


## [5.7.8] - 2022-08-18

### Important Notes:
 


### Changed
**[TRANSLATE-2380](https://jira.translate5.net/browse/TRANSLATE-2380): VisualReview / VisualTranslation - Visual: Also connect segments, that contain variables with the layout** <br>
Visual: Segmentation of PDF/HTML based reviews now finds segments containing variables in the layout
FIX: The Segmentation result is now calculated for all visual files together
FIX: Alike Segments may have been not updated in the layout when changing the master


### Bugfixes
**[TRANSLATE-3025](https://jira.translate5.net/browse/TRANSLATE-3025): OpenTM2 integration - OpenTM2 returns sometimes empty source language** <br>
On TMX export from OpenTM2 the source xml:lang attribute of a segment was sometimes empty. This is fixed now for a proper migration to t5memory.

**[TRANSLATE-3024](https://jira.translate5.net/browse/TRANSLATE-3024): LanguageResources - Solve Problems with Empty Sources and TMs** <br>
FIX: Empty sources in segments lead to errors when saving them to Translation Memories

**[TRANSLATE-2916](https://jira.translate5.net/browse/TRANSLATE-2916): VisualReview / VisualTranslation - Repetitions in the segment grid are not linked to the visual** <br>
NOTHING TO MENTION, issue resolved with TRANSLATE-2380


## [5.7.7] - 2022-08-09

### Important Notes:
 


## [5.7.6] - 2022-08-05

### Important Notes:
#### [TRANSLATE-3022](https://jira.translate5.net/browse/TRANSLATE-3022)
Stay in field: This issue is security related!

#### [TRANSLATE-3020](https://jira.translate5.net/browse/TRANSLATE-3020)
This issue is security related!
 


### Added
**[TRANSLATE-3010](https://jira.translate5.net/browse/TRANSLATE-3010): LanguageResources - Set default pivot language in systemconfiguration** <br>
Default task pivot languages can be configured for each customer.

**[TRANSLATE-2812](https://jira.translate5.net/browse/TRANSLATE-2812): Editor general, LanguageResources - Send highlighted word in segment to concordance search or synonym search** <br>
Enables selected text in editor to be send as synonym or concordance search.

**[TRANSLATE-2538](https://jira.translate5.net/browse/TRANSLATE-2538): Auto-QA - AutoQA: Include Spell-, Grammar- and Style-Check** <br>
All spelling, grammar and style errors found by languagetool for all segments of a task are now listed in AutoQA and it is possible to filter the segments by error type.
In addition errors are now not only marked in the segment open for editing, but also in all other segments.
In addition there are now many more subtypes for errors (before we had only spelling, grammar and style).


### Changed
**[TRANSLATE-3008](https://jira.translate5.net/browse/TRANSLATE-3008): LanguageResources - Change tooltip for checkbox "Pre-translate (MT)"** <br>
Improves tooltip texts in match analysis.

**[TRANSLATE-2932](https://jira.translate5.net/browse/TRANSLATE-2932): Okapi integration, Task Management - BCONF Management Milestone 2** <br>
BCONF Management Milestone 2
* adds capabilities to upload/update the SRX files embedded in a BCONF
* adds the frontend to manage the embedded filters/FPRM's of a bconf together with the related extension-mapping
* New filters can be created by cloning existing (customized or default) ones
* adds capabilities to generally edit and validate filters/FPRM's
* adds frontend editors for the following filters: okf_html, okf_icml, okf_idml, okf_itshtml5, okf_openxml, okf_xml, okf_xmlstream


### Bugfixes
**[TRANSLATE-3022](https://jira.translate5.net/browse/TRANSLATE-3022): Editor general - RXSS with help page editordocumentation possible** <br>
Security related fix.

**[TRANSLATE-3020](https://jira.translate5.net/browse/TRANSLATE-3020): Editor general - PXSS on showing reference files** <br>
Security related fix.

**[TRANSLATE-3011](https://jira.translate5.net/browse/TRANSLATE-3011): Import/Export - Extend error handling in xlf parser** <br>
Error handling code improvement for xlf parser.

**[TRANSLATE-3009](https://jira.translate5.net/browse/TRANSLATE-3009): Editor general - Base tooltip class problem** <br>
Fix for a general problem when tooltips are shown in some places in the application.

**[TRANSLATE-2935](https://jira.translate5.net/browse/TRANSLATE-2935): Auto-QA, TermTagger integration - Avoid term-check false positive in case of homonyms and display homonyms in source and target** <br>
TermTagger: Fixed term-check false positives in case of homonyms

**[TRANSLATE-2063](https://jira.translate5.net/browse/TRANSLATE-2063): Import/Export - Enable parallele use of multiple okapi versions to fix Okapi bugs** <br>
Multiple okapi instances can be configured and used for task imports.


## [5.7.5] - 2022-07-22

### Important Notes:
#### [TRANSLATE-3002](https://jira.translate5.net/browse/TRANSLATE-3002)
Activate in client instance, see TS-1787!
 


### Added
**[TRANSLATE-3002](https://jira.translate5.net/browse/TRANSLATE-3002): Workflows - Ask for task finish on task close too** <br>
Added dialog shown on leaving the application in embedded mode, with finish task and just leave as possible choices. Added config option to control whether such dialog should be shown.


### Changed
**[TRANSLATE-2999](https://jira.translate5.net/browse/TRANSLATE-2999): TermPortal - Create missing term attributes datatype foreign key** <br>
Fixed problem with missing data types for term attributes in term portal.


### Bugfixes
**[TRANSLATE-3007](https://jira.translate5.net/browse/TRANSLATE-3007): InstantTranslate - Instant translate search content with tags** <br>
FIXED Bug in Instanttranslate when segmented results are processed due to a missing API

**[TRANSLATE-3006](https://jira.translate5.net/browse/TRANSLATE-3006): LanguageResources - Problem with DeepL target language** <br>
Fixes problem where the DeepL language resource target language was saved as lowercase value.

**[TRANSLATE-3004](https://jira.translate5.net/browse/TRANSLATE-3004): Editor general - Error on deleting project** <br>
Solves problem where error pop-up was shown when deleting project.

**[TRANSLATE-3000](https://jira.translate5.net/browse/TRANSLATE-3000): Editor general - Use project task store for task reference in import wizard** <br>
Solves problem in import wizard when assigning task users.

**[TRANSLATE-2996](https://jira.translate5.net/browse/TRANSLATE-2996): MatchAnalysis & Pretranslation - Analysis grid reconfigure leads to an error** <br>
Solves problem with front-end error in match analysis overview.

**[TRANSLATE-2995](https://jira.translate5.net/browse/TRANSLATE-2995): Main back-end mechanisms (Worker, Logging, etc.) - Event logger error** <br>
Fixed back-end error with workflow actions info logging.

**[TRANSLATE-2987](https://jira.translate5.net/browse/TRANSLATE-2987): Task Management - Routing problems when jumping from and to project overview** <br>
Fixed a problem where the selected task was not focused after switching between the overviews.

**[TRANSLATE-2963](https://jira.translate5.net/browse/TRANSLATE-2963): Main back-end mechanisms (Worker, Logging, etc.), MatchAnalysis & Pretranslation - Queuing matchanalysis multiple times leads to locked tasks** <br>
FIX: Prevent running multiple operations for the same task

**[TRANSLATE-2813](https://jira.translate5.net/browse/TRANSLATE-2813): Client management, LanguageResources, Task Management, User Management - Copy&paste content of PM grids** <br>
Now you can copy text from all grids cells in translate5.

**[TRANSLATE-2786](https://jira.translate5.net/browse/TRANSLATE-2786): Import/Export - xliff 1.2 import fails if a g tag contains a mrk segment tag** <br>
The XLF import fails if there are g tags surrounding the mrk segmentation tags.


## [5.7.4] - 2022-06-30

### Important Notes:
#### [TRANSLATE-2984](https://jira.translate5.net/browse/TRANSLATE-2984)
Configure in client instance! See internal notes.
 


### Added
**[TRANSLATE-2984](https://jira.translate5.net/browse/TRANSLATE-2984): Task Management - Archive and delete old tasks** <br>
Implement a workflow action to export ended tasks, save the export (xliff2 and normal export) to a configurable destination and delete the task afterwards.
This action is disabled by default.

**[TRANSLATE-2855](https://jira.translate5.net/browse/TRANSLATE-2855): MatchAnalysis & Pretranslation - Pre-translate pivot language with language resource** <br>
Pivot segments in task now can be be filled/translated using language resources. For api usage check this link: https://confluence.translate5.net/display/TAD/LanguageResources%3A+pivot+pre-translation

**[TRANSLATE-2839](https://jira.translate5.net/browse/TRANSLATE-2839): OpenTM2 integration - Attach to t5memory service** <br>
Structural adjustments for t5memory service.


### Changed
**[TRANSLATE-2988](https://jira.translate5.net/browse/TRANSLATE-2988): LanguageResources - Make translate5 fit for switch to t5memory** <br>
Add some fixes and data conversions when exporting a TMX from OpenTM2 so that it can be imported into t5memory.


### Bugfixes
**[TRANSLATE-2992](https://jira.translate5.net/browse/TRANSLATE-2992): Main back-end mechanisms (Worker, Logging, etc.) - PHP's setlocale has different default values** <br>
The PHP's system locale was not correctly set. This is due a strange behaviour setting the default locale randomly.

**[TRANSLATE-2990](https://jira.translate5.net/browse/TRANSLATE-2990): OpenTM2 integration - Improve error handling on task re-import into TM** <br>
Sometimes the re-import a task into a TM feature was hanging and blocking the task. This is solved, the task is reopened in the case of an error and the logging was improved.

**[TRANSLATE-2989](https://jira.translate5.net/browse/TRANSLATE-2989): Import/Export - XLIFF2 export is failing** <br>
The XLIFF 2 export was failing if the imported tasks was containing one file which was ignored on import (for example if all segments were tagged with translate no)


## [5.7.3] - 2022-06-14

### Important Notes:
 


### Added
**[TRANSLATE-2811](https://jira.translate5.net/browse/TRANSLATE-2811): Editor general, LanguageResources - Integrate MS Translator synonym search in editor** <br>
Microsoft's translator synonym search is now part of translate5 editor.

**[TRANSLATE-2539](https://jira.translate5.net/browse/TRANSLATE-2539): Auto-QA - AutoQA: Numbers check** <br>
AutoQA: added 12 number-checks from SNC library


### Changed
**[TRANSLATE-2986](https://jira.translate5.net/browse/TRANSLATE-2986): Main back-end mechanisms (Worker, Logging, etc.) - Trigger callback when all users did finish the assigned role** <br>
After all jobs are finished, callback workflow action can be configured. How this can be configured it is explained in this link:  https://confluence.translate5.net/display/BUS/Workflow+Action+and+Notification+Customization#:~:text=Remote%20callback%20when%20all%20users%20finish%20there%20jobs

**[TRANSLATE-2978](https://jira.translate5.net/browse/TRANSLATE-2978): Editor Length Check - Disable automatic adding of newlines on segments by configuration** <br>
The automatic adding of newlines could now disabled by configuration.


### Bugfixes
**[TRANSLATE-2985](https://jira.translate5.net/browse/TRANSLATE-2985): Editor general - Error on configuration overview filtering** <br>
The error which pops-up when quick-typing in configuration filter is solved.

**[TRANSLATE-2983](https://jira.translate5.net/browse/TRANSLATE-2983): Editor general - Task action menu error after leaving a task** <br>
Opening the task action menu after leaving the task will no longer produce error.

**[TRANSLATE-2982](https://jira.translate5.net/browse/TRANSLATE-2982): TermPortal, TermTagger integration - Empty term in TBX leads to crashing termtagger** <br>
If an imported TBX was containing empty terms (which is basically non sense) and that term collection was then used for termtagging in asian languages, the termtagger was hanging in an endless loop and was not usable anymore.

**[TRANSLATE-2981](https://jira.translate5.net/browse/TRANSLATE-2981): TBX-Import - Importing TBX with invalid XML leads to high CPU usage** <br>
On importing a TBX file with invalid XML the import process was caught in an endless loop. This is fixed and the import stops now with an error message.

**[TRANSLATE-2980](https://jira.translate5.net/browse/TRANSLATE-2980): Editor general - On task delete translate5 keeps the old route** <br>
Missing task message when the task is removed will no longer be shown.


## [5.7.2] - 2022-05-24

### Important Notes:
#### [TRANSLATE-2314](https://jira.translate5.net/browse/TRANSLATE-2314)
Wording and Icon changed: Introduced a new processing state "locked" with a lock icon. This segments can be locked / unlocked by PM users. The processing state blocked remains for segments which can not be unlocked by PMs.
 


### Added
**[TRANSLATE-2642](https://jira.translate5.net/browse/TRANSLATE-2642): LanguageResources - DeepL terminology integration** <br>
Enable deepL language resources to use terminology as glossar.

**[TRANSLATE-2314](https://jira.translate5.net/browse/TRANSLATE-2314): Editor general - Be able to lock/unlock segments in the editor by a PM** <br>
The project-manager is now able to lock and unlock single segments (CTRL+L). 
A jump to segment is implemented (CTRL+G).
Bookmarks can now be set also on just a selected segment, not only on an opened one (CTRL+D). Locking and bookmarking can be done in a batch way on all segments in the current filtered grid. 


### Changed
**[TRANSLATE-2976](https://jira.translate5.net/browse/TRANSLATE-2976): Okapi integration - Make MS Office document properties translatable by default** <br>
The Okapi default settings are changed, so that MS Office document properties are now translateable by default.



### Bugfixes
**[TRANSLATE-2973](https://jira.translate5.net/browse/TRANSLATE-2973): LanguageResources - Tag Repair creates Invalid Internal tags when Markup is too complex** <br>
FIX: Automatic tag repair may generated invalid internal tags when complex markup was attempted to be translated

**[TRANSLATE-2972](https://jira.translate5.net/browse/TRANSLATE-2972): Editor general - Leaving and Navigating to Deleted Tasks** <br>
Trying to access a deleted task via URL was not handled properly. Now the user is redirected to the task overview.

**[TRANSLATE-2969](https://jira.translate5.net/browse/TRANSLATE-2969): Import/Export - Reintroduce BCONF import via ZIP** <br>
FIX: Re-enabled using a customized BCONF for OKAPI via the import zip. Please note, that this feature is nevertheless deprecated and the BCONF in the import zip will not be added to the application's BCONF pool.

**[TRANSLATE-2968](https://jira.translate5.net/browse/TRANSLATE-2968): LanguageResources - Deleted space at start or end of fuzzy match not highlighted** <br>
Fixed visualization issues of added / deleted white-space in the fuzzy match grind of the lower language resource panel in the editor.

**[TRANSLATE-2967](https://jira.translate5.net/browse/TRANSLATE-2967): TermPortal - TermPortal: grid-attrs height problem** <br>
Fixed the tiny height of attribute grids. 

**[TRANSLATE-2965](https://jira.translate5.net/browse/TRANSLATE-2965): GroupShare integration - GroupShare sync deletes all associations between tasks and language-resources** <br>
The synchronization of GroupShare TMs was deleting to much task language resource associations.

**[TRANSLATE-2964](https://jira.translate5.net/browse/TRANSLATE-2964): Workflows - PM Project Notification is triggered on each project instead only on term translation projects** <br>
Project creation notifications can now be sent only for certain project types.

**[TRANSLATE-2926](https://jira.translate5.net/browse/TRANSLATE-2926): Okapi integration - Index and variables can not be extracted from Indesign** <br>
So far it was not possible to translate Indesign text variables and index entries, because Okapi did not extract them.

With an okapi contribution by Denis, financed by translate5, this is changed now.

Also translate5 default okapi settings are changed, so that text variables and index entries are now translated by default for idml.


## [5.7.1] - 2022-05-10

### Important Notes:
#### [TRANSLATE-2931](https://jira.translate5.net/browse/TRANSLATE-2931)
Remove Support for bconf files included in Import Archives

#### [TRANSLATE-2884](https://jira.translate5.net/browse/TRANSLATE-2884)
A new role systemadmin is added, to be used only for technical people and translate5 system administrators. Read below the details for usage and what it enables.
 


### Changed
**[TRANSLATE-2960](https://jira.translate5.net/browse/TRANSLATE-2960): VisualReview / VisualTranslation - Enable Markup processing in Subtitle Import parsers** <br>
Visual Video: Enable markup protection in internal tags as well as whitespace  for the import

**[TRANSLATE-2931](https://jira.translate5.net/browse/TRANSLATE-2931): Okapi integration, Task Management - Import file format and segmentation settings - Bconf Management (Milestone 1)** <br>
Translate5 can now manage Okapi BatchConfiguration files - needed for configuring the import file filters. Admins and PMs can upload, download, rename Bconfs and upload and download contained SRX files in the new 'File format and segmentation settings' grid under 'Preferences'. It is also available under 'Clients' to easily handle specific requirements of different customers. You can also set a default there, which overrides the one from the global perspective. During Project Creation a dropdown menu presents the available Bconf files for the chosen client, preset with the configured default. The selected one is then passed to Okapi on import.

**[TRANSLATE-2901](https://jira.translate5.net/browse/TRANSLATE-2901): InstantTranslate - Languageresource type filter in instanttranslate API** <br>
ENHANCEMENT: Added filters to filter InstantTranslate API for language resource types and id's. See https://confluence.translate5.net/display/TAD/InstantTranslate for details

FIX: fixed whitespace-rendering in translations when Translation Memories were requested and text to translate was segmented therefore

**[TRANSLATE-2884](https://jira.translate5.net/browse/TRANSLATE-2884): Main back-end mechanisms (Worker, Logging, etc.) - Further restrict nightly error mail summaries** <br>
A new role systemadmin is added, to be used only for technical people and translate5 system administrators. 
Only users with that role will receive the nightly error summary e-mail in the future (currently all admins). Only systemadmins can set the role systemadmin and api.
For hosted clients: contact us so that we can enable the right for desired users.
For on premise clients: the role must be added manually in the DB to one user. With that user the role can then be set on other users.


### Bugfixes
**[TRANSLATE-2962](https://jira.translate5.net/browse/TRANSLATE-2962): LanguageResources - DeepL error when when sending large content** <br>
Fixes problem with failing request to DeepL because of exhausted request size.

**[TRANSLATE-2961](https://jira.translate5.net/browse/TRANSLATE-2961): Editor general - Error on repetition save** <br>
Solves a problem where an error happens in the UI after saving repetitions with repetition editor.

**[TRANSLATE-2959](https://jira.translate5.net/browse/TRANSLATE-2959): OpenId Connect - Overlay for SSO login auto-redirect** <br>
Adds overlay when auto-redirecting with SSO authentication.

**[TRANSLATE-2957](https://jira.translate5.net/browse/TRANSLATE-2957): OpenId Connect - Missing default text on SSO button** <br>
When configuring SSO via OpenID no default button text is provided, therefore the SSO Login button may occur as button without text - not recognizable as button then.

**[TRANSLATE-2910](https://jira.translate5.net/browse/TRANSLATE-2910): TermPortal, User Management - Role rights for approval workflow of terms in the TermPortal** <br>
Terms/attributes editing/deletion access logic reworked for Term Proposer, Term Reviewer and Term Finalizer roles

**[TRANSLATE-2558](https://jira.translate5.net/browse/TRANSLATE-2558): Editor general - Task focus after login** <br>
On application load always the first project was selected, instead the one given in the URL. This is fixed now. Other application parts (like preferences or clients) can now also opened directly after application start by passing its section in the URL.


## [5.7.0] - 2022-04-26

### Important Notes:
#### [TRANSLATE-2949](https://jira.translate5.net/browse/TRANSLATE-2949)
Update the config in the corresponding client instance according to TS-1664.

#### [TRANSLATE-2799](https://jira.translate5.net/browse/TRANSLATE-2799)
All EN and PT DeepL language resources must be changed to EN-GB and PT-PT

#### [TRANSLATE-2762](https://jira.translate5.net/browse/TRANSLATE-2762)
Enable HTML Markup in InstantTranslate

#### [TRANSLATE-2534](https://jira.translate5.net/browse/TRANSLATE-2534)
Update / restart of message bus required after Update!
API users using /editor/session endpoint: providing a taskGuid on session API login is obsolete. Just login and open the task by putting the task ID in the URL: /editor/taskid/123/ - the auth call returns the URL for convenience.
 


### Added
**[TRANSLATE-2949](https://jira.translate5.net/browse/TRANSLATE-2949): Configuration, User Management - Make settings for new users pre-configurable** <br>
Enable setting default pre-selected source and target languages in instant translate. For more info how this can be configured, please check the config option runtimeOptions.InstantTranslate.user.defaultLanguages in this link
https://confluence.translate5.net/display/TAD/InstantTranslate

**[TRANSLATE-2869](https://jira.translate5.net/browse/TRANSLATE-2869): Import/Export, Task Management - Export of editing history of a task** <br>
Provide for PMs the possibility to download the tasks content as spreadsheet containing all segments, with the pre-translated target and the target content after each workflow step.

**[TRANSLATE-2822](https://jira.translate5.net/browse/TRANSLATE-2822): MatchAnalysis & Pretranslation - Match Analysis on a character basis** <br>
Match analysis now can be displayed on character or word base.

**[TRANSLATE-2779](https://jira.translate5.net/browse/TRANSLATE-2779): Auto-QA - QA check for leading/trailing white space in segments** <br>
Added check for 3 different kinds of leading/trailing whitespaces within a segment

**[TRANSLATE-2762](https://jira.translate5.net/browse/TRANSLATE-2762): InstantTranslate - Enable tags in InstantTranslate text field** <br>
Instant Translate now supports using HTML markup in the text to translate. Tag-errors maybe caused by the used services (e.g. DeepL) are automatically repaired when markup is submitted. Please note, that for the time, the typed markup is incomplete or the markup is syntactically incorrect, an error hinting at the invalidity of the markup is shown.


### Changed
**[TRANSLATE-2952](https://jira.translate5.net/browse/TRANSLATE-2952): Editor general - Automated workflow and user roles video** <br>
Integrates the automated workflow and user roles in translate5 help page.

**[TRANSLATE-2902](https://jira.translate5.net/browse/TRANSLATE-2902): Configuration, Task Management, TermPortal - Send e-mail to specific PM on creation of project through TermTranslation Workflow** <br>
Added system config to specify user to be assigned as PM for termtranslation-projects by default, and to send an email notification to that user on termtranslation-project creation


### Bugfixes
**[TRANSLATE-2958](https://jira.translate5.net/browse/TRANSLATE-2958): TermPortal - TermCollection not updateable after deleting the initial import user** <br>
If a user was deleted, and this user has imported a TBX, the resulting term collection could no be updated by re-importing a TBX anymore. This is fixed.

**[TRANSLATE-2955](https://jira.translate5.net/browse/TRANSLATE-2955): LanguageResources, OpenTM2 integration - Segment can not be saved if language resource is writable and not available** <br>
If a language resource is assigned writable to a task and the same language resource is not available, the segment can not be saved.

**[TRANSLATE-2954](https://jira.translate5.net/browse/TRANSLATE-2954): Import/Export - If Import reaches PHP max_file_uploads limit there is no understandable error message** <br>
If the amount of files reaches the configured max_file_uploads in PHP there is no understandable error message for the user what is the underlying reason why the upload is failing. 

**[TRANSLATE-2953](https://jira.translate5.net/browse/TRANSLATE-2953): Import/Export - Create task without selecting file** <br>
Fixes a problem where the import wizard form could be submitted without selecting a valid workfile.

**[TRANSLATE-2951](https://jira.translate5.net/browse/TRANSLATE-2951): API, InstantTranslate - Instant-translate filelist does not return the taskId** <br>
Fixes a problem where the task-id was not returned as parameter in the instant-translate filelist api call.

**[TRANSLATE-2947](https://jira.translate5.net/browse/TRANSLATE-2947): Import/Export - Can not import SDLXLIFF where sdl-def tags are missing** <br>
For historical reasons sdl-def tags were mandatory in SDLXLIFF trans-units, which is not necessary anymore.

**[TRANSLATE-2924](https://jira.translate5.net/browse/TRANSLATE-2924): InstantTranslate - translate file not usable in InstantTranslate** <br>
Improved GUI behaviour, file translation is always selectable and shows an Error-message if no translation service is available for the selected languages. Also, when changing languages the mode is not automatically reset to "text translation" anymore

**[TRANSLATE-2862](https://jira.translate5.net/browse/TRANSLATE-2862): InstantTranslate - Issue with the usage of "<" in InstantTranslate** <br>
BUGFIX InstantTranslate Plugin: Translated text is not terminated anymore after a single "<" in the original text

**[TRANSLATE-2850](https://jira.translate5.net/browse/TRANSLATE-2850): Import/Export - File review.html created in import-zip, even if not necessary** <br>
reviewHtml.txt will be no longer created when there are no visual-urls defined on import.

**[TRANSLATE-2843](https://jira.translate5.net/browse/TRANSLATE-2843): Import/Export - translate5 requires target language in xliff-file** <br>
Xml based files where no target language is detected on import(import wizard), will be imported as non-bilingual files.

**[TRANSLATE-2799](https://jira.translate5.net/browse/TRANSLATE-2799): LanguageResources - DeepL API - some languages missing compared to https://www.deepl.com/translator** <br>
All DeepL resources where the target language is EN or PT, will be changed from EN -> EN-GB and PT to PT-PT. The reason for this is a recent DeepL api change.

**[TRANSLATE-2534](https://jira.translate5.net/browse/TRANSLATE-2534): Editor general - Enable opening multiple tasks in multiple tabs** <br>
Multiple tasks can now be opened in different browser tabs within the same user session at the same time. This is especially interesting for embedded usage of translate5 where tasks are opened via custom links instead of the translate5 internal task overview.


## [5.6.10] - 2022-04-07

### Important Notes:
 


### Added
**[TRANSLATE-2942](https://jira.translate5.net/browse/TRANSLATE-2942): Repetition editor - Make repetitions more restrict by including segment meta fields into repetition calculation** <br>
Make repetition calculation more restrict by including segment meta fields (like maxLength) into repetition calculation. Can be defined by new configuration runtimeOptions.alike.segmentMetaFields.

**[TRANSLATE-2842](https://jira.translate5.net/browse/TRANSLATE-2842): Workflows - new configuration to disable workflow mails** <br>
Workflow mails can be disabled via configuration.

**[TRANSLATE-2386](https://jira.translate5.net/browse/TRANSLATE-2386): Configuration, Editor general - Add language specific special characters in database configuration for usage in editor** <br>
The current bar in the editor that enables adding special characters (currently non-breaking space, carriage return and tab) can be extended by characters, that can be defined in the configuration.
Example of the config layout can be found here:
https://confluence.translate5.net/display/BUS/Special+characters


### Bugfixes
**[TRANSLATE-2946](https://jira.translate5.net/browse/TRANSLATE-2946): Editor general, Editor Length Check - Multiple problems on automatic adding of newlines in to long segments** <br>
Multiple Problems fixed: add newline or tab when with selected text in editor lead to an error. Multiple newlines were added in some circumstances in multiline segments with to long content. Optionally overwrite the trailing whitespace when newlines are added automatically.

**[TRANSLATE-2943](https://jira.translate5.net/browse/TRANSLATE-2943): MatchAnalysis & Pretranslation - No analysis is shown if all segments were pre-translated and locked for editing** <br>
No analysis was shown if all segments were locked for editing due successful pre-translation although the analysis was run. Now an empty result is shown.

**[TRANSLATE-2941](https://jira.translate5.net/browse/TRANSLATE-2941): Editor general - Ignore case for imported files extensions** <br>
The extension validator in the import wizard will no longer be case sensitive.

**[TRANSLATE-2940](https://jira.translate5.net/browse/TRANSLATE-2940): Main back-end mechanisms (Worker, Logging, etc.) - Login redirect routes** <br>
Instant-translate / Term-portal routes will be evaluated correctly on login.

**[TRANSLATE-2939](https://jira.translate5.net/browse/TRANSLATE-2939): TermTagger integration - Fix language matching on term tagging** <br>
The language matching between a task and terminology was not correct. Now terms in a major language (de) are also used in tasks with a sub language (de-DE)

**[TRANSLATE-2914](https://jira.translate5.net/browse/TRANSLATE-2914): I10N - Missing localization for Chinese** <br>
Added missing translations for Chinese languages in the language drop downs.


## [5.6.9] - 2022-03-30

### Important Notes:
 


### Added
**[TRANSLATE-2697](https://jira.translate5.net/browse/TRANSLATE-2697): VisualReview / VisualTranslation - General plugin which parses a visual HTML source from a reference file** <br>
Added capabilities to download the visual source from an URL embedded in a reference XML file


### Changed
**[TRANSLATE-2923](https://jira.translate5.net/browse/TRANSLATE-2923): MatchAnalysis & Pretranslation - Enable 101% Matches to be shown as <inContextExact in Trados analysis XML export** <br>
A matchrate of 101% may be mapped to InContextExact matches in the analysis XML export for Trados (if configured: runtimeOptions.plugins.MatchAnalysis.xmlInContextUsage)


### Bugfixes
**[TRANSLATE-2938](https://jira.translate5.net/browse/TRANSLATE-2938): Editor general - Remove the limit from the global customer switch** <br>
The global customer dropdown has shown only 20 customers, now all are show.

**[TRANSLATE-2937](https://jira.translate5.net/browse/TRANSLATE-2937): Main back-end mechanisms (Worker, Logging, etc.) - Workflow user prefs loading fails on importing task** <br>
Solves a problem with user preferences in importing tasks.

**[TRANSLATE-2934](https://jira.translate5.net/browse/TRANSLATE-2934): VisualReview / VisualTranslation - Bookmark segment in visual does not work** <br>
The segment bookmark filter button in the simple view mode of visual review was not working, this is fixed.

**[TRANSLATE-2930](https://jira.translate5.net/browse/TRANSLATE-2930): InstantTranslate - Instant-translate task types listed in task overview** <br>
Pre-translated files with instant-translate will not be listed anymore as tasks in task overview.

**[TRANSLATE-2922](https://jira.translate5.net/browse/TRANSLATE-2922): MatchAnalysis & Pretranslation - 103%-Matches are shown in wrong category in Trados XML Export** <br>
A matchrate of 103% must be mapped to perfect matches in the analysis XML export for Trados (was previously mapped to InContextExact).

**[TRANSLATE-2921](https://jira.translate5.net/browse/TRANSLATE-2921): TermPortal - Batch edit should only change all terms on affected level** <br>
Batch editing was internally changed, so the only selected terms and language- and termEntry- levels of selected terms are affected.

**[TRANSLATE-2844](https://jira.translate5.net/browse/TRANSLATE-2844): Import/Export - upload wizard is blocked by zip-file as reference file** <br>
Disallow zip files to be uploaded as a reference file via the UI, since they can not be processed and were causing errors.

**[TRANSLATE-2835](https://jira.translate5.net/browse/TRANSLATE-2835): OpenTM2 integration - Repair invalid OpenTM2 TMX export** <br>
Depending on the content in the TM the exported TMX may result in invalid XML. This is tried to be fixed as best as possible to provide valid XML.

**[TRANSLATE-2766](https://jira.translate5.net/browse/TRANSLATE-2766): Client management - Change client sorting in drop-downs to alphabethically** <br>
All over the application clients in the drop-downs were sorted by the order, they have been added to the application. Now they are sorted alphabetically.


## [5.6.8] - 2022-03-22

### Important Notes:
 


### Changed
**[TRANSLATE-2915](https://jira.translate5.net/browse/TRANSLATE-2915): Okapi integration - Optimize okapi android xml and ios string settings** <br>
Settings for android xml and IOs string files were optimized to protect certain tag structures, cdata and special characters

**[TRANSLATE-2907](https://jira.translate5.net/browse/TRANSLATE-2907): InstantTranslate - Improve FileTranslation in InstantTranslate** <br>
InstantTranslate FileTranslation always starts direct after selecting (or Drag'nDrop) the file no matter what is configed for runtimeOptions.InstantTranslate.instantTranslationIsActive

**[TRANSLATE-2903](https://jira.translate5.net/browse/TRANSLATE-2903): TermPortal - Batch edit for Process Status and Usage Status attrs** <br>
TermPortal: batch editing is now possible for Process Status and Usage Status attributes


### Bugfixes
**[TRANSLATE-2920](https://jira.translate5.net/browse/TRANSLATE-2920): Editor general - REVERT:  TRANSLATE-2345-fix-jumping-cursor** <br>
ROLLBACK: Fix for jumping cursor reverted

**[TRANSLATE-2912](https://jira.translate5.net/browse/TRANSLATE-2912): Import/Export - reviewHTML.txt import in zip file does not work anymore** <br>
Fixes a problem where reviewHTML.txt file in the zip import package is ignored.

**[TRANSLATE-2911](https://jira.translate5.net/browse/TRANSLATE-2911): Editor general - Cursor jumps to start of segment** <br>
FIX: Cursor Jumps when SpellChecker runs and after navigating with arrow-keys 

**[TRANSLATE-2905](https://jira.translate5.net/browse/TRANSLATE-2905): InstantTranslate - No usable error message on file upload error due php max file size reached** <br>
Custom error message when uploading larger files as allowed in instant-translate.

**[TRANSLATE-2890](https://jira.translate5.net/browse/TRANSLATE-2890): Main back-end mechanisms (Worker, Logging, etc.) - Module redirect based on initial_page acl** <br>
Authentication acl improvements

**[TRANSLATE-2848](https://jira.translate5.net/browse/TRANSLATE-2848): Import/Export - TermCollection not listed in import wizard** <br>
Language resources will be grouped by task in language-resources to task association panel in the import wizard.


## [5.6.7] - 2022-03-17

### Important Notes:
#### [TRANSLATE-2906](https://jira.translate5.net/browse/TRANSLATE-2906)
For users with large amount of terminology: due a DB collation change the SQL file of this fix may run several minutes.

#### [TRANSLATE-2895](https://jira.translate5.net/browse/TRANSLATE-2895)
For XLF imports the behaviour how and which surrounding tags are ignored is changed! See the details below.
 


### Added
**[TRANSLATE-2895](https://jira.translate5.net/browse/TRANSLATE-2895): Import/Export - Optionally remove single tags and bordering tag pairs at segment borders** <br>
The behaviour how tags are ignored from XLF (not SDLXIFF!) imports has been improved so that all surrounding tags can be ignored right now. The config runtimeOptions.import.xlf.ignoreFramingTags has therefore been changed and has now 3 config values: disabled, paired, all. Where paired ignores only tag pairs at the start and end of a segment, and all ignores all tags before and after plain text. Tags inside of text (and their paired partners) remain always in the segment. The new default is to ignore all tags, not only the paired ones.

**[TRANSLATE-2891](https://jira.translate5.net/browse/TRANSLATE-2891): TermPortal - Choose in TermTranslation Workflow, if definitions are translated** <br>
It's now possible to choose whether definition-attributes should be exported while exporting terms from TermPortal to main Translate5 app


### Changed
**[TRANSLATE-2899](https://jira.translate5.net/browse/TRANSLATE-2899): VisualReview / VisualTranslation - Base Work for Visual API tests** <br>
Added capabilities for generating API -tests for the Visual

**[TRANSLATE-2897](https://jira.translate5.net/browse/TRANSLATE-2897): Import/Export - Make XML Parser more standard conform** <br>
The internal used XML parser was not completly standard conform regarding the naming of tags.


### Bugfixes
**[TRANSLATE-2906](https://jira.translate5.net/browse/TRANSLATE-2906): TBX-Import - Improve slow TBX import of huge TBX files** <br>
Due a improvement in TBX term ID handling, the import performance for bigger TBX files was reduced. This is repaired now.

**[TRANSLATE-2900](https://jira.translate5.net/browse/TRANSLATE-2900): OpenId Connect - Auto-set roles for sso authentications** <br>
Auto set roles is respected in SSO created users.

**[TRANSLATE-2898](https://jira.translate5.net/browse/TRANSLATE-2898): Editor general - Disable project deletion while task is importing** <br>
Now project can not be deleted while there is a running project-task import.

**[TRANSLATE-2896](https://jira.translate5.net/browse/TRANSLATE-2896): Editor general - Remove null safe operator from js code** <br>
Javascript code improvement.

**[TRANSLATE-2883](https://jira.translate5.net/browse/TRANSLATE-2883): VisualReview / VisualTranslation - Enable visual with source website, html, xml/xslt and images to provide more than 19 pages** <br>
FIX: The Pager for the visual now shows reviews with more than 9 pages properly.

**[TRANSLATE-2868](https://jira.translate5.net/browse/TRANSLATE-2868): Editor general - Jump to segment on task open: priority change** <br>
URL links to segments work now. The segment id from the URL hash gets prioritized over the last edited segment id.

**[TRANSLATE-2859](https://jira.translate5.net/browse/TRANSLATE-2859): TermPortal - Change logic, who can edit and delete attributes** <br>
The rights who can delete terms are finer granulated right now.

**[TRANSLATE-2849](https://jira.translate5.net/browse/TRANSLATE-2849): Import/Export - Disable Filename-Matching for 1:1 Files, it is possible to upload matching-faults** <br>
File-name matching in visual for single project tasks is disabled and additional import project wizard improvements.

**[TRANSLATE-2345](https://jira.translate5.net/browse/TRANSLATE-2345): Editor general, TrackChanges - Cursor jumps to start of segment, when user enters space and stops typing for a while** <br>
FIX: Cursor Jumps when inserting Whitespace, SpellChecking and in various other situations


## [5.6.6] - 2022-03-08

### Important Notes:
 


### Bugfixes
**[TRANSLATE-2892](https://jira.translate5.net/browse/TRANSLATE-2892): Import/Export - Visual Mapping source for project uploads** <br>
Solves problem of visual mapping not set to the correct value for project imports.


## [5.6.5] - 2022-03-07

### Important Notes:
 


### Bugfixes
**[TRANSLATE-2889](https://jira.translate5.net/browse/TRANSLATE-2889): API - logoutOnWindowClose does not work** <br>
If just closing the application window the user is now logged out correctly (if configured).

**[TRANSLATE-2888](https://jira.translate5.net/browse/TRANSLATE-2888): Comments, VisualReview / VisualTranslation - Commenting a segment via Visual does not work** <br>
The creation of comments in Visual by clicking in the Visual window was not working any more.


**[TRANSLATE-2887](https://jira.translate5.net/browse/TRANSLATE-2887): Editor general - Search/Replace is not working sometimes** <br>
Make Search/Replace work again on tasks with many segments.


## [5.6.4] - 2022-03-03

### Important Notes:
#### [TRANSLATE-2872](https://jira.translate5.net/browse/TRANSLATE-2872)
For all API users: The task import can now call an URL after finishing a task import and hanging imports are cancelled after (configurable) 48h.
 


### Added
**[TRANSLATE-2872](https://jira.translate5.net/browse/TRANSLATE-2872): Import/Export - Implement a URL callback triggered after task import is finished** <br>
Now a URL can be configured (runtimeOptions.import.callbackUrl) to be called after a task was imported. 
The URL is called via POST and receives the task object as JSON. So systems creating tasks via API are getting now immediate answer if the task is imported. The status of the task (error on error, or open on success) contains info about the import success. If the task import is running longer as 48 hours, the task is set to error and the callback is called too.

**[TRANSLATE-2860](https://jira.translate5.net/browse/TRANSLATE-2860): TermPortal - Attribute levels should be collapsed by default** <br>
Entry-level images added to language-level ones in Images-column of Siblings-panel

**[TRANSLATE-2483](https://jira.translate5.net/browse/TRANSLATE-2483): InstantTranslate - Save InstantTranslate translation to TM** <br>
Enables translation to be saved to "Instant-Translate" TM memory. For more info how this should be used, check this link: https://confluence.translate5.net/display/TAD/InstantTranslate


### Bugfixes
**[TRANSLATE-2882](https://jira.translate5.net/browse/TRANSLATE-2882): Main back-end mechanisms (Worker, Logging, etc.) - Calling updateProgress on export triggers error in the GUI** <br>
The progress update was also triggered on exports, causing some strange task undefined errors in the GUI.

**[TRANSLATE-2879](https://jira.translate5.net/browse/TRANSLATE-2879): TermPortal - termPM-role have no sufficient rights to transfer terms from TermPortal** <br>
Fixed: terms transfer was unavailable for termPM-users

**[TRANSLATE-2878](https://jira.translate5.net/browse/TRANSLATE-2878): Editor general - Metadata export error with array type filter** <br>
Filtered tasks with multiple option filter will no longer produce an error when Export meta data is clicked.

**[TRANSLATE-2876](https://jira.translate5.net/browse/TRANSLATE-2876): Search & Replace (editor) - Search and replace match case search** <br>
Error will no longer happen when searching with regular expression with match-case on.

**[TRANSLATE-2875](https://jira.translate5.net/browse/TRANSLATE-2875): Import/Export - Task Entity not found message on sending a invalid task setup in upload wizard** <br>
The message "Task Entity not found" was sometimes poping up when creating a new task with invalid configuration.

**[TRANSLATE-2874](https://jira.translate5.net/browse/TRANSLATE-2874): InstantTranslate, MatchAnalysis & Pretranslation - MT stops pre-translation at first repeated segment** <br>
On pre-translating against MT only, repetitions are producing an error, preventing the pre-translation to be finshed. 

**[TRANSLATE-2871](https://jira.translate5.net/browse/TRANSLATE-2871): InstantTranslate - Instant-translate result list name problem** <br>
Problem with listed results in instant translate with multiple resources with same name.

**[TRANSLATE-2870](https://jira.translate5.net/browse/TRANSLATE-2870): Task Management - Deleting a cloned task deletes the complete project** <br>
This bug affects only projects containing one target task. If this single task is cloned, and the original task was deleted, the whole project was deleted erroneously. This is changed now by implicitly creating a new project for such tasks. 

**[TRANSLATE-2858](https://jira.translate5.net/browse/TRANSLATE-2858): TermPortal - Proposal for Term entries cant be completed** <br>
Fixed proposal creation when newTermAllLanguagesAvailable config option is Off

**[TRANSLATE-2854](https://jira.translate5.net/browse/TRANSLATE-2854): TermPortal - Term-portal error: join(): Argument #1 ($pieces) must be of type array, string given** <br>
Fixed bug in loading terms.


## [5.6.3] - 2022-02-24

### Important Notes:
 


### Changed
**[TRANSLATE-2852](https://jira.translate5.net/browse/TRANSLATE-2852): TermPortal - Allow role TermPM to start Term-Translation-Workflow** <br>
termPM-role is now sifficient for Transfer-button to be shown.
TermPortal filter window will assume *-query if yet empty.

**[TRANSLATE-2851](https://jira.translate5.net/browse/TRANSLATE-2851): TermPortal - Security dialogue, when deleting something in TermPortal** <br>
Added confirmation dialogs on term/attribute deletion attempt


### Bugfixes
**[TRANSLATE-2856](https://jira.translate5.net/browse/TRANSLATE-2856): API, Editor general - Login/Logout issues** <br>
Fixed a race condition on logout that sometimes resulted in HTML being parsed as javascript.

**[TRANSLATE-2853](https://jira.translate5.net/browse/TRANSLATE-2853): Editor general - User association error** <br>
Solves problem when assigning users in import wizard after a workflow is changed and the current import produces only one task.

**[TRANSLATE-2846](https://jira.translate5.net/browse/TRANSLATE-2846): Task Management - Filter on QA errors column is not working** <br>
FIX: Sorting/Filtering of column "QS Errors" in task grid now functional

**[TRANSLATE-2818](https://jira.translate5.net/browse/TRANSLATE-2818): Auto-QA - Length-Check must Re-Evaluate also when processing Repititions** <br>
FIX: AutoQA now re-evaluates the length check for each segment individually when saving repititions


## [5.6.2] - 2022-02-17

### Important Notes:
#### [TRANSLATE-2834](https://jira.translate5.net/browse/TRANSLATE-2834)
The calculation of the match-rate of repeated and pre-translated fuzzy segments has been changed. More details in the concrete change log entry of that issue.

#### [TRANSLATE-2827](https://jira.translate5.net/browse/TRANSLATE-2827)
The matching between the workfile and pivot filenames is more easier right now, since the filename is compared now only to the first dot. So file.en-de.xlf matches now file.en-it.xlf and there is no need to rename such pivot files.
 


### Added
**[TRANSLATE-2789](https://jira.translate5.net/browse/TRANSLATE-2789): Import/Export - Import: Support specially tagged bilingual pdfs from a certain client** <br>
FEATURE: Support special bilingual PDFs as source for the Visual

**[TRANSLATE-2717](https://jira.translate5.net/browse/TRANSLATE-2717): Client management, Configuration - Take over client configuration from another client** <br>
New feature where customer configuration and default user assignments can be copied from one customer to another.


### Changed
**[TRANSLATE-2819](https://jira.translate5.net/browse/TRANSLATE-2819): SpellCheck (LanguageTool integration) - SpellChecker: Add toggle button to activate/deactivate the SpellCheck** <br>


**[TRANSLATE-2722](https://jira.translate5.net/browse/TRANSLATE-2722): InstantTranslate, TermPortal - Customizable header for InstantTranslate including custom HTML** <br>
Enables custom header content configuration in instant-translate and term-portal. For more info see the instant-translate and term-portal header section in this link https://confluence.translate5.net/pages/viewpage.action?pageId=3866712


### Bugfixes
**[TRANSLATE-2841](https://jira.translate5.net/browse/TRANSLATE-2841): Client management - Contents of clients tabs are not updated, when a new client is selected** <br>
Editing a customer in the customer panel is now possible with just selecting a row.

**[TRANSLATE-2840](https://jira.translate5.net/browse/TRANSLATE-2840): Import/Export - Delete user association if the task import fails** <br>
Remove all user associations from a task, if the task import fails. So no e-mail will be sent to the users.

**[TRANSLATE-2837](https://jira.translate5.net/browse/TRANSLATE-2837): Okapi integration - Change default segmentation rules to match Trados and MemoQ instead of Okapi and Across** <br>
So far translate5 (based on Okapi) did not segment after a colon.
Since Trados and MemoQ do that by default, this is changed now to make translate5 better compatible with the vast majority of TMs out there.

**[TRANSLATE-2834](https://jira.translate5.net/browse/TRANSLATE-2834): MatchAnalysis & Pretranslation - Change repetition behaviour in pre-translation** <br>
On pre-translations with using fuzzy matches, repeated segments may be filled with different tags / amount of tags as there are tags in the source content. Then the repetition algorithm could not process such segments as repetitions and finally the analysis was not counting them as repetitions.
Now such segments always count as repetition in the analysis, but it does not get the 102% matchrate (since this may lead the translator to jump over the segment and ignore its content). Therefore such a repeated segment is filled with the fuzzy match content and the fuzzy match-rate. If the translator then edits and fix the fuzzy to be the correct translation , and then uses the repetition editor to fill the repetitions, then it is set to 102% matchrate.

**[TRANSLATE-2832](https://jira.translate5.net/browse/TRANSLATE-2832): LanguageResources - Language filter in language resources overview is wrong** <br>
Language filter in language resources overview will filter for rfc values instead of language name.

**[TRANSLATE-2828](https://jira.translate5.net/browse/TRANSLATE-2828): Editor general - Pivot language selector for zip uploads** <br>
Pivot language can now be set when uploading zip in the import wizard.

**[TRANSLATE-2827](https://jira.translate5.net/browse/TRANSLATE-2827): Import/Export, Task Management - Improve workfile and pivot file matching** <br>
The matching between the workfile and pivot filenames is more easier right now, since the filename is compared now only to the first dot. So file.en-de.xlf matches now file.en-it.xlf and there is no need to rename such pivot files.

**[TRANSLATE-2826](https://jira.translate5.net/browse/TRANSLATE-2826): TermPortal, TermTagger integration - processStatus is not correctly mapped by tbx import** <br>
processStatus is now set up correctly on processStatus-col in terms_term-table

**[TRANSLATE-2818](https://jira.translate5.net/browse/TRANSLATE-2818): Auto-QA - AutoQA: Length-Check must Re-Evaluate also when processing Repititions** <br>
FIX: AutoQA now re-evaluates the length check for each segment individually when saving repititions


## [5.6.1] - 2022-02-09

### Important Notes:
 


### Changed
**[TRANSLATE-2810](https://jira.translate5.net/browse/TRANSLATE-2810): TermPortal - All roles should be able to see all terms with all process status.** <br>
unprocessed-terms are now searchable even if user has no termProposer-role

**[TRANSLATE-2809](https://jira.translate5.net/browse/TRANSLATE-2809): TermPortal - Reimport term should be only possible for tasks created by the Term-Translation workflow** <br>
Reimport of terms back to their TermCollections is possible only for task, created via TermPortal terms transfer function


### Bugfixes
**[TRANSLATE-2825](https://jira.translate5.net/browse/TRANSLATE-2825): Task Management - Multiple files with multiple pivot files can not be uploaded** <br>
Multiple files with multiple pivot files can not be added in the task creation wizard. The pivot files are marked as invalid.

**[TRANSLATE-2824](https://jira.translate5.net/browse/TRANSLATE-2824): Okapi integration - Enable aggressive tag clean-up in Okapi for MS Office files by default** <br>
Office often creates an incredible mess with inline tags, if users edit with character based markup.
Okapi has an option to partly clean this up when converting an office file.
This option is now switched on by default.

**[TRANSLATE-2821](https://jira.translate5.net/browse/TRANSLATE-2821): Auto-QA - Empty segment check does not report completely empty segments** <br>
Segments with completely empty targets are now counted in AutoQA: Empty-check

**[TRANSLATE-2817](https://jira.translate5.net/browse/TRANSLATE-2817): VisualReview / VisualTranslation - Solve Problems with CommentNavigation causing too much DB strain** <br>
FIX: Loading of Comment Navigation may was slow

**[TRANSLATE-2816](https://jira.translate5.net/browse/TRANSLATE-2816): Comments - Comment Overview performance problem and multiple loading calls** <br>
"AllComments" store: Prevent multiple requests by only making new ones when none are pending.

**[TRANSLATE-2815](https://jira.translate5.net/browse/TRANSLATE-2815): Import/Export, Task Management - Upload time out for bigger files** <br>
The upload timeout in the import wizard is increased to prevent timeouts for slower connections.

**[TRANSLATE-2814](https://jira.translate5.net/browse/TRANSLATE-2814): VisualReview / VisualTranslation - Solve Problems with Caching of plugin resources** <br>
FIX: Resources needed for the visual may become cached too long generating JS errors

**[TRANSLATE-2808](https://jira.translate5.net/browse/TRANSLATE-2808): TermPortal - Mind sublanguages while terms transfer validation** <br>
Sublanguages are now respected while terms transfer validation

**[TRANSLATE-2803](https://jira.translate5.net/browse/TRANSLATE-2803): Editor general - Displaying the logos causes issues** <br>
If the consortium logos were shown with a configured delay on the application startup, this may lead to problems when loading the application via an URL containing a task ID to open that task directly.

**[TRANSLATE-2802](https://jira.translate5.net/browse/TRANSLATE-2802): Task Management - Add isReview and isTranslation methods to task entity** <br>
Internal functions renamed.

**[TRANSLATE-2685](https://jira.translate5.net/browse/TRANSLATE-2685): Editor general - Error on pasting tags inside segment-editor** <br>
There was JS problem when editing a segment and pasting external content containing XML fragments.


## [5.6.0] - 2022-02-03

### Important Notes:
#### [TRANSLATE-2801](https://jira.translate5.net/browse/TRANSLATE-2801)
In the last release it was introduced that segments edited with the repetition editor was getting always the 102% match-rate for repetitions. Since is now changed so that this affects only translations and in review tasks the match rate is not touched in using repetitions.

#### [TRANSLATE-2796](https://jira.translate5.net/browse/TRANSLATE-2796)


#### [TRANSLATE-2780](https://jira.translate5.net/browse/TRANSLATE-2780)
For embedded usage of the translate5 editor only: In visual review simple mode there is now also a close application button.




#### [TRANSLATE-2671](https://jira.translate5.net/browse/TRANSLATE-2671)
There is a JavaScript Mediaplayer used which is under MIT License:
https://github.com/mediaelement/mediaelement
https://www.mediaelementjs.com/
This player is added as a resource to the public resources of the visual, not via composer

#### [TRANSLATE-2080](https://jira.translate5.net/browse/TRANSLATE-2080)
The first page of the project / task creation wizard was completely reworked with regard to the file upload. Now files can be added by drag and drop. The source and target language of bilingual files is automatically read out from the file and set then in wizard. This allows project creation directly out of a bunch of files without putting them in a ZIP file before. The well known ZIP import will still work.
 


### Added
**[TRANSLATE-2727](https://jira.translate5.net/browse/TRANSLATE-2727): Task Management - Column for "ended" date of a task in the task grid and the exported meta data file for a task** <br>
A new column "ended date" is added to the task overview. It is filled automatically with the timestamp when the task is ended by the pm (not to be confused with finishing a workflow step).

**[TRANSLATE-2671](https://jira.translate5.net/browse/TRANSLATE-2671): Import/Export, VisualReview / VisualTranslation - WYSIWIG for Videos** <br>
The visual now has capabilities to load a video as source together with segments and their timecodes (either as XSLX or SRT file). This gives the following new Features:

* Video highlights the timecoded segments when the player reaches the play position
* Annotations can be added to the video that appear as tooltip with an arrow pointing to the position on the selected timecodes frame
* Import of subtitle (.srt) files as workfiles
* Player can be navigated by clicking on the segments in the grid to play the segment
* Clicking on the timerail of the video highlights the associated segment
* Jumping from segment to segment, forth and back with player buttons and shortcuts
* In the Comment/Annotation Overview, clicking Comments/Annotations will navigate the video
* The Items in the Comment/Annotation Overview show their timecodes and are ordered by timecode

The Following prequesites must be fullfilled by a video to be used as visual source:
* mp4 file-format,
* h264 Codec
* max FullHD (1920x1080) resolution


**[TRANSLATE-2540](https://jira.translate5.net/browse/TRANSLATE-2540): Auto-QA - Check "target is empty or contains only spaces, punctuation, or alike"** <br>
Empty segments check added

**[TRANSLATE-2537](https://jira.translate5.net/browse/TRANSLATE-2537): Auto-QA - Check inconsistent translations** <br>
Added consistency checks: segments with same target, but different source and segments with same source, but different target. In both cases tags ignored.

**[TRANSLATE-2491](https://jira.translate5.net/browse/TRANSLATE-2491): TermPortal - Term-translation-Workflow** <br>
Added ability to transfer terms from TermPortal to Translate5, and import back to those terms TermCollection(s) once translated

**[TRANSLATE-2080](https://jira.translate5.net/browse/TRANSLATE-2080): Task Management - Round up project creation wizard by refactoring and enhancing first screen** <br>
The first page of the project / task creation wizard was completely reworked with regard to the file upload. Now files can be added by drag and drop. The source and target language of bilingual files is automatically read out from the file and set then in wizard. This allows project creation directly out of a bunch of files without putting them in a ZIP file before. The well known ZIP import will still work.


### Changed
**[TRANSLATE-2792](https://jira.translate5.net/browse/TRANSLATE-2792): TermPortal - Sort attributes filter drop down alphabetically** <br>
options in TermPortal filter-window attributes-combobox are now sorted alphabetically

**[TRANSLATE-2777](https://jira.translate5.net/browse/TRANSLATE-2777): TermPortal - Usability enhancements for TermPortal** <br>
Added a number of usability enhancements for TermPortal




**[TRANSLATE-2678](https://jira.translate5.net/browse/TRANSLATE-2678): VisualReview / VisualTranslation - WYSIWIG for Videos: Export Video Annotations** <br>
See TRANSLATE-2671

**[TRANSLATE-2676](https://jira.translate5.net/browse/TRANSLATE-2676): VisualReview / VisualTranslation - WYSIWIG for Videos: Frontend: Extending Annotations for Videos** <br>
See TRANSLATE-2671

**[TRANSLATE-2675](https://jira.translate5.net/browse/TRANSLATE-2675): VisualReview / VisualTranslation - WYSIWIG for Videos: Frontend: New IframeController "Video", new Visual iframe for Videos** <br>
See TRANSLATE-2671

**[TRANSLATE-2674](https://jira.translate5.net/browse/TRANSLATE-2674): VisualReview / VisualTranslation - WYSIWIG for Videos: Add new Review-type, Video-HTML-Template** <br>
See TRANSLATE-2671

**[TRANSLATE-2673](https://jira.translate5.net/browse/TRANSLATE-2673): Import/Export - WYSIWIG for Videos: Import Videos with Excel Timeline** <br>
See TRANSLATE-2671


### Bugfixes
**[TRANSLATE-2801](https://jira.translate5.net/browse/TRANSLATE-2801): Repetition editor - Do not update matchrate on repetitions for review tasks** <br>
In the last release it was introduced that segments edited with the repetition editor was getting always the 102% match-rate for repetitions. Since is now changed so that this affects only translations and in review tasks the match rate is not touched in using repetitions.

**[TRANSLATE-2800](https://jira.translate5.net/browse/TRANSLATE-2800): Editor general - User association wizard error when removing users** <br>
Solves problem when removing associated users from the task and quickly selecting another user from the grid afterwards.

**[TRANSLATE-2797](https://jira.translate5.net/browse/TRANSLATE-2797): TBX-Import - Definition is not addable on language level due wrong default datatype** <br>
In some special cases the collected term attribute types and labels were overwriting some default labels. This so overwritten labels could then not be edited any more in the GUI.

**[TRANSLATE-2796](https://jira.translate5.net/browse/TRANSLATE-2796): TermPortal - Change tooltip / Definition on language level cant be set / Double attribute of "Definition" on entry level** <br>
tooltips changed to 'Forbidden' / 'Verboten' for deprecatedTerm and supersededTerm statuses

**[TRANSLATE-2795](https://jira.translate5.net/browse/TRANSLATE-2795): Import/Export, TermPortal - Term TBX-ID and term tbx-entry-id should be exported in excel-export** <br>
TermCollection Excel-export feature is now exporting Term/Entry tbx-ids instead of db-ids

**[TRANSLATE-2794](https://jira.translate5.net/browse/TRANSLATE-2794): TermPortal - TermEntries are not deleted on TermCollection deletion** <br>
TermEntries are not deleted automatically on TermCollection deletion due a missing foreign key connection in database.

**[TRANSLATE-2791](https://jira.translate5.net/browse/TRANSLATE-2791): TermTagger integration - Extend term attribute mapping to <descrip> elements** <br>
In the TermPortal proprietary TBX attributes could be mapped to the Usage Status. This was restricted to termNotes, now all types of attributes can be mapped (for example xBool_Forbidden in descrip elements).

**[TRANSLATE-2790](https://jira.translate5.net/browse/TRANSLATE-2790): OpenTM2 integration - Disable OpenTM2 fixes if requesting t5memory** <br>
The OpenTM2 TMX import fixes are not needed anymore for the new t5memory, they should be disabled if the language resource is pointing to t5memory instead OpenTM2.

**[TRANSLATE-2788](https://jira.translate5.net/browse/TRANSLATE-2788): Configuration - No default values in config editor for list type configs with defaults provided** <br>
For some configuration values the config editor in the settings was not working properly. This is fixed now.

**[TRANSLATE-2785](https://jira.translate5.net/browse/TRANSLATE-2785): LanguageResources - Improve DeepL error handling and other fixes** <br>
DeepL was shortly not reachable, the produced errors were not handled properly in translate5, this is fixed. 

**[TRANSLATE-2781](https://jira.translate5.net/browse/TRANSLATE-2781): Editor general - Access to job is still locked after user has closed his window** <br>
If a user just closes the browser it may happen that the there triggered automaticall logout does not work. Then the edited task of the user remains locked. The garbage cleaning and the API access to so locked jobs are improved, so that the task is getting unlocked then.

**[TRANSLATE-2780](https://jira.translate5.net/browse/TRANSLATE-2780): VisualReview / VisualTranslation - Add missing close button to visual review simple mode** <br>
For embedded usage of the translate5 editor only: In visual review simple mode there is now also a close application button - in the normal mode it was existing already.

**[TRANSLATE-2776](https://jira.translate5.net/browse/TRANSLATE-2776): Import/Export - XLF translate no with different mrk counts lead to unknown mrk tag error** <br>
The combination of XLF translate = no and a different amount of mrk segments in source and target was triggering erroneously this error.

**[TRANSLATE-2775](https://jira.translate5.net/browse/TRANSLATE-2775): InstantTranslate - Issue with changing the language in InstantTranslate** <br>
fixed issue with changing the language in InstantTranslate

**[TRANSLATE-2774](https://jira.translate5.net/browse/TRANSLATE-2774): Workflows - The calculation of a tasks workflow step is not working properly** <br>
The workflow step calculation of a task was calculating a wrong result if a workflow step (mostly visiting of a visitor) was added as first user.

**[TRANSLATE-2773](https://jira.translate5.net/browse/TRANSLATE-2773): Auto-QA - Wrong job loading method in quality context used** <br>
There were errors on loading a tasks qualities on a no workflow task.

**[TRANSLATE-2771](https://jira.translate5.net/browse/TRANSLATE-2771): OpenTM2 integration - translate5 sends bx / ex tags to opentm2 instead of paired g-tag** <br>
The XLF tag pairer does not work if the string contains a single tag in addition to the paired tag.

**[TRANSLATE-2770](https://jira.translate5.net/browse/TRANSLATE-2770): TermPortal - Creating terms in TermPortal are creating null definitions instead empty strings** <br>
Fixed a bug on importing TBX files with empty definitions.

**[TRANSLATE-2769](https://jira.translate5.net/browse/TRANSLATE-2769): VisualReview / VisualTranslation - Hide and collapse annotations is not working** <br>
Fixes the problem with hide and collapse annotations in visual.

**[TRANSLATE-2767](https://jira.translate5.net/browse/TRANSLATE-2767): TermPortal - Issues popped up in Transline presentation** <br>
fixed js error, added tooltips for BatchWindow buttons

**[TRANSLATE-2723](https://jira.translate5.net/browse/TRANSLATE-2723): Task Management, User Management - Reminder E-Mail sent multiple times** <br>
Fixed an annoying bug responsible for sending the deadline reminder e-mails multiple times. 

**[TRANSLATE-2712](https://jira.translate5.net/browse/TRANSLATE-2712): VisualReview / VisualTranslation - Visual review: cancel segment editing removes the content from layout** <br>
FIXED: Bug where Text in the Visual disappeared, when the segment-editing was canceled


## [5.5.6] - 2021-12-17

### Important Notes:
#### [TRANSLATE-2756](https://jira.translate5.net/browse/TRANSLATE-2756)
The match-rate in the editor for repetitions is now 102% as defined and not any more the original percentage from the repeated segment. This is now the same behaviour as it is already in the analysis.
 


### Changed
**[TRANSLATE-2761](https://jira.translate5.net/browse/TRANSLATE-2761): Test for tbx specialchars import** <br>
Added test for import tbx containing specialchars

**[TRANSLATE-2760](https://jira.translate5.net/browse/TRANSLATE-2760): AutoQA also processed when performing an Analysis  & add AutoQA Reanalysis** <br>
* The AnalysisOperation in a task's MatchAnalysis panel now covers a re-evaluation of the QA
* This makes the seperate Button to tag the Terms obsolete, so it is removed
* added Button to Re-check the QA in the task's QA panel

**[TRANSLATE-2488](https://jira.translate5.net/browse/TRANSLATE-2488): Excel export of TermCollection** <br>
Added ability to export TermCollections into xlsx-format


### Bugfixes
**[TRANSLATE-2763](https://jira.translate5.net/browse/TRANSLATE-2763): Term term entries older than current import deletes also unchanged terms** <br>
TBX Import: The setting "Term term entries older than current import" did also delete the terms which are contained unchanged in the TBX.

**[TRANSLATE-2759](https://jira.translate5.net/browse/TRANSLATE-2759): Deleted newlines were still counting as newline in length calculation** <br>
When using the line counting feature in segment content deleted newlines were still counted since they still exist as trackchanges.

**[TRANSLATE-2758](https://jira.translate5.net/browse/TRANSLATE-2758): scrollToAnnotation: Annotation references, sorting and size** <br>
Scrolling, size and sorting of annotations has been fixed

**[TRANSLATE-2756](https://jira.translate5.net/browse/TRANSLATE-2756): Segments were locked after pre-translation but no translation content was set** <br>
It could happen that repeated segments were blocked with a matchrate >= 100% but no content was pre-translated in the segment. Also the target original field was filled wrong on using repetitions. And the match-rate for repetitions is now 102% as defined and not original the percentage from the repeated segment. This is now the same behaviour as in the analysis.

**[TRANSLATE-2755](https://jira.translate5.net/browse/TRANSLATE-2755): Workers getting PHP fatal errors remain running** <br>
Import workers getting PHP fatal errors were remain running, instead of being properly marked crashed. 

**[TRANSLATE-2751](https://jira.translate5.net/browse/TRANSLATE-2751): Mouse over segment with add-annotation active** <br>
The cursor will be of type cross when the user is in annotation creation mode and the mouse is over the segment.

**[TRANSLATE-2750](https://jira.translate5.net/browse/TRANSLATE-2750): Make project tasks overview and task properties resizable and stateful** <br>
The height of the project tasks overview and the property panel of a single task are now resizeable.

**[TRANSLATE-2749](https://jira.translate5.net/browse/TRANSLATE-2749): Blocked segments in workflow progress** <br>
The blocked segments now will be included in the workflow step progress calculation.

**[TRANSLATE-2747](https://jira.translate5.net/browse/TRANSLATE-2747): Proposals are not listed in search results in some cases** <br>
TermPortal: it's now possible to find proposals for existing terms using 'Unprocessed' as a value of 'Process status' filter

**[TRANSLATE-2746](https://jira.translate5.net/browse/TRANSLATE-2746): Add a Value for "InstantTranslate: TM minimum match rate"** <br>
Set the default value to 70 for minimum matchrate allowed to be displayed in InstantTranslate result list for TM language resources.

**[TRANSLATE-2745](https://jira.translate5.net/browse/TRANSLATE-2745): 500 Internal Server Error on creating comments** <br>
Creating a segment comment was leading to an error due the new comment overview feature.

**[TRANSLATE-2744](https://jira.translate5.net/browse/TRANSLATE-2744): XLIFF2 Export with more than one translator does not work** <br>
The XLIFF2 export was not working with more than one translator associated to the task.

**[TRANSLATE-2719](https://jira.translate5.net/browse/TRANSLATE-2719): TermPortal result column is empty, despite matches are shown** <br>
TermPortal: fixed 'left column is empty, despite matches are shown' bug


## [5.5.5] - 2021-12-08

### Important Notes:
#### [TRANSLATE-2740](https://jira.translate5.net/browse/TRANSLATE-2740)
WARNING: PHP 8 is now required on server side!

#### [TRANSLATE-2666](https://jira.translate5.net/browse/TRANSLATE-2666)
To use this Feature the following prequesites must be fullfilled:
* Google Vision API Key stored in  configuration
* PHP Imagick Extension installed & working

#### [TRANSLATE-2387](https://jira.translate5.net/browse/TRANSLATE-2387)
Google material icons are integrated per composer.

#### [TRANSLATE-2303](https://jira.translate5.net/browse/TRANSLATE-2303)
A new Comment section has been added to the left-hand side of the Segment editor. It lists all the segment comments and visual annotations ordered by page.
 


### Added
**[TRANSLATE-2728](https://jira.translate5.net/browse/TRANSLATE-2728): Link terms in segment meta panel to the termportal** <br>
In the segments meta panel all terms of the currently edited segment are shown. This terms are now clickable linked to the termportal - if the termportal is available.

**[TRANSLATE-2713](https://jira.translate5.net/browse/TRANSLATE-2713): Use HTML linking in Visual based on xml/xsl, if workfiles are xliff** <br>
Added option to add a XML/XSL combination as visual source direct in the /visual folder of the import zip: If there is an XML in the /visual folder with a linked XSL stylesheet that is present in the /visual folder as well, the visual HTML is generated from these files using the normal, text-based segmentation (and not aligning the XML against the imported bilingual workfiles)

**[TRANSLATE-2666](https://jira.translate5.net/browse/TRANSLATE-2666): WYSIWYG for Images with Text** <br>
This new feature enables using a single Image as a source for a Visual. 
This Image is then analyzed (OCR) and the found text can be edited in the right WYSIWIG-frame. 
* The Image must be imported in the subfolder /visual/image of the import-zip
* A single WebFont-file (*.woff) can be added alongside the Image and then will be used as Font for the whole text on the Image
* If no font is provided, Arial is the general fallback
* Any text not present in the bilingual file in /workfiles will be removed from the OCR's output. This means, the bilingual file should contain exactly the text, that is expected to be on the image and to be translated

**[TRANSLATE-2387](https://jira.translate5.net/browse/TRANSLATE-2387): Annotate visual** <br>
The users are able to add text annotations(markers) where ever he likes in the visual area.  Also the users are able to create segment annotations when clicking on a segment in the layout.

**[TRANSLATE-2303](https://jira.translate5.net/browse/TRANSLATE-2303): Overview of comments** <br>
A new Comment section has been added to the left-hand side of the Segment editor.
It lists all the segment comments and visual annotations ordered by page. The type is indicated by a small symbol to the left. Its background color indicates the authoring user.
When an element of that list is clicked, translate5 jumps to the corresponding remark, either in the VisualReview or in the segment grid.
On hover the full remark is shown in a tooltip, together with the authoring user and the last change date.
New comments are added in realtime to the list.


### Changed
**[TRANSLATE-2740](https://jira.translate5.net/browse/TRANSLATE-2740): PHP 8 is now required - support for older PHP versions is dropped** <br>
Translate5 and all dependencies use now PHP 8.

**[TRANSLATE-2733](https://jira.translate5.net/browse/TRANSLATE-2733): Embed translate5 task video in help window** <br>
Embed the translate5 task videos as iframe in the help window. The videos are either in german or english, they are chosen automatically depending on the GUI interface. A list of links to jump to specific parts of the videos are provided.

**[TRANSLATE-2726](https://jira.translate5.net/browse/TRANSLATE-2726): Invert tooltipt font color in term-column in left panel** <br>
Term tooltip font color set to black for proposals to be readable

**[TRANSLATE-2693](https://jira.translate5.net/browse/TRANSLATE-2693): Write tests for new TermPortal** <br>
Created tests for all termportal api endpoints

**[TRANSLATE-2670](https://jira.translate5.net/browse/TRANSLATE-2670): WYSIWIG for Images: Frontend - General Review-type, new (mostly dummy) ImageScroller, extensions IframeController** <br>
see Translate-2666

**[TRANSLATE-2669](https://jira.translate5.net/browse/TRANSLATE-2669): WYSIWIG for Images: Extend Font-Management** <br>
see TRANSLATE-2666

**[TRANSLATE-2668](https://jira.translate5.net/browse/TRANSLATE-2668): WYSIWIG for Images: Add new Review-type, add worker & file managment, creation of HTML file representing the review** <br>
see TRANSLATE-2666

**[TRANSLATE-2667](https://jira.translate5.net/browse/TRANSLATE-2667): WYSIWIG for Images: Implement Text Recognition** <br>
see TRANSLATE-2666

**[TRANSLATE-2487](https://jira.translate5.net/browse/TRANSLATE-2487): Edit an attribute for multiple occurrences at once** <br>
Added ability for attributes batch editing


### Bugfixes
**[TRANSLATE-2741](https://jira.translate5.net/browse/TRANSLATE-2741): Segment processing status is wrong on unchanged segments with tags** <br>
On reviewing the processing state of a segment was set wrong if the segment contains tags and was saved unchanged.

**[TRANSLATE-2739](https://jira.translate5.net/browse/TRANSLATE-2739): Segment length validation does also check original target on TM usage** <br>
On tasks using segment length restrictions some segments could not be saved if content was overtaken manually from a language resource and edited afterwards to fit in the length restriction.

**[TRANSLATE-2737](https://jira.translate5.net/browse/TRANSLATE-2737): VisualReview height not saved in session** <br>
Persist VisualReview height between reloads.

**[TRANSLATE-2736](https://jira.translate5.net/browse/TRANSLATE-2736): State of show/hide split iframe is not saved correctly** <br>
Fix issues with the saved state of the show/hide split frame button in the visual

**[TRANSLATE-2732](https://jira.translate5.net/browse/TRANSLATE-2732): Advanced filter users list anonymized users query** <br>
Solves advanced filter error for users with no "read-anonymized" users right.

**[TRANSLATE-2731](https://jira.translate5.net/browse/TRANSLATE-2731): No redirect to login page if maintenance is scheduled** <br>
The initial page of the translate5 instance does not redirect to the login page if a maintenance is scheduled.

**[TRANSLATE-2730](https://jira.translate5.net/browse/TRANSLATE-2730): Improve maintenance handling regarding workers** <br>
If maintenance is scheduled the export was hanging in a endless loop, also import related workers won't start anymore one hour before maintenance. 

**[TRANSLATE-2729](https://jira.translate5.net/browse/TRANSLATE-2729): PDO type casting error in bind parameters** <br>
The user will no longer receive an error when the customer was deleted.

**[TRANSLATE-2724](https://jira.translate5.net/browse/TRANSLATE-2724): Translation error in the Layout** <br>
Workflow name is localized now.

**[TRANSLATE-2720](https://jira.translate5.net/browse/TRANSLATE-2720): Termportal initial loading takes dozens of seconds** <br>
Solved termportal long initial loading problem

**[TRANSLATE-2715](https://jira.translate5.net/browse/TRANSLATE-2715): String could not be parsed as XML - on tbx import** <br>
The exported TBX was no valid XML therefore was an error on re-importing that TBX.

**[TRANSLATE-2708](https://jira.translate5.net/browse/TRANSLATE-2708): Visual review: iframe scaling problem** <br>
Enables zoom in in all directions in visual.

**[TRANSLATE-2707](https://jira.translate5.net/browse/TRANSLATE-2707): correct display language-selection in Instant-Translate** <br>
Fixed the language listing in InstantTranslate, which was broken for a lot of languages.

**[TRANSLATE-2706](https://jira.translate5.net/browse/TRANSLATE-2706): Not all repetitions are saved after exchanging the term-collection** <br>
Not all repeated segments were changed if saving repetitions with terminology and the term-collection was changed in the task.

**[TRANSLATE-2700](https://jira.translate5.net/browse/TRANSLATE-2700): Improve termtagging performance due table locks** <br>
The queuing of the segments prepared for term tagging is improved, so that multiple term taggers really should work in parallel. 


## [5.5.4] - 2021-11-15

### Important Notes:
#### [TRANSLATE-2638](https://jira.translate5.net/browse/TRANSLATE-2638)
Implement new layout for InstantTranslate as discussed with the consortium members.

#### [TRANSLATE-2404](https://jira.translate5.net/browse/TRANSLATE-2404)
The layout of the start analysis panel has been changed. The checkboxes were reordered, so that they need less space. And a separate button was introduced to run the terminology check. That means running a terminology check after the import is now completely independent of running analyses.
 


### Added
**[TRANSLATE-2638](https://jira.translate5.net/browse/TRANSLATE-2638): Implement new layout for InstantTranslate** <br>
Implement new layout for InstantTranslate as discussed with the consortium members.


### Changed
**[TRANSLATE-2683](https://jira.translate5.net/browse/TRANSLATE-2683): Editor Embedded: export may be started while last edited segment still is saving** <br>
For translate5 embedded usage: the JS API function Editor.util.TaskActions.isTaskExportable() returns true or false if the currently opened task can be exported regarding the last segment save call.

**[TRANSLATE-2649](https://jira.translate5.net/browse/TRANSLATE-2649): Small fixes for TermPortal** <br>
A number of fixes/improvements implemented

**[TRANSLATE-2632](https://jira.translate5.net/browse/TRANSLATE-2632): TermPortal code refactoring** <br>
Termportal code and related tests are now refactored for better maintainability.

**[TRANSLATE-2489](https://jira.translate5.net/browse/TRANSLATE-2489): Change of attribute label in GUI** <br>
Added ability to edit attribute labels


### Bugfixes
**[TRANSLATE-2701](https://jira.translate5.net/browse/TRANSLATE-2701): Source term from InstantTranslate not saved along with target term** <br>
TermPortal: In case the source term, that had been translated in InstantTranslate was not contained in the TermCollection, only the target term was added, the new source term not. This is fixed.

**[TRANSLATE-2699](https://jira.translate5.net/browse/TRANSLATE-2699): Add missing ID column to task overview and fix date type in meta data excel** <br>
Add missing ID column to task overview and fix date type in meta data excel export.

**[TRANSLATE-2696](https://jira.translate5.net/browse/TRANSLATE-2696): Malicious segments may lead to endless loop while term tagging** <br>
Segments with specific / malicious content may lead to endless loops while term tagging so that the task import is running forever.

**[TRANSLATE-2695](https://jira.translate5.net/browse/TRANSLATE-2695): JS error task is null** <br>
Due unknown conditions there might be an error task is null in the GUI. Since the reason could not be determined, we just fixed the symptoms. As a result a user might click twice on the menu action item to get all items.

**[TRANSLATE-2694](https://jira.translate5.net/browse/TRANSLATE-2694): Improve GUI logging for false positive "Not all repeated segments could be saved" messages** <br>
Improve GUI logging for message like: Not all repeated segments could be saved. With the advanced logging should it be possible to detect the reason behind.

**[TRANSLATE-2691](https://jira.translate5.net/browse/TRANSLATE-2691): SDLXLIFF diff export is failing with an endless loop** <br>
The SDLXLIFF export with diff fails by hanging in an endless loop if the segment content has a specific form. This is fixed by updating the underlying diff library.

**[TRANSLATE-2690](https://jira.translate5.net/browse/TRANSLATE-2690): task is null: User association in import wizard** <br>
Fix for "task is null" error in import user-assoc wizard

**[TRANSLATE-2689](https://jira.translate5.net/browse/TRANSLATE-2689): TBX import fails because of some ID error** <br>
Terminology containing string based IDs could not be imported if the same ID was used one time lower case and one time uppercase.

**[TRANSLATE-2688](https://jira.translate5.net/browse/TRANSLATE-2688): For many languages the lcid is missing in LEK_languages** <br>
Added some missing LCID values in the language table.

**[TRANSLATE-2687](https://jira.translate5.net/browse/TRANSLATE-2687): Wrong texts in system config options** <br>
Improve description and GUI-text for system configurations.

**[TRANSLATE-2686](https://jira.translate5.net/browse/TRANSLATE-2686): TermTagging does not work after import** <br>
If term tagging is started along with analysis on an already imported task, nothing gets tagged.

**[TRANSLATE-2404](https://jira.translate5.net/browse/TRANSLATE-2404): There is no way to run only the terminology check only after import** <br>
There is no way to start the terminology check only from the language resource association panel, a analysis is always started as well. This is changed now.


## [5.5.3] - 2021-10-28

### Important Notes:
 


### Added
**[TRANSLATE-2613](https://jira.translate5.net/browse/TRANSLATE-2613): Add Locaria Logo to Website and App** <br>
Added Locaria logo to the app

**[TRANSLATE-2076](https://jira.translate5.net/browse/TRANSLATE-2076): Define analysis fuzzy match ranges** <br>
The ranges of the match rates for the analysis can now be defined in the configuration: runtimeOptions.plugins.MatchAnalysis.fuzzyBoundaries


### Changed
**[TRANSLATE-2652](https://jira.translate5.net/browse/TRANSLATE-2652): Add keyboard short-cuts for Accept/Reject TrackChanges** <br>
ENHANCEMENT: Keyboard Shortcuts for TrackChanges accept/reject feature

**[TRANSLATE-2625](https://jira.translate5.net/browse/TRANSLATE-2625): Solve tag errors automatically on export** <br>
Internal Tag Errors (faulty structure) will be fixed automatically when exporting a task: Orphan opening/closing tags will be removed, structurally broken tag pairs will be corrected. The errors in the task itself will remain.


### Bugfixes
**[TRANSLATE-2681](https://jira.translate5.net/browse/TRANSLATE-2681): Language naming mismatch regarding the chinese languages** <br>
The languages zh-Hans and zh-Hant were missing. Currently zh-CN was named "Chinese simplified", this is changed now to Chinese (China).

**[TRANSLATE-2680](https://jira.translate5.net/browse/TRANSLATE-2680): Okapi empty target fix was working only for tasks with editable source** <br>
The Okapi export fix TRANSLATE-2384 was working only for tasks with editable source. Now it works in general. Also in case of an export error, the XLF in the export zip was named as original file (so file.docx was containing XLF). This is changed, so that the XLF is named now file.docx.xlf). Additionally a export-error.txt is created which explains the problem.


**[TRANSLATE-2679](https://jira.translate5.net/browse/TRANSLATE-2679): Microsoft translator connection language code mapping is not case insensitive** <br>
Microsoft translator returns zh-Hans for simplified Chinese, we have configured zh-hans in our language table. Therefore the language can not be used. This is fixed now.

**[TRANSLATE-2672](https://jira.translate5.net/browse/TRANSLATE-2672): UI theme selection may be wrong if system default is not triton theme** <br>
The users selected theme may be resetted to triton theme instead to the system default theme.

**[TRANSLATE-2664](https://jira.translate5.net/browse/TRANSLATE-2664): Fix TermPortal client-specific favicon and CSS usage** <br>
The technical possibilities to customize the TermPortal layout were not fully migrated from the old termportal.

**[TRANSLATE-2658](https://jira.translate5.net/browse/TRANSLATE-2658): Wrong tag numbering between source and target in imported MemoQ XLF files** <br>
For MemoQ XLF files it may happen that tag numbering between source and target was wrong. This is corrected now.

**[TRANSLATE-2657](https://jira.translate5.net/browse/TRANSLATE-2657): Missing term roles for legacy admin users** <br>
Activate the term portal roles for admin users not having them.

**[TRANSLATE-2656](https://jira.translate5.net/browse/TRANSLATE-2656): Notify associated users checkbox is not effective** <br>
The bug is fixed where the "notify associated users checkbox" in the import wizard does not take effect when disabled.

**[TRANSLATE-2592](https://jira.translate5.net/browse/TRANSLATE-2592): Reduce and by default hide use of TrackChanges in the translation step** <br>
Regarding translation and track changes: changes are only recorded for pre-translated segments and changes are hidden by default for translators (and can be activated by the user in the view modes drop-down of the editor)




## [5.5.2] - 2021-10-11

### Important Notes:
 


### Changed
**[TRANSLATE-2637](https://jira.translate5.net/browse/TRANSLATE-2637): Warn regarding merging terms** <br>
Warning message will be shown when using merge terms functionality in term collection import/re-import

**[TRANSLATE-2630](https://jira.translate5.net/browse/TRANSLATE-2630): Add language resource name to language resource pop-up - same for projects** <br>
Improves info messages and windows titles in language resources, project and task overview.


### Bugfixes
**[TRANSLATE-2597](https://jira.translate5.net/browse/TRANSLATE-2597): Set resource usage log lifetime by default to 30 days** <br>
This will set the default lifetime days for resources usage log configuration to 30 days when there is no value set.

**[TRANSLATE-2528](https://jira.translate5.net/browse/TRANSLATE-2528): Instant-translate and Term-portal route after login** <br>
Fixed problems accessing TermPortal / InstantTranslate with external URLs.


## [5.5.1] - 2021-10-07

### Important Notes:
#### [TRANSLATE-2645](https://jira.translate5.net/browse/TRANSLATE-2645)
Please set innodb_ft_min_token_size in your mysql installation to 1 and  	innodb_ft_enable_stopword to 0.
This is necessary for TermPortal to find words shorter than 3 characters. If you did already install translate5 5.5.0 on your server OR if you did install translate 5.5.1 BEFORE you did change that settings in your mysql installation, then you would need to update the fulltext indexes of your DB term-tables manually. 
If this is the case, please call "./translate5.sh termportal:reindex" or contact us, how to do this.
Please run "./translate5.sh system:check" to check afterwards if everything is properly configured.

#### [TRANSLATE-2634](https://jira.translate5.net/browse/TRANSLATE-2634)
By default the new PDF documentation for translate5s editor is integrated in the help window of the editor. If you do not want to show this to your users, please deactivate it after the upgrade in the system configuration (GUI). For detailed info how this can be configured please check this link: https://confluence.translate5.net/display/CON/Database+based+configuration
If you happen to have defined custom help content in the editor, and the help content is in written text/pdf/html , it make sense this content to be loaded with editordocumentation.phtml
 


### Added
**[TRANSLATE-2640](https://jira.translate5.net/browse/TRANSLATE-2640): Remove InstantTranslate on/off button from InstantTranslate and move functionality to configuration** <br>
The auto-translate feature in instant translate can be configured if active for each client.


### Changed
**[TRANSLATE-2645](https://jira.translate5.net/browse/TRANSLATE-2645): TermPortal: set mysql fulltext search minimum word length to 1 and disable stop words** <br>
Please set innodb_ft_min_token_size in your mysql installation to 1 and  	innodb_ft_enable_stopword to 0.
This is necessary for TermPortal to find words shorter than 3 characters. If you did already install translate5 5.5.0 on your server OR if you did install translate 5.5.1 BEFORE you did change that settings in your mysql installation, then you would need to update the fulltext indexes of your DB term-tables manually. 
If this is the case, please call "./translate5.sh termportal:reindex" or contact us, how to do this.
Please run "./translate5.sh system:check" to check afterwards if everything is properly configured.

**[TRANSLATE-2641](https://jira.translate5.net/browse/TRANSLATE-2641): AdministrativeStatus default attribute and value** <br>
The "Usage Status (administrativeStatus)" attribute is now the leading one regarding the term status. Its value is synchronized to all other similar attributes (normativeAuthorization and other custom ones).

**[TRANSLATE-2634](https://jira.translate5.net/browse/TRANSLATE-2634): Integrate PDF documentation in translate5 help window** <br>
Pdf documentation in the editor help window is available now.
To change PDF location or disable see config runtimeOptions.frontend.helpWindow.editor.documentationUrl

**[TRANSLATE-2607](https://jira.translate5.net/browse/TRANSLATE-2607): Make type timeout in InstantTranslate configurable** <br>
The translation delay in instant translate can be configured now.


### Bugfixes
**[TRANSLATE-2644](https://jira.translate5.net/browse/TRANSLATE-2644): Task related notification emails should link directly to the task** <br>
Currently task related notification E-Mails do not point to the task but to the portal only. This is changed.

**[TRANSLATE-2643](https://jira.translate5.net/browse/TRANSLATE-2643): Usability improvements: default user assignment** <br>
Usability improvements in default user association overview.


## [5.5.0] - 2021-09-30

### Important Notes:
#### [TRANSLATE-2623](https://jira.translate5.net/browse/TRANSLATE-2623)
All user-set themes different from "thriton" or "arria" are set to the translate5 default theme: thriton. From now on, there are only 2 available themes in the dropdown: Dark theme (Aria) and Default theme (Triton)

#### [TRANSLATE-1405](https://jira.translate5.net/browse/TRANSLATE-1405)
Due the new TermPortal all terminology data is migrated to a new database structure, this may run a long time depending on the size of the term databases. The progress can be watched in the transalte5 system log.

The config values runtimeOptions.tbx.termLabelMap.* are merged into one config runtimeOptions.tbx.termLabelMap

The config values runtimeOptions.tbx.termImportMap.* (which maps custom to valid TBX term status value) are moved into a own configuration table. 
If the previoulsy confiuration was completly in DB all is fine, conversion is done automatically. If such config was still/again in installation.ini, then migratation must be done by hand. Unknown status values are logged on TBX import.
 


### Added
**[TRANSLATE-2302](https://jira.translate5.net/browse/TRANSLATE-2302): Accept and reject TrackChanges** <br>
Plugin TrackChanges
* added capabilities for the editor, to accept/reject changes from preceiding workflow-steps
* reduced tracking of changes in the translation step, only pretranslated segments are tracked
* by default, TrackChanges is invisible in the translation step
* the visibility of changes is normally reduced to the changes of the preceiding workflow steps
* the visibility and capability to accept/reject for the editor can be set via the user assocciations on the task and customer level

**[TRANSLATE-1405](https://jira.translate5.net/browse/TRANSLATE-1405): TermPortal as terminology management solution** <br>
Introduced the brand new TermPortal, now completely usable as terminology management solution.


### Changed
**[TRANSLATE-2629](https://jira.translate5.net/browse/TRANSLATE-2629): Integrate beo-proposals for German names of standard tbx attributes** <br>
Term-portal improvement UI names of standard TBX attributes

**[TRANSLATE-2625](https://jira.translate5.net/browse/TRANSLATE-2625): Solve tag errors automatically on export** <br>
Internal Tag Errors (faulty structure) will be fixed automatically when exporting a task: Orphan opening/closing tags will be removed, structurally broken tag pairs will be corrected. The errors in the task itself will remain.

**[TRANSLATE-2623](https://jira.translate5.net/browse/TRANSLATE-2623): Move theme switch button and language switch button in settings panel** <br>
The drop-down for switching the translate5 language and translate5 theme is moved under "Preferences" ->"My settings" tab.

**[TRANSLATE-2622](https://jira.translate5.net/browse/TRANSLATE-2622): CLI video in settings help window** <br>
Integrate CLI video in preferences help page.

**[TRANSLATE-2611](https://jira.translate5.net/browse/TRANSLATE-2611): Check Visual Review URLs before downloading them if they are accessible** <br>
Added additional check for Visual Review URLs if the URL is accessible before downloading it to improve the logged error


### Bugfixes
**[TRANSLATE-2621](https://jira.translate5.net/browse/TRANSLATE-2621): Logging task specific stuff before task is saved leads to errors** <br>
In seldom cases it may happen that task specific errors should be logged in the time before the task was first saved to DB, this was producing a system error on processing the initial error and the information about the initial error was lost.

**[TRANSLATE-2618](https://jira.translate5.net/browse/TRANSLATE-2618): Rename tooltips for next segment in translate5** <br>
Improves tooltip text in editor meta panel segment navigation.

**[TRANSLATE-2614](https://jira.translate5.net/browse/TRANSLATE-2614): Correct translate5 workflow names of complex workflow** <br>
Improve the step names and translations of the complex workflow

**[TRANSLATE-2612](https://jira.translate5.net/browse/TRANSLATE-2612): Job status changes from open to waiting on deadline change** <br>
If the deadline of a job in a task is changed, the status of the job changes from "open" to "waiting". This is fixed.

**[TRANSLATE-2609](https://jira.translate5.net/browse/TRANSLATE-2609): Import of MemoQ comments fails** <br>
HOTFIX: MemoQ comment parsing produces corrupt comments with single comment nodes. Add Exception to the base parsing API to prevent usage of negative length's

**[TRANSLATE-2603](https://jira.translate5.net/browse/TRANSLATE-2603): Browser does not refresh cache for maintenance page** <br>
It could happen that users were hanging in the maintenance page - depending on their proxy / cache settings. This is solved now.

**[TRANSLATE-2602](https://jira.translate5.net/browse/TRANSLATE-2602): msg is not defined** <br>
Fixed a ordinary programming error in the frontend message bus.

**[TRANSLATE-2601](https://jira.translate5.net/browse/TRANSLATE-2601): role column is not listed in workflow mail** <br>
The role was not shown any more in the notification e-mails if a task was assigned to users.

**[TRANSLATE-2599](https://jira.translate5.net/browse/TRANSLATE-2599): reviewer can not open associated task in read-only mode** <br>
If a user with segment ranges tries to open a task read-only due workflow state waiting or finished this was resulting in an error.

**[TRANSLATE-2598](https://jira.translate5.net/browse/TRANSLATE-2598): Layout Change Logout** <br>
Changing translate5 theme will no longer logout the user.

**[TRANSLATE-2591](https://jira.translate5.net/browse/TRANSLATE-2591): comments of translate no segments are not exported anymore** <br>
comments of segments with translate = no were not exported any more, this is fixed now.


## [5.2.7] - 2021-08-06

### Important Notes:


### Bugfixes
**[TRANSLATE-2596](https://jira.translate5.net/browse/TRANSLATE-2596): Message bus session synchronization rights** <br>
Solves the problem where the message bus did not have the rights to synchronize the session.

**[TRANSLATE-2595](https://jira.translate5.net/browse/TRANSLATE-2595): Customers store autoload for not authorized users** <br>
Solves the problem with loading of the customers for not-authorized users.


## [5.2.6] - 2021-08-04

### Important Notes:
#### [TRANSLATE-2570](https://jira.translate5.net/browse/TRANSLATE-2570)
FIX must not be applied when imports are running

#### [TRANSLATE-2564](https://jira.translate5.net/browse/TRANSLATE-2564)
FIX must not be applied when imports are running

#### [TRANSLATE-2416](https://jira.translate5.net/browse/TRANSLATE-2416)
In order to use (set to a user) the new role PM-light, the admin or PM has to re-login and reload the application.
 


### Added
**[TRANSLATE-2580](https://jira.translate5.net/browse/TRANSLATE-2580): Add segment length check to AutoQA** <br>
AutoQA now incorporates a check of the(pixel based)  segment-length

**[TRANSLATE-2416](https://jira.translate5.net/browse/TRANSLATE-2416): Create PM-light system role** <br>
A new role PM-light is created, which may only administrate its own projects and tasks and has no access to user management or language resources management.


### Changed
**[TRANSLATE-2586](https://jira.translate5.net/browse/TRANSLATE-2586): Check the URLs in the reviewHtml.txt file for the visual** <br>
ENHANCEMENT: Warn and clean visual source URLs that can not be imported because they have a fragment "#"
ENHANCEMENT: Skip duplicates and clean URLs in the reviewHtml.txt file

**[TRANSLATE-2583](https://jira.translate5.net/browse/TRANSLATE-2583): Save config record instead of model sync** <br>
Code improvements in the configuration overview grid.


### Bugfixes
**[TRANSLATE-2589](https://jira.translate5.net/browse/TRANSLATE-2589): Exclude meta data of images for word files by default** <br>
By default translate5 will now not extract any more meta data of images, that are embedded in MS Word files.

**[TRANSLATE-2587](https://jira.translate5.net/browse/TRANSLATE-2587): Improve error logging** <br>
Improves error messages in instant-translate.

**[TRANSLATE-2585](https://jira.translate5.net/browse/TRANSLATE-2585): Evaluate auto_set_role acl for OpenID authentications** <br>
All missing mandatory translate roles for users authentication via SSO will be automatically added.

**[TRANSLATE-2584](https://jira.translate5.net/browse/TRANSLATE-2584): Across XLF with translate no may contain invalid segmented content** <br>
Across XLF may contain invalid segmented content for not translatable (not editable) segments. This is fixed by using the not segment content in that case.

**[TRANSLATE-2570](https://jira.translate5.net/browse/TRANSLATE-2570): AutoQA checks blocked segments / finds unedited fuzzy errors in unedited bilingual segments** <br>
ENHANCEMENT: blocked segments will no longer be evaluated in the quality-management, only if they have structural internal tag-errors they will appear in a new category for this
FIX: Missing internal tags may have been detected in untranslated empty segments
FIX: Added task-name & guid to error-logs regarding structural internal tag errors
FIX: Quality-Management is now bound to a proper ACL
FIX: Re-establish proper layout of action icons in Task-Grid



**[TRANSLATE-2564](https://jira.translate5.net/browse/TRANSLATE-2564): Do not render MQM-Tags parted by overlappings** <br>
FIX: MQM-Tags now are visualized with overlappings unresolved (not cut into pieves)



## [5.2.5] - 2021-07-20

### Important Notes:
#### [TRANSLATE-2388](https://jira.translate5.net/browse/TRANSLATE-2388)
The task usageMode can now be set via API on task creation (not as mentioned in the issue before via config).

#### [TRANSLATE-1808](https://jira.translate5.net/browse/TRANSLATE-1808)
Test this feature after making a release! 
- on our server with create instance 
- sole installation
 


### Added
**[TRANSLATE-2518](https://jira.translate5.net/browse/TRANSLATE-2518): Add project description to project and tasks** <br>
A project description can be added on project creation.

**[TRANSLATE-2477](https://jira.translate5.net/browse/TRANSLATE-2477): Language resource to task assoc: Set default for pre-translation and internal-fuzzy options in system config** <br>
Default values for "internal fuzzy", "translate MT" and "translate TM and Term" checkboxes  can be defined as system configuration configuration (overwritable on client level).

**[TRANSLATE-992](https://jira.translate5.net/browse/TRANSLATE-992): New Keyboard shortcuts for process / cancel repetition editor** <br>
Adding keyboard shortcuts to save (ctrl+s) or cancel (esc) the processing of repetitions in the repetition editor.


### Changed
**[TRANSLATE-2566](https://jira.translate5.net/browse/TRANSLATE-2566): Integrate Theme-Switch in translate5** <br>
Users are able to change the translate5 theme.

**[TRANSLATE-2381](https://jira.translate5.net/browse/TRANSLATE-2381): Visual: Enhance the reflow mechanism for overlapping elements** <br>
Visual: Improved Text-Reflow. This signifantly reduces the rate of PDFs that cannot be imported with a functional WYSIWIG preview. There now is a threshhold for detected reflow-rendering errors that can be raised for individual tasks that had to many errors on Import as a last ressort. Although that will rarely be neccessary.

**[TRANSLATE-1808](https://jira.translate5.net/browse/TRANSLATE-1808): Installer should set the timezone** <br>
The installer always set timezone europe/berlin, know the  user is asked on installation which timezone should be used.


### Bugfixes
**[TRANSLATE-2581](https://jira.translate5.net/browse/TRANSLATE-2581): Task user assoc workflow step drop-down filtering** <br>
If a user was added twice to a task, and the workflow step of the second user was changed to the same step of the first user, this led to a duplicated key error message.

**[TRANSLATE-2578](https://jira.translate5.net/browse/TRANSLATE-2578): Reload users to task association grid after task import finishes** <br>
Refresh users to task association grid after the task import is done.

**[TRANSLATE-2576](https://jira.translate5.net/browse/TRANSLATE-2576): Notify associated user button does not work** <br>
Fixes problem with "Notify users" button not sending emails.

**[TRANSLATE-2575](https://jira.translate5.net/browse/TRANSLATE-2575): System default configuration on instance or client level has no influence on Multiple user setting in import wizard** <br>
The default value for the "multiple user" setting drop-down was not correctly preset from config.

**[TRANSLATE-2573](https://jira.translate5.net/browse/TRANSLATE-2573): User assignment entry disappears in import wizard, when pre-assigned deadline is changed** <br>
Edited user association in import wizard was disappearing after switching the workflow.

**[TRANSLATE-2571](https://jira.translate5.net/browse/TRANSLATE-2571): ERROR in core: E9999 - TimeOut on waiting for the following materialized view to be filled** <br>
There was a problem when editing a default associated user of a task in the task add wizard. This is fixed now.

**[TRANSLATE-2568](https://jira.translate5.net/browse/TRANSLATE-2568): ModelFront plug-in is defect and prevents language resource usage** <br>
The ModelFront plug-in was defect and stopped match analysis and pre-translation from working.

**[TRANSLATE-2567](https://jira.translate5.net/browse/TRANSLATE-2567): TagProtection can not deal with line breaks in HTML attributes** <br>
When using TagProtection (protect plain HTML code in XLF as tags) line breaks in HTML attributes were not probably resolved.

**[TRANSLATE-2565](https://jira.translate5.net/browse/TRANSLATE-2565): GroupShare: Wrong tag order using the groupshare language resource** <br>
Nested internal tags were restored in wrong order if using a segment containing such tags from the groupshare language resource. 

**[TRANSLATE-2546](https://jira.translate5.net/browse/TRANSLATE-2546): New uuid column of match analysis is not filled up for existing analysis** <br>
The new uuid database column of the match analysis table is not filled up for existing analysis.

**[TRANSLATE-2544](https://jira.translate5.net/browse/TRANSLATE-2544): Focus new project after creating it** <br>
After task/project creation the created project will be focused in the project overview

**[TRANSLATE-2525](https://jira.translate5.net/browse/TRANSLATE-2525): npsp spaces outside of mrk-tags of mtype "seg" should be allowed** <br>
Due to invalid XLIFF from Across there is a check in import, that checks, if there is text outside of mrk-tags of mtype "seg" inside of seg-source or target tags. Spaces and tags are allowed, but nbsp characters were not so far. This is changed and all other masked whitespace tags are allowed to be outside of mrk tags too.

**[TRANSLATE-2388](https://jira.translate5.net/browse/TRANSLATE-2388): Ensure config overwrite works for "task usage mode"** <br>
The task usageMode can now be set via API on task creation.


## [5.2.4] - 2021-07-06

### Important Notes:
#### [TRANSLATE-2560](https://jira.translate5.net/browse/TRANSLATE-2560)
These changes must not be applied with running imports!

#### [TRANSLATE-2545](https://jira.translate5.net/browse/TRANSLATE-2545)
The usage of at least PHP >= 7.4 is mandatory now! (PHP 8 is not yet supported).
The field role on associating a user to a task is deprecated. Use the field workflowStepName instead. The change is downwards compatible and creates a warning on further usage of the role field. See https://confluence.translate5.net/display/TAD/Task+User+Associations

#### [TRANSLATE-2081](https://jira.translate5.net/browse/TRANSLATE-2081)
The form field group "Auto-Assignment" based on languages in the user management is removed completely.
If you now want to pre-define, if a user should be assigned to a task automatically, please use the new very extended mechanisms in the client management panel.
Existing pre-definitions are NOT migrated.
The OpenID-Connect configuration is moved into a separate tab.
 


### Added
**[TRANSLATE-2081](https://jira.translate5.net/browse/TRANSLATE-2081): Preset of user to task assignments** <br>
Provides the functionality to configure auto-assignment of users to tasks on client configuration level, filtered by language, setting the to be used user and workflow step.


### Changed
**[TRANSLATE-2545](https://jira.translate5.net/browse/TRANSLATE-2545): Flexibilize workflow by putting role and step definitions in database** <br>
The definition of all available workflow steps and roles is now stored in the database instead in a fixed workflow class. A new complex workflow is added for demonstration purposes and usage if wanted.

**[TRANSLATE-2516](https://jira.translate5.net/browse/TRANSLATE-2516): Add user column to Excel language resource usage log** <br>
The spreadsheet with the usage log of language resources is extended with a user column, that shows, who actually did the request.


### Bugfixes
**[TRANSLATE-2563](https://jira.translate5.net/browse/TRANSLATE-2563): Adjust texts that connect analysis and locking of 100%-Matches** <br>
Adjust texts that connect analysis and locking of 100%-Matches.

**[TRANSLATE-2560](https://jira.translate5.net/browse/TRANSLATE-2560): Combination of term-tagging and enabled source editing duplicates tags on saving a segment, AutoQA removes/merges TrackChanges from different Users** <br>
FIXED BUG in the TermTagger leading to duplication of internal tags when source editing was activated
FIXED BUG in the AutoQA leading to TrackChanges tags from different users being merged

**[TRANSLATE-2557](https://jira.translate5.net/browse/TRANSLATE-2557): Select correct okapi file filter for txt-files by default** <br>
By default the file format conversion used for txt-files the okapi-filter "moses-text". In this filter xml-special characters like & < > where kept in encoded version when the file was reconverted back to txt after export from translate5. This was wrong. Now the default was changed to the okapi plain-text filter, what handles the xml-special chars correctly.

**[TRANSLATE-2547](https://jira.translate5.net/browse/TRANSLATE-2547): Clean-up project tasks** <br>
Deleting a project deletes all files from database but not from disk. This is fixed.

**[TRANSLATE-2536](https://jira.translate5.net/browse/TRANSLATE-2536): Task Configuration Panel does show old Values after Import** <br>
FIX: Task Qualities & Task Configuration panels now update their view automatically after import to avoid outdated date is being shown

**[TRANSLATE-2533](https://jira.translate5.net/browse/TRANSLATE-2533): Line breaks in InstantTranslate are deleted** <br>
InstantTranslate dealing of line breaks is fixed.


## [5.2.3] - 2021-06-24

### Important Notes:
This release contains important Hotfixes for the releases 5.2.0 / 5.2.1 / 5.2.2!

### Bugfixes
**[TRANSLATE-2556](https://jira.translate5.net/browse/TRANSLATE-2556): PHP Error Specified column previousOrigin is not in the row** <br>
This error was triggered in certain circumstances by the import of SDLXLIFF files containing empty origin information.

**[TRANSLATE-2555](https://jira.translate5.net/browse/TRANSLATE-2555): XML errors in uploaded TMX files are not shown properly in the TM event log** <br>
The XML error was logged in the system log, but was not added to the specific log of the TM. This is changed now so that the PM can see what is wrong.

**[TRANSLATE-2554](https://jira.translate5.net/browse/TRANSLATE-2554): BUG TermTagger Worker: Workers are scheduled exponentially** <br>
FIXED: Bug in TermTagger Worker leads to scheduling workers exponentially what causes database deadlocks

**[TRANSLATE-2552](https://jira.translate5.net/browse/TRANSLATE-2552): Typos in translate5** <br>
Fixes couple of typos in translate5 locales


## [5.2.2] - 2021-06-09

### Important Notes:
 
**This release contains important Hotfixes for [TRANSLATE-2196](https://jira.translate5.net/browse/TRANSLATE-2196): Complete Auto QA for translate5 released in version 5.2.0.**


### Bugfixes
**[TRANSLATE-2500](https://jira.translate5.net/browse/TRANSLATE-2500): Worker Architecture: Solving Problems with Deadlocks and related Locking/Mutex Quirks** <br>
Improved the internal worker handling regarding DB dead locks and a small opportunity that workers run twice.


## [5.2.1] - 2021-06-08

### Important Notes:
In addition to the below listed fixes, several minor fixes for the new features of major release 5.2.0 were implemented.


### Changed
**[TRANSLATE-2501](https://jira.translate5.net/browse/TRANSLATE-2501): Create table that contains all attribute types of a termCollection** <br>
All available data type attributes for term collection are saved in database.


### Bugfixes
**[TRANSLATE-2532](https://jira.translate5.net/browse/TRANSLATE-2532): ERROR in core: E9999 - Call to a member function getMessage() on null** <br>
Fix a seldom PHP error, only happening when translate5 instance is tried to be crawled.

**[TRANSLATE-2531](https://jira.translate5.net/browse/TRANSLATE-2531): Microsoft Translator language resource connector is not properly implemented** <br>
The Microsoft Translator language resource connector is not properly implemented regarding error handling and if a location restriction is used in the azure API configuration.

**[TRANSLATE-2529](https://jira.translate5.net/browse/TRANSLATE-2529): Brute-Force attacks may produce: ERROR in core: E9999 - $request->getParam('locale') war keine gültige locale** <br>
Providing invalid locales as parameter on application loading has produced an error. Now the invalid locale is ignored and the default one is loaded.

**[TRANSLATE-2526](https://jira.translate5.net/browse/TRANSLATE-2526): Run analysis on task import wizard** <br>
Fixes problem with analysis and pre-translation not triggered for default associated resources on task import (without opening the language resources wizard)


## [5.2.0] - 2021-05-31

### Important Notes:
#### [TRANSLATE-2417](https://jira.translate5.net/browse/TRANSLATE-2417)
The default enabled for configuration of language resources is now split up into read default rights and write default rights, so that reading and writing is configurable separately. The write default right is not automatically set for existing language resources.
The old API field "resourcesCustomersHidden" in language-resources to customers association will no longer be supported. It was marked as deprecated since April 2020. Please use only customerUseAsDefaultIds from now on.

#### [TRANSLATE-2410](https://jira.translate5.net/browse/TRANSLATE-2410)
This was no bug in translate5 - everything correct here - but a problem with Firefox on Windows for Korean and Vietnamese, preventing the users to enter Asiatic characters. Translate5 users with Korean or Vietnamese target language will get a warning message now, that they should switch to Chrome or Edge.

#### [TRANSLATE-2315](https://jira.translate5.net/browse/TRANSLATE-2315)
Added a filter in the segments grid to filter for repeated segments. For the already imported tasks some data must be recalculated, so the database migration could need some time. The corresponding database migration script can be restarted if it should stop unexpected.

#### [TRANSLATE-2196](https://jira.translate5.net/browse/TRANSLATE-2196)
Introducing a new Quality Assurance, for details see below change log entry.
The REST API Endpoint for the download of quality statistics (MQM subsegment tags) was renamed from "editor/qmstatistics" to "editor/quality/downloadstatistics"

#### [TRANSLATE-1643](https://jira.translate5.net/browse/TRANSLATE-1643)
Introduced new processing state (AutoStatus) "pretranslated".
This state is used for segments pre-translated in translate5, but also for imported segments which provide such information. For example SDLXLIFF: 
if edit100%percentMatch is disabled, used full TM matches not edited in Trados manually are not editable. So edited 100% matches are editable in translate5 by the reviewer now. Not changed has the behaviour for auto-propagated segments and segments with a match-rate < 100%: they are still editable as usual.

#### [TRANSLATE-1481](https://jira.translate5.net/browse/TRANSLATE-1481)
The TMX files imported into OpenTM2 are modified. The internal tags are modified (removing type attribute and convert tags with content to single placeholder tags) to improve matching when finding segments.
 


### Added
**[TRANSLATE-2417](https://jira.translate5.net/browse/TRANSLATE-2417): OpenTM: writeable by default** <br>
The default enabled for configuration of language resources is now split up into read default rights and write default rights, so that reading and writing is configurable separately. The write default right is not automatically set for existing language resources.
The old API field "resourcesCustomersHidden" in language-resources to customers association will no longer be supported. It was marked as deprecated since April 2020. Please use only customerUseAsDefaultIds from now on.

**[TRANSLATE-2315](https://jira.translate5.net/browse/TRANSLATE-2315): Filtering for Repeated segments in translate5s editor** <br>
Added a filter in the segments grid to filter for repeated segments.

**[TRANSLATE-2196](https://jira.translate5.net/browse/TRANSLATE-2196): Complete Auto QA for translate5** <br>
Introduces a new Quality Assurance:

* Panel to filter the Segment Grid by quality
* GUI to set evaluated quality errors as "false positives"
* Improved panels to set the manual QA for the whole segment and within the segment (now independant from saving edited segment content)
* Automatic evaluation of several quality problems (AutoQA)

For an overview how to use the new feature, please see https://confluence.translate5.net/pages/viewpage.action?pageId=557218

For an overview of the new REST API, please see https://confluence.translate5.net/pages/viewpage.action?pageId=256737288

**[TRANSLATE-2077](https://jira.translate5.net/browse/TRANSLATE-2077): Offer export of Trados-Style analysis xml** <br>
The match analysis report can be exported now in a widely usable XML format.


### Changed
**[TRANSLATE-2494](https://jira.translate5.net/browse/TRANSLATE-2494): Plugins enabled by default** <br>
Enables ModelFront, IpAuthentication and PangeaMt plugins to be active by default.

**[TRANSLATE-2481](https://jira.translate5.net/browse/TRANSLATE-2481): Enable default deadline in configuration to be also decimal values (number of days in the future)** <br>
Default deadline date configuration accepts decimal number as configuration. You will be able to define 1 and a half day for the deadline when setting the config to 1.5

**[TRANSLATE-2473](https://jira.translate5.net/browse/TRANSLATE-2473): Show language names in language drop downs in InstantTranslate** <br>
The languages drop-down in instant translate will now show the full language name + language code


### Bugfixes
**[TRANSLATE-2527](https://jira.translate5.net/browse/TRANSLATE-2527): Remove instant-Translate default rest api routes** <br>
The default rest-routes in instant translate are removed.

**[TRANSLATE-2517](https://jira.translate5.net/browse/TRANSLATE-2517): NULL as string in Zf_configuration defaults instead real NULL values** <br>
Some default values in the configuration are not as expected.

**[TRANSLATE-2515](https://jira.translate5.net/browse/TRANSLATE-2515): Remove the limit from customers drop-down** <br>
Fixes the customer limit in language resources customers combobox.

**[TRANSLATE-2511](https://jira.translate5.net/browse/TRANSLATE-2511): PHP error on deleting tasks** <br>
Fixed seldom problem on deleting tasks:
ERROR in core: E9999 - Argument 1 passed to editor_Models_Task_Remover::cleanupProject() must be of the type int, null given

**[TRANSLATE-2509](https://jira.translate5.net/browse/TRANSLATE-2509): Bugfix: target "_blank" in Links in the visual review causes unwanted popups with deactivated links** <br>
External Links opening a new window still cause unwanted popups in the Visual Review

**[TRANSLATE-2499](https://jira.translate5.net/browse/TRANSLATE-2499): Search window saved position can be moved outside of the viewport** <br>
Search window saved position can be moved outside of the viewport and the user is then not able to move it back. This is fixed now for the search window, for other windows the bad position is not saved, so after reopening the window it is accessible again.
Also fixed logged configuration changes, always showing old value the system value instead the overwritten level value.

**[TRANSLATE-2496](https://jira.translate5.net/browse/TRANSLATE-2496): Enable target segmentation in Okapi** <br>
So far target segmentation had not been activated in okapi segmentation settings. For PO files with partly existing target this let to <mrk>-segment tags in the source, but not in the target and thus to an import error in translate5. This is changed now.


**[TRANSLATE-2484](https://jira.translate5.net/browse/TRANSLATE-2484): Buffered grid "ensure visible" override** <br>
Fixes problems with the segment grid.

**[TRANSLATE-2482](https://jira.translate5.net/browse/TRANSLATE-2482): Serialization failure: 1213 Deadlock found when trying to get lock** <br>
Fixes update worker progress mysql deadlock.

**[TRANSLATE-2480](https://jira.translate5.net/browse/TRANSLATE-2480): Instant-translate expired user session** <br>
On expired session, the user will be redirected to the login page in instant translate or term portal.

**[TRANSLATE-2478](https://jira.translate5.net/browse/TRANSLATE-2478): Add missing languages** <br>
Adds additional languages: 
sr-latn-rs, so-so, am-et, es-419, rm-ch, es-us, az-latn-az, uz-latn-uz, bs-latn-ba

**[TRANSLATE-2455](https://jira.translate5.net/browse/TRANSLATE-2455): Empty Segment Grid after opening a task** <br>
Fixing a seldom issue where the segment grid remains empty after opening a task.

**[TRANSLATE-2439](https://jira.translate5.net/browse/TRANSLATE-2439): prevent configuration mismatch on level task-import** <br>
Task import specific configurations are now fixed after the task import and can neither be changed for the rest of the task's lifetime nor can they be overwritten otherwise

**[TRANSLATE-2410](https://jira.translate5.net/browse/TRANSLATE-2410): Add Warning for users editing Korean, Vietnamese or Japanese tasks when working with Firefox** <br>
This was no bug in translate5 - everything correct here - but a problem with Firefox on Windows for Korean and Vietnamese, preventing the users to enter Asiatic characters. Translate5 users with Korean or Vietnamese target language will get a warning message now, that they should switch to Chrome or Edge.

**[TRANSLATE-1643](https://jira.translate5.net/browse/TRANSLATE-1643): A separate autostatus pretranslated is missing for pretranslation** <br>
Introduced new processing state (AutoStatus) "pretranslated".
This state is used for segments pre-translated in translate5, but also for imported segments which provide such information. For example SDLXLIFF: 
if edit100%percentMatch is disabled, used full TM matches not edited in Trados manually are not editable. So edited 100% matches are editable in translate5 by the reviewer now. Not changed has the behaviour for auto-propagated segments and segments with a match-rate < 100%: they are still editable as usual.

**[TRANSLATE-1481](https://jira.translate5.net/browse/TRANSLATE-1481): Improve tag handling with matches coming from OpenTM2** <br>
The TMX files imported into OpenTM2 are modified. The internal tags are modified (removing type attribute and convert tags with content to single placeholder tags) to improve matching when finding segments.


## [5.1.3] - 2021-04-15

### Important Notes:
 


### Added
**[TRANSLATE-2363](https://jira.translate5.net/browse/TRANSLATE-2363): Development tool session:impersonate accessible via api** <br>
Enables an API user to authenticate in a name of different user. This feature is only available via translate5 API and for users with api role. More info you can find here : https://confluence.translate5.net/display/TAD/Session


### Bugfixes
**[TRANSLATE-2471](https://jira.translate5.net/browse/TRANSLATE-2471): Auto-assigned users and deadline-date** <br>
Fixes missing deadline date for auto assigned users.

**[TRANSLATE-2470](https://jira.translate5.net/browse/TRANSLATE-2470): Errors on log mail delivery stops whole PHP process** <br>
Errors on log e-mail delivery stops whole application process and leads to additional errors. The originating error is not logged in the translate5 log, only in the PHP log.

**[TRANSLATE-2468](https://jira.translate5.net/browse/TRANSLATE-2468): Instant-translate custom title** <br>
Enables instant-translate custom title definition in client-specific locales.

**[TRANSLATE-2467](https://jira.translate5.net/browse/TRANSLATE-2467): RootCause Error "Cannot read property 'nodeName' of null"** <br>
Fixed Bug in TrackChanges when editing already edited segments

**[TRANSLATE-2465](https://jira.translate5.net/browse/TRANSLATE-2465): Add version parameter to instanttranslate and termportal assets** <br>
The web assets (CSS and JS files) were not probably updated in termportal and instanttranslate after an update.

**[TRANSLATE-2464](https://jira.translate5.net/browse/TRANSLATE-2464): Tag protection feature does not work if content contains XML comments or CDATA blocks** <br>
The tag protection feature was not working properly if the content contains XML comments or CDATA blocks.

**[TRANSLATE-2463](https://jira.translate5.net/browse/TRANSLATE-2463): Match analysis and batch worker fix** <br>
Fixes that machine translation engines were queried to often with enabled batch quries and projects with multiple target languages and some other minor problems with match analysis and batch query workers.

**[TRANSLATE-2461](https://jira.translate5.net/browse/TRANSLATE-2461): Non Public Plugin Classes referenced in public code** <br>
Pure public translate5 installations were not usable due a code reference to non public code.

**[TRANSLATE-2459](https://jira.translate5.net/browse/TRANSLATE-2459): Segments grid scroll-to uses private function** <br>
Segments grid scroll to segment function improvement.

**[TRANSLATE-2458](https://jira.translate5.net/browse/TRANSLATE-2458): Reenable logout on window close also for open id users** <br>
Currently the logout on window close feature is not working for users logging in via OpenID connect.

**[TRANSLATE-2457](https://jira.translate5.net/browse/TRANSLATE-2457): Globalese engines string IDs crash translate5 task import wizard** <br>
Globalese may return also string based engine IDs, translate5 was only supporting integer ids so far.

**[TRANSLATE-2431](https://jira.translate5.net/browse/TRANSLATE-2431): Errors on update with not configured mail server** <br>
If there is no e-mail server configured, the update shows an error due missing SMTP config.


## [5.1.2] - 2021-03-31

### Important Notes:
#### [TRANSLATE-2442](https://jira.translate5.net/browse/TRANSLATE-2442)
Adding a repetition column in language resource usage log excel.

#### [TRANSLATE-2435](https://jira.translate5.net/browse/TRANSLATE-2435)
Attention: Backwards-incompatible change: The mail address of the project manager of a task is now added as reply-to mail address to all mails, that are automatically send in the workflow (assignment notifications, mails on workflow step finish, deadline reminders). The main system mail address stays as sender mail address.
If you  do not want this, do not upgrade, but get in touch with translate5s development team.

#### [TRANSLATE-2432](https://jira.translate5.net/browse/TRANSLATE-2432)
The default okapi bconf files now can be defined as config:
 - runtimeOptions.plugins.Okapi.import.okapiBconfDefaultName
 - runtimeOptions.plugins.Okapi.export.okapiBconfDefaultName
All bconf files defined in the Okapi/data folder, will be listed as selectable config value.

#### [TRANSLATE-2375](https://jira.translate5.net/browse/TRANSLATE-2375)
For each workflow step, you can define in the configuration(system, customer and task-import defaults) how many days(weekends will be skipped in the calculation) after the order date, the deadline date will be.

#### [TRANSLATE-2248](https://jira.translate5.net/browse/TRANSLATE-2248)
IMPORTANT: The "visualReview" folder in the zip import package is deprecated from now on. In the future please always use the new folder "visual" instead. All files that need to be reviewed or translated will have to be placed in the new folder "visual" from now on. In some future version of translate5 the support for "visualReview" folder will be completely removed. Currently it still is supported, but will write a "deprecated" message to the php error-log.

#### [TRANSLATE-1596](https://jira.translate5.net/browse/TRANSLATE-1596)
IMPORTANT: The "proofRead" folder in the zip import package is deprecated from now on. In the future please always use the new folder "workfiles" instead. All files that need to be reviewed or translated will have to be placed in the new folder "workfiles" from now on. In some future version of translate5 the support for "proofRead" folder will be completely removed. Currently it still is supported, but will write a "deprecated" message to the php error-log.
 


### Added
**[TRANSLATE-2412](https://jira.translate5.net/browse/TRANSLATE-2412): Create a shortcut to directly get into the concordance search bar** <br>
New editor shortcut (F3) to get the cursor in "concordance search" source field.

**[TRANSLATE-2375](https://jira.translate5.net/browse/TRANSLATE-2375): Set default deadline per workflow step in configuration** <br>
Define default deadline date for task-user association

**[TRANSLATE-2342](https://jira.translate5.net/browse/TRANSLATE-2342): Show progress of document translation** <br>
Import progress bar in instant translate file translation and in the task overview.


### Changed

**[TRANSLATE-2446](https://jira.translate5.net/browse/TRANSLATE-2446): Fonts Management for Visual: Add search capabilities by name / taskname** <br>
ENHANCEMENT: Added search-field to search for fonts by task name in the font management

**[TRANSLATE-2440](https://jira.translate5.net/browse/TRANSLATE-2440): Project task backend tests** <br>
Implement API tests testing the import of multiple tasks bundled in a project (one source language, multiple target languages).

**[TRANSLATE-2424](https://jira.translate5.net/browse/TRANSLATE-2424): Add Language as label under Language Flag image** <br>
TermPortal - added language label to language flag to display RFC language.

**[TRANSLATE-2350](https://jira.translate5.net/browse/TRANSLATE-2350): Make configurable if pivot language should be available in add task wizard** <br>
The availability / visibility of the pivot language in the add task wizard can be configured in the configuration for each customer now.

**[TRANSLATE-2248](https://jira.translate5.net/browse/TRANSLATE-2248): Change name of "visualReview" folder to "visual"** <br>
The "visualReview" folder in the zip import package is deprecated from now on. In the future please always use the new folder "visual" instead. All files that need to be reviewed or translated will have to be placed in the new folder "visual" from now on. In some future version of translate5 the support for "visualReview" folder will be completely removed. Currently it still is supported, but will write a "deprecated" message to the php error-log.

**[TRANSLATE-1925](https://jira.translate5.net/browse/TRANSLATE-1925): BUG: Workers running parallelism is not implemented correctly** <br>
Enhancement: Setting more workers to "waiting" in the "wakeupScheduled" call independently of the calling worker to improve the parallelism of running workers

**[TRANSLATE-1596](https://jira.translate5.net/browse/TRANSLATE-1596): Change name of "proofRead" folder to "workfiles"** <br>
The "proofRead" folder in the zip import package is deprecated from now on. In the future please always use the new folder "workfiles" instead. All files that need to be reviewed or translated will have to be placed in the new folder "workfiles" from now on. In some future version of translate5 the support for "proofRead" folder will be completely removed. Currently it still is supported, but will write a "deprecated" message to the php error-log.


### Bugfixes
**[TRANSLATE-2456](https://jira.translate5.net/browse/TRANSLATE-2456): Quote in task name produces error** <br>
Fixed problem with language resources to task association when the task name contains single or double quotes.

**[TRANSLATE-2454](https://jira.translate5.net/browse/TRANSLATE-2454): Configuration userCanModifyWhitespaceTags is not loaded properly** <br>
Users were not able to save segments with changed whitespace tags, since the corresponding configuration which allows this was not loaded properly.

**[TRANSLATE-2453](https://jira.translate5.net/browse/TRANSLATE-2453): Fix unescaped control characters in language resource answers** <br>
Solving the the following error coming from OpenTM2: ERROR in editor.languageresource.service.connector: E1315 - JSON decode error: Control character error, possibly incorrectly encoded

**[TRANSLATE-2451](https://jira.translate5.net/browse/TRANSLATE-2451): Fix description text of lock segment checkbox and task column** <br>
Clarify that feature "Locked segments in the imported file are also locked in translate5" is for SDLXLIFF files only.

**[TRANSLATE-2449](https://jira.translate5.net/browse/TRANSLATE-2449): Grid grouping feature collapse/expand error** <br>
Fixes error with collapse/expand in locally filtered config grid.

**[TRANSLATE-2448](https://jira.translate5.net/browse/TRANSLATE-2448): Unable to refresh entity after save** <br>
Fixing an error which may occur when using pre-translation with enabled batch mode of language resources.

**[TRANSLATE-2445](https://jira.translate5.net/browse/TRANSLATE-2445): Unknown bullet prevents proper segmentation** <br>
FIX: Added some more bullet characters to better filter out list markup during segmentation
FIX: Priorize longer segments during segmentation to prevent segments containing each other (e.g. "Product XYZ", "Product XYZ is good") can not be found properly.

**[TRANSLATE-2442](https://jira.translate5.net/browse/TRANSLATE-2442): Disabled connectors and repetitions** <br>
Fixing a problem with repetitions in match analysis and pre-translation context, also a repetition column is added in resource usage log excel export.

**[TRANSLATE-2441](https://jira.translate5.net/browse/TRANSLATE-2441): HTML Cleanup in Visual Review way structurally changed internal tags** <br>
FIXED: Segments with interleaving term-tags and internal-tags may were not shown properly in the visual review (parts of the text missing).

**[TRANSLATE-2438](https://jira.translate5.net/browse/TRANSLATE-2438): Fix plug-in XlfExportTranslateByAutostate for hybrid usage of translate5** <br>
The XlfExportTranslateByAutostate plug-in was designed for t5connect only, a hybrid usage of tasks directly uploaded and exported to and from translate5 was not possible. This is fixed now.

**[TRANSLATE-2435](https://jira.translate5.net/browse/TRANSLATE-2435): Add reply-to with project-manager mail to all automated workflow-mails** <br>
In all workflow mails, the project manager e-mail address is added as reply-to mail address.

**[TRANSLATE-2433](https://jira.translate5.net/browse/TRANSLATE-2433): file extension XLF can not be handled - xlf can** <br>
Uppercase file extensions (XLF instead xlf) were not imported. This is fixed now.

**[TRANSLATE-2432](https://jira.translate5.net/browse/TRANSLATE-2432): Make default bconf path configurable** <br>
More flexible configuration for Okapi import/export .bconf files changeable per task import.

**[TRANSLATE-2428](https://jira.translate5.net/browse/TRANSLATE-2428): Blocked segments and task word count** <br>
Include or exclude the blocked segments from task total word count and match-analysis when enabling or disabling  "100% matches can be edited" task flag.

**[TRANSLATE-2427](https://jira.translate5.net/browse/TRANSLATE-2427): Multiple problems with worker related to match analsis and pretranslation** <br>
A combination of multiple problems led to hanging workers when importing a project with multiple targets and activated pre-translation.

**[TRANSLATE-2426](https://jira.translate5.net/browse/TRANSLATE-2426): Term-tagging with default term-collection** <br>
term-tagging was not done with term collection assigned as default for the project-task customer

**[TRANSLATE-2425](https://jira.translate5.net/browse/TRANSLATE-2425): HTML Import does not work properly when directPublicAccess not set** <br>
FIX: Visual Review does not show files from subfolders of the review-directory when directPublicAccess is not active (Proxy-access)

**[TRANSLATE-2423](https://jira.translate5.net/browse/TRANSLATE-2423): Multicolumn CSV import was not working anymore in some special cases** <br>
Multicolumn CSV import with multiple files and different target columns was not working anymore, this is fixed now.

**[TRANSLATE-2421](https://jira.translate5.net/browse/TRANSLATE-2421): Worker not started due maintenance should log to the affected task** <br>
If a worker is not started due maintenance, this should be logged to the affected task if possible.

**[TRANSLATE-2420](https://jira.translate5.net/browse/TRANSLATE-2420): Spelling mistake: Task finished, E-mail template** <br>
Spelling correction.

**[TRANSLATE-2413](https://jira.translate5.net/browse/TRANSLATE-2413): Wrong E-Mail encoding leads to SMTP error with long segments on some mail servers** <br>
When finishing a task an email is sent to the PM containing all edited segments. If there are contained long segments, or segments with a lot of tags with long content, this may result on some mail servers in an error. 

**[TRANSLATE-2411](https://jira.translate5.net/browse/TRANSLATE-2411): Self closing g tags coming from Globalese pretranslation can not be resolved** <br>
Globalese receives a segment with a <g>tag</g> pair, but returns it as self closing <g/> tag, which is so far valid XML but could not be resolved by the reimport of the data.

**[TRANSLATE-2325](https://jira.translate5.net/browse/TRANSLATE-2325): TermPortal: Do not show unknown tag name in the attribute header.** <br>
Do not show tag name any more in TermPortal for unkown type-attribute values and other attribute values

**[TRANSLATE-2256](https://jira.translate5.net/browse/TRANSLATE-2256): Always activate button "Show/Hide TrackChanges"** <br>
Show/hide track changes checkbox will always be available (no matter on the workflow step)

**[TRANSLATE-198](https://jira.translate5.net/browse/TRANSLATE-198): Open different tasks if editor is opened in multiple tabs** <br>
The user will no longer be allowed to edit 2 different tasks using 2 browser tabs. 


## [5.1.1] - 2021-02-17

### Important Notes:
#### [TRANSLATE-2391](https://jira.translate5.net/browse/TRANSLATE-2391)
The "Complete task?" text in the pop-up dialog was changed since it was confusing.

#### [TRANSLATE-1484](https://jira.translate5.net/browse/TRANSLATE-1484)
Attention: The numbers exported by this new feature are only collected from the point in time onwards, when translate5 is updated to the release with this feature.
To configure log auto clean, define how many days the log should stay in the database in runtimeOptions.LanguageResources.usageLogger.logLifetime.
 


### Added
**[TRANSLATE-1484](https://jira.translate5.net/browse/TRANSLATE-1484): Count translated characters by MT engine and customer** <br>
Enables language resources usage log and statistic export.


### Changed
**[TRANSLATE-2407](https://jira.translate5.net/browse/TRANSLATE-2407): Embed new configuration help window** <br>
The brand-new help videos about the configuration possibilities are available now and embedded in the application as help pop-up.

**[TRANSLATE-2402](https://jira.translate5.net/browse/TRANSLATE-2402): Remove rights for PMs to change instance defaults for configuration** <br>
The PM will not longer be able to modify instance level configurations, only admin users may do that.

**[TRANSLATE-2379](https://jira.translate5.net/browse/TRANSLATE-2379): Workflow mails: Show only changed segments** <br>
Duplicating TRANSLATE-1979


### Bugfixes
**[TRANSLATE-2406](https://jira.translate5.net/browse/TRANSLATE-2406): Translated text is not replaced with translation but concatenated** <br>
FIX: Solved problem where the Live editing did not remove the original text completely when replacing it with new contents

**[TRANSLATE-2403](https://jira.translate5.net/browse/TRANSLATE-2403): Visual Review: Images are missing, the first Image is not shown in one Iframe** <br>
FIX: A downloaded Website for the Visual Review may not show responsive images when they had a source set defined
FIX: Elements with a background-image set by inline style in a downloaded website for the Visual Review may not show the background image
FIX: Some images were not shown either in the original iframe or the WYSIWIG iframe in a Visual Review
ENHANCEMENT: Focus-styles made the current page hard to see in the Visual Review pager 

**[TRANSLATE-2401](https://jira.translate5.net/browse/TRANSLATE-2401): DeepL formality fallback** <br>
Formality will be set to "default" for resources with unsupported target languages.

**[TRANSLATE-2396](https://jira.translate5.net/browse/TRANSLATE-2396): Diverged GUI and Backend version after update** <br>
The user gets an error message if the version of the GUI is older as the backend - which may happen after an update in certain circumstances. Normally this is handled due the usage of the maintenance mode.

**[TRANSLATE-2391](https://jira.translate5.net/browse/TRANSLATE-2391): "Complete task?". Text in dialog box is confusing.** <br>
The "Complete task?" text in the pop-up dialog was changed since it was confusing.

**[TRANSLATE-2390](https://jira.translate5.net/browse/TRANSLATE-2390): TermImport plug-in matches TermCollection name to non-Termcollection-type languageresources** <br>
The termImport plug-in imports a TBX into an existing termCollection, if the name is the same as the one specified in the plug-in config file. Although the language resource type was not checked, so this led to errors if the found language resource was not of type term collection.

**[TRANSLATE-1979](https://jira.translate5.net/browse/TRANSLATE-1979): Do not list "changes" of translator in mail send after finish of translation step** <br>
The changed segments will not longer be listed in the notification mails after translation step is finished - since all segments were changed here.


## [5.1.0] - 2021-02-02

### Important Notes:

#### [TRANSLATE-471](https://jira.translate5.net/browse/TRANSLATE-471)
VERY IMPORTANT: The configuration of translate5 is changed fundamentally. 
The installation.ini is cleaned up to the values which are intended to be there: Basic DB, Mailing and Logging configuration.
All other configurations made in the installation.ini are adopted automatically into the database based configuration, now maintainable via the GUI or the translate5 CLI command. A backup of the installation.ini will be made as installation.ini.bak for reference, since comments and out-commented configurations are not overtaken.
For CSV Users: 
For config "runtimeOptions.import.csv.fields.mid" the "value" and the "default" are changed to "id" (default/value was mid). 
For the config "runtimeOptions.import.csv.fields.source" the "value" and "default" are changed to source (default/value was quelle).

#### [TRANSLATE-2362](https://jira.translate5.net/browse/TRANSLATE-2362)
For CSV file importers: the protection of HTML tags in the CSV content is now configurable (tag protection config) and is disabled by default.

#### [TRANSLATE-2354](https://jira.translate5.net/browse/TRANSLATE-2354)
For API Users: ensure that the changed filename has no effect on your api usage. The URL for downloading remains the same.

#### [TRANSLATE-2311](https://jira.translate5.net/browse/TRANSLATE-2311)
Important for users which are using an own task administration: test if the integration works, if not the samesite cookie config in application.ini must be removed and this issue reopened!

#### [TRANSLATE-929](https://jira.translate5.net/browse/TRANSLATE-929)
The usage of the task template is not supported any more after the release of this issue. Instead the configurations that so far had been supported by the task template now can be made in the system configuration in the GUI and can be customized/overwritten on client level and task-import level.
As fallback a task-config.ini file can be placed in the import package, containing task-configuration in an INI style: config.name = value.


### Added
**[TRANSLATE-2385](https://jira.translate5.net/browse/TRANSLATE-2385): introduce user login statistics** <br>
Now the login usage of the users is tracked in the new Zf_login_log table.

**[TRANSLATE-2374](https://jira.translate5.net/browse/TRANSLATE-2374): Time of deadlines also visible in grid columns and notification mails** <br>
The date-time is now visible in the translate5 interface for date fields(if the time is relevant for this date field), and also in the mail templates.

**[TRANSLATE-2362](https://jira.translate5.net/browse/TRANSLATE-2362): HTML / XML tag protection of tags in any kind of file format** <br>
XLF and CSV files can now contain HTML content (CSV: plain, XLF: encoded), the  HTML tags are protected as internal tags. This must be enabled in the config for the affected tasks.

**[TRANSLATE-471](https://jira.translate5.net/browse/TRANSLATE-471): Overwrite system config by client and task** <br>
Adds possibility to overwrite system configuration on 4 different levels: system, client, task import and task overwrite,


### Changed
**[TRANSLATE-2368](https://jira.translate5.net/browse/TRANSLATE-2368): Add segment matchrate to Xliff 2 export as translate5 namespaced element** <br>
Each segment in the xliff 2 export will have the segment matchrate as translate5 namespace attribute.

**[TRANSLATE-2357](https://jira.translate5.net/browse/TRANSLATE-2357): introduce DeepL config switch "formality"** <br>
The "formality" deepl api flag now is available as task import config.
More about the formality flag:

Sets whether the translated text should lean towards formal or informal language. This feature currently works for all target languages except "EN" (English), "EN-GB" (British English), "EN-US" (American English), "ES" (Spanish), "JA" (Japanese) and "ZH" (Chinese).
Possible options are:
"default" (default)
"more" - for a more formal language
"less" - for a more informal language

**[TRANSLATE-2354](https://jira.translate5.net/browse/TRANSLATE-2354): Add language code to filename of translate5 export zip** <br>
When exporting a task, in the exported zip file name, the task source and target language codes are included.

**[TRANSLATE-1120](https://jira.translate5.net/browse/TRANSLATE-1120): Change default values of several configuration parameters** <br>
The default value in multiple system configurations is changed.

**[TRANSLATE-929](https://jira.translate5.net/browse/TRANSLATE-929): Move old task template values to new system overwrite** <br>
The task template parameters definition moved to system configuration.


### Bugfixes
**[TRANSLATE-2384](https://jira.translate5.net/browse/TRANSLATE-2384): Okapi does not always fill missing targets with source content** <br>
In some use cases only a few segments are translated, and on export via Okapi the not translated segments are filled up by copying the source content to target automatically. This copying was failing for specific segments.

**[TRANSLATE-2382](https://jira.translate5.net/browse/TRANSLATE-2382): ERROR in core.api.filter: E1223 - Illegal field "customerUseAsDefaultIds" requested** <br>
Sometimes it may happen that a filtering for customers used as default in the language resource grid leads to the above error message. This is fixed now.

**[TRANSLATE-2373](https://jira.translate5.net/browse/TRANSLATE-2373): Prevent termtagger usage if source and target language are equal** <br>
FIX: Prevent termtagger hanging when source and target language of a task are identical. Now in these cases the terms are not tagged anymore

**[TRANSLATE-2372](https://jira.translate5.net/browse/TRANSLATE-2372): Whitespace not truncated InstantTranslate text input field** <br>
All newlines, spaces (including non-breaking spaces), and tabs are removed from the beginning and the end of the searched string in instant translate.

**[TRANSLATE-2367](https://jira.translate5.net/browse/TRANSLATE-2367): NoAccessException directly after login** <br>
Opening Translate5 with an URL containing a task to be opened for editing leads to ZfExtended_Models_Entity_NoAccessException exception if the task was already finished or still in state waiting instead of opening the task in read only mode.

**[TRANSLATE-2365](https://jira.translate5.net/browse/TRANSLATE-2365): Help window initial size** <br>
On smaller screens the close button of the help window (and also the "do not show again" checkbox) were not visible.

**[TRANSLATE-2352](https://jira.translate5.net/browse/TRANSLATE-2352): Visual: Repetitions are linked to wrong position in the layout** <br>
FIXED: Problem in Visual Review that segments pointing to multiple occurances in the visual review always jumped to the first occurance when clicking on the segment in the segment grid. Now the current context (position of segment before, scroll-position of review) is taken into account

**[TRANSLATE-2351](https://jira.translate5.net/browse/TRANSLATE-2351): Preserve "private use area" of unicode characters in visual review and ensure connecting segments** <br>
Characters of the Private Use Areas (as used in some symbol fonts e.g.) are now preserved in the Visual Review layout

**[TRANSLATE-2335](https://jira.translate5.net/browse/TRANSLATE-2335): Do not query MT when doing analysis in batch mode without MT pre-translation** <br>
When the MT pre-translation checkbox is not checked in the match analysis overview, and batch query is enabled, all associated MT resources will not be used for batch query.

**[TRANSLATE-2311](https://jira.translate5.net/browse/TRANSLATE-2311): Cookie Security** <br>
Set the authentication cookie according to the latest security recommendations.

**[TRANSLATE-2383](https://jira.translate5.net/browse/TRANSLATE-2383): OpenTM2 workaround to import swiss languages** <br>
Since OpenTM2 is not capable of importing sub languages we have to provide fixes on demand. Here de-CH, it-CH and fr-CH are fixed. 


## [5.0.15] - 2020-12-21

### Important Notes:
#### [TRANSLATE-2336](https://jira.translate5.net/browse/TRANSLATE-2336)
Now language resources of the same customer and with a sub-language (de-de, de-at) are also added automatically to tasks using only the base language (de).
 


### Added
**[TRANSLATE-2249](https://jira.translate5.net/browse/TRANSLATE-2249): Length restriction for sdlxliff files** <br>
SDLXLIFF specific length restrictions are now read out and used for internal processing.


### Changed
**[TRANSLATE-2343](https://jira.translate5.net/browse/TRANSLATE-2343): Enhance links from default skin to www.translate5.net** <br>
Change links from default skin to www.translate5.net

**[TRANSLATE-390](https://jira.translate5.net/browse/TRANSLATE-390): Prevent that the same error creates a email on each request to prevent log spam** <br>
Implemented the code base to recognize duplicated errors and prevent sending error mails.


### Bugfixes
**[TRANSLATE-2353](https://jira.translate5.net/browse/TRANSLATE-2353): OpenTM2 strange matching of single tags** <br>
In the communication with OpenTM2 the used tags are modified to improve found matches.

**[TRANSLATE-2346](https://jira.translate5.net/browse/TRANSLATE-2346): Wrong Tag numbering on using language resources** <br>
If a segment containing special characters and is taken over from a language resource, the tag numbering could be messed up. This results then in false positive tag errors.

**[TRANSLATE-2339](https://jira.translate5.net/browse/TRANSLATE-2339): OpenTM2 can not handle  datatype="unknown" in TMX import** <br>
OpenTM2 does not import any segments from a TMX, that has  datatype="unknown" in its header tag, this is fixed by modifying the TMX on upload.

**[TRANSLATE-2338](https://jira.translate5.net/browse/TRANSLATE-2338): Use ph tag in OpenTM2 to represent line-breaks** <br>
In the communication with OpenTM2 line-breaks are converted to ph type="lb" tags, this improves the matchrates for affected segments.

**[TRANSLATE-2336](https://jira.translate5.net/browse/TRANSLATE-2336): Auto association of language resources does not use language fuzzy match** <br>
Now language resources with a sub-language (de-de, de-at) are also added to tasks using only the base language (de). 

**[TRANSLATE-2334](https://jira.translate5.net/browse/TRANSLATE-2334): Pressing ESC while task is uploading results in task stuck in status import** <br>
Escaping from task upload window while uploading is now prevented.

**[TRANSLATE-2332](https://jira.translate5.net/browse/TRANSLATE-2332): Auto user association on task import does not work anymore** <br>
Auto associated users are added now again, either as translators or as revieweres depending on the nature of the task.

**[TRANSLATE-2328](https://jira.translate5.net/browse/TRANSLATE-2328): InstantTranslate: File upload will not work behind a proxy** <br>
InstantTranslate file upload may not work behind a proxy, depending on the network configuration. See config worker.server.

**[TRANSLATE-2294](https://jira.translate5.net/browse/TRANSLATE-2294): Additional tags from language resources are not handled properly** <br>
The tag and whitespace handling of all language resources are unified and fixed, regarding to missing or additional tags.


## [5.0.13] - 2020-11-17

### Important Notes:
#### [TRANSLATE-2312](https://jira.translate5.net/browse/TRANSLATE-2312)
Re-enabled full text search in the target language field of the task creation wizard.

#### [TRANSLATE-2306](https://jira.translate5.net/browse/TRANSLATE-2306)
The button in the editor to leave a task (formerly "Leave task"), which is currently labeled "Continue task later" is renamed to "Back to task list" as agreed in monthly meeting.
 


### Added
**[TRANSLATE-2225](https://jira.translate5.net/browse/TRANSLATE-2225): Import filter for special Excel file format containing texts with special length restriction needs** <br>
A client specific import filter for a data in a client specific excel file format.


### Changed
**[TRANSLATE-2296](https://jira.translate5.net/browse/TRANSLATE-2296): Improve Globalese integration to work with project feature** <br>
Fix Globalese integration with latest translate5.


### Bugfixes
**[TRANSLATE-2313](https://jira.translate5.net/browse/TRANSLATE-2313): InstantTranslate: new users sometimes can not use InstantTranslate** <br>
New users are sometimes not able to use instanttranslate. That depends on the showSubLanguages config and the available languages.

**[TRANSLATE-2312](https://jira.translate5.net/browse/TRANSLATE-2312): Can't use "de" anymore to select a target language** <br>
In project creation target language field type "(de)" and you get no results. Instead typing "Ger" works. The first one is working now again.

**[TRANSLATE-2311](https://jira.translate5.net/browse/TRANSLATE-2311): Cookie Security** <br>
Set the authentication cookie according to the latest security recommendations.

**[TRANSLATE-2308](https://jira.translate5.net/browse/TRANSLATE-2308): Disable webserver directory listing** <br>
The apache directory listing is disabled for security reasons in the .htaccess file.

**[TRANSLATE-2307](https://jira.translate5.net/browse/TRANSLATE-2307): Instanttranslate documents were accessable for other users** <br>
Instanttranslate documents could be accessed from other users by guessing the task id in the URL.

**[TRANSLATE-2306](https://jira.translate5.net/browse/TRANSLATE-2306): Rename "Continue task later" button** <br>
The button in the editor to leave a task (formerly "Leave task"), which is currently labeled "Continue task later" is renamed to "Back to task list" as agreed in monthly meeting.

**[TRANSLATE-2293](https://jira.translate5.net/browse/TRANSLATE-2293): Custom panel is not state full** <br>
The by default disabled custom panel is now also stateful.

**[TRANSLATE-2288](https://jira.translate5.net/browse/TRANSLATE-2288): Reduce translate5.zip size to decrease installation time** <br>
The time needed for an update of translate5 depends also on the package size. The package was blown up in the last time, now the size is reduced again.

**[TRANSLATE-2287](https://jira.translate5.net/browse/TRANSLATE-2287): Styles coming from plugins are added multiple times to the HtmlEditor** <br>
Sometimes the content styles of the HTML Editor are added multiple times, this is fixed.

**[TRANSLATE-2265](https://jira.translate5.net/browse/TRANSLATE-2265): Microsoft translator directory lookup change** <br>
Solves the problem that microsoft translator does not provide results when searching text in instant translate with more then 5 characters.

**[TRANSLATE-2224](https://jira.translate5.net/browse/TRANSLATE-2224): Deleted tags in TrackChanges do not really look deleted** <br>
FIX: Deleted tags in TrackChanges in the HTML-Editor now look deleted as well (decorated with a strike-through)

**[TRANSLATE-2172](https://jira.translate5.net/browse/TRANSLATE-2172): maxNumberOfLines currently only works for pixel-length and not char-length checks** <br>
Enabling line based length check also for length unit character.

**[TRANSLATE-2151](https://jira.translate5.net/browse/TRANSLATE-2151): Visual Editing: If page grows to large (gets blue footer) and had  been zoomed, some visual effects do not work, as they should** <br>
Fixed inconsistencies with the Text-Reflow and especially the page-growth colorization when zooming the visual review. Pages now keep their grown size  when scrolling them out of view & back.

**[TRANSLATE-1034](https://jira.translate5.net/browse/TRANSLATE-1034): uploading file bigger as post_max_size or upload_max_filesize gives no error message, just a empty window** <br>
If uploading a file bigger as post_max_size or upload_max_filesize gives an error message is given now.


## [5.0.12] - 2020-10-21

### Important Notes:
-  


### Changed
**[TRANSLATE-2279](https://jira.translate5.net/browse/TRANSLATE-2279): Integrate git hook checks** <br>
Development: Integrate git hooks to validate source code.


### Bugfixes
**[TRANSLATE-2282](https://jira.translate5.net/browse/TRANSLATE-2282): Mixing XLF id and rid values led to wrong tag numbering** <br>
When in some paired XLF tags the rid was used, and in others the id to pair the tags, this could lead to duplicated tag numbers.

**[TRANSLATE-2280](https://jira.translate5.net/browse/TRANSLATE-2280): OpenTM2 is not reachable anymore if TMPrefix configuration is empty** <br>
OpenTM2 installations were not reachable anymore from the application if the tmprefix was not configured. Empty tmprefixes are valid again.

**[TRANSLATE-2278](https://jira.translate5.net/browse/TRANSLATE-2278): Check if the searched text is valid for segmentation** <br>
Text segmentation and text segmentation search in instant-translate only will be done only when for the current search TM is available or risk-predictor (ModelFront) is enabled.

**[TRANSLATE-2277](https://jira.translate5.net/browse/TRANSLATE-2277): UserConfig value does not respect config data type** <br>
The UserConfig values did not respect the underlying configs data type, therefore the preferences of the repetition editor were not loaded correctly and the repetition editor did not come up.

**[TRANSLATE-2265](https://jira.translate5.net/browse/TRANSLATE-2265): Microsoft translator directory lookup change** <br>
Solves the problem that microsoft translator does not provide results when searching text in instant translate with more then 5 characters.

**[TRANSLATE-2264](https://jira.translate5.net/browse/TRANSLATE-2264): Relative links for instant-translate file download** <br>
Fixed file file download link in instant translate when the user is accessing translate5 from different domain.

**[TRANSLATE-2263](https://jira.translate5.net/browse/TRANSLATE-2263): Do not use ExtJS debug anymore** <br>
Instead of using the debug version of ExtJS now the normal one is used. This reduces the initial load from 10 to 2MB.

**[TRANSLATE-2262](https://jira.translate5.net/browse/TRANSLATE-2262): Remove sensitive data of API endpoint task/userlist** <br>
The userlst needed for filtering in the task management exposes the encrypted password.

**[TRANSLATE-2261](https://jira.translate5.net/browse/TRANSLATE-2261): Improve terminology import performance** <br>
The import performance of large terminology was really slow, by adding some databases indexes the imported was boosted. 

**[TRANSLATE-2260](https://jira.translate5.net/browse/TRANSLATE-2260): Visual Review: Normalizing whitespace when comparing segments for content-align / pivot-language** <br>
Whitespace will now be normalized when aligned visuals in the visual review or pivot languages are validated against the segments 

**[TRANSLATE-2252](https://jira.translate5.net/browse/TRANSLATE-2252): Reapply tooltip over processing status column** <br>
The tool-tips were changed accidentally and are restored now.

**[TRANSLATE-2251](https://jira.translate5.net/browse/TRANSLATE-2251): Reapply "Red bubble" to changed segments in left side layout of split screen** <br>
The red bubble representing edited segments will now also show in the left (unedited) frame of the split-view of the visual review

**[TRANSLATE-2250](https://jira.translate5.net/browse/TRANSLATE-2250): Also allow uploading HTML for VisualReview** <br>
Since it is possible to put HTML files as layout source in the visual folder of the zip import package, selecting an HTML file in the GUI should be allowed, too.

**[TRANSLATE-2245](https://jira.translate5.net/browse/TRANSLATE-2245): Switch analysis to batch mode, where language resources support it** <br>
Sending multiple segment per request when match analysis and pre-translation is running now can be configured in (default enabled): runtimeOptions.plugins.MatchAnalysis.enableBatchQuery; Currently this is supported by the following language resources: Nectm, PangeaMt, Microsoft, Google, DeepL

**[TRANSLATE-2220](https://jira.translate5.net/browse/TRANSLATE-2220): XML/XSLT import for visual review: Filenames may not be suitable for OKAPI processing** <br>
FIX: Any filenames e.g. like "File (Kopie)" now can be processed, either as aligned XML/XSLT file or with a direct XML/XSL import 


## [5.0.11] - 2020-10-14

### Important Notes:
#### [TRANSLATE-2045](https://jira.translate5.net/browse/TRANSLATE-2045)
- This update modifies the whole data of the database! 
Therefore a back up of the database directly before the update is mandatory!
- On larger installations this update may need some time (for example for 2.5 million segments in 700 tasks the script needed about 15 minutes)
- The database script requires user with ALTER privilege on the database - which should be the case if installed translate5 as described in the installation guide.
- In the case of errors collect them and send them to us and restore your backup. 
- In the issue description is a manual guide for the migration
 


### Changed
[TRANSLATE-2246](https://jira.translate5.net/browse/TRANSLATE-2246): Move the Ip based exception and the extended user model into the same named Plugin<br>
Some code refactoring.


### Bugfixes
[TRANSLATE-2259](https://jira.translate5.net/browse/TRANSLATE-2259): Inconsistent workflow may lead in TaskUserAssoc Entity Not Found error when saving a segment.<br>
The PM is allowed to set the Job associations as they want it. This may lead to an inconsistent workflow. One error when editing segments in an inconsistent workflow is fixed now.

[TRANSLATE-2258](https://jira.translate5.net/browse/TRANSLATE-2258): Fix error E1161 "The job can not be modified due editing by a user" so that it is not triggered by viewing only users.<br>
The above mentioned error is now only triggered if the user has opened the task for editing, before also a readonly opened task was triggering that error.

[TRANSLATE-2247](https://jira.translate5.net/browse/TRANSLATE-2247): New installations save wrong mysql executable path (for installer and updater)<br>
Fix a bug preventing new installations to be usable.

[TRANSLATE-2045](https://jira.translate5.net/browse/TRANSLATE-2045): Use utf8mb4 charset for DB<br>
Change all utf8 fields to the mysql datatype utf8mb4. 


## [5.0.10] - 2020-10-06

### Important Notes:

### Added
[TRANSLATE-2160](https://jira.translate5.net/browse/TRANSLATE-2160): IP-based Authentication, that creates temporary users
For the roles "InstantTranslate" and "Term search" it is now possible to configure IP addresses in translate5s configuration. Users coming from these IPs will then be logged in automatically with a temporary user. All uploaded data and the temporary user will automatically be deleted, when the session expires.

### Changed
[TRANSLATE-2244](https://jira.translate5.net/browse/TRANSLATE-2244): Embed translate5 guide video in help window<br>
Embed the translate5 guide videos as iframe in the help window. The videos are either in german or english, they are chosen automatically depending on the GUI interface. A list of links to jump to specific parrs of the videos are provided.

[TRANSLATE-2214](https://jira.translate5.net/browse/TRANSLATE-2214): Change SSO Login Button Position<br>
The SSO Login Button is now placed right of the login button instead between the login input field and the submit button.

[TRANSLATE-1237](https://jira.translate5.net/browse/TRANSLATE-1237): Exported xliff 2.1 is not valid<br>
The XLF 2.1 output is now valid (validated against https://okapi-lynx.appspot.com/validation).


### Bugfixes
[TRANSLATE-2243](https://jira.translate5.net/browse/TRANSLATE-2243): Task properties panel stays enabled without selected task<br>
Sometimes the task properties panel was enabled even when there is no task selected in the project tasks grid.

[TRANSLATE-2242](https://jira.translate5.net/browse/TRANSLATE-2242): Source text translation in matches and concordance search grid<br>
Change the German translation for matches and concordance search grid source column from: Quelltext to Ausgangstext.

[TRANSLATE-2240](https://jira.translate5.net/browse/TRANSLATE-2240): PDF in InstantTranslate<br>
Translating a PDF file with InstantTranslate document upload leads to a file with 0 bytes and file extension .pdf instead a TXT file named .pdf.txt. (like Okapi is producing it).

[TRANSLATE-2239](https://jira.translate5.net/browse/TRANSLATE-2239): Installer is broken due zend library invocation change<br>
The installer is broken since the the zend libraries were moved and integrated with the composer auto loader. Internally a class_exist is used which now returns always true which is wrong for the installation.

[TRANSLATE-2237](https://jira.translate5.net/browse/TRANSLATE-2237): Auto state translations<br>
Update some of the auto state translations (see image attached)

[TRANSLATE-2236](https://jira.translate5.net/browse/TRANSLATE-2236): Change quality and state flags default values<br>
Update the default value of the runtimeOptions.segments.stateFlags and runtimeOptions.segments.qualityFlags to more usable demo values.

[TRANSLATE-2235](https://jira.translate5.net/browse/TRANSLATE-2235): Not all segmentation rules (SRX rules) in okapi bconf acutally are triggered<br>
The reason seems to be, that all segment break="no" rules of a language need to be above all break="yes" rules, even if the break="yes" rules do not interfere with the break="no" rules.

[TRANSLATE-2234](https://jira.translate5.net/browse/TRANSLATE-2234): Error on global customers filter<br>
-

[TRANSLATE-2233](https://jira.translate5.net/browse/TRANSLATE-2233): Remove autoAssociateTaskPm workflow action<br>
Remove the autoAssociateTaskPm workflow functionality from the workflow action configuration and from the source code too.

[TRANSLATE-2232](https://jira.translate5.net/browse/TRANSLATE-2232): Action button "Associated tasks" is visible for non TM resources<br>
The action button for re-importing segments to tm in the language resource overview grid is visible for no tm resources (ex: the button is visible for mt resources). The button only should be visible for TM resources.

[TRANSLATE-2218](https://jira.translate5.net/browse/TRANSLATE-2218): Trying to edit a segment with disabled editable content columns lead to JS error<br>
Trying to edit a segment when all editable columns are hidden, was leading to a JS error.

[TRANSLATE-2173](https://jira.translate5.net/browse/TRANSLATE-2173): Language resources without valid configuration should be shown with brackets in "Add" dialogue<br>
Available but not configured LanguageResources are shown in the selection list in brackets.

[TRANSLATE-2075](https://jira.translate5.net/browse/TRANSLATE-2075): Fuzzy-Selection of language resources does not work as it should<br>
When working with language resources the mapping between the languages of the language resource and the languages in translate5 was improved, especially in matching sub-languages. For Details see the issue.

[TRANSLATE-2041](https://jira.translate5.net/browse/TRANSLATE-2041): Tag IDs of created XLF 2 are invalid for importing in other CAT tools<br>
The XLF 2.1 output is now valid (validated against https://okapi-lynx.appspot.com/validation).

[TRANSLATE-2011](https://jira.translate5.net/browse/TRANSLATE-2011): translate 2 standard term attributes for TermPortal<br>
Added the missing term-attribute translations.


## [5.0.9] - 2020-09-16

### Important Notes:
 ADD MANUALLY Infos from Jiras 'Important release notes:' here


### Added
[TRANSLATE-1050](https://jira.translate5.net/browse/TRANSLATE-1050): Save user customization of editor<br>
The user may now change the visible columns and column positions and widths of the segment grid. This customizations are restored on next login.

[TRANSLATE-2071](https://jira.translate5.net/browse/TRANSLATE-2071): VisualReview: XML with "What you see is what you get" via XSL transformation<br>
A XML with a XSLT can be imported into translate5. The XML is then converted into viewable content in VisualReview.

[TRANSLATE-2111](https://jira.translate5.net/browse/TRANSLATE-2111): Make pop-up about "Reference files available" and "Do you really want to finish" pop-up configurable<br>
For both pop ups it is now configurable if they should be used and shown in the application.

[TRANSLATE-1793](https://jira.translate5.net/browse/TRANSLATE-1793): search and replace: keep last search field or preset by workflow step.<br>
The last searched field and content is saved and remains in the search window when it was closed.


### Changed
[TRANSLATE-1617](https://jira.translate5.net/browse/TRANSLATE-1617): Renaming of buttons on leaving a task<br>
The label of the leave Button was changed.

[TRANSLATE-2180](https://jira.translate5.net/browse/TRANSLATE-2180): Enhance displayed text for length restrictions in the editor<br>
The display text of the segment length restriction was changed.

[TRANSLATE-2186](https://jira.translate5.net/browse/TRANSLATE-2186): Implement close window button for editor only usage<br>
To show that Button set runtimeOptions.editor.toolbar.hideCloseButton to 0. This button can only be used if translate5 was opened via JS window.open call.

[TRANSLATE-2193](https://jira.translate5.net/browse/TRANSLATE-2193): Remove "log out" button in editor<br>
The user has first to leave the task before he can log out.


### Bugfixes
[TRANSLATE-630](https://jira.translate5.net/browse/TRANSLATE-630): Enhance, when text filters of columns are send<br>
When using a textfilter in a grid in the frontend, the user has to type very fast since the filters were sent really fast to the server. This is changed now.

[TRANSLATE-1877](https://jira.translate5.net/browse/TRANSLATE-1877): Missing additional content and filename of affected file in E1069 error message<br>
Error E1069 shows now also the filename and the affected characters.

[TRANSLATE-2010](https://jira.translate5.net/browse/TRANSLATE-2010): Change tooltip of tasks locked because of excel export<br>
The content of the tooltip was improved.

[TRANSLATE-2014](https://jira.translate5.net/browse/TRANSLATE-2014): Enhance "No results found" message in InstantTranslate<br>
Enhance "No results found" message in InstantTranslate

[TRANSLATE-2156](https://jira.translate5.net/browse/TRANSLATE-2156): Remove "Choose automatically" option from drop-down, that chooses source or target for connecting the layout with<br>
Since this was confusing users the option was removed and source is the new default

[TRANSLATE-2195](https://jira.translate5.net/browse/TRANSLATE-2195): InstantTranslate filepretranslation API has a wrong parameter name<br>
The parameter was 0 instead as documented in confluence.

[TRANSLATE-2215](https://jira.translate5.net/browse/TRANSLATE-2215): VisualReview JS Error: me.down(...) is null<br>
Error happend in conjunction with the usage of the action buttons in Visual Review.

[TRANSLATE-1031](https://jira.translate5.net/browse/TRANSLATE-1031): Currently edited column in row editor is not aligned right<br>
When scrolling horizontally in the segment grid, this could lead to positioning problems of the segment editor.



## [5.0.8] - 2020-09-07

### Important Notes:
#### TRANSLATE-2177: Commandline Interface to maintain translate5
For the usage of the pre-released CLI tool for maintaining translate5 see: 
https://confluence.translate5.net/display/CON/CLI+Maintenance+Command
#### TRANSLATE-2184: User info endpoint is unreachable
With this improvement new openid config is introduced : runtimeOptions.openid.requestUserInfo
If this config is active (by default active), the user info endpoint will be requested for additional user information. In some authentication providers, this request is not required at all, since all needed user information can be fetched from the claims. 




#### TRANSLATE-2053: Deadline by hour and not only by day
This feature requires an activated periodical cron. For activation see: https://confluence.translate5.net/display/CON/Install+translate5+and+direct+dependencies#Installtranslate5anddirectdependencies-cronjobsConfigureCronjobs/taskscheduler
#### TRANSLATE-2025: Change default for runtimeOptions.segments.userCanIgnoreTagValidation to 0
The system setting that allows users to ignore tag validation has been set to "do not allow".
If you need users to be allowed to ignore the tag validation, you need to switch this on again.
To switch it on again, call in the translate5 installation folder:
./translate5.sh config runtimeOptions.segments.userCanIgnoreTagValidation 1

### Added
[TRANSLATE-1134](https://jira.translate5.net/browse/TRANSLATE-1134): Jump to last edited/active segment<br>
The last edited/active segment is selected again on reopening a task.

[TRANSLATE-2111](https://jira.translate5.net/browse/TRANSLATE-2111): Make pop-up about "Reference files available" and "Do you really want to finish" pop-up configurable<br>
Make pop-up abaout "Reference files available" and "Do you really want to finish" pop-up configurable

[TRANSLATE-2125](https://jira.translate5.net/browse/TRANSLATE-2125): Split screen for Visual Editing (sponsored by Transline)<br>
In Visual Editing the original and the modified is shown in two beneath windows.


### Changed
[TRANSLATE-2113](https://jira.translate5.net/browse/TRANSLATE-2113): Check if translate5 runs with latest MariaDB and MySQL versions<br>
It was verified that translate5 can be installed and run with latest MariaDB and MySQL versions.

[TRANSLATE-2122](https://jira.translate5.net/browse/TRANSLATE-2122): Unify naming of InstantTranslate and TermPortal everywhere<br>
Unify naming of InstantTranslate and TermPortal everywhere

[TRANSLATE-2175](https://jira.translate5.net/browse/TRANSLATE-2175): Implement maintenance command to delete orphaned data directories<br>
With the brand new ./translate5.sh CLI command several maintenance tasks can be performed. See https://confluence.translate5.net/display/CON/CLI+Maintenance+Command

[TRANSLATE-2189](https://jira.translate5.net/browse/TRANSLATE-2189): Ignore segments with tags only in SDLXLIFF import if enabled<br>
SDLXLIFF Import: If a segment contains only tags it is ignored from import. This is the default behaviour in native XLF import.

[TRANSLATE-2025](https://jira.translate5.net/browse/TRANSLATE-2025): Change default for runtimeOptions.segments.userCanIgnoreTagValidation to 0<br>
Tag errors can now not ignored anymore on saving a segment. 

[TRANSLATE-2163](https://jira.translate5.net/browse/TRANSLATE-2163): Enhance documentation of Across termExport for translate5s termImport Plug-in<br>
Enhance documentation of Across termExport for translate5s termImport Plug-in

[TRANSLATE-2165](https://jira.translate5.net/browse/TRANSLATE-2165): Make language resource timeout for PangeaMT configurable<br>
Make language resource timeout for PangeaMT configurable

[TRANSLATE-2179](https://jira.translate5.net/browse/TRANSLATE-2179): Support of PHP 7.4 for translate5<br>
Support of PHP 7.4 for translate5

[TRANSLATE-2182](https://jira.translate5.net/browse/TRANSLATE-2182): Change default colors for Matchrate Colorization in the VisualReview<br>
Change default colors for Matchrate Colorization in the VisualReview

[TRANSLATE-2184](https://jira.translate5.net/browse/TRANSLATE-2184): OpenID Authentication: User info endpoint is unreachable<br>
This is fixed.

[TRANSLATE-2192](https://jira.translate5.net/browse/TRANSLATE-2192): Move "leave task" button in simple mode to the upper right corner of the layout area<br>
Move "leave task" button in simple mode to the upper right corner of the layout area

[TRANSLATE-2199](https://jira.translate5.net/browse/TRANSLATE-2199): Support more regular expressions in segment search<br>
Support all regular expressions in segment search, that are possible based on MySQL 8 or MariaDB 10.2.3


### Bugfixes
[TRANSLATE-2002](https://jira.translate5.net/browse/TRANSLATE-2002): Translated PDF files should be named xyz.pdf.txt in the export package<br>
Okapi may return translated PDF files only as txt files, so the file should be named .txt instead .pdf.

[TRANSLATE-2049](https://jira.translate5.net/browse/TRANSLATE-2049): ERROR in core: E9999 - Action does not exist and was not trapped in __call()<br>
Sometimes the above error occurred, this is fixed now.

[TRANSLATE-2062](https://jira.translate5.net/browse/TRANSLATE-2062): Support html fragments as import files without changing the structure<br>
This feature was erroneously disabled by a bconf change which is revoked right now.

[TRANSLATE-2149](https://jira.translate5.net/browse/TRANSLATE-2149): Xliff import deletes part of segment and a tag<br>
In seldom circumstances XLF content was deleted on import.

[TRANSLATE-2157](https://jira.translate5.net/browse/TRANSLATE-2157): Company name in deadline reminder footer<br>
The company name was added in the deadline reminder footer e-mail.

[TRANSLATE-2162](https://jira.translate5.net/browse/TRANSLATE-2162): Task can not be accessed after open randomly<br>
It happend randomly, that a user was not able to access a task after opening it. The error message was: You are not authorized to access the requested data. This is fixed.

[TRANSLATE-2166](https://jira.translate5.net/browse/TRANSLATE-2166): Add help page for project and preferences overview<br>
Add help page for project and preferences overview

[TRANSLATE-2167](https://jira.translate5.net/browse/TRANSLATE-2167): Save filename with a save request to NEC-TM<br>
A filenames is needed for later TMX export, so one filename is generated and saved to NEC-TM.

[TRANSLATE-2176](https://jira.translate5.net/browse/TRANSLATE-2176): remove not race condition aware method in term import<br>
A method in the term import was not thread safe.




[TRANSLATE-2187](https://jira.translate5.net/browse/TRANSLATE-2187): Bad performance on loading terms in segment meta panel<br>
Bad performance on loading terms in segment meta panel

[TRANSLATE-2188](https://jira.translate5.net/browse/TRANSLATE-2188): Text in layout of xsl-generated html gets doubled<br>
Text in layout of xsl-generated html gets doubled

[TRANSLATE-2190](https://jira.translate5.net/browse/TRANSLATE-2190): PHP ERROR in core: E9999 - Cannot refresh row as parent is missing - fixed in DbDeadLockHandling context<br>
In DbDeadLockHandling it may happen that on redoing the request a needed row is gone, this is no problem so far, so this error is ignored in that case.

[TRANSLATE-2191](https://jira.translate5.net/browse/TRANSLATE-2191): Session Problem: Uncaught Zend_Session_Exception: Zend_Session::start()<br>
Fixed this PHP error.

[TRANSLATE-2194](https://jira.translate5.net/browse/TRANSLATE-2194): NEC-TM not usable in InstantTranslate<br>
NEC-TM not usable in InstantTranslate

[TRANSLATE-2198](https://jira.translate5.net/browse/TRANSLATE-2198): Correct spelling of "Ressource(n)" in German<br>
Correct spelling of "Ressource(n)" in German

[TRANSLATE-2210](https://jira.translate5.net/browse/TRANSLATE-2210): If a task is left, it is not focused in the project overview<br>
This is fixed now




## [5.0.7] - 2020-08-05

### Added

TRANSLATE-2069: Show task-id and segment-id in URL and enable to access a task via URL (sponsored by Supertext)
A user is now able to send an URL that points to a certain segment of an opened task to another user and he will be able to automatically open the segment and scroll to the task alone via entering the URL (provided he has access rights to the task). This works also, if the user still has to log in and also if login works via OpenID Connect.

### Changed

TRANSLATE-2150: Disable default enabled workflow action finishOverduedTaskUserAssoc
Disable default enabled workflow action finishOverduedTaskUserAssoc

TRANSLATE-2159: Update Third-Party-Library Horde Text Diff
Include the up2date version of the used diff library

### Bugfixes


Again further major improvments of the layout for the „What you see is what you get“ feature compared to version 5.0.6

TRANSLATE-2148: Load module plugins only
A fix in the architecture of translate5

TRANSLATE-2153: In some cases translate5 deletes spaces between segments
This refers to the visual layout representation of segments (not the actual translation)

TRANSLATE-2155: Visual HTML fails on import for multi-target-lang project
Creating a mulit-lang project failed, when fetching the layout via URL

TRANSLATE-2158: Reflect special whitespace characters in the layout
Entering linebreak, non-breaking-space and tabs in the segment effects now „What you see is what you get“ the layout

## [5.0.6] - 2020-07-23

### Changed

TRANSLATE-2139: Pre-translation exceptions
The error handling for integrated language resources has been improved

### Bugfixes

TRANSLATE-2117: LanguageResources: update & query segments with tags
For PangeaMT and NEC-TM the usage of internal tags was provided / fixed and a general mechanism for language resources for this issue introduced

TRANSLATE-2127: Xliff files with file extension xml are passed to okapi instead of translate5s xliff parser
XML files that acutally contain XLIFF had been passed to Okapi instead of the translate5 xliff parser, if they startet with a BOM (Byte order mark)

TRANSLATE-2138: Visual via URL does not work in certain cases
In some cases passing the layout via URL did not work

TRANSLATE-2142: Missing property definition
A small fix

TRANSLATE-2143: Problems Live-Editing: Shortened segments, insufficient whitespace
Major enhancements in the „What you see is what you get“ feature regarding whitespace handling and layout issues

TRANSLATE-2144: Several problems with copy and paste content into an edited segment

TRANSLATE-2146: Exclude materialized view check in segments total count
A small fix

## [5.0.5] - 2020-07-13

### Added

[TRANSLATE-2137: Translate files with InstantTranslate: Enable it to turn the feature of via configuration

### Bugfixes

TRANSLATE-2035: Add extra column to languageresource log table

TRANSLATE-2047: Errormessages on DB Update V 3.4.1

TRANSLATE-2120: Add missing DB constraint to Zf_configuration table

TRANSLATE-2129: Look for and solve open Javascript bugs (theRootCause)

TRANSLATE-2131: APPLICATON_PATH under Windows contains slash

TRANSLATE-2132: Kpi buttons are visible for editor only users

TRANSLATE-2134: Remove document properties for MS Office and LibreOffice formats of default okapi bconf

## [5.0.4] - 2020-07-06

### Added

TRANSLATE-2016: Align visual jobs with sdlxliff for review purposes

### Changed

TRANSLATE-2128: Add capabilities to disable the "What you see is what you get" via config-option

### Bugfixes

TRANSLATE-2074: Login: Syntax error or access violation (depending on role)

TRANSLATE-2114: Missing session leads to Javascript-Error

TRANSLATE-2123: Don't use zend cache for materialized view table check

## [5.0.3] - 2020-06-30

### Added

TRANSLATE-1774: Integrate NEC-TM with translate5 as LanguageResource
Integrated NEC-TM with translate5 as Language-Resource

TRANSLATE-2052: Assign different segments of same task to different users
Added capabilities to assign different segments of the same task to different users

### Bugfixes

TRANSLATE-2094: Set finish date for all reviewers
Removed workflow action „setReviewersFinishDate“

TRANSLATE-2096: Use FontAwesome5 icons in translate5
Use FontAwesome5 for all icons in translate5

TRANSLATE-2097: Minimum characters requirement for client name in clients form
Minimum characters requirement for client name in clients form is now 1

TRANSLATE-2101: Disable automated translation xliff creation from notFoundTranslation xliff in production instances
Disable automated creation of a xliff-file from notFoundTranslation xliff in production instances

TRANSLATE-2102: Comma in PDF filename leads to failing visual import
VisualTranslation: Commas in PDF filenames (formerly leading to failing imports) are now automatically corrected

TRANSLATE-2104: KPI button does not work
The KPI Button works as expected now

TRANSLATE-2105: Serverside check for pixel-based length check fails on multiple lines
The serverside check for the pixel-based length check works as expected with multiple lines now

TRANSLATE-2106: Remove white spaces from user login and password
Whitespace and blanks from user login and password in the login form are automatically removed

TRANSLATE-2109: Remove string length restriction flag
Remove string length restriction configuration option

TRANSLATE-2121: filename issues with tmx import and export from and to NEC-TM
Fixed issues with filenames on NEC-TM tmx export and import

## [5.0.2] - 2020-06-19

### Added

TRANSLATE-1900: Pixel length check: Handle characters with unkown pixel length
Pixel length check: Handle characters with unkown pixel length

TRANSLATE-2054: Integrate PangeaMT with translate5
Integrate PangeaMT as new machine translation language resource.

TRANSLATE-2092: Import specific DisplayText XML
Import specific DisplayText XML

TRANSLATE-2071: XML mit "What you see is what you get" via XSL transformation
An imported XML may contains a link to an XSL stylesheet. If this link exists (as a file or valid URL) the Source for the VisualTranslation is generated from the XSL processing of the XML

### Changed

TRANSLATE-2070: In XLF Import: Move also bx,ex and it tags out of the segment (sponsored by Supertext)
Move paired tags out of the segment, where the corresponding tag belongs to another segment

### Bugfixes

TRANSLATE-2091: Prevent hanging imports when starting maintenance mode
Starting an improt while a maintenance is scheduled could lead to hanging import workers. Now workers don't start when a maintenance is scheduled.

## [5.0.1] - 2020-06-17

### Added

TRANSLATE-1900: Pixel length check: Handle characters with unkown pixel length
Pixel length check: Handle characters with unkown pixel length

TRANSLATE-2054: Integrate PangeaMT with translate5
Integrate PangeaMT as new machine translation language resource.

TRANSLATE-2092: Import specific DisplayText XML
Import specific DisplayText XML

### Changed

TRANSLATE-2070: In XLF Import: Move also bx,ex and it tags out of the segment (sponsored by Supertext)
Move paired tags out of the segment, where the corresponding tag belongs to another segment

### Bugfixes

TRANSLATE-2091: Prevent hanging imports when starting maintenance mode
Starting an improt while a maintenance is scheduled could lead to hanging import workers. Now workers don't start when a maintenance is scheduled.

## [5.0.0] - 2020-06-04

### Added

TRANSLATE-1610: Bundle tasks to projects
Several tasks with same content and same source language can now be bundled to projects. A completely new project overview was created therefore.

TRANSLATE-1901: Support lines in pixel-based length check
If configured the width of each new-line in target content is calculated and checked separately.




TRANSLATE-2086: Integrate ModelFront (MT risk prediction)
ModelFront risk prediction for MT matches is integrated.

TRANSLATE-2087: VisualTranslation: Highlight pre-translated segments of bad quality / missing translations
Highlight pre-translated segments of bad quality / missing translations in visual translation 

TRANSLATE-1929: VisualTranslation: HTML files can import directly
HTML files can be used directly as import file in VisualTranslation

### Changed

TRANSLATE-2072: move character pixel definition from customer to file level
The definition of character pixel widths is move from customer to file level

TRANSLATE-2084: Disable possiblity to delete tags by default
The possibility to save a segment with tag errors and ignore the warn message is disabled now. This can be re-enabled as described in https://jira.translate5.net/browse/TRANSLATE-2084. Whitespace tags can still be deleted. 

TRANSLATE-2085: InstantTranslate: handling of single segments with dot
Translating one sentence with a trailing dot was recognized as multiple sentences instead only one.

## [3.4.4] - 2020-05-27

### Changed

TRANSLATE-2043: Use Composer to manage all the PHP dependencies in development
All PHP third party code libraries are now delivered as one third-party package. In development composer is used now to manage all the PHP dependencies.

### Bugfixes

TRANSLATE-2082: Missing surrounding tags on export of translation tags
For better usability surrounding tags of a segment are not imported. In translation task this tags are not added anymore on export. For review tasks everything was working.

## [3.4.3] - 2020-05-11

### Added

TRANSLATE-1661: MatchAnalysis: GroupShare TMs support now also count of internal fuzzies
The GroupShare connector is now able to support the count of internal fuzzies

### Bugfixes

TRANSLATE-2062: Support html fragments as import files without changing the structure
The Okapi import filter was changed, so that also HTML fragments (instead only valid HTML documents) can be imported

## [3.4.2] - 2020-05-07

### Added

TRANSLATE-1999: Optional custom content can be displayed in the file area of the editor
See configuration runtimeOptions.editor.customPanel.url and runtimeOptions.editor.customPanel.title

TRANSLATE-2028: Change how help window urls are defined in Zf_configuration
See https://confluence.translate5.net/display/CON/Database+based+configuration

TRANSLATE-2039: InstantTranslate: Translate text area segmented against TM and MT and Terminology
InstantTranslate can deal now with multiple sentences

TRANSLATE-2048: Provide segment auto-state summary via API
A segment auto-state summary is now provided via API

### Changed

TRANSLATE-2044: Change Edge browser support version
Minimum Edge Version is now: Version 80.0.361.50: 11. Februar or higher

TRANSLATE-2042: Introduce a tab panel used for the administrative main components
The administration main menu was improved

TRANSLATE-1926: Add LanguageResources: show all services that translate5 can handle
On adding LanguageResources also the not configured resources are shown (disabled, but the user knows now that it does exist)

TRANSLATE-2031: NEC-TM: Categeries are mandatory
On the creation and usage of NEC-TM categeries are now mandatory

### Bugfixes

TRANSLATE-1769: Fuzzy-Matching of languages in TermTagging does not work, when a TermCollection is added after task import
If choosing a language with out a sublanguage in translate5 (just "de" for example) the termtagger should also tag terms in the language de_DE. This was not working anymore.

TRANSLATE-2024: InstantTranslate file translation: Segments stay empty, if no translation is provided
If for a segment no translation could be find, the source text remains.

TRANSLATE-2029: NEC-TM Error in GUI: Save category assocs
A JS error occured on saving NEC-TMs

TRANSLATE-2030: Garbage Collector produces DB DeadLocks due wrong timezone configuration
The problem was fixed internally, although it should be ensured, that the DB and PHP run in the same timezone.

TRANSLATE-2033: JS error when leaving the application
The JS error "Sync XHR not allowed in page dismissal" was solved

TRANSLATE-2034: In Chinese languages some ^h characters are added which prevents export then due invalid XML 
The characters are masked now as special character, which prevents the XML getting scrambled.

TRANSLATE-2036: Handle empty response from the spell check
The Editor may handle empty spell check results now

TRANSLATE-2037: VisualReview: Leaving a task leads to an error in Microsoft Edge
Is fixed now, was reproduced on Microsoft Edge: 44.18362.449.0

TRANSLATE-2050: Change Language Resource API so that it is understandable
Especially the handling of the associated clients and the default clients was improved

TRANSLATE-2051: TaskGrid advanced datefilter is not working
Especially the date at was not working

TRANSLATE-2055: Switch okapi import to tags, that show tag markup to translators
Instead of g and x tags Okapi produces know ph, it, bpt and ept tags, which in the end shows the real tag content to the user in the Editor.

TRANSLATE-2056: Finished task can not be opened readonly
Tasks finished in the workflow could not be opened anymore read-only by the finishing user

TRANSLATE-2057: Disable term tagging in read only segments
This can be changed in the configuration, so that terms of non editable segments can be tagged if needed

TRANSLATE-2059: Relais import fails with DB error message
This is fixed now.

TRANSLATE-2023: InstantTranslate - Filetranslation: Remove associations to LanguageResources after translation
On using the file translation in InstantTranslate some automatically used language resources are now removed again

## [3.4.1] - 2020-04-08

### Added

TRANSLATE-1997: Show help window automatically and remember "seen" click
If configured the window pops up automatically and saves the "have seen" info

TRANSLATE-2001: Support MemoQ comments for im- and export
Added comment support to the MemoQ im- and export

### Changed

TRANSLATE-2007: LanguageResources that cannot be used: Improve error handling
Improved the error handling if a chosen language-resource is not available.

### Bugfixes

TRANSLATE-2022: Prevent huge segments to be send to the termTagger
Huge Segments (configurable, default more then 150 words) are not send to the TermTagger anymore due performance reasons.

TRANSLATE-1753: Import Archive for single uploads misses files and can not be reimported
In the import archive for single uploads some files were missing, so that the task could not be reimported with the clone button.

TRANSLATE-2018: mysql error when date field as default value has CURRENT_TIMESTAMP
The problem is solved in translate5 by adding the current timestamp there

TRANSLATE-2008: Improve TermTagger usage when TermTagger is not reachable
The TermTagger is not reachable in the time when it is tagging terms. So if the segments are bigger this leads to timeout messages when trying to connect to the termtagger.

TRANSLATE-2004: send import summary mail to pm on import errors
Sends a summary of import errors and warnings to the PM, by default only if the PM did not start the import but via API. Can be overriden by setting always to true in the workflow notification configuration.

TRANSLATE-1977: User can not be assigned to 2 different workflow roles of the same task
A user can not added multiple times in different roles to a task. For example: first as translator and additionaly as second reviewer.

TRANSLATE-1998: Not able to edit segment in editor, segment locked
This was an error in the multi user backend

TRANSLATE-2013: Not replaced relaisLanguageTranslated in task association e-mail
A text fragment was missing in the task association e-mail

TRANSLATE-2012: MessageBus is not reacting to requests
The MessageBus-server was hanging in an endless loop in some circumstances.

TRANSLATE-2003: Remove criticical data from error mails
Some critical data is removed automatically from log e-mails.

TRANSLATE-2005: "Display tracked changes" only when TrackChanges are active for a task
The button to toggle TrackChanges is disabled if TrackChanges are not available due workflow reasons

## [3.4.0] - 2020-03-04

### VERY IMPORTANT NOTES for API users (due TRANSLATE-1455):

*   On assigning users to task the role "lector" was replaced with "reviewer". When using the old value a deprecated message is created and the value is transformed. This should be changed in your application talking to translate5 very soon!

*	In a task the fields taskDeliveryDate and realDeliveryDate are removed! The values are moved on job level (task user association). There are added the new fields deadlineDate and finishedDate. 

### Special Notes

*	TRANSLATE-1969: for adding general hunspell directories to the spellchecker see: https://confluence.translate5.net/display/TIU/Activate+additional+languages+for+spell+checking

*	TRANSLATE-1831: DeepL is now integrated in translate5 for users with support- and development contract: See https://confluence.translate5.net/display/TPLO/DeepL

### Added

TRANSLATE-1960: Define if source or target is connected with visualReview on import
The user can choose now if the uploaded PDF corresponds to the source or target content.

TRANSLATE-1831: Integrate DeepL in translate5 (Only for users with support- and development contract)
The DeepL Integration is only available for users with a support- and development contract. The Plug-In must be activated and the DeepL key configured in the config for usage. See https://confluence.translate5.net/display/TPLO/DeepL

TRANSLATE-1455: Deadlines and assignment dates for every role of a task
This was only possible for the whole task, now per each associated user a dedicated deadline can be defined.

TRANSLATE-1987: Load custom page in the editors branding area
Custom content in the branding area can now be included via URL

TRANSLATE-1927: Pre-translate documents in InstantTranslate
InstantTranslate is now able to translate documents

### Changed

TRANSLATE-1959: InstantTranslate: handle tags in the source as part of the source-text
InstantTranslate is now supposed to handle tags in the source as part of the source-text.

TRANSLATE-1918: VisualReview: log segmentation results
The results of the segmentation is logged into the task log and is sent via email.

TRANSLATE-1916: Change supported browser message
The message about the supported browsers was changed, also IE11 is no not supported anymore.

TRANSLATE-905: Improve maintenance mode
The maintenance mode has now a free-text field to display data to the users, also the maintenance can be announced to all admin users. See https://confluence.translate5.net/display/TIU/install-and-update.sh+functionality

### Bugfixes

TRANSLATE-1989: Erroneously locked segment on tasks with only one user and no simultaneous usage mode
Some segments were locked in the frontend although only one user was working on the task.

TRANSLATE-1988: Enhanced filters button provides drop-down with to much user names
Only the users associated to the tasks visible to the current user should be visible.

TRANSLATE-1986: Unable to import empty term with attributes
An error occurs when importing term with empty term value, valid term attributes and valid term id.

TRANSLATE-1980: Button "open task" is missing for unaccepted jobs
For jobs that are not accepted so far, the "open task" action icon is missing. It should be shown again.

TRANSLATE-1978: In InstantTranslate the Fuzzy-Match is not highlighted correctly
The source difference of fuzzy matches was not shown correctly.

TRANSLATE-1911: Error if spellcheck answer returns from server after task was left already
When the task was left before the spellcheck answer was returned from the server an error occured.

TRANSLATE-1841: pc elements in xliff 2.1 exports are not correctly nested in conjunction with TrackChanges Markup
The xliff 2.1 export produced invalid XML in some circumstances.

TRANSLATE-1981: Sorting the bookmark column produces errors
Sorting the by default hidden bookmark column in the segment table produced an error.

TRANSLATE-1975: Reenable Copy & Paste from term window
Copy and paste was not working any more for the terms listed in the segment meta panel on the right.

TRANSLATE-1973: TrackChanges should not added by default on translation tasks without a workflow with CTRL+INS
When using CTRL+INS to copy the source to the target content, TrackChanges should be only added for review tasks in any case.

TRANSLATE-1972: Default role in translation tasks should be translator not reviewer
This affects the front-end default role in the task user association window.

TRANSLATE-1971: segments excluded with excluded framing ept and bpt tags could not be exported
Very seldom error in combination with segments containing ept and bpt tags.

TRANSLATE-1970: Unable to open Instant-translate/Term-portal from translate5 buttons
This bug was applicable only if the config runtimeOptions.logoutOnWindowClose is enabled.

TRANSLATE-1968: Correct spelling mistake
Fixed a german typo in the user notification on association pop-up.

TRANSLATE-1969: Adding hunspell directories for spell checking does not work for majority of languages
Using external hunspell directories via LanguageTool is working now. Usage is described in https://confluence.translate5.net/display/TIU/Activate+additional+languages+for+spell+checking

TRANSLATE-1966: File-system TBX import error on term-collection create
The file-system based TBX import is now working again.

TRANSLATE-1964: OpenID: Check for provider roles before the default roles check
OpenID was throwing an exception if the default roles are not set for the client domain even if the openid provider provide the roles in the claims response.

TRANSLATE-1963: Tbx import fails when importing a file
On TBX import the TBX parser throws an exception and the import process is stopped only when the file is uploaded from the users itself.

TRANSLATE-1962: SDLLanguageCloud: status always returns unavailable
Checking the status was always returning unavailable, although the LanguageResource is available and working.

TRANSLATE-1919: taskGuid column is missing in LEK_comment_meta
A database column was missing.

TRANSLATE-1913: Missing translation if no language resource is available for the language combination
Just added the missing English translation.

## [3.3.2] - 2019-12-18

### Added

TRANSLATE-1531: Provide progress data about a task
Editors and PMs see the progress of the tasks.

### Changed

TRANSLATE-1896: Delete MemoQ QA-tags on import of memoq xliff
Otherwise the MemoQ file could not be imported

TRANSLATE-1910: When talking to an OpenId server missing ssl certificates can be configured
If the SSO server uses a self signed certificate or is not configured properly a missing certificate chain can be configured in the SSO client used by translate5.

### Bugfixes

TRANSLATE-1824: xlf import does not handle some unicode entities correctly
The special characters are masked as tags now.

TRANSLATE-1909: Reset the task tbx hash when assigned termcollection to task is updated
For the termtagger a cached TBX is created out of all term-collections assigned to a task. On term-collection update this cached file is updated too.

TRANSLATE-1885: Several BugFixes in the GUI
Several BugFixes in the GUI

TRANSLATE-1760: TrackChanges: Bugs with editing content
Some errors according to TrackChanges were fixed.

TRANSLATE-1864: Usage of changealike editor may duplicate internal tags
This happened only under special circumstances.

TRANSLATE-1804: Segments containing only the number 0 are not imported
There were also problems on the export of such segments.

TRANSLATE-1879: Handle removals of corresponding opening and closing tags for tasks with and without trackChanges
If a removed tag was part of a tag pair, the second tag is deleted automatically.

## [3.3.1] - 2019-12-02

### Added

TRANSLATE-1167: Edit task simultanously with multiple users
Multiple users can edit the same task at the same time. See Translate5 confluence how to activate that feature!

TRANSLATE-1493: Filter by user, workflow-step, job-status and language combination
Several new filters can be used in the task overview.

### Changed

TRANSLATE-1871: Enhance theRootCause integration: users can activate video-recording after login
Users can activate optionally video-recording after login to improve error reporting.

TRANSLATE-1889: rfc 5646 value for estonian is wrong
The RFC 5646 value for estonian was wrong

TRANSLATE-1886: Error on refreshing GroupShare TMs when a used TM should be deleted
The error is fixed right now.

TRANSLATE-1884: Special Character END OF TEXT in importable content produces errors.
The special character END OF TEXT is masked in the import now.

TRANSLATE-1840: Insert opening and closing tag surround text selections with one key press
Insert opening and closing tag surround text selections with one key press

## [3.2.13] - 2019-11-12

### Added

TRANSLATE-1839: Show some KPIs in translate5 task overview
One KPI is for example the average time until delivery of a task.

### Changed

TRANSLATE-1858: GroupShare TMs with several languages
Such TMs are listed now correctly.

TRANSLATE-1849: OpenID Connect integration should be able to handle and merge roles from different groups for one user
OpenID Connect integration should be able to handle and merge roles from different groups for one user

TRANSLATE-1848: define collection per user in automated term proposal export
the collections to be exported can be defined now

### Bugfixes

TRANSLATE-1869: Calling TermPortal without Session does not redirect to login
Now the user is redirected to the login page.

TRANSLATE-1866: TermPortal does not filter along termCollection, when showing terms of a termEntry
This is fixed now.

TRANSLATE-1819: TermPortal: comment is NOT mandatory when editing is canceled
TermPortal: comment is NOT mandatory when editing is canceled

TRANSLATE-1865: JS error when resetting segment to initial value
JS error when resetting segment to initial value

TRANSLATE-1480: JS Error on using search and replace
This is fixed now.

TRANSLATE-1863: InvalidXMLException: E1024 - Invalid XML does not bubble correctly into frontend on import
Now the error is logged and shown correctly

TRANSLATE-1861: Not all known default matchrate Icons are shown
All icons are shown again.

TRANSLATE-1850: Non userfriendly error on saving workflow user prefs with an already deleted user
A human readable error message is shown now.

TRANSLATE-1860: Error code error logging in visual review
Errors are now logged into the task log.

TRANSLATE-1862: Copy & Paste from outside the segment
Copy & Paste from outside the segment is now possible

TRANSLATE-1857: Some strings in the interface are shown in German
Translated the missing strings

TRANSLATE-1363: Ensure that search and replace can not be sent without field to be searched
The problem is fixed now

TRANSLATE-1867: TBX-Import: In TBX without termEntry-IDs terms get merged along autogenerated termEntry-ID
The generation of termEntry-ID was changed in the case the TBX does not provide such an ID.

TRANSLATE-1552: Auto set needed ACL roles
If a user gets the role pm, the editor role is needed too. Such missing roles are added now automatically.

VISUAL-52: Red bubble on changed alias segments in layout
Changed alias segments are now also shown as edited

VISUAL-62: Integrate PDF optimization via ghostscript to reduce font errors on HTML conversion
This must be activated in the config. If activated import errors of the PDF files should be reduced.

## [3.2.12] - 2019-10-16

### Added

TRANSLATE-1838: OpenID integration: Support different roles for default roles than for maximal allowed roles

### Bugfixes

TRANSLATE-1719: The supplied node is incorrect or has an incorrect ancestor for this operation

TRANSLATE-1820: TermPortal (engl.): "comment", not "note" or "Anmerkung"

## [3.2.11] - 2019-10-14

### Changed

TRANSLATE-1378 Search & Replace: Activate "Replace"-key right away

TRANSLATE-1615 Move whitespace buttons to segment meta-panel

TRANSLATE-1815 Segment editor should automatically move down a bit

TRANSLATE-1836: Get rid of message "Segment updated in TM!"

### Bugfixes

TRANSLATE-1826: Include east asian sub-languages and thai in string-based termTagging

## [3.2.10] - 2019-10-08

### Added

TRANSLATE-1774: Integrate NEC-TM with translate5 as LanguageResource

## [3.2.9] - 2019-10-07

### Added

TRANSLATE-1671: (Un)lock 100%-Matches in task properties

TRANSLATE-1803: New-options-for-automatic-term-proposal-deletion

TRANSLATE-1816: Create a search & replace button

TRANSLATE-1817: Get rid of head panel in editor

### Bugfixes

TRANSLATE-1551: Readonly task is editable when using VisualReview

TRANSLATE-1761: Clean-up-tbx-for-filesystem-import-directory

TRANSLATE-1790: In-the-general-mail-template-the-portal-link-points-to-wrong-url

## [3.2.8] - 2019-09-24

### Bugfixes

TRANSLATE-1045: javascript error: rendered block refreshed at (this is the fix for the doRefreshView override function in the BufferedRenderer)

TRANSLATE-1219: Editor iframe body is reset and therefore not usable due missing content

TRANSLATE-1756: Excel export error with segments containing an equal sign at the beginning

TRANSLATE-1796: Error on match analysis tab panel open

TRANSLATE-1797: Deleting of terms on import does not work

TRANSLATE-1798: showSubLanguages in TermPortal does not work as it should

TRANSLATE-1799: TermEntry Proposals get deleted, when they should not

TRANSLATE-1800: Uncaught Error: rendered block refreshed at 0 rows

## [3.2.7] - 2019-09-12

### Added

TRANSLATE-1736: Config switch to disable sub-languages for TermPortal search field

TRANSLATE-1741: Usage of user crowds in translate5

TRANSLATE-1734: InstantTranslate: Preset of languages used for translation

TRANSLATE-1735: Optionally make note field in TermPortal mandatory

TRANSLATE-1733: System config in TermPortal: All languages available for adding a new term?

### Changed

TRANSLATE-1792: Make columns in user table of workflow e-mails configurable

TRANSLATE-1791: Enable neutral salutation

### Bugfixes

TRANSLATE-1742: Not configured mail server may crash application

TRANSLATE-1771: "InstantTranslate Into" available in to many languages

TRANSLATE-1788: Javascript error getEditorBody.textContent() is undefined

TRANSLATE-1782: Minor TermPortal bugs fixed

## [3.2.6] - 2019-08-29

### Added

TRANSLATE-1763: Import comments from SDLXLIFF to translate5

TRANSLATE-1776: Terminology in meta panel is also shown on just clicking on a segment

### Bugfixes

TRANSLATE-1730: Delete change markers from SDLXLIFF

TRANSLATE-1778: TrackChanges fail cursor-position in Firefox

TRANSLATE-1781: TrackChanges: reset in combination with matches is buggy

TRANSLATE-1770: TrackChanges: reset to initial content must not mark own changes as as change

TRANSLATE-1765: TrackChanges: Content marked as insert produces problems with SpellChecker

TRANSLATE-1767: Cloning of task where assigned TBX language resource has been deleted leads to failed import

## [3.2.5] - 2019-08-20

### Changed

TRANSLATE-1738: Add "Added from MT" to note field of Term, if term stems from InstantTranslate

TRANSLATE-1739: InstantTranslate: Add button to switch languages

TRANSLATE-1737: Only show "InstantTranslate into" drop down, if no field is open for editing

TRANSLATE-1743: Term proposal system: Icons and Shortcuts for Editing

### Bugfixes

TRANSLATE-1752: error E1149 - Export: Some segments contains tag errors is logged to much on proofreading tasks.

TRANSLATE-1732: Open Bugs term proposal system

TRANSLATE-1749: spellcheck is not working any more in Firefox

TRANSLATE-1758: Combination of trackchanges and terminology produces sometimes corrupt segments (warning "E1132")

TRANSLATE-1755: Transit Import is not working anymore

TRANSLATE-1754: Authentication via session auth hash does a wrong redirect if the instance is located in a sub directory

TRANSLATE-1750: Loading of tasks in the task overview had a bad performance

TRANSLATE-1747: E9999 - Missing Arguments $code and $message

TRANSLATE-1757: JS Error in LanguageResources Overview if task names contain " characters

## [3.2.4] - 2019-07-30

### Added

TRANSLATE-1720: Add segment editing history (snapshots) to JS debugging (rootcause)

TRANSLATE-1273: Propose new terminology and terminology changes

### Bugfixes

TRANSLATE-717: Blocked column in segment grid shows no values and filter is inverted

TRANSLATE-1305: Exclude framing internal tags from xliff import also for translation projects

TRANSLATE-1724: TrackChanges: JavaSript error: WrongDocumentError (IE11 only)

TRANSLATE-1721: JavaScript error: me.allMatches is null

TRANSLATE-1045: JavaScript error: rendered block refreshed at 16 rows while BufferedRenderer view size is 48

TRANSLATE-1717: Segments containing one whitespace character can crash Okapi on export

TRANSLATE-1718: Flexibilize LanguageResource creation via API by allow also language lcid

TRANSLATE-1716: Pretranslation does not replace tags in repetitions correctly

TRANSLATE-1634: TrackChanges: CTRL+Z: undo works, but looses the TrackChange-INS

TRANSLATE-1711: TrackChanges are not added on segment reset to import state

TRANSLATE-1710: TrackChanges are not correct on taking over TM match

TRANSLATE-1627: SpellCheck impedes TrackChanges for CTRL+V and CTRL+. into empty segments

## [3.2.3] - 2019-07-17

### Added

TRANSLATE-1489: Export task as excel and be able to reimport it

### Bugfixes

TRANSLATE-1464: SpellCheck for Japanese and other languages using the Microsoft Input Method Editor

TRANSLATE-1715: XLF Import: Segments with tags only should be ignored and pretranslated automatically on translation tasks

TRANSLATE-1705: Pre-translation does not remove "AdditionalTag"-Tag from OpenTM2

TRANSLATE-1637: MatchAnalysis: Errors in Frontend when analysing multiple tasks

TRANSLATE-1658: Notify assoc users with state open in notifyOverdueTasks

TRANSLATE-1709: Missing translator checkers in email when all proofreaders are finished

TRANSLATE-1708: Possible server error on segment search

TRANSLATE-1707: XLIFF 2.1 Export creates invalid XML

TRANSLATE-1702: Multiple parallel export of the same task from the same session leads to errors

TRANSLATE-1706: Improve TrackChanges markup for internal tags in Editor

## [3.2.2] - 2019-06-27

### Added

TRANSLATE-1676: Disable file extension check if a custom bconf is provided

### Changed

TRANSLATE-1665: Change font colour to black

### Bugfixes

TRANSLATE-1701: Searching in bookmarked segments leads to SQL error (missing column)

TRANSLATE-1660: Remove message for unsupported browser for MS Edge

TRANSLATE-1620: Relais (pivot) import does not work, if Trados alters mid

TRANSLATE-1181: Workflow Cron Daily actions are called multiple times

TRANSLATE-1695: VisualReview: segmentmap generation has a bad performance on task load

				** one of the two improvements is not applied automatically to the task **

				** if you still experience loading timeouts in the GUI on opening a task **

				** go to task administration, end the task, and reopen it again, this is decribed in: **

				** https://jira.translate5.net/browse/TRANSLATE-1695?focusedCommentId=20594&page=com.atlassian.jira.plugin.system.issuetabpanels:comment-tabpanel#comment-20594 **

TRANSLATE-1694: Allow SDLXLIFF tags with dashes in the ID

TRANSLATE-1691: Search and Replace does not escape entities in the replaced text properly

TRANSLATE-1684: Uneditable segments with tags only can lose content on export

TRANSLATE-1669: repetition editor deletes wrong tags

TRANSLATE-1693: Search and Replace does not open segment on small tasks

TRANSLATE-1666: Improve error communication when uploading a import package without proofRead folder

TRANSLATE-1689: Pressing "tab" in search and replace produces a JS error

TRANSLATE-1683: Inserting white-space tags in the editor can overwrite other tags in the target

TRANSLATE-1659: Change of description for auto-assignment area in user management

TRANSLATE-1654: TermTagger stops working on import of certain task - improved error management and logging

				** if a termtagger is not reachable anymore (due crash or not started) it will be deactivated in translate5 **

				** for reactivation of such deactivated termtaggers see the instructions to E1129 **

				** in https://confluence.translate5.net/display/TAD/EventCodes#EventCodes-E1129 **

## [3.2.1] - 2019-05-10

### Added

TRANSLATE-1403: Anonymize users in the workflow

### Changed

TRANSLATE-1648: Disable the drop down menu in the column head of the task grid via ACL

TRANSLATE-1636: OpenID Connect: Automatically remove protocol from translate5 domain

VISUAL-64: VisualReview: Improve texts on leaving visualReview task

### Bugfixes

TRANSLATE-1646: The frontend inserts invisible BOM (EFBBBF) characters into the saved segment

TRANSLATE-1642: Saving client with duplicate "translate5 domain" shows wrong error message

T5DEV-267: GroupShare Integration pre-translation and analysis does not work

TRANSLATE-1635: OpenID Connect: Logout URL of TermPortal leads to error, when directly login again with OpenID via MS ActiveDirectory

TRANSLATE-1633: Across XLF comment import does provide wrong comment date

TRANSLATE-1641: Adjust the translate5 help window width and height

TRANSLATE-1640: OpenID Connect: Customer domain is mandatory for OpenId group

TRANSLATE-1632: JS: Cannot read property 'length' of undefined

TRANSLATE-1631: JS: me.store.reload is not a function

TRANSLATE-337: uniqid should not be used for security relevant issues

TRANSLATE-1639: OpenID Connect: OpenId authorization redirect after wrong translate5 password

TRANSLATE-1638: OpenID Connect: OpenId created user is not editable

## [3.2.0] - 2019-04-17

### Added

VISUAL-63: VisualReview for translation tasks

TRANSLATE-355: Better error handling and user communication on import and export errors

### Changed

TRANSLATE-702: Migrate translate5 to be using PHP 7.3

TRANSLATE-613: Refactor error messages and error handling

TRANSLATE-293: create separate config for error mails receiver

### Bugfixes

TRANSLATE-1605: TrackChanges splits up the words send to the languagetool

TRANSLATE-1624: TrackChanges: type after CTRL+A after choosing a match

TRANSLATE-1256: In the editor CTRL-Z (undo) does not work after pasting content

TRANSLATE-1356: In the editor the caret is placed wrong after CTRL+Z

TRANSLATE-1520: Last CTRL+Z "loses" the caret in the Edtior

## [3.1.3] - 2019-04-08

### Added

TRANSLATE-1600: TrackChanges: Make tracked change marks hideable via a button and keyboard short-cut

TRANSLATE-1390: Microsoft translator can be used as language resource

### Bugfixes

TRANSLATE-1613: The segment timestamp is not set properly with MySQL 8

TRANSLATE-1612: Task clone does not clone language resources

TRANSLATE-1604: Jobs may not be created with status finished

TRANSLATE-1609: API Usage: On task creation no PM can be explicitly defined

TRANSLATE-1603: Show the link to TermPortal in InstantTranslate only, if user has TermPortal access rights

TRANSLATE-1595: Match analysis export button is disabled erroneously

TRANSLATE-1597: Concordance search uses only the source language

TRANSLATE-1607: Feature logout on page change disables language switch

TRANSLATE-1599: Error in Search and Replace repaired

T5DEV-266: Sessions can be hijacked

## [3.1.1] - 2019-02-28

### Added

TRANSLATE-1589: Separate button to sync the GroupShare TMs in LanguageResources panel

TRANSLATE-1586: Close session on browser window close

TRANSLATE-1581: Click on PM Name in task overview opens e-mail program to send an e-mail to the PM

TRANSLATE-1457: Use OpenID Connect optionally for authentication and is now able to run under different domains

### Changed

TRANSLATE-1583: VisualReview: Change the button layout in "leave visual review" messagebox

TRANSLATE-1584: Rename "Autostatus" to "Bearbeitungsstatus" in translate5 editor (german GUI)

TRANSLATE-1542: InstantTranslate: Improve language selection in InstantTranslate

TRANSLATE-1587: Enable session delete to delete via internalSessionUniqId

### Bugfixes

TRANSLATE-1579: TermTagger is not tagging terminology automatically on task import wizard

TRANSLATE-1588: Pre-translation is running although it was disabled

TRANSLATE-1572: Import language resources in background

TRANSLATE-1575: Unable to take over match from language resources match grid in editor

TRANSLATE-1567: Globalese integration: Error occurred during file upload or translation

TRANSLATE-1560: Introduce a config switch to disable match resource panel

TRANSLATE-1580: Remove word count field from the task import wizard

TRANSLATE-1571: Copy and paste segment content does not work when selecting whole source segment

## [3.0.5] - 2019-02-07

### Bugfixes

TRANSLATE-1570: Editor-only usage (embedded translate5) was not working properly due JS errors

TRANSLATE-1548: TrackChanges: nested DEL tags in the frontend

TRANSLATE-1526: TrackChanges: pasting content into the editor could lead to an JS error

TRANSLATE-1566: Segment pixel length restriction does not work with globalese pretranslation

TRANSLATE-1556: pressing ctrl-c in language resource panel produced an JS error

TRANSLATE-910: Fast clicking on segment bookmark button produces an error on server side

TRANSLATE-1545: Term details are not displayed in term portal

TRANSLATE-1525: TrackChanges: seldom error in the GUI fixed

TRANSLATE-1230: Translate5 was not usable on touch devices

## [3.0.4] - 2019-01-31

### Changed

TRANSLATE-1555: Okapi Import: Add SRX segmentation rules for most common languages

### Bugfixes

TRANSLATE-1557: Implement the missing workflow step workflowEnded

TRANSLATE-1299: metaCache generation is cut off by mysql setting

TRANSLATE-1554: List only terms in task languages combination in editor terminology list

TRANSLATE-1550: unnecessary okapiarchive.zip wastes harddisk space

## [3.0.3] - 2019-01-24

### Added

TRANSLATE-1547: Workflow: send mail to PM if one user finishes a task

TRANSLATE-1386: Pixel-based length restrictions for display text translation

## [3.0.2] - 2019-01-21

### Added

TRANSLATE-1523: Configurable: Should source files be auto-attached as reference files?

### Changed

TRANSLATE-1543: InstantTranslate: show main languages in InstantTranslate language selection

TRANSLATE-1533: Switch API value, that is checked to know, if Globalese engine is available

### Bugfixes

TRANSLATE-1540: Filtering language resources by customer replaces resource name with customer name

TRANSLATE-1541: For title tag of TermPortal and InstantTranslate translation mechanism is not used

TRANSLATE-1537: GroupShare sync throws an exception if a language can no be found locally

TRANSLATE-1535: GroupShare license cache ID may not contain special characters

TRANSLATE-1534: internal target marker persists as translation on pretranslation with fuzzy match analysis

TRANSLATE-1532: Globalese integration: error 500 thrown, if no engines are available

TRANSLATE-1518: Multitenancy language resources to customer association fix (customer assoc migration fix)

TRANSLATE-1522: Autostaus "Autoübersetzt" is untranslated in EN

VISUAL-57: VisualReview: Prevent translate5 to scroll layout, if segment has been opened by click in the layout

TRANSLATE-1519: Termcollection is not assigned with default customer with zip import

TRANSLATE-1521: OpenTM2 Matches with <it> or <ph> tags are not shown

TRANSLATE-1501: TrackChanges: Select a word with double click then type new text produces JS error and wrong track changes

TRANSLATE-1544: JS error on using grid filters

TRANSLATE-1527: JS error on copy text content in task overview area

TRANSLATE-1524: JS Error when leaving task faster as server responds terms of segment

TRANSLATE-1503: CTRL+Z does not undo CTRL+.

TRANSLATE-1412: TermPortal logout URL is wrong - same for InstantTranslate

TRANSLATE-1517: Add user: no defaultcustomer if no customer is selected

TRANSLATE-1538: click in white head area of TermPortal or InstantTranslate leads to action

TRANSLATE-1539: click on info icon of term does not transfer sublanguage, when opening term in TermPortal

## [3.0.1] - 2018-12-21

### Bugfixes

TRANSLATE-1412: TermPortal logout URL is wrong

TRANSLATE-1504: TermTagging does not work with certain terms

Fixing several smaller problems

## [3.0.0] - 2018-12-20

### PHP Installation

For PHP installation the package intl must be activated!

 

### Added

TRANSLATE-1490: Highlight fuzzy range in source of match in translate5 editor

TRANSLATE-1430: Enable copy and paste of internal tags from source to target

TRANSLATE-1397: Multitenancy phase 1

TRANSLATE-1206: Add Whitespace chars to segment

### Changed

TRANSLATE-1483: PHP Backend: Implement an easy way to join tables for filtering via API

TRANSLATE-1460: Deactivate export menu in taskoverview for editor users

### Bugfixes

TRANSLATE-1500: PM dropdown field in task properties shows max 25 users

TRANSLATE-1497: Convert JSON.parse calls to Ext.JSON.decode calls for better debugging

TRANSLATE-1491: Combine multiple OpenTM2 100% matches to one match

TRANSLATE-1488: JS Error "Cannot read property 'row' of null" on using bookmark functionality

TRANSLATE-1487: User can not change his own password

TRANSLATE-1477: Error on removing a user from a task which finished then the task

TRANSLATE-1476: TrackChanges: JS Error when replacing a character in certain cases

TRANSLATE-1475: Merging of term tagger result and track changes content leads to several errors

TRANSLATE-1474: Clicking in Treepanel while segments are loading is creating an error

TRANSLATE-1472: Task delete throws DB foreign key constraint error

TRANSLATE-1470: Do not automatically add anymore missing tags on overtaking results from language resources

TRANSLATE-146: Internal translation mechanism creates corrupt XLIFF

TRANSLATE-1465: InstantTranslate: increased input-field must not be covered by other elements

TRANSLATE-1463: Trigger workflow action not in all remove user cases

TRANSLATE-1449: Spellcheck needs to handle whitespace tags as space / word boundary

TRANSLATE-1440: Short tag view does not accurately reflect tag order and relationship between tags

TRANSLATE-1505: Several smaller issues

TRANSLATE-1429: TrackChanges: Unable to get property 'className' of undefined or null reference

TRANSLATE-1398: TrackChanges: Backspace and DEL are removing whole content instead only single characters

TRANSLATE-1333: Search and Replace: JS Error: Die Eigenschaft "getActiveTab" eines undefinierten oder Nullverweises kann nicht abgerufen werden

TRANSLATE-1332: Search and Replace - JS error: record is undefined

TRANSLATE-1300: TrackChanges: Position of the caret after deleting from CTRL+A

TRANSLATE-1020: Tasknames with HTML entities are producing errors in segmentstatistics plugin

T5DEV-251: Several issues in InstantTranslate

T5DEV-253: Several issues in match analysis and pre-translation

TRANSLATE-1499: Task Name filtering does not work anymore after leaving a task

## [2.9.2] - 2018-10-30

### Bugfixes

Fixing Problems in IE11

TRANSLATE-1451: Missing customer frontend right blocks whole language resources

TRANSLATE-1453: Updating from an older version of translate5 led to errors in updating

## [2.9.1] - 2018-10-25

### Added

TRANSLATE-1339: InstantTranslate-Portal: integration of SDL Language Cloud, Terminology, TM and MT resources and similar

TRANSLATE-1362: Integrate Google Translate as language resource

TRANSLATE-1162: GroupShare Plugin: Use SDL Trados GroupShare as Language-Resource

### Changed

VISUAL-56: VisualReview: Change text that is shown, when segment is not connected

### Bugfixes

TRANSLATE-1447: Escaping XML Entities in XLIFF 2.1 export (like attribute its:person)

TRANSLATE-1448: translate5 stops loading with Internet Explorer 11

## [2.8.7] - 2018-10-16

### Added

TRANSLATE-1433: Trigger workflow actions also on removing a user from a task

VISUAL-26: VisualReview: Add buttons to resize layout

TRANSLATE-1207: Add buttons to resize/zoom segment table

TRANSLATE-1135: Highlight and Copy text in source and target columns

### Changed

TRANSLATE-1380: Change skeleton-files location from DB to filesystem

TRANSLATE-1381: Print proper error message if SDLXLIFF with comments is imported

TRANSLATE-1437: Collect relais file alignment errors instead mail and log each error separately

TRANSLATE-1396: Remove the misleading "C:\fakepath\" from task name

### Bugfixes

TRANSLATE-1442: Repetition editor uses sometimes wrong tag 

TRANSLATE-1441: Exception about missing segment materialized view on XLIFF2 export

TRANSLATE-1382: Deleting PM users associated to tasks can lead to workflow errors

TRANSLATE-1335: Wrong segment sorting and filtering because of internal tags

TRANSLATE-1129: Missing segments on scrolling with page-down / page-up

TRANSLATE-1431: Deleting a comment can lead to a JS exception

VISUAL-55: VisualReview: Replace special Whitespace-Chars

TRANSLATE-1438: Okapi conversion did not work anymore due to Okapi Longhorn bug

## [2.8.6] - 2018-09-13

### Added

TRANSLATE-1425: Provide ImportArchiv.zip as download from the export menu for admin users

### Bugfixes

TRANSLATE-1426: Segment length calculation was not working due not updated metaCache

TRANSLATE-1370: Xliff Import can not deal with empty source targets as single tags

TRANSLATE-1427: Date calculation in Notification Mails is wrong

TRANSLATE-1177: Clicking into empty area of file tree produces sometimes an JS error

TRANSLATE-1422: Uncaught TypeError: Cannot read property 'record' of undefined

## [2.8.5] - 2018-08-27

### Added

VISUAL-50: VisualReview: Improve initial loading performance by accessing images directly and not via PHP proxy

### Changed

VISUAL-49: VisualReview: Extend default editor mode to support visualReview

TRANSLATE-1415: Rename startViewMode values in config

### Bugfixes

TRANSLATE-1416: exception 'PDOException' with message 'SQLSTATE[42S01]: Base table or view already exists: 1050 Table 'siblings' already exists'

VISUAL-48: VisualReview: Improve visualReview scroll performance on very large VisualReview Projects

TRANSLATE-1413: TermPortal: Import deletes all old Terms, regardless of the originating TermCollection

TRANSLATE-1392: Unlock task on logout

TRANSLATE-1417: Task Import ignored termEntry IDs and produced there fore task mismatch

## [2.8.4] - 2018-08-17

### Added

TRANSLATE-1375: Map arbitrary term attributes to administrativeStatus

### Bugfixes

VISUAL-46: Loading screen until everything loaded

## [2.8.3] - 2018-08-14

### Bugfixes

TRANSLATE-1404: TrackChanges: Tracked changes disappear when using backspace/del

## [2.8.2] - 2018-08-14

### Bugfixes

TRANSLATE-1376: Segment length calculation does not include length of content outside of mrk tags

TRANSLATE-1399: Using backspace on empty segment increases segment length

TRANSLATE-1395: Enhance error message on missing relais folder

TRANSLATE-1379: TrackChanges: disrupt conversion into japanese characters

TRANSLATE-1373: TermPortal: TermCollection import stops because of unsaved term

TRANSLATE-1372: TrackChanges: Multiple empty spaces after export

## [2.8.1] - 2018-08-08

### Added

TRANSLATE-1352: Include PM changes in changes-mail and changes.xliff (xliff 2.1)

TRANSLATE-884: Implement generic match analysis and pre-translation (on the example of OpenTM2)

TRANSLATE-392: Systemwide (non-persistent) memory

### Changed

VISUAL-31: Visual Review: improve segmentation

TRANSLATE-1360: Make PM dropdown in task properties searchable

### Bugfixes

TRANSLATE-1383: Additional workflow roles associated to a task prohibit a correct workflow switching

TRANSLATE-1161: Task locking clean up is only done on listing the task overview

TRANSLATE-1067: API Usage: 'Zend_Exception' with message 'Indirect modification of overloaded property Zend_View::$rows has no effect

TRANSLATE-1385: PreFillSession Resource Plugin must be removed

TRANSLATE-1340: IP based SessionRestriction is to restrictive for users having multiple IPs

TRANSLATE-1359: PM to task association dropdown in task properties list does not contain all PMs

## [2.7.9] - 2018-07-17

### Changed

TRANSLATE-1349: Remove the message of saving a segment successfully

### Bugfixes

TRANSLATE-1337: removing orphaned tags is not working with tag check save anyway

TRANSLATE-1245: Add missing keyboard shortcuts related to segment commenting

TRANSLATE-1326: Comments for non-editable segment in visualReview mode and normal mode

TRANSLATE-1345: Unable to import task with Relais language and terminology

TRANSLATE-1347: Unknown Term status are not set to the default as configured

TRANSLATE-1351: Remove jquery from official release and bundle it as dependency

TRANSLATE-1353: Huge TBX files can not be imported

## [2.7.8] - 2018-07-04

### Changed

VISUAL-43: VisualReview: Split segments search into long, middle, short

TRANSLATE-1323: SpellCheck must not remove the TermTag-Markup

TRANSLATE-1331: add application version to task table

### Bugfixes

TRANSLATE-1234: changes.xliff diff algorithm fails under some circumstances

TRANSLATE-1306: SpellCheck: blocked after typing with MatchResources

TRANSLATE-1336: TermPortal: functions by IE11 in termportal

## [2.7.7] - 2018-06-27

### Bugfixes

TRANSLATE-1324: RepetitionEditor: repetitions could not be saved due JS error

## [2.7.6] - 2018-06-27

### Added

TRANSLATE-1269: TermPortal: Enable deletion of older terms

TRANSLATE-858: SpellCheck: Integrate languagetool grammer, style and spell checker as micro service

VISUAL-44: VisualReview: Make "switch editor mode"-button configureable in visualReview

### Changed

TRANSLATE-1310: Improve import performance by SQL optimizing in metacache update

TRANSLATE-1317: Check for /data/import folder

TRANSLATE-1304: remove own js log call for one specific segment editing error in favour of rootcause

TRANSLATE-1287: TermPortal: Introduce scrollbar in left result column of termPortal

TRANSLATE-1296: Simplify error message on missing tags

TRANSLATE-1295: Remove sorting by click on column header in editor

### Bugfixes

TRANSLATE-1311: segmentMeta transunitId was set to null or was calculated wrong for string ids

TRANSLATE-1313: No error handling if tasks languages are not present in TBX

TRANSLATE-1315: SpellCheck & TrackChanges: corrected errors still marked

T5DEV-245: Error on opening a segment

TRANSLATE-1283: TermPortal: Term collection attributes translation

TRANSLATE-1318: TermPortal: Pre-select search language with matching GUI language group

TRANSLATE-1294: TermPortal: Undefined variable: translate in termportal

TRANSLATE-1292: TermPortal: Undefined variable: file in okapi worker

TRANSLATE-1286: TermPortal: Number shows up, when selecting term from the live search

## [2.7.5] - 2018-05-30

### Changed

TRANSLATE-1269: Enable deletion of older terms

TINTERNAL-28: Change TBX Collection directory naming scheme

TRANSLATE-1268: Pre-select language of term search with GUI-language

TRANSLATE-1266: Show "-" as value instead of provisionallyProcessed

### Bugfixes

TRANSLATE-1231: xliff 1.2 import can not handle different number of mrk-tags in source and target

TRANSLATE-1265: Deletion of task does not delete dependent termCollection

TRANSLATE-1283: TermPortal: Add GUI translations for Term collection attributes

TRANSLATE-1284: TermPortal: term searches are not restricted to a specific term collection

## [2.7.4] - 2018-05-24

### Added

TRANSLATE-1135: Highlight and Copy text in source and target columns

### Bugfixes

TRANSLATE-1267: content between two track changes DEL tags is getting deleted on some circumstances

VISUAL-33: Huge VisualReview projects lead to preg errors in PHP postprocessing of generated HTML

TRANSLATE-1102: Calling default modules pages by ajax can lead to logout by loosing the session

TRANSLATE-1226: Zend_Exception with message Array to string conversion

## [2.7.3] - 2018-05-09

### Bugfixes

TRANSLATE-1243: IE11 could not load Segment.js

TRANSLATE-1239: JS: Uncaught TypeError: Cannot read property 'length' of undefined

## [2.7.2] - 2018-05-08

### Changed

TRANSLATE-1240: Integrate external libs correctly in installer

### Bugfixes

requests producing a 404 were causing a logout instead of showing 404

## [2.7.1] - 2018-05-07

### Added

TRANSLATE-1136: Check for content outside of mrk-tags (xliff)

TRANSLATE-1192: Length restriction: Add length of several segments

TRANSLATE-1130: Show specific whitespace-Tag

TRANSLATE-1190: Automatic import of TBX files

TRANSLATE-1189: Flexible Term and TermEntry Attributes

TRANSLATE-1187: Introduce TermCollections

TRANSLATE-1188: Extending the TBX-import

TRANSLATE-1186: new system role "termCustomerSearch"

TRANSLATE-1184: Client management

TRANSLATE-1185: Add field "end client" to user management

### Changed

VISUAL-30: The connection algorithm connects segments only partially

### Bugfixes

TRANSLATE-1229: xliff 1.2 export deletes tags

TRANSLATE-1236: User creation via API should accept a given userGuid

TRANSLATE-1235: User creation via API produces errors on POST/PUT with invalid content

TRANSLATE-1128: Selecting segment and scrolling leads to jumping of grid

TRANSLATE-1233: Keyboard Navigation through grid looses focus

## [2.6.30] - 2018-04-16

### Changed

TRANSLATE-1218: XLIFF Import: preserveWhitespace per default to true

Renamed all editor modes

### Bugfixes

TRANSLATE-1154: Across xliff import does not set match rate

TRANSLATE-1215: TrackChanges: JS Exception on CTRL+. usage

TRANSLATE-1140: Row editor is not displayed after the first match in certain situations.

TRANSLATE-1219: Editor iframe body is reset and therefore not usable due missing content

VISUAL-28: Opening of visual task in IE 11 throws JS error

## [2.6.29] - 2018-04-11

### Added

TRANSLATE-1130: Show specific whitespace-Tag

TRANSLATE-1132: Whitespace tags: Always deleteable

TRANSLATE-1127: xliff: Preserve whitespace between mrk-Tags

TRANSLATE-1137: Show bookmark and comment icons in autostatus column

TRANSLATE-1058: Send changelog via email to admin users when updating with install-and-update script

### Changed

T5DEV-217: remaining search and replace todos

TRANSLATE-1200: Refactor images of internal tags to SVG content instead PNG

### Bugfixes

TRANSLATE-1209: TrackChanges: content tags in DEL INS tags are not displayed correctly in full tag mode

TRANSLATE-1212: TrackChanges: deleted content tags in a DEL tag can not readded via CTRL+, + Number

TRANSLATE-1210: TrackChanges: Using repetition editor on segments where a content tag is in a DEL and INS tag throws an exception

TRANSLATE-1194: TrackChanges: When the export removes deleted words, no double spaces must be left.

TRANSLATE-1124: store whitespace tag metrics into internal tag

VISUAL-24: visualReview: After adding a comment, a strange white window appears

## [2.6.27] - 2018-03-15

### Changed

T5DEV-236; visualReview: Matching-Algorithm: added some more "special spaces"

### Bugfixes

TRANSLATE-1183: Error in TaskActions.js using IE11

TRANSLATE-1182: VisualReview - JS Error: Cannot read property 'getIframeBody' of undefined

## [2.6.26] - 2018-03-15

### Added

T5DEV-213: XlfExportTranslateByAutostate Plug-In

### Changed

TRANSLATE-1180: improve logging and enduser communication in case of ZfExtended_NoAccessException exceptions

TRANSLATE-1179: HEAD and OPTIONS request should not create a log entry

## [2.6.25] - 2018-03-12

### Added

TRANSLATE-1166: task-status-unconfirmed

TRANSLATE-1070: Make initial values of checkboxes in task add window configurable

TRANSLATE-949: delete old tasks by cron job (config sql file)

### Changed

TRANSLATE-1144: Disable translate5 update popup for non admin users

PMs without loadAllTasks should be able to see their tasks, even without a task assoc.

TRANSLATE-1114: TrackChanges: fast replacing selected content triggers debugger statement

TRANSLATE-1145: Using TrackChanges and MatchResources

TRANSLATE-1143: The text in the tooltips with ins-del tags is not readable in visualReview layout

T5DEV-234 TrackChanges: reproduce handleDigitPreparation for Keyboard-Events

### Bugfixes

TRANSLATE-1178: if there are only directories and not files in proofRead, this results in "no importable files in the task"

TRANSLATE-1078: visualReview: Upload of PDF in wizard does not work

TRANSLATE-1164: VisualReview throws an exception with disabled headpanel

TRANSLATE-1155: Adding a translation check user to a proofreading task changes workflow step to translation

TRANSLATE-1153: Find Editor after opening another Task

TRANSLATE-1148: Maximum characters allowed in toSort column is over the limit

TRANSLATE-969: Calculation of next editable segment fails when sorting and filtering for a content column

TRANSLATE-1147: #UT messages still inside of trackChanges tooltip

TRANSLATE-1042: copy source to target is not working in firefox

## [2.6.23] - 2018-02-15

### Changed

TRANSLATE-1142: Task DB migration tracker

T5DEV-228: VisualReview: aliased segments get a tooltip now

### Bugfixes

TRANSLATE-1096: Changelog model produce unneeded error log

## [2.6.22] - 2018-02-13

### Added

TRANSLATE-32: Search and Replace in translate5 editor

TRANSLATE-1116: Clone a already imported task

TRANSLATE-1109: Enable import of invalid XLIFF used for internal translations

TRANSLATE-1107: VisualReview converter server wrapper

### Changed

TRANSLATE-1019: Improve File Handling Architecture in the import process

T5DEV-218: Enhance visualReview matching algorithm

TRANSLATE-1017: Use Okapi longhorn for merging files back instead tikal

TRANSLATE-1121: Several minor improvement in the installer

TRANSLATE-667: GUI cancels task POST requests longer than 60 seconds

### Bugfixes

TRANSLATE-1131: Internet Explorer compatibility mode results in non starting application

TRANSLATE-1122: TrackChanges: saving content to an attached matchresource (openTM2) saves also the <del> content

TRANSLATE-1108: VisualReview: absolute paths for CSS and embedded fonts are not working on installations with a modified APPLICATION_RUNDIR

TRANSLATE-1138: Okapi Export does not work with files moved internally in translate5

TRANSLATE-1112: Across XML parser has problems with single tags in the comment XML

TRANSLATE-1110: Missing and wrong translated user roles in the notifyAllAssociatedUsers e-mail

TRANSLATE-1117: In IE Edge in the HtmlEditor the cursor cannot be moved by mouse only by keyboard

TRANSLATE-1141: TrackChanges: Del-tags are not ignored when the characters are counted in min/max length

## [2.6.21] - 2018-01-22

### Bugfixes

TRANSLATE-1076: Windows Only: install-and-update-batch overwrites path to mysql executable

TRANSLATE-1103: TrackChanges Plug-In: Open segment for editing leads to an error in IE11

## [2.6.20] - 2018-01-18

### Bugfixes

TRANSLATE-1097: Current release produces SQL error on installation

## [2.6.18] - 2018-01-17

### Added

TRANSLATE-950: Implement a user hierarchy for user listing and editing

TRANSLATE-1089: Create segment history entry when set autostatus untouched, auto-set and reset username on unfinish

TRANSLATE-1099: Exclude framing internal tags from xliff import

TRANSLATE-941: New front-end rights

TRANSLATE-942: New task attributes tab in task properties window

TRANSLATE-1090: A user without setaclrole for a specific role can revoke such already granted roles

### Changed

Integrate segmentation rules for EN in Okapi default bconf-file

TRANSLATE-1091: Rename "language" field/column in user grid / user add window

### Bugfixes

TRANSLATE-1101: Using Translate5 in internet explorer leads sometimes to logouts while application load

TRANSLATE-1086: Leave visualReview task leads to error in IE 11

T5DEV-219: Subsegment img found on saving some segments with tags and enabled track changes

## [2.6.16] - 2017-12-14

### Changed

TRANSLATE-1084: refactor internal translation mechanism

### Bugfixes

several smaller issues

## [2.6.14] - 2017-12-11

### Added

TRANSLATE-1061: Add user locale dropdown to user add and edit window

### Bugfixes

TRANSLATE-1081: Using a taskGuid filter on /editor/task does not work for non PM users

TRANSLATE-1077: Segment editing in IE 11 does not work

## [2.6.13] - 2017-12-07

### Added

TRANSLATE-822: segment min and max length - activated in Frontend

TRANSLATE-869: Okapi integration - improved tikal logging

## [2.6.12] - 2017-12-06

### Added

TRANSLATE-1074: Editor-only mode: On opening finished task: Open in read-only mode

### Changed

TRANSLATE-1055: Disable therootcause feedback button

TRANSLATE-1073: Update configured languages.

TRANSLATE-1072: Set default GUI language for users to EN

### Bugfixes

visualReview: fixes for translate5 embedded editor usage and RTL fixes

## [2.6.11] - 2017-11-30

### Added

TRANSLATE-935: Configure columns of task overview on system level

### Changed

TRANSLATE-905: Improve formatting of the maintenance mode message and add timezone to the timestamp.

### Bugfixes

T5DEV-198: Fixes for the non public VisualReview Plug-In

TRANSLATE-1063: VisualReview Plug-In: missing CSS for internal tags and to much line breaks

TRANSLATE-1053: Repetition editor starts over tag check dialog on overtaking segments from MatchResource

## [2.6.10] - 2017-11-14

### Added

TRANSLATE-931: Tag check can NOT be skipped in case of error

TRANSLATE-822: segment min and max length

TRANSLATE-1027: Add translation step in workflow

### Changed

Bundled OpenTM2 Installer 1.4.1.2 

### Bugfixes

TRANSLATE-1001: Tag check does not work for translation tasks

TRANSLATE-1037: VisualReview and feedback button are overlaying each other

TRANSLATE-763: SDLXLIFF imports no segments with empty target tags

TRANSLATE-1051: Internal XLIFF reader for internal application translation can not deal with single tags

## [2.6.4] - 2017-10-19

### Added

TRANSLATE-944: Import and Export comments from Across Xliff

TRANSLATE-1013: Improve embedded translate5 usage by a static link

T5DEV-161: Non public VisualReview Plug-In

### Changed

TRANSLATE-1028: Correct wrong or misleading language shortcuts

## [2.6.2] - 2017-10-16

### Added

TRANSLATE-869: Okapi integration for source file format conversion

TRANSLATE-995: Import files with generic XML suffix with auto type detection

TRANSLATE-994: Support RTL languages in the editor

### Changed

TRANSLATE-1012: Improve REST API on task creation

TRANSLATE-1004: Enhance text description for task grid column to show task type

### Bugfixes

TRANSLATE-1011: XLIFF Import can not deal with internal unicodePrivateUseArea tags

TRANSLATE-1015: Reference Files are not attached to tasks

TRANSLATE-983: More tags in OpenTM2 answer than in translate5 segment lead to error

TRANSLATE-972: translate5 does not check, if there are relevant files in the import zip

## [2.6.1] - 2017-09-14

### Added

TRANSLATE-994: Support RTL languages in the editor (must be set in LEK_languages)

TRANSLATE-974: Save all segments of a task to a TM

### Changed

TRANSLATE-925: support xliff 1.2 as import format - improve fileparser to file extension mapping

TRANSLATE-926: ExtJS 6.2 update

TRANSLATE-972: translate5 does not check, if there are relevant files in the import zip

TRANSLATE-981: User inserts content copied from rich text wordprocessing tool

### Bugfixes

TRANSLATE-984: The editor converts single quotes to the corresponding HTML entity

TRANSLATE-997: Reset password works only once without reloading the user data

TRANSLATE-915: JS Error: response is undefined

## [2.5.35] - 2017-08-17

### Changed

TRANSLATE-957: XLF Import: Different tag numbering on tags swapped position from source to target

TRANSLATE-955: XLF Import: Whitespace import in XLF documents

### Bugfixes

TRANSLATE-937: translate untranslated GUI elements

TRANSLATE-925: XLF Import: support xliff 1.2 as import format - several smaller fixes

TRANSLATE-971: XLF Import: Importing an XLF with comments produces an error

TRANSLATE-968: XLF Import: Ignore CDATA blocks in the Import XMLParser

TRANSLATE-967: SDLXLIFF segment attributes could not be parsed

MITTAGQI-42: Changes.xliff filename was invalid under windows and minor issue in error logging

TRANSLATE-960: Trying to delete a task user assoc entry produces an exception

## [2.5.34] - 2017-08-07

### Added

TRANSLATE-925: support xliff 1.2 as import format

### Changed

T5DEV-172: (Ext 6.2 update prework) Quicktip manager instances have problems if configured targets does not exist anymore

T5DEV-171: (Ext 6.2 update prework) Get Controller instance getController works only with full classname

### Bugfixes

TRANSLATE-953: Direct Workers (like GUI TermTagging) are using the wrong worker state

## [2.5.33] - 2017-07-11

### Changed

TRANSLATE-628: Log changed terminology in changes xliff

### Bugfixes

TRANSLATE-921: Saving ChangeAlikes reaches PHP max_input_vars limit with a very high repetition count

TRANSLATE-922: Segment timestamp updates only on the first save of a segment

## [2.5.32] - 2017-07-04

### Changed

TRANSLATE-911: Workflow Notification mails could be too large for underlying mail system

TRANSLATE-906: translation bug: "Mehr Info" in EN

TRANSLATE-909: Editor window - change column title "Target text(zur Importzeit)"

TRANSLATE-894: Copy source to target – FIX

TRANSLATE-907: Rename QM-Subsegments to MQM in the GUI

TRANSLATE-818: internal tag replace id usage with data-origid and data-filename - additional migration script

TRANSLATE-895: Copy individual tags from source to target - ToolTip

TRANSLATE-885: fill non-editable target for translation tasks - compare targetHash to history

small fix for empty match rate tooltips showing "null"

## [2.5.31] - 2017-06-23

### Changed

TRANSLATE-882: Switch default match resource color from red to a nice green

### Bugfixes

TRANSLATE-845: Calling task export on task without segment view produces an error (with enabled SegmentStatistics Plugin)

TRANSLATE-904: json syntax error in match resource plugin

Multiple minor changes/fixes (code comment changes, missing tooltip) 

## [2.5.30] - 2017-06-13

### Added

TRANSLATE-885: fill non-editable target for translation tasks

TRANSLATE-894: Copy source to target

TRANSLATE-895: Copy individual tags from source to target

TRANSLATE-901: GUI task creation wizard

TRANSLATE-902: Pretranslation with Globalese Machine Translation

### Changed

TRANSLATE-296: Harmonize whitespace and unicode special chars protection throughout the import file formats

TRANSLATE-896: Restructure editor menu

## [2.5.27] - 2017-05-29

### Added

TRANSLATE-871: New Tooltip shows segment meta data over segmentNrInTask column

TRANSLATE-878: Enable GUI JS logger TheRootCause

TRANSLATE-877: Make Worker URL separately configurable

### Changed

TRANSLATE-823: ignore sdlxliff bookmarks for relais import check

TRANSLATE-870: Enable MatchRate and Relays column per default in ergonomic mode

TRANSLATE-857: change target column names in the segment grid

TRANSLATE-880: XLF import: Copy source to target, if target is empty or does not exist

TRANSLATE-897: changes.xliff generation: alt-trans shorttext for target columns must be changed

### Bugfixes

TRANSLATE-875: Width of relays column is too small

TRANSLATE-891: OpenTM2 answer with Unicode characters and internal tags produces invalid HTML in answer

TRANSLATE-888: Mask tab character in source files with internal tag

TRANSLATE-879: SDLXliff and XLF import does not work with missing target tags

## [2.5.26] - 2017-04-24

### Added

TRANSLATE-871: New Tooltip should show segment meta data over segmentNrInTask column

### Changed

TRANSLATE-823: ignore sdlxliff bookmarks for relais import check

TRANSLATE-870: Enable MatchRate and Relais column per default in ergonomic mode

### Bugfixes

TRANSLATE-875: Width of relais column is too small

## [2.5.25] - 2017-04-06

### Changed

MITTAGQI-36: Add new license plug-in exception

## [2.5.24] - 2017-04-05

### Bugfixes

TRANSLATE-850: Task can not be closed when user was logged out in the meantime

## [2.5.23] - 2017-04-05

### Changed

Included OpenTM2 Community Edition updated to Version 1.3.4.2

## [2.5.22] - 2017-04-05

### Changed

TRANSLATE-854: Change font-size in ergo-mode to 13pt

### Bugfixes

TRANSLATE-849: wrong usage of findRecord in frontend leads to wired errors

TRANSLATE-853: installer fails with "-" in database name

## [2.5.14] - 2017-03-30

### Added

TRANSLATE-807: Change default editor mode to ergonomic mode

TRANSLATE-796: Enhance concordance search

TRANSLATE-826: Show only a maximum of MessageBox messages

TRANSLATE-821: Switch translate5 to Triton theme

TRANSLATE-502: OpenTM2-Integration into MatchResource Plug-In

### Changed

TRANSLATE-820: Generalization of Languages model

TRANSLATE-818: internal tag replace id usage with data-origid and data-filename

MITTAGQI-30: Update license informations

### Bugfixes

TRANSLATE-833: Add application locale to the configurable Help URL

TRANSLATE-839: Ensure right character set of DB import with importer

TRANSLATE-844: roweditor minimizes its height

TRANSLATE-758: DbUpdater under Windows can not deal with DB Passwords with special characters

TRANSLATE-805: show match type tooltip also in row editor

## [2.5.9] - 2017-01-23

### Bugfixes

fixing an installer issue with already existing tables while installation

TRANSLATE-783: Indentation of fields

## [2.5.7] - 2017-01-19

### Bugfixes

TRANSLATE-767: Changealike Window title was always in german

TRANSLATE-787: Translate5 editor does not start anymore - on all installed instances

TRANSLATE-782: Change text in task creation pop-up

TRANSLATE-781: different white space inside of internal tags leads to failures in relais import

TRANSLATE-780: id column of LEK_browser_log must not be NULL

TRANSLATE-768: Db Updater complains about Zf_worker_dependencies is missing

## [2.5.6] - 2016-11-04

### Changed

Content changes in the pages surround the editor

### Bugfixes

TRANSLATE-758: DbUpdater under Windows can not deal with DB Passwords with special characters

TRANSLATE-761: Task must be reloaded when switching from state import to open

## [2.5.2] - 2016-10-26

### Added

TRANSLATE-726: New Column "type" in ChangeLog Plugin

TRANSLATE-743: Implement filters in change-log grid

### Changed

improved worker exception logging

TRANSLATE-759: Introduce config switch to set application language instead of browser recognition

TRANSLATE-751: Updater must check for invalid DB settings

TRANSLATE-612: User-Authentication via API - enable session deletion, login counter

TRANSLATE-644: enable editor-only usage in translate5 - enable direct task association

TRANSLATE-750: Make API auth default locale configurable

### Bugfixes

TRANSLATE-760: The source and target columns are missing sometimes after import for non PM users

TRANSNET-10: Login and passwd reset page must be also in english

TRANSLATE-684: Introduce match-type column - fixing tests

TRANSLATE-745: double tooltip on columns with icon in taskoverview

TRANSLATE-749: session->locale sollte an dieser Stelle bereits durch LoginController gesetzt sein

TRANSLATE-753: change-log-window is not translated on initial show

## [2.5.1] - 2016-09-27

### Added

TRANSLATE-637: Inform users about new features

TRANSLATE-137: Maintenance Mode

TRANSLATE-680: Automatic substituations of tags for repetitions

TRANSLATE-612: User-Authentication via API

TRANSLATE-664: Integrate separate help area in translate5 editor

TRANSLATE-684: Introduce match-type column

TRANSLATE-644: enable editor-only usage in translate5

TRANSLATE-718: Introduce a config switch to disable comment export (default is to enable export)

TRANSLATE-625: Switch Task-Import and -export to worker-architecture

TRANSLATE-621: Implement task status "error"

### Changed

TRANSLATE-646: search for "füll" is finding the attribute-value "full", that is contained in every internal tag

TRANSLATE-750: Make API auth default locale configurable

### Bugfixes

TRANSLATE-725: Filtering status column in task overview throws error

TRANSLATE-727: Filtering source language column in task overview throws an error

TRANSLATE-728: Missing column title for match resource column

several

TRANSLATE-715: Fix MQM short cut labels

TRANSLATE-749: session locale fix

## [2.4.16] - 2016-08-04

### Added

TRANSLATE-711: Check-Script for translate-683

enable application zip override on commandline

### Changed

TRANSLATE-710: change generated dates in changes.xliff to DateTime::ATOM format

TRANSLATE-705: Single click leads to opening of segment

TRANSLATE-712: remote sorting not working in task and user grid

TRANSLATE-713: JS Error when opening segments with terminology with unknown term status

### Changed - for supporters only

TRANSLATE-421: Display TM-Assoc in task-Overview panel & Task-Assoc in TM-Overview panel
             Only available for supporters of the crowdfunding until the crowdfunding is fully financed,
             see https://www.startnext.com/joined-os-translation-system

## [2.4.14] - 2016-07-27

### Added

TRANSLATE-707: Export comments to sdlxliff

TRANSLATE-684: adding a matchRateType column

translate5 Plugins: added support for translations, public files and php controllers

### Added - for supporters only

TRANSLATE-421: translate5 connects and uses results from third party TM (openTM2) and MT (Moses MT) resources
             Only available for supporters of the crowdfunding until the crowdfunding is fully financed,
             see https://www.startnext.com/joined-os-translation-system

### Changed

TRANSLATE-706: Check during relais import, if source of relais file is identical to source of to be translated file

TRANSLATE-689: Files containing empty segments cannot be imported in Transit

TRANSLATE-701: remove legacy content tag export code

TRANSLATE-700: Move regexInternalTags from config to class constant 

## [2.4.9] - 2016-06-02

### Changed

TRANSLATE-678: Diff Export is destroying entities in certain rare cases

TRANSLATE-670: Keyboard short cut collision under windows: 
              CTRL + ALT + DIGIT changed to ALT + S and then DIGIT
              CTRL + ALT + C changed ALT + C

TRANSLATE-631: ExtJS6 Update, fixes (related to keyboard shortcuts)

TRANSLATE-682: translate5 export contains closing div tags from termtagger: PORTAL-88

TRANSLATE-683: repetition editor changes the source, even if it is non-editable

TRANSLATE-686: Autostate calculation in ChangeAlike handling is wrong in some circumstances

## [2.4.8] - 2016-05-06

### Added

integrate crowdfunding success in frontpage

### Changed

TRANSLATE-631: ExtJS6 Update, fixes (IE-warnmessage, errors related to shortcut CTRL-G)

## [2.4.7] - 2016-04-25

### Added

TRANSLATE-679: Notify User about outdated browser

### Changed

TRANSLATE-631: ExtJS6 Update, fixes

TRANSLATE-668: Termtagger config GUI repaired

TRANSLATE-671: Improve filemap performance (memory peak on huge tasks)

## [2.4.6] - 2016-04-06

### Changed

TRANSLATE-631: ExtJs 6 Update, several fixes

## [2.4.5] - 2016-03-17

### Added

TRANSLATE-586: Allow user only to add MQM-tags, but not to edit the content

TRANSLATE-631: ExtJs 6 Update, including new features:
- decoupling segment editor from the grid
- segment editor can be moved vertically
- the opened segment stays open, regardless where the other segments are scrolled
- Navi Button to scroll back to the opened segment

TRANSLATE-598: Show count of filtered segments in GUI

### Changed

TRANSLATE-659: Multiple tags of the same type are producing DomQuery warnings

TRANSLATE-218: enable MQM for empty strings / missing content

TRANSLATE-578: Change MQM-syntax in exported CSV

TRANSLATE-622: Change order of the save and cancel button in the meta panel

TRANSLATE-654: Improve tag protection and regex-based protection in CSV files

TRANSLATE-653: Stop import, if TBX-file is given but does not contain entries for one of the selected languages

## [2.3.103] - 2016-02-04

### Added

TRANSLATE-576: Added Keyboard shortcuts for most common actions

TRANSLATE-216: Introduced a user specific segment watch-list

TRANSLATE-641: Revert segment to initial version

TRANSLATE-653: Stopping import, if given TBX-file does not contain entries for one of the selected languages

TRANSLATE-635: lock segments in translate5 that are locked in original bilingual system

TRANSLATE-640: make maxParallelProcesses for all other worker types configurable

TRANSLATE-627: Make configurable, if unfiltered statistic file is generated or not

TRANSLATE-620: add columns for number of chars and lines per file to statistics

### Changed

TRANSLATE-652: transNotDefined in XliffTermTagger-Responses leads to duplicate CSS-class definitions

TRANSLATE-655: Fixed sql-error in Installer on sql-import of new installation from the scratch

TRANSLATE-650: switch XliffTermTagger version checking to new version output

TRANSLATE-648: MQM-Shortcut-Hint does not show correct shortcuts

TRANSLATE-594: Fixed entity encode on import and decode on export of CSV files

TRANSLATE-624: don't copy icons in terminology portlet of editor

## [2.3.102] - 2015-12-09

### Added

TRANSLATE-614: JS-based serverside Log of Browser-Version of the user

TRANSLATE-619: Import statistics: configurable value for generating statistic tables for single language pairs

### Changed

TRANSLATE-611: Fixed Error-Message "Terme"

TRANSLATE-610: Enhance Error-Message on tag error in editor

TRANSLATE-615: Repetition editor sets wrong autostate for unchanged source match with different target content

TRANSLATE-609: Improve error message on receiving a termtagger error while loading TBX

TRANSLATE-608: Internal space tag is not reconverted in changes.xml

TRANSLATE-607: DB Deadlock on taskUserAssoc clean up

TRANSLATE-604: Termtagger errors when importing already imported taskGuid
improve striptermtags error output

TRANSLATE-623: Change segment grid column order

TRANSLATE-622: Change order of the save and cancel button in the meta panel

TRANSLATE-598: Show count of filtered segments in GUI

