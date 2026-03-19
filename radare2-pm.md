# radare2-pm Open Issues Review

*Generated 2026-03-18 — 9 issues reviewed*

## Summary

| Status | Count | % |
|--------|------:|--:|
| ✅ likely_resolved | 2 | 22% |
| 🗑️ obsolete | 2 | 22% |
| 🔧 still_open | 5 | 55% |
| **Total** | **9** | |

### Closeable confidence breakdown

| Confidence | Resolved | Obsolete | Total |
|:----------:|--------:|---------:|------:|
| 🟢 5 | 1 | 1 | 2 |
| 🔵 4 | 1 | 1 | 2 |

## ✅ Likely Resolved (2)

### Confidence 🟢 5 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#170](https://github.com/radareorg/radare2-pm/issues/170) — Document pkg-config dependency
*5mo old · 2 comments*

The r2ai package now includes 'R2PM_NEEDS "gcc pkg-config"' which documents that pkg-config is required. The maintainer confirmed adding this in the issue comments and asked the reporter to test with r2pm -U. While this addresses the specific r2ai case, the broader documentation of pkg-config as a dependency for other packages may still be incomplete. The specific request has been fulfilled.

---

</details>

### Confidence 🔵 4 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#167](https://github.com/radareorg/radare2-pm/issues/167) — r2pm -ci frida should install frida inside a venv
*1y old · 0 comments*

The current frida package in r2pm does install into a venv. The package script creates a virtual environment (python3 -m venv venv), activates it, and installs frida/frida-tools via pip3 within it. Wrapper scripts are created in the bin directory that activate the venv before running. This matches exactly what was requested.

---

</details>

## 🗑️ Obsolete (2)

### Confidence 🟢 5 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#7](https://github.com/radareorg/radare2-pm/issues/7) — Add r2pm package for bjoern tool
*9y old · 3 comments*

The bjoern tool (https://github.com/fabsx00/bjoern-radare) has been dead since at least 2019. A contributor noted it was dead in March 2019, and another said it was 'planned to be revived' in November 2019, but no revival occurred. The GitHub repository is archived/inactive. No bjoern package exists in the current r2pm database. After 7+ years with no progress, this is definitively obsolete.

---

</details>

### Confidence 🔵 4 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#4](https://github.com/radareorg/radare2-pm/issues/4) — Update all r2pm packages to support home and system installation
*9y old · 4 comments*

This issue is from 2016 and tracks updating packages like bcl, bokken, microblaze, etc. to support both home and system installation. The r2pm system has been completely rewritten since then (r2pm.c replaced the shell-based system). Many of the listed packages are no longer maintained or relevant. The checklist references packages and patterns from a decade ago. The entire package management approach has changed.

---

</details>

## 🔧 Still Open (5)

### Confidence 🟢 5 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#145](https://github.com/radareorg/radare2-pm/issues/145) — Add and use R2PM_VERSION
*3y old · 1 comments*

R2PM_VERSION is not used anywhere in the package database. No package files reference this keyword. The maintainer also suggested R2PM_GLOBALS() as an alternative approach but neither was implemented.

---

</details>

### Confidence 🔵 4 (2)

<details>
<summary>Click to expand 2 issues</summary>

#### [#144](https://github.com/radareorg/radare2-pm/issues/144) — Use more R2PM_DOC
*3y old · 0 comments*

Only a handful of packages use R2PM_DOC (r2k-linux, r2frida, r2frida-15, r2wiki, r2msdn, r2ghidra, r2retdec, r2retdec-cli, r2commodore, r2frida-objection). The vast majority of packages have no documentation. The request to extend documentation across more packages remains largely unaddressed.

---

#### [#146](https://github.com/radareorg/radare2-pm/issues/146) — Support windows in more packages
*3y old · 0 comments*

Only 8 packages have R2PM_INSTALL_WINDOWS instructions (r2frida, r2frida-15, r2frida-precompiled, r2ghidra, r2ghidra-sleigh, python, yara, decai). The vast majority of packages still lack Windows installation support. The issue specifically asks to update more packages with Windows scripts, which has seen only incremental progress.

---

</details>

### Confidence 🟡 3 (2)

<details>
<summary>Click to expand 2 issues</summary>

#### [#149](https://github.com/radareorg/radare2-pm/issues/149) — Duplicate installations of radare-extras for each package
*2y old · 0 comments*

The vc4 package still uses R2PM_GIT pointing to the full radare2-extras repository. Looking at the package definition, each package from radare2-extras clones the entire repo into its own directory. This wastes disk space with duplicate copies. The issue has not been addressed -- the package definitions still clone the full repo per package. However, the r2pm system may have been updated to share clones, which would need runtime testing to confirm.

---

#### [#157](https://github.com/radareorg/radare2-pm/issues/157) — ERROR: This package does not have R2PM_INSTALL_WINDOWS instructions
*2y old · 2 comments*

The issue reports r2frida failing on Windows with missing R2PM_INSTALL_WINDOWS. The maintainer confirmed Windows support in r2frida was broken since Frida 16 and would be updated when ready. The current r2frida package does have R2PM_INSTALL_WINDOWS instructions, suggesting some Windows support was added. However, it is unclear if the instructions actually work with current Frida versions. The fix may be partial.

---

</details>
