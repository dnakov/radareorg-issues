# radare2-webui Open Issues Review

*Generated 2026-03-18 — 40 issues reviewed*

## Summary

| Status | Count | % |
|--------|------:|--:|
| ✅ likely_resolved | 6 | 15% |
| 🗑️ obsolete | 5 | 12% |
| 🔧 still_open | 29 | 72% |
| **Total** | **40** | |

### Closeable confidence breakdown

| Confidence | Resolved | Obsolete | Total |
|:----------:|--------:|---------:|------:|
| 🟢 5 | 4 | 1 | 5 |
| 🔵 4 | 2 | 3 | 5 |
| 🟡 3 | 0 | 1 | 1 |

## ✅ Likely Resolved (6)

### Confidence 🟢 5 (4)

<details>
<summary>Click to expand 4 issues</summary>

#### [#141](https://github.com/radareorg/radare2-webui/issues/141) — Add view graph entry in contextual menu of the disasm
*9y old · 0 comments*

The disassembly context menu in Disassembly.js contains a 'view graph' entry: { aoj: false, name: 'view graph', shortcut: 'G', fct: function loadgraph() { return uiContext.navigateTo(Widgets.DISASSEMBLY_GRAPH);}}. Right-clicking in the disassembly shows a context menu with a graph option that navigates to the graph widget. This directly addresses the feature request.

---

#### [#125](https://github.com/radareorg/radare2-webui/issues/125) — Add an option to enable asm.emu and toggle asm.emustr in /m settings
*9y old · 1 comments*

The SettingsWidget.js has a dedicated 'Emulator' section (drawEmulator) with two switches: 'Enable ESIL' (asm.emu) and 'Enable ESIL (Strings Only)' (emu.str). The R2Wrapper.js defines ASMEMU and ASMEMUSTR settings that map to 'e asm.emu=' and 'e emu.str=' r2 commands. A commenter on the issue even asked to close it since the PR was merged. This feature request has been fully implemented.

---

#### [#124](https://github.com/radareorg/radare2-webui/issues/124) — Add "analyze references" in the analysis panel
*9y old · 0 comments*

The AnalysisCard.js in the overview panel includes 'Analyse References' with the 'aar' command as one of the analysis methods. The FunctionsWidget.js also has an 'aar' button, and the disassembly context menu includes aar. This feature has been implemented in multiple places.

---

#### [#119](https://github.com/radareorg/radare2-webui/issues/119) — Add button in settings to reset settings
*9y old · 0 comments*

The SettingsWidget.js has a 'Reset configuration' section (drawReset) with a RESET button that calls r2Settings.resetAll(). The SettingsManager.resetAll() method clears localStorage and reloads all defaults. This feature request has been fully implemented.

---

</details>

### Confidence 🔵 4 (2)

<details>
<summary>Click to expand 2 issues</summary>

#### [#151](https://github.com/radareorg/radare2-webui/issues/151) — Install fails: Unable to find suitable version for material-design-lite
*8y old · 3 comments*

The /m UI's package.json now lists material-design-lite ^1.3.0 as a direct npm dependency rather than relying on bower to resolve conflicting versions. The package-lock.json shows material-design-lite 1.3.0 resolved. The original issue was a bower dependency conflict between mdl-selectfield requiring ~1.1.3 and the main project requiring ^1.3.0. By pinning ^1.3.0 directly in package.json, this conflict is avoided. The commenter also noted that material design is already shipped with r2.

---

#### [#50](https://github.com/radareorg/radare2-webui/issues/50) — Add statusbar line
*9y old · 2 comments*

The statusbar has been implemented with a statusbar element, statusMessage function, multiple display modes (LINE, HALF, FULL), tabs (LOGS, CONSOLE), and toggle/fullscreen capabilities. The statusbar.legacy.js implements clicking to open, console tabs, and status messages. A commit reference (b08c6d1) was noted as 'half done'. While not all the originally requested sub-features are complete (assembler/disassembler, calculator, notes tabs are missing), the core statusbar line with expandable console has been implemented.

---

</details>

## 🗑️ Obsolete (5)

### Confidence 🟢 5 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#101](https://github.com/radareorg/radare2-webui/issues/101) — Integration with Viper web interface
*9y old · 1 comments*

No Viper integration exists in the codebase. Viper (viper-framework) is a binary analysis framework that had its own web UI. This was a speculative integration request from 2016. The Viper project itself has not been actively maintained. This feature request is obsolete.

---

</details>

### Confidence 🔵 4 (3)

<details>
<summary>Click to expand 3 issues</summary>

#### [#158](https://github.com/radareorg/radare2-webui/issues/158) — /up/test.bin not found
*7y old · 4 comments*

This is a user configuration issue, not a bug in the webui. The user was trying to run the webui from a separate Apache server rather than through r2's built-in HTTP server. The upload functionality requires r2's http.upload=true setting and only works with r2's built-in server. The comments explain the solution. The issue is a support question that has been answered, and the project likely does not intend to support running from external web servers with upload functionality.

---

#### [#138](https://github.com/radareorg/radare2-webui/issues/138) — Embedding r2 webui into IPython notebook (or in reverse order)
*9y old · 0 comments*

This was a speculative feature request from 2017 to integrate with IPython/Jupyter notebooks. No IPython or Jupyter integration exists in the codebase. The project has moved in a different direction, and r2 now has other interfaces (r2pipe, r2frida, etc.) for programmatic integration. Modern r2 has r2pipe-python which can be used in Jupyter notebooks directly. This feature request is obsolete as the ecosystem has evolved.

---

#### [#73](https://github.com/radareorg/radare2-webui/issues/73) — Run this one vs embedded in main radare2 repo on the cloud.rada.re
*9y old · 1 comments*

This was about deploying the webui on cloud.rada.re with auto-pull from the repo. This is an infrastructure/deployment concern from 2016, not a code issue. The suggestion was to handle it in the dockers repo. This is an ops task that is obsolete in the current context.

---

</details>

### Confidence 🟡 3 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#54](https://github.com/radareorg/radare2-webui/issues/54) — Click on function doesn't work
*9y old · 2 comments · `/p`*

This is specific to the /p (panels) UI. The /p UI uses jQuery-based code and has its own function list handling. The bug was confirmed as specific to /p. The /p UI appears to be a legacy interface alongside the more actively developed /m UI. The codebase has not had significant changes to /p, but this is a very old issue (2016) on a legacy UI. Likely obsolete given the age and that /m is the primary UI.

---

#### [#30](https://github.com/radareorg/radare2-webui/issues/30) — /p show locs instead of syms in arm binary
*9y old · 0 comments*

This was moved from a radare2 core issue about ARM symbol display in the /p webui. It is likely an r2 core issue rather than a webui issue. The /p UI is a legacy interface. The issue is from 2016 and relates to how r2 resolves symbols for ARM binaries, which has seen many improvements in r2 core since then. Likely obsolete.

---

#### [#8](https://github.com/radareorg/radare2-webui/issues/8) — Button for saving project doesn't work in Webui & OS Windows
*10y old · 1 comments*

This is from 2016 about the /p UI on Windows. The issue involves running 'Ps' command from the webui resulting in empty project files. This is likely an r2 core issue with how the HTTP server handles the Ps command on Windows, not a webui bug. The /p UI is legacy, and the r2 project system has been significantly reworked since 2016. Likely obsolete due to age and r2 core changes.

---

</details>

## 🔧 Still Open (29)

### Confidence 🟢 5 (9)

<details>
<summary>Click to expand 9 issues</summary>

#### [#228](https://github.com/radareorg/radare2-webui/issues/228) — Integrate markmap for the callgraphs
*11mo old · 0 comments*

No evidence of markmap integration anywhere in the codebase. No markmap dependency in any package.json. The callgraph currently uses ASCII art (agf) rendered in a pre element. This is a feature request that has not been implemented.

---

#### [#136](https://github.com/radareorg/radare2-webui/issues/136) — Use jsonTree widget
*9y old · 0 comments*

No jsonTree library is referenced anywhere in the codebase. No JSON tree visualization widget exists. The feature has not been implemented.

---

#### [#110](https://github.com/radareorg/radare2-webui/issues/110) — Allow pinch-zoom in graph for /m
*9y old · 0 comments · `/m`*

No touch event handling (touchstart, touchmove, touchend, gesturechange) or pinch-zoom logic exists in the graph widget (DisassemblyGraphWidget.js). The graph is rendered as ASCII art in a pre element with basic overflow:auto scrolling. No zoom functionality of any kind is implemented.

---

#### [#55](https://github.com/radareorg/radare2-webui/issues/55) — Add button to reopen
*9y old · 0 comments · `/m`*

No 'oo+' (reopen read-write) or 'ood' (relaunch process) commands are exposed through any button in the /m UI. Searching for 'oo+' and 'ood' in the /m codebase yields no results. This feature has not been implemented.

---

#### [#41](https://github.com/radareorg/radare2-webui/issues/41) — Slide split (vert/horizontal) with click+drag
*9y old · 2 comments · `enhancement` `/m`*

No drag-to-resize split panel functionality exists in the /m UI. The layout uses FlexContainer and ContainerZone classes, but these do not implement draggable resizing. The comments reference jQuery draggable/resizable over iframes but no such implementation was added.

---

#### [#23](https://github.com/radareorg/radare2-webui/issues/23) — Toggle to show/hide comments in graph
*10y old · 0 comments · `/m`*

The DisassemblyGraphWidget renders ASCII art graph via 'agf|H' with no options to toggle comments. The context menu for the disassembly includes a 'view graph' entry but the graph view itself has no comment toggle. The disassembly context menu comment in Disassembly.js line 657 shows '// highlight word' is commented out, suggesting graph customization features were considered but not implemented.

---

#### [#19](https://github.com/radareorg/radare2-webui/issues/19) — Live search in flags, strings, imports panel...
*10y old · 0 comments · `/m`*

The FlagsWidget shows a list of flags in a table but has no search/filter input. The SearchWidget exists but is a separate widget for searching binary content (hex, string, code, ROP), not for filtering existing panel content. No live/incremental search filtering exists in the flags, strings, or imports panels.

---

#### [#17](https://github.com/radareorg/radare2-webui/issues/17) — /m graph addresses links must scroll to the bb
*10y old · 0 comments · `/m`*

The DisassemblyGraphWidget renders ASCII art graph. The formatOffsets helper creates clickable links from addresses, but clicking them seeks to the address (navigating away from the graph). No within-graph scrolling to basic blocks is implemented. The graph has no anchor-based navigation.

---

#### [#13](https://github.com/radareorg/radare2-webui/issues/13) — WebUI can't do "real time" collaboration
*10y old · 0 comments*

No WebSocket, Server-Sent Events, or polling-based real-time update mechanism exists in the webui. The r2.js library has a basic autorefresh function but it just polls the server at intervals for a single client. No multi-client notification or the 'T' command integration is implemented. Real-time collaboration remains unimplemented.

---

#### [#12](https://github.com/radareorg/radare2-webui/issues/12) — Follow WebAccessibility rules for webui
*10y old · 0 comments*

No ARIA attributes (aria-label, aria-role, etc.) are used in the /m UI's HTML or JavaScript-generated DOM. The index.html and dynamically created elements lack accessibility attributes. Material Design Lite provides some baseline accessibility but the custom widgets and dynamic content do not follow WAI guidelines.

---

#### [#1](https://github.com/radareorg/radare2-webui/issues/1) — Visual backtraces
*10y old · 0 comments*

No backtrace visualization exists in the codebase. JointJS (the suggested library) is not referenced anywhere. The debugger widget exists but does not include backtrace visualization. This feature has not been implemented.

---

</details>

### Confidence 🔵 4 (9)

<details>
<summary>Click to expand 9 issues</summary>

#### [#173](https://github.com/radareorg/radare2-webui/issues/173) — Static Gzip support for the r2 webserver
*5y old · 0 comments*

The /t (tiled) UI does include gulp-gzip in its package.json build dependencies, suggesting some gzip build support exists for that UI. However, the core feature request is about r2's HTTP server serving pre-compressed .gz files with Content-Encoding headers, which is a server-side feature in radare2 core, not in the webui repo. No evidence of .gz file serving logic in the webui codebase. The feature remains unimplemented.

---

#### [#114](https://github.com/radareorg/radare2-webui/issues/114) — Add two themes for /m (light | dark)
*9y old · 0 comments · `/m`*

The /m UI has color theme support via the r2 'eco' command (color themes in settings), and some widgets have a 'dark' CSS class. However, there is no explicit light/dark theme toggle for the /m UI itself. The widgets use hardcoded dark backgrounds (e.g., backgroundColor = '#202020' or '#303030'). The Settings panel has a color theme selector that changes r2's color scheme but not the webui's own light/dark appearance. A full light/dark theme toggle has not been implemented.

---

#### [#99](https://github.com/radareorg/radare2-webui/issues/99) — Closing the project in /m results in 404 open.html
*9y old · 1 comments*

The project_management.legacy.js still redirects to 'open.html' when closing or opening a project (location.href = 'open.html'). However, no open.html file exists in the /m directory (only index.html and test/index.html). The /m menu also has a link to '../open.html' which would point to www/open.html, but that file does not exist either. This 404 issue is still present in the code.

---

#### [#98](https://github.com/radareorg/radare2-webui/issues/98) — Implement /upload and /open in /m
*9y old · 0 comments*

The /m UI has menu items linking to '../open.html' but no dedicated open/upload page exists that works with /m. The www/upload.html is a minimal upload form at the root level. The /m UI does not have its own integrated upload or file open functionality. The project_management.legacy.js references open.html but this file doesn't exist in /m.

---

#### [#97](https://github.com/radareorg/radare2-webui/issues/97) — Move notes from comments->notes to statusbar
*9y old · 0 comments · `question`*

The NotesWidget exists as a separate widget accessible from the Comments widget (it has a 'Back to Comments' button). The statusbar has tabs for LOGS and CONSOLE but does not include a NOTES tab. The notes have not been moved to the statusbar as requested.

---

#### [#65](https://github.com/radareorg/radare2-webui/issues/65) — scrollTop when clicking the % graphs
*9y old · 0 comments · `/m`*

The GraphCard.js creates SVG pie charts for code, data, strings, and functions in the overview. Clicking them navigates to different widgets (DISASSEMBLY, HEXDUMP, etc.) but there is no scrollTop call when clicking the charts. The charts use event listeners that call r2Wrapper.seek() or uiContext.navigateTo() without explicit scroll-to-top behavior.

---

#### [#56](https://github.com/radareorg/radare2-webui/issues/56) — /m graph configurable
*9y old · 0 comments*

The graph in /m (DisassemblyGraphWidget.js) renders ASCII art with hardcoded color settings (inColor = true, white text). None of the requested features are implemented: no comment toggle for graph, no ESIL view in graph, no color theme selection for graph, no font selection, no centering on first block. The graph widget is minimal with no configuration options.

---

#### [#47](https://github.com/radareorg/radare2-webui/issues/47) — On /, Display an error/warning or disable upload when http.upload == false
*9y old · 1 comments*

The root index.html and upload.html show the upload form unconditionally without checking http.upload status. No JavaScript code queries the http.upload r2 config to conditionally show or hide the upload UI. The commenter noted this needs to be done in both r2 and the webui. It has not been implemented in the webui.

---

#### [#29](https://github.com/radareorg/radare2-webui/issues/29) — Better Visualization
*10y old · 0 comments*

This was a broad feature request for D3.js-based visualizations (callgraphs, function sizes as word clouds, section/flag/basic block treemaps, etc.). The /p UI uses D3 in bower.json and the enyo UI uses d3 in its bower.json, but the /m UI does not use D3 for any of the suggested visualization types. The GraphCard in /m uses simple SVG pie charts. None of the advanced D3 visualizations suggested have been implemented.

---

#### [#11](https://github.com/radareorg/radare2-webui/issues/11) — WebUI should have an (options bar at the top showing sections)
*10y old · 0 comments*

The /m UI has a navigation drawer and overview with pie charts for code/data/strings/functions sections, but no options bar at the top showing sections with a seek arrow like IDA. The enyo UI was mentioned as having this as a POC but being unusable. The /m UI does not have a section navigation bar with current offset indicator.

---

#### [#10](https://github.com/radareorg/radare2-webui/issues/10) — Graph-related issues
*10y old · 1 comments*

Checklist status: [ ] Draggable background - not implemented, the /m graph is ASCII art in a pre element. [x] z-index issues with minimap - the /m graph doesn't use minimap/js-graph-it. [ ] Real-time minimap dragging - not applicable to current ASCII art graph. The /graph/ standalone page uses js-graph-it which has drag support but has its own layout issues. The fundamental graph rendering approach in /m (ASCII art) means these issues remain or are not applicable.

---

</details>

### Confidence 🟡 3 (8)

<details>
<summary>Click to expand 8 issues</summary>

#### [#186](https://github.com/radareorg/radare2-webui/issues/186) — Can't scroll completely down in disassembler output.
*4y old · 0 comments*

The disassembly scrolling is handled via InfiniteScrolling.js and the Disassembly module. The reported bug (screen goes black and jumps when scrolling to the bottom) relates to how the infinite scrolling reloads content. The code still uses the same chunk-based infinite scrolling approach that could exhibit this behavior. Issue #159 reports the same fundamental problem. With only one commit in the shallow clone, there is no evidence of a targeted fix for this scrolling behavior.

---

#### [#159](https://github.com/radareorg/radare2-webui/issues/159) — Can not scroll properly using webmode inside disassembly window
*7y old · 0 comments*

Same fundamental issue as #186. The disassembly infinite scrolling implementation uses chunk-based rendering that auto-seeks when reaching boundaries. This auto-seeking behavior is likely what causes the 'jump back to middle' effect described in the issue. The scrolling architecture has not fundamentally changed.

---

#### [#137](https://github.com/radareorg/radare2-webui/issues/137) — The enyo and material web interfaces are vulnerable to XSS
*9y old · 4 comments*

The codebase extensively uses innerHTML assignments without sanitization throughout the /m UI (ui.legacy.js, statusbar.legacy.js, console.legacy.js, Table.js, Inputs.js, etc.). The reported XSS vector is through binary strings displayed in the disassembly window. While the formatOffsets helper creates DOM elements rather than using innerHTML for the disassembly, many other parts of the UI still use unsanitized innerHTML. The comments indicate confusion about whether this is a webui or r2 core issue. No comprehensive XSS sanitization has been added.

---

#### [#130](https://github.com/radareorg/radare2-webui/issues/130) — Honor cfg.fortunes.tts in the webui
*9y old · 0 comments*

The /m UI has a TTS toggle in settings (USE_TTS) and a Speak.js helper that uses the browser's SpeechSynthesis API. There is also a FortunesCard in the overview. However, there is no code that checks the r2 cfg.fortunes.tts setting and ties it to the webui's TTS behavior. The webui TTS and the r2 config setting remain independent. The issue specifically asks to honor the r2 config setting, which is not done.

---

#### [#116](https://github.com/radareorg/radare2-webui/issues/116) — Use `aod` to describe instruction under the mouse with a tooltip
*9y old · 5 comments · `/m`*

The settings have a 'DescribeOps' toggle that sets asm.describe=true/false in r2, which adds instruction descriptions inline in the disassembly output. However, the original request was for a tooltip on mouse hover showing aod output, not an inline description. The last comment from trufae suggests using asm.describe as a workaround, effectively saying the tooltip approach won't be implemented. Partially addressed but the specific tooltip UX was never built.

---

#### [#115](https://github.com/radareorg/radare2-webui/issues/115) — Add more vertical space to the uiSwitch butons
*9y old · 1 comments · `/m`*

The uiSwitch function in ui.legacy.js creates Material Design Lite switch components. No specific CSS or styling changes for increased vertical spacing were found. The original request was to improve touch-screen usability. The collaborator asked for clarification about which buttons, and no follow-up occurred. The styling issue likely remains.

---

#### [#100](https://github.com/radareorg/radare2-webui/issues/100) — Fix /graph/
*9y old · 0 comments · `/m`*

The /graph/ directory exists with js-graph-it.js (a JavaScript graph layout library) and index.html. The /m UI uses ASCII art graphs via the agf command rather than the /graph/ HTML graph. The issue requests fixing /graph/ or integrating it into /m. The /m graph widget (DisassemblyGraphWidget.js) uses ASCII art, not the js-graph-it library. The /graph/ standalone page still exists but its integration status is unclear.

---

#### [#94](https://github.com/radareorg/radare2-webui/issues/94) — paginate on top (see comments for example) In /m
*9y old · 0 comments · `/m`*

The disassembly uses InfiniteScrolling for forward pagination, but there is no evidence of backward/upward pagination being implemented. The DisassemblyNavigator handles seeking forward and backward but the pagination UX for scrolling up is not clearly addressed.

---

#### [#69](https://github.com/radareorg/radare2-webui/issues/69) — Enhance and integrate /graph into /m
*9y old · 2 comments · `/m`*

The /m UI has a DisassemblyGraphWidget that uses ASCII art via 'agf|H' command. However, the /graph/ HTML-based graph (using js-graph-it.js with draggable blocks) has not been integrated into /m. The comments requested using r2's layout export, choosing between ASCII and HTML graphs in settings, and adding xref/ref graph buttons. None of these enhancements have been fully implemented. The 'view graph' context menu entry exists but only shows ASCII art.

---

#### [#66](https://github.com/radareorg/radare2-webui/issues/66) — : key toggle console and enhance statusbar
*9y old · 0 comments · `/m`*

The statusbar has a console toggle (Tab.CONSOLE) and can switch between LINE, HALF, and FULL modes. A terminal input is available. However, the requested features (tabs for logs, console, assemble/disassemble, encode/decode, calculator, notes accessible from keyboard) are not fully implemented. Only LOGS and CONSOLE tabs exist in the statusbar.

---

#### [#63](https://github.com/radareorg/radare2-webui/issues/63) — Make the graph view more accessible
*9y old · 1 comments · `/m`*

The checklist items: [x] Toggle between disasm and graph - partially done via context menu 'view graph' entry and graph widget's back button. [ ] Center bbgraph on current node - not implemented, no centering logic. [ ] Add callgraph for xrefs - not implemented. [ ] Add full program callgraph view - not implemented. Only the first item has been addressed. The graph view remains basic ASCII art without the requested enhancements.

---

#### [#52](https://github.com/radareorg/radare2-webui/issues/52) — Stand out the seek position
*9y old · 0 comments*

The disassembly view uses formatOffsets to create clickable offset links. There may be some highlighting via r2's color output (the graph uses agf|H for HTML coloring). However, no explicit 'current seek address' highlighting was found in the Disassembly.js rendering code. The seek position may be indirectly visible through r2's output formatting but is not explicitly highlighted by the webui.

---

#### [#5](https://github.com/radareorg/radare2-webui/issues/5) — Better disassembly
*10y old · 0 comments*

Checklist: [ ] Change color theme - partially done via Settings theme selector. [ ] Show/hide bytes, lines, references, asmemu/emustr - partially done, Settings has bytes toggle, asm.emu toggle, and DescribeOps toggle. [ ] All numbers should be clickable - formatOffsets creates clickable offset links. [ ] Support multiple columns for horizontal ref walking - not implemented. Some items have been partially addressed but the overall request for a more configurable disassembly view remains open.

---

</details>

### Confidence 🟠 2 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#85](https://github.com/radareorg/radare2-webui/issues/85) — Fix glitch in statusbar
*9y old · 0 comments*

The original issue showed a visual glitch in the statusbar with a screenshot. The statusbar implementation in statusbar.legacy.js is complex with multiple modes (LINE, HALF, FULL) and tab switching. Without being able to reproduce the exact glitch, it's difficult to confirm whether it has been fixed. The statusbar code appears to have had some work done but the specific glitch may or may not persist.

---

</details>
