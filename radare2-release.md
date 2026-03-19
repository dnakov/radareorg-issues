# radare2-release Open Issues Review

*Generated 2026-03-18 — 14 issues reviewed*

## Summary

| Status | Count | % |
|--------|------:|--:|
| ✅ likely_resolved | 2 | 14% |
| 🗑️ obsolete | 11 | 78% |
| 🔧 still_open | 1 | 7% |
| **Total** | **14** | |

### Closeable confidence breakdown

| Confidence | Resolved | Obsolete | Total |
|:----------:|--------:|---------:|------:|
| 🟢 5 | 0 | 5 | 5 |
| 🔵 4 | 2 | 6 | 8 |

## ✅ Likely Resolved (2)

### Confidence 🔵 4 (2)

<details>
<summary>Click to expand 2 issues</summary>

#### [#34](https://github.com/radareorg/radare2-release/issues/34) — Push bins to the radare2's release github page
*6y old · 3 comments*

Request to automatically push release binaries to GitHub Releases. Comments reference the same PR (radare2#16001) and GitHub Actions for upload-release-asset. The radare2 repository now publishes releases with binaries via GitHub Releases. This functionality appears to have been implemented in the main radare2 CI/CD pipeline rather than in this repo.

---

#### [#35](https://github.com/radareorg/radare2-release/issues/35) — Make release scripts a GitHub Action in radare2 repository
*6y old · 4 comments*

Request to convert release scripts into GitHub Actions in the radare2 repository. Comments reference PR radare2#16001. The radare2 main repository now uses GitHub Actions for CI/CD including release builds. The radare2-release repo itself hasn't been updated since March 2020, suggesting its functionality was migrated. The release process has been modernized to use GitHub Actions in the main repo.

---

</details>

## 🗑️ Obsolete (11)

### Confidence 🟢 5 (5)

<details>
<summary>Click to expand 5 issues</summary>

#### [#3](https://github.com/radareorg/radare2-release/issues/3) — Publishing requires interaction
*9y old · 0 comments*

Suggestion to add an interactive confirmation prompt before publishing releases. The radare2-release repo is inactive since 2020. Release publishing is now automated via GitHub Actions with proper review gates (PR approval, tag triggers). This manual safeguard is obsolete.

---

#### [#9](https://github.com/radareorg/radare2-release/issues/9) — Build the webuis
*9y old · 2 comments*

Request to build web UIs as part of the release process. The radare2 web UI has since been deprecated in favor of iaito (formerly Cutter). The radare2-release repo is inactive since 2020. The web UI landscape for radare2 has completely changed.

---

#### [#13](https://github.com/radareorg/radare2-release/issues/13) — Include -extras -r2pipe .. in release-notes/
*9y old · 0 comments*

Request to include radare2-extras, r2pipe, etc. in release notes. The radare2-release repo is inactive since 2020. radare2-extras has been deprecated/merged. Release notes are now generated differently. This is completely obsolete.

---

#### [#17](https://github.com/radareorg/radare2-release/issues/17) — output() returns No such file or directory for every target
*9y old · 5 comments*

Build script bug from February 2017 where Android build targets fail with 'cp: cannot stat' errors. The discussion involves Docker cross-compilation setup and specific PRs from 2017. The radare2-release repo hasn't been updated since March 2020 and the build infrastructure has completely changed. The specific build.sh referenced is from an era of different build tooling.

---

#### [#30](https://github.com/radareorg/radare2-release/issues/30) — Add VS2019 builds
*6y old · 0 comments*

Request from 2019 to add Visual Studio 2019 builds. VS2019 has since been superseded by VS2022. The radare2-release repo has been inactive since March 2020. Release builds are now handled by GitHub Actions in the main radare2 repository which uses current toolchains. This request is completely obsolete.

---

</details>

### Confidence 🔵 4 (6)

<details>
<summary>Click to expand 6 issues</summary>

#### [#2](https://github.com/radareorg/radare2-release/issues/2) — Add static build for mips
*9y old · 2 comments*

Request for static MIPS builds for router targets. The radare2-release repo is inactive since 2020. MIPS cross-compilation support exists in the main radare2 build system but dedicated release builds from this repo are no longer produced.

---

#### [#6](https://github.com/radareorg/radare2-release/issues/6) — Build tiny static binaries for every arch
*9y old · 0 comments*

Request for static binary builds for multiple architectures (linux-x86, linux-arm, android-arm64). The radare2-release repo is inactive since 2020. Static builds are now handled via GitHub Actions in the main radare2 repository. Some static builds are available in radare2 releases.

---

#### [#10](https://github.com/radareorg/radare2-release/issues/10) — Make hardened builds too
*9y old · 0 comments*

Request for hardened (security-hardened) builds. The radare2-release repo is inactive since 2020. Build hardening flags are handled in the main radare2 build system (meson/configure). This is obsolete in the context of this abandoned repository.

---

#### [#11](https://github.com/radareorg/radare2-release/issues/11) — Add ASAN targets
*9y old · 0 comments*

Request to add Address Sanitizer (ASAN) build targets. The radare2-release repo is inactive since 2020. ASAN builds are now part of the CI in the main radare2 repository via GitHub Actions. This is obsolete in the context of this repository.

---

#### [#16](https://github.com/radareorg/radare2-release/issues/16) — Build SDK zips like Frida does
*9y old · 1 comments*

Request to build SDK zip packages for multiple platforms (Windows, Mac, iOS, Android). References sys/sdk.sh from 2017. The radare2-release repo is inactive since 2020. SDK builds are now handled differently in the main radare2 project. Frida has also significantly changed its distribution model since 2017.

---

#### [#23](https://github.com/radareorg/radare2-release/issues/23) — Add post-release checks
*8y old · 0 comments*

Request to verify download links and build outputs after a release. The radare2-release repo has been inactive since March 2020. Release processes have moved to GitHub Actions in the main radare2 repo, which has its own CI checks. This issue is obsolete in the context of this abandoned repository.

---

</details>

## 🔧 Still Open (1)

### Confidence 🟡 3 (1)

<details>
<summary>Click to expand 1 issues</summary>

#### [#25](https://github.com/radareorg/radare2-release/issues/25) — Do some download stats page or tool
*7y old · 0 comments*

Request for download statistics tracking via GitHub API, PyPI stats, etc. Links to pypistats.org/packages/r2pipe and a stats page. No evidence this was ever implemented as a dedicated tool in this repository. The pypistats link still works for r2pipe but no consolidated stats page exists.

---

</details>
