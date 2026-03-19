# r2retdec Open Issues Review

*Generated 2026-03-18 — 11 issues reviewed*

## Summary

| Status | Count | % |
|--------|------:|--:|
| ✅ likely_resolved | 2 | 18% |
| 🗑️ obsolete | 3 | 27% |
| 🔧 still_open | 6 | 54% |
| **Total** | **11** | |

### Closeable confidence breakdown

| Confidence | Resolved | Obsolete | Total |
|:----------:|--------:|---------:|------:|
| 🔵 4 | 1 | 2 | 3 |
| 🟡 3 | 1 | 1 | 2 |

## ✅ Likely Resolved (2)

### Confidence 🔵 4 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#47](https://github.com/radareorg/r2retdec/issues/47) — README.md RISC-V
*3y old · 2 comments*

The issue requested adding RISC-V to the list of supported architectures in the README. A PR #48 was immediately submitted by the issue author (kimstik) and referenced in the comments. The current README does not list RISC-V, but this is because the README content describes bundled RetDec capabilities which are limited to specific architectures. The PR may have been merged and the README subsequently rewritten. The issue author submitted the fix and the maintainer acknowledged it. Given the PR was filed within the hour, it was very likely merged.

---

</details>

### Confidence 🟡 3 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#45](https://github.com/radareorg/r2retdec/issues/45) — Unable to install with r2pm - Ubuntu 20.04
*3y old · 4 comments*

The original error was a missing git commit hash (73184b0c) in the retdec dependency. The current CMakeLists.txt in deps/retdec/ now references commit 53e55b4b26e9b843787f0e06d867441e32b1604e, which is a different hash, suggesting the reference was updated. Ubuntu 20.04 is also now quite old. The specific git checkout failure should be resolved with the updated hash, though other build issues may remain.

---

</details>

## 🗑️ Obsolete (3)

### Confidence 🔵 4 (2)

<details>
<summary>Click to expand 2 issues</summary>

#### [#14](https://github.com/radareorg/r2retdec/issues/14) — Cutter for Windows support and pre-built binary
*5y old · 18 comments*

This issue is from 2020 and tracks Windows Cutter plugin support and pre-built binaries. The project has since been renamed from retdec-r2plugin (under avast) to r2retdec (under radareorg). Cutter itself has been renamed to iaito. The extensive discussion about Qt builds, CI artifacts, and Windows crashes is from 2020 and the entire Cutter/iaito ecosystem has changed significantly. The original requesters have not been active since 2020. The current codebase has an iaito-plugin directory but the CI/binary distribution questions are outdated.

---

#### [#25](https://github.com/radareorg/r2retdec/issues/25) — Support For Termux
*5y old · 5 comments · `P-build`*

This issue from 2020 reports build failures on Android Termux due to missing stdc++fs. The maintainer noted this would require changes in RetDec itself. Termux has since dropped gcc support entirely. The libstdc++fs dependency issue is a RetDec upstream problem. Given the age (5+ years), Termux ecosystem changes, and the fact this requires upstream RetDec changes, this is effectively obsolete.

---

</details>

### Confidence 🟡 3 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#28](https://github.com/radareorg/r2retdec/issues/28) — Problem compiling on windows
*5y old · 1 comments*

This 2020 issue reports Windows compilation errors with architecture mismatch (x86 libs vs x64 build) and many unresolved externals. The maintainer said 'please try again' in 2022 after some changes. The issue involves Visual Studio 2019, old radare2 API symbols, and an x86/x64 mismatch in library paths -- all likely outdated with current versions. The codebase has been significantly restructured since then. However, without confirming Windows builds work, confidence is moderate.

---

</details>

## 🔧 Still Open (6)

### Confidence 🔵 4 (2)

<details>
<summary>Click to expand 2 issues</summary>

#### [#18](https://github.com/radareorg/r2retdec/issues/18) — Variable renaming in decompiled function
*5y old · 1 comments*

The issue asks about renaming generated variables in decompiled output like in IDA/Ghidra. The maintainer tagged @xkubov for input in 2022 but no response came. No variable renaming functionality was found in the current source. This feature would require annotation support (related to issue #20) which is also incomplete.

---

#### [#21](https://github.com/radareorg/r2retdec/issues/21) — Provide import/export of basic blocks
*5y old · 0 comments · `enhancement`*

The issue requests importing basic blocks from RetDec's LLVM module and exporting blocks from r2 into RetDec. This requires a new interface on the RetDec side. No basic block import/export functionality was found in the current codebase. The issue has been open since 2020 with no activity.

---

</details>

### Confidence 🟡 3 (4)

<details>
<summary>Click to expand 4 issues</summary>

#### [#2](https://github.com/radareorg/r2retdec/issues/2) — Export information from r2 so that they can be used in RetDec
*6y old · 0 comments · `new-feature`*

Several checkboxes in this tracking issue remain unchecked: function demangled names, function comments, global variable data types, and all control flow items (basic blocks and their relations). The r2utils.cpp file contains some struct parsing logic and r2data/r2cgen handle some exports, but the checklist is incomplete. The issue has been open since 2019 with no recent activity.

---

#### [#9](https://github.com/radareorg/r2retdec/issues/9) — Provide support for complex types
*6y old · 0 comments · `enhancement`*

The issue tracks complex struct/array type support from RetDec. The r2utils.cpp file has some complex type parsing but the three sub-tasks (complex struct parsing, complex array types, better C-to-LLVM conversions) do not appear fully completed. No recent commits address this. The issue has been open since 2020 with no updates.

---

#### [#20](https://github.com/radareorg/r2retdec/issues/20) — Emit new annotations to support new features in the decompiler in Cutter
*5y old · 0 comments · `P-output` `enhancement`*

The issue requests adding new annotation types (function_name, global_variable, constant_variable, local_variable, function_parameter) to r2retdec output. The r2cgen.cpp file handles r_annotated_code but it is unclear if all the requested annotation types are fully implemented. The issue references the decompiler-refactoring branch in Cutter which has since been merged, but r2retdec may not have been updated to match. No recent activity on this issue since 2020.

---

#### [#23](https://github.com/radareorg/r2retdec/issues/23) — Reduce output and provide optional sections
*5y old · 0 comments · `P-output` `enhancement`*

The issue requests reducing redundant decompilation output (headers, meta-info, function prototypes) and providing evaluable vars to control optional sections. No r2 evaluable vars for controlling output sections were found in the source. The decompilation output appears unchanged from the described behavior. No recent activity since 2020.

---

</details>
