# radare2-rlang Open Issues Review

*Generated 2026-03-18 — 11 issues reviewed*

## Summary

| Status | Count | % |
|--------|------:|--:|
| ✅ likely_resolved | 3 | 27% |
| 🗑️ obsolete | 2 | 18% |
| 🔧 still_open | 6 | 54% |
| **Total** | **11** | |

### Closeable confidence breakdown

| Confidence | Resolved | Obsolete | Total |
|:----------:|--------:|---------:|------:|
| 🟢 5 | 1 | 2 | 3 |
| 🔵 4 | 1 | 0 | 1 |
| 🟡 3 | 1 | 0 | 1 |

## ✅ Likely Resolved (3)

### Confidence 🟢 5 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#5](https://github.com/radareorg/radare2-rlang/issues/5) — Add README
*6y old · 0 comments · `good first issue`*

A README.md file exists at the root of the radare2-rlang repository. The issue requested adding a README and one is now present.

---

</details>

### Confidence 🔵 4 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#23](https://github.com/radareorg/radare2-rlang/issues/23) — rlang-python won't install right
*5y old · 0 comments*

The issue reports that r2pm install rlang-python fails because ./configure is not run before make, resulting in missing config.mk. Looking at the current r2pm package definition for rlang-python, it now explicitly runs './configure --prefix=${R2PM_PREFIX}' before 'cd python' and make. This matches exactly the workaround the reporter suggested. The package script has been fixed.

---

</details>

### Confidence 🟡 3 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#25](https://github.com/radareorg/radare2-rlang/issues/25) — Cannot use multiple python io plugins at the same time
*5y old · 1 comments*

The issue claims global scope vars prevent multiple Python IO plugins from running simultaneously. The maintainer (trufae) responded that this is not true and multiple Python plugins work at the same time within a single Python VM. The issue reporter (condret) did not follow up to confirm the actual problem. Given the maintainer's direct rebuttal and no further discussion, this appears to be a misunderstanding rather than a real bug.

---

</details>

## 🗑️ Obsolete (2)

### Confidence 🟢 5 (2)

<details>
<summary>Click to expand 2 issues</summary>

#### [#10](https://github.com/radareorg/radare2-rlang/issues/10) — Rename repo to radare2-lang ?
*6y old · 7 comments*

The discussion concluded with the maintainer (trufae) saying 'im fine with radare2-rlang for now' in October 2020. The repo is still named radare2-rlang. This renaming discussion was closed without action and the name has been kept for 5+ years. No rename is planned.

---

#### [#35](https://github.com/radareorg/radare2-rlang/issues/35) — error: pathspec 'r2-5.3.1' did not match any file(s) known to git
*4y old · 7 comments*

This issue from 2021 reports errors installing rlang-python with radare2 5.3.1 on CentOS 7. CentOS 7 reached end of life in June 2024. Radare2 is now at version 5.9+. The specific git tag error was for an old r2 version. The pkg-config issue was resolved by one commenter installing libxxhash-dev. All aspects of this issue are tied to obsolete software versions.

---

</details>

## 🔧 Still Open (6)

### Confidence 🟢 5 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#7](https://github.com/radareorg/radare2-rlang/issues/7) — Add meson/ninja buildsystem
*6y old · 1 comments · `help wanted`*

No meson.build or ninja files were found anywhere in the repository. The build system remains Make-based with configure scripts. The maintainer cleaned up Makefiles in 2020 but meson support was never added.

---

</details>

### Confidence 🔵 4 (2)

<details>
<summary>Click to expand 2 issues</summary>

#### [#2](https://github.com/radareorg/radare2-rlang/issues/2) — Python RLang API for RParse and RPseudo plugins
*7y old · 1 comments · `python`*

No RParse or RPseudo API wrappers were found in the Python plugin code. The python directory contains python.c with RIO, RCore, RAsm, and RAnal wrappers but no RParse or RPseudo support. The maintainer mentioned adding explanations to a website but the actual API implementation was never done.

---

#### [#14](https://github.com/radareorg/radare2-rlang/issues/14) — Split Duktape plugins on a separate files, similar to Python ones
*6y old · 0 comments · `duktape`*

The duktape directory contains a single duktape.c file with the entire plugin implementation. The Python plugin has its code split across python.c and separate files in the python/ subdirectory. The requested refactoring to split duktape into separate files has not been done.

---

</details>

### Confidence 🟡 3 (3)

<details>
<summary>Click to expand 3 issues</summary>

#### [#1](https://github.com/radareorg/radare2-rlang/issues/1) — Python bin plugin issues
*7y old · 4 comments · `python`*

The issue reports three problems with the Python bin plugin: bin_obj not being useful, PyBinFile_new/init not being called, and write_files being incomplete. The python directory still contains python.c and the same structure. The RBin refactoring in radare2 itself has been ongoing for years. While some cleanup PRs were mentioned, the fundamental issues with the Python bin plugin appear to persist. Last activity was 2019.

---

#### [#8](https://github.com/radareorg/radare2-rlang/issues/8) — Add tests and Travis/AppVeyor
*6y old · 1 comments · `good first issue` `help wanted` `python`*

The maintainer noted in 2020 that CI was added for build testing and mentioned plans to add r2r tests. Travis and AppVeyor are now largely deprecated in favor of GitHub Actions. The repo has a .github directory with CI but the request for actual plugin tests (not just build tests) using r2r appears incomplete. The issue scope has shifted from Travis/AppVeyor to GitHub Actions.

---

#### [#49](https://github.com/radareorg/radare2-rlang/issues/49) — crash with IO python
*1y old · 0 comments*

The issue reports a segfault when using a Python IO plugin (pyio://33) with radare2 5.9.9 on linux-x86-32. No fix was found in the codebase. The issue is from January 2025 with no comments or responses. The crash could be in the Python IO wrapper in python.c but without debugging information it is hard to determine the cause.

---

</details>
