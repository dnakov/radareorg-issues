# radare2-bindings Open Issues Review

*Generated 2026-03-18 — 12 issues reviewed*

## Summary

| Status | Count | % |
|--------|------:|--:|
| ✅ likely_resolved | 2 | 16% |
| 🗑️ obsolete | 6 | 50% |
| 🔧 still_open | 4 | 33% |
| **Total** | **12** | |

### Closeable confidence breakdown

| Confidence | Resolved | Obsolete | Total |
|:----------:|--------:|---------:|------:|
| 🟢 5 | 0 | 3 | 3 |
| 🔵 4 | 2 | 3 | 5 |

## ✅ Likely Resolved (2)

### Confidence 🔵 4 (2)

<details>
<summary>Click to expand 2 issues</summary>

#### [#48](https://github.com/radareorg/radare2-bindings/issues/48) — radare grabs CTRL-C while loading binary and dont return it
*11y old · 6 comments*

Report that radare2 captures SIGINT during bin_load() and doesn't restore it. Comments from 2018 show both XVilka and pancake/radare saying it was likely fixed. The radare2 signal handling has been significantly reworked over the years with proper r_cons_break/r_cons_break_end patterns. The SWIG bindings this was reported against are also largely deprecated in favor of r2pipe.

---

#### [#216](https://github.com/radareorg/radare2-bindings/issues/216) — Upgrade to latest SWIG 4.0
*7y old · 1 comments*

Request to upgrade to SWIG 4.0 once released. A comment from May 2019 confirms SWIG 4.0 was released and documentation is available. SWIG is now at version 4.2+. The repo's SWIG-based bindings would use whatever SWIG version is installed on the build system. The blocker (SWIG 4.0 not being released) has been resolved for years.

---

</details>

## 🗑️ Obsolete (6)

### Confidence 🟢 5 (3)

<details>
<summary>Click to expand 3 issues</summary>

#### [#27](https://github.com/radareorg/radare2-bindings/issues/27) — Go bindings are broken
*11y old · 9 comments · `enhancement` `good first issue`*

Report from 2014 about broken Go SWIG bindings. Discussion spanned years with suggestions to use valabind or c-for-go instead of SWIG. In October 2019, XVilka mentioned a Python script for generating bindings via c-for-go (radare2-bindgen). The Go directory in the repo still contains only the old SWIG-based Makefile and test file. Go users should use r2pipe-go, which is mature and stable as noted by pancake.

---

#### [#88](https://github.com/radareorg/radare2-bindings/issues/88) — Cannot start a few examples for Nodejs bindings
*10y old · 2 comments · `nodejs`*

Report from 2015 about broken Node.js FFI binding examples. Same root cause as #89 - the valabind node-ffi generator is broken. A collaborator explicitly stated 'node.js ffi bindings are broken since long time ago'. The node-ffi approach has been abandoned in favor of r2pipe. These examples will never work without a complete rewrite of the binding generator.

---

#### [#89](https://github.com/radareorg/radare2-bindings/issues/89) — Cannot normally install nodejs bindings
*10y old · 2 comments · `bug` `nodejs`*

Report from 2015 about broken node-ffi bindings. A collaborator confirmed 'node.js ffi bindings are broken since long time ago' and suggested using r2pipe instead. The maintainer confirmed the valabind node-ffi generator broke when ffi modules changed their API. The node-ffi directory still exists but is clearly unmaintained legacy code from 2015. Users should use r2pipe for Node.js.

---

</details>

### Confidence 🔵 4 (3)

<details>
<summary>Click to expand 3 issues</summary>

#### [#2](https://github.com/radareorg/radare2-bindings/issues/2) — Support of arrays and constants in ctypes bindings
*12y old · 1 comments · `bug` `python` `good first issue`*

Report from 2013 about valabind ctypes generator not supporting arrays and constants. The maintainer noted this might belong in the valabind issue tracker. The ctypes bindings have been largely superseded by r2libr (which uses ctypes internally but with auto-generated bindings). This issue is 12 years old and the tooling has completely changed.

---

#### [#76](https://github.com/radareorg/radare2-bindings/issues/76) — corrupted double-linked list or segfault when using get_bbs
*10y old · 0 comments · `bug`*

Crash report from 2015 when using Python SWIG bindings to access basic blocks. The radare2 API has changed dramatically since 2015 (anal_all, get_fcns, get_bbs have all been refactored). The SWIG bindings would need regeneration against current headers. This bug report is against a version from 11 years ago and is no longer reproducible or relevant.

---

#### [#167](https://github.com/radareorg/radare2-bindings/issues/167) — Travis and AppVeyor tests
*8y old · 0 comments · `enhancement` `question` `good first issue`*

Request to add Travis CI and AppVeyor tests for bindings and r2pipe APIs. Travis CI has been deprecated for open source projects. AppVeyor is also less commonly used. The repo now has GitHub Actions workflows (visible from the dependabot commit). The specific CI platforms requested are obsolete, though the goal of having CI tests remains partially addressed.

---

</details>

## 🔧 Still Open (4)

### Confidence 🔵 4 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#172](https://github.com/radareorg/radare2-bindings/issues/172) — prefix directive in configuration tool has no effect on install target(s)
*8y old · 1 comments*

Bug where --prefix is ignored during 'make install' because the install target uses paths from 'r2 -H' instead of the configured prefix. The maintainer acknowledged the issue in December 2018 but no fix was committed. The Makefile in libr/lang/p still copies to the r2 plugin directory. This is a build system bug that was never fixed.

---

</details>

### Confidence 🟡 3 (3)

<details>
<summary>Click to expand 3 issues</summary>

#### [#31](https://github.com/radareorg/radare2-bindings/issues/31) — Add test (make test) target for the (at least) python binding, ctypes one
*11y old · 0 comments · `enhancement` `python`*

Request to add a 'make test' target for Python ctypes bindings. The ctypes directory exists but there's no evidence of a test target being added. The r2libr sub-project has its own tests directory, but the original ctypes bindings test target was never implemented.

---

#### [#206](https://github.com/radareorg/radare2-bindings/issues/206) — Retiring bindings
*7y old · 1 comments · `python` `lua` `good first issue`*

Discussion about removing outdated bindings: Python 2, PHP5, Luvit, Newlisp, Guile, Awk. The maintainer (pancake/radare) pushed back on removing most of them, arguing they cost zero effort to maintain. The checklist shows all items checked but the repo still contains many of these directories. This appears to be an ongoing maintenance discussion rather than a resolved cleanup.

---

#### [#231](https://github.com/radareorg/radare2-bindings/issues/231) — pypi should offer arm builds of r2libr
*4y old · 3 comments*

Request for ARM builds of r2libr on PyPI. Initially blocked because GitHub Actions didn't support ARM64 runners. In May 2024, trufae noted that GitHub now offers ARM64 runners for macOS and Linux, and asked wtdcode to try. No follow-up response. The r2libr directory exists in the repo with build infrastructure but PyPI (pypi.org/project/r2libr/#files) would need to be checked for current ARM builds. The issue remains open with no confirmation of completion.

---

</details>
