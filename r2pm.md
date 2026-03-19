# r2pm Open Issues Review

*Generated 2026-03-18 — 16 issues reviewed*

## Summary

| Status | Count | % |
|--------|------:|--:|
| ✅ likely_resolved | 1 | 6% |
| 🗑️ obsolete | 15 | 93% |
| 🔧 still_open | 0 | 0% |
| **Total** | **16** | |

### Closeable confidence breakdown

| Confidence | Resolved | Obsolete | Total |
|:----------:|--------:|---------:|------:|
| 🟢 5 | 0 | 8 | 8 |
| 🔵 4 | 0 | 7 | 7 |
| 🟡 3 | 1 | 0 | 1 |

## ✅ Likely Resolved (1)

### Confidence 🟡 3 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#72](https://github.com/radareorg/r2pm/issues/72) — Support for git tags/releases
*5y old · 2 comments · `enhancement`*

The package schema (docs/packages.md) already supports a 'source.ref' field for git-type packages, allowing specification of a tag or branch. A collaborator (qbarrand) confirmed this in the comments, and the issue author (XVilka) agreed it would solve the problem. However, the Go r2pm project was abandoned before this could be widely adopted in practice. The schema support exists but the project is defunct.

---

</details>

## 🗑️ Obsolete (15)

### Confidence 🟢 5 (8)

<details>
<summary>Click to expand 8 issues</summary>

#### [#1](https://github.com/radareorg/r2pm/issues/1) — Simple dependency support
*7y old · 5 comments*

Feature request for versioned dependency support between packages. Discussion included version comparison syntax and interaction with the proposed R2Version template variable. None of this was implemented before the Go r2pm project was abandoned in 2020. The package schema has no dependency field.

---

#### [#7](https://github.com/radareorg/r2pm/issues/7) — Support for binary packages
*7y old · 1 comments*

Feature request for binary package support (pre-built binaries for Windows/macOS). The package schema in docs/packages.md supports zip-type sources with pre-built binaries, but the full binary package workflow was never completed. The Go r2pm project was abandoned in 2020.

---

#### [#8](https://github.com/radareorg/r2pm/issues/8) — Support all command available in original shell script
*7y old · 1 comments*

Checklist tracking parity with the original shell r2pm script. Many commands remain unimplemented (global-install, run, test, clean, doc, cd, ls, suicide, cache). The Go r2pm project was abandoned in 2020 without completing this list. The original shell script r2pm continues to be maintained in the radare2 repository.

---

#### [#29](https://github.com/radareorg/r2pm/issues/29) — Once it is usable update the documentation in r2book
*6y old · 0 comments*

Task to update r2book documentation for the Go r2pm. The Go r2pm was never completed to a usable state and has been abandoned since 2020. The r2book has since been updated to document the shell-script r2pm that ships with radare2.

---

#### [#34](https://github.com/radareorg/r2pm/issues/34) — Add the ability to install/update radare2 and Cutter themselves
*6y old · 3 comments*

Feature request to make r2pm a version manager for radare2 and Cutter (like rustup). The Go r2pm project was abandoned in 2020. This was never implemented. Cutter has since been renamed to iaito and has its own release process.

---

#### [#36](https://github.com/radareorg/r2pm/issues/36) — Supply simple radare2 plugin channeling commands to r2pm
*6y old · 1 comments · `enhancement`*

Feature request to embed r2pm as a radare2 plugin providing a REPL mode (similar to Julia's Pkg). The Go r2pm project was abandoned in 2020. This was never implemented and the project is defunct.

---

#### [#39](https://github.com/radareorg/r2pm/issues/39) — OpenBSD and C build
*6y old · 3 comments*

Go's '-buildmode=c-shared' is not supported on OpenBSD. A Go upstream issue was filed (golang/go#33896). This is a Go compiler limitation that cannot be fixed in r2pm. Moreover, the Go r2pm project has been abandoned since 2020, making this entirely obsolete.

---

#### [#60](https://github.com/radareorg/r2pm/issues/60) — Add "Nightly"/git master install radare2
*6y old · 0 comments*

Request to add ability to install nightly/git radare2 builds via r2pm. The Go r2pm project has been completely abandoned since September 2020. This feature was never implemented and the project is defunct.

---

</details>

### Confidence 🔵 4 (7)

<details>
<summary>Click to expand 7 issues</summary>

#### [#4](https://github.com/radareorg/r2pm/issues/4) — Idea for plugin directories
*7y old · 4 comments*

Architectural proposal to have r2pm install packages in self-contained directories and provide paths to radare2. This design was discussed but never implemented. The Go r2pm project was abandoned in 2020.

---

#### [#68](https://github.com/radareorg/r2pm/issues/68) — Make r2pm list packages related to plugins only
*6y old · 4 comments*

Request to integrate r2pm into radare2 tool output (e.g., rasm2 -L listing plugins from r2pm). The Go r2pm project is abandoned. The discussion already pointed to issue #54 (tags/categories) and #36 (embedding r2pm as plugin). None of these were implemented in the Go version before it was abandoned.

---

#### [#54](https://github.com/radareorg/r2pm/issues/54) — Support plugin categories (or tags)
*6y old · 2 comments · `enhancement` `good first issue` `question`*

Enhancement request to add category/tag support to packages (e.g. 'asm', 'anal', 'python'). The package schema in docs/packages.md has no category or tags field. The Go r2pm project was abandoned in 2020 before this was implemented.

---

#### [#59](https://github.com/radareorg/r2pm/issues/59) — Error when doing r2pm ls and init was not called
*6y old · 0 comments · `bug` `help wanted`*

Bug report about missing error handling when r2pm-db hasn't been initialized. The Go r2pm project has been abandoned since 2020. While the bug likely still exists in the Go codebase, the project itself is no longer maintained or used.

---

#### [#67](https://github.com/radareorg/r2pm/issues/67) — Option to install old versions of packages for compatability
*6y old · 7 comments · `enhancement`*

Detailed discussion about version pinning for r2pm packages to support stable radare2 releases. A proposal for a '{{ .R2Version }}' template variable was agreed upon but never implemented. The Go r2pm project was abandoned in September 2020. The package schema has 'source.ref' which partially addresses this, but the full version-aware installation was never completed.

---

#### [#70](https://github.com/radareorg/r2pm/issues/70) — Radare2 Plugin and snippets hub
*5y old · 1 comments · `enhancement` `help wanted` `good first issue`*

Feature request for a web-based package browser (like Hackage or Opam) for r2pm packages. The domain r2.pm was purchased for this purpose. However, the Go r2pm project has been abandoned since 2020 and r2pm functionality moved back to radare2's shell scripts. No web hub was ever built. This is a wishlist item for a defunct project.

---

#### [#73](https://github.com/radareorg/r2pm/issues/73) — r2pm doesn't works if Cmake's default generator isn't make
*5y old · 2 comments*

This issue is about individual package build scripts calling 'make' instead of 'cmake --build .'. However, the Go r2pm project has been abandoned since September 2020, with the last commit being 'Use Go 1.15'. The r2pm functionality has been moved back into the main radare2 repository as a shell script. Package manifests in r2pm-db are maintained separately. The issue is specific to the defunct Go r2pm and its package ecosystem, making it obsolete in the context of this repository.

---

</details>
