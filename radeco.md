# radeco Open Issues Review

*Generated 2026-03-18 -- 89 issues reviewed*

> **Note:** The radeco project (radareorg/radeco) is effectively abandoned. The last meaningful
> development activity was in mid-2019. Most open issues will never be addressed. This review
> classifies issues to help with repository cleanup.

## Summary

| Status | Count | % |
|--------|------:|--:|
| Resolved | 4 | 4% |
| Obsolete | 6 | 6% |
| Still Open | 79 | 88% |
| **Total** | **89** | |

### Closeable confidence breakdown

| Confidence | Resolved | Obsolete | Total |
|:----------:|--------:|---------:|------:|
| 5/5 | 0 | 2 | 2 |
| 4/5 | 2 | 4 | 6 |
| 3/5 | 2 | 0 | 2 |

## Resolved (4)

### Confidence 4/5 (2)

<details>
<summary>Click to expand 2 issues</summary>

#### [#331](https://github.com/radareorg/radeco/issues/331) -- Stabilize used Rust features
*6y old -- 0 comments*

The #![feature] directives listed (box_patterns, box_syntax, slice_patterns, try_trait, custom_attribute) have all been removed from the current codebase. No feature gates remain in radeco-lib/src/lib.rs. The stated goal of this issue is achieved.

---

#### [#338](https://github.com/radareorg/radeco/issues/338) -- cargo build failed
*5y old -- 2 comments*

The issue was about #![feature] attributes preventing build on stable Rust. The current codebase no longer contains any #![feature] directives (box_patterns, box_syntax, slice_patterns, try_trait), nor NoneError references. These have been removed. However, the project likely still won't build on modern Rust due to other bit-rot, but the specific reported issue is resolved.

---

</details>

### Confidence 3/5 (2)

<details>
<summary>Click to expand 2 issues</summary>

#### [#295](https://github.com/radareorg/radeco/issues/295) -- thread ... panicked at 'lastsz unset!', .../parser.rs:251:31
*7y old -- 2 comments -- `bug` `high-prio` `analysis`*

The esil-rs parser now uses unwrap_or for lastsz instead of a hard panic. The lastsz handling has been improved with Option<Token> and default fallbacks. A commenter also noted the issue was resolved with updated r2. However, edge cases may still cause issues.

---

#### [#235](https://github.com/radareorg/radeco/issues/235) -- Add C Syntaxic color
*7y old -- 4 comments*

A highlighting.rs module exists in the radeco crate, and PR #54 was referenced as adding syntax highlighting. However, comments indicate it adds newlines when enabled and is optional/not default. The feature partially exists but may not be fully satisfactory.

---

</details>

## Obsolete (6)

### Confidence 5/5 (2)

<details>
<summary>Click to expand 2 issues</summary>

#### [#288](https://github.com/radareorg/radeco/issues/288) -- prebuilt
*10y old -- 4 comments -- `infra` `client`*

Prebuilt binary distribution was never set up and is irrelevant for an abandoned project.

---

#### [#262](https://github.com/radareorg/radeco/issues/262) -- AppVeyour and gcc.exe problems
*6y old -- 0 comments -- `infra`*

CI infrastructure issue for AppVeyor Windows builds. The project is abandoned and no longer maintaining CI. The backtrace-sys dependency issue is irrelevant for a dead project.

---

</details>

### Confidence 4/5 (4)

<details>
<summary>Click to expand 4 issues</summary>

#### [#36](https://github.com/radareorg/radeco/issues/36) -- Fuzzing
*9y old -- 3 comments*

Fuzzing with afl.rs was a nice-to-have that was deprioritized. The esil-rs crate has a fuzz directory suggesting some fuzzing was set up, but this is a low-priority enhancement for an abandoned project.

---

#### [#89](https://github.com/radareorg/radeco/issues/89) -- Remove obsolete branches and pull requests
*8y old -- 1 comments*

Repository housekeeping task. The project has been consolidated into a monorepo and is now abandoned. Stale branches are moot for an inactive project.

---

#### [#285](https://github.com/radareorg/radeco/issues/285) -- Tests and Continuous Integration
*8y old -- 0 comments -- `rune`*

The project is abandoned. CI (Travis) configuration exists but is no longer running. Test coverage for rune was never achieved, and the project is no longer maintained.

---

#### [#264](https://github.com/radareorg/radeco/issues/264) -- Petgraph and Quickcheck
*6y old -- 0 comments -- `help wanted`*

The upstream petgraph/quickcheck compatibility issue (petgraph#253) has long since been resolved. The project still has quickcheck as a dev dependency, and the compatibility issue is no longer relevant. The project itself is abandoned (last meaningful activity ~2019), making this obsolete.

---

</details>

## Still Open (79)

### Confidence 5/5 (29)

<details>
<summary>Click to expand 29 issues</summary>

#### [#12](https://github.com/radareorg/radeco/issues/12) -- Diaphora support based on RadecoIR
*10y old -- 2 comments -- `feature`*

Binary diffing based on RadecoIR was explicitly marked as very low priority and a long-term goal. Never implemented.

---

#### [#290](https://github.com/radareorg/radeco/issues/290) -- Python bindings
*9y old -- 2 comments -- `enhancement`*

No Python bindings were ever created for radeco-lib.

---

#### [#48](https://github.com/radareorg/radeco/issues/48) -- Predefined Call Summaries
*9y old -- 1 comments -- `feature` `easy` `good first issue`*

No predefined call summaries (arguments, types, preserved registers, return types) for standard library functions were created.

---

#### [#81](https://github.com/radareorg/radeco/issues/81) -- Document radeco-ir
*8y old -- 0 comments -- `IR` `documentation`*

No comprehensive IR documentation exists. The ir.rs file has code comments but no standalone documentation describing the IR design, semantics, and usage.

---

#### [#90](https://github.com/radareorg/radeco/issues/90) -- Ability to handle variadic functions
*8y old -- 1 comments -- `enhancement`*

No variadic function handling (printf-like format string argument counting) in radeco-lib. The radare2 side added format parsing but radeco does not consume it.

---

#### [#91](https://github.com/radareorg/radeco/issues/91) -- Ability to set value limits
*8y old -- 3 comments -- `enhancement` `discussion`*

No interactive or programmatic ability to set value ranges/limits for arguments, variables, or return values. No range information in SSAExtra.

---

#### [#284](https://github.com/radareorg/radeco/issues/284) -- Handle symbolic jumps
*8y old -- 0 comments -- `rune`*

The rune RuneContext does not handle symbolic jumps. No constraint solving or VSA integration for resolving symbolic jump targets.

---

#### [#283](https://github.com/radareorg/radeco/issues/283) -- rune should use incremental solving features
*8y old -- 1 comments -- `rune`*

No incremental solving (push/pop assertions) was implemented in rune's SMT interface.

---

#### [#282](https://github.com/radareorg/radeco/issues/282) -- Engine Functionality for rune
*8y old -- 0 comments -- `rune`*

The formal definition of Engine functionality for rune was never completed. The Engine trait exists but is minimal.

---

#### [#281](https://github.com/radareorg/radeco/issues/281) -- Breakpointing and Hooks
*8y old -- 0 comments -- `rune`*

No breakpointing or hooks system was implemented in the rune symbolic execution engine.

---

#### [#280](https://github.com/radareorg/radeco/issues/280) -- rerune (integration with radeco-lib)
*8y old -- 0 comments -- `rune`*

The rune crate exists but rerune (symbolic execution over radeco-IR rather than ESIL) was never implemented. The rune crate still operates on ESIL directly.

---

#### [#279](https://github.com/radareorg/radeco/issues/279) -- Define communication formats between rune <-> radare2 <-> radeco-lib
*8y old -- 0 comments -- `rune`*

No formal communication format specification was created. The diagram in the issue was never turned into a defined API.

---

#### [#104](https://github.com/radareorg/radeco/issues/104) -- Add notes on implementing new opcodes
*8y old -- 0 comments -- `documentation`*

No documentation about implementing new opcodes was found in the repository.

---

#### [#182](https://github.com/radareorg/radeco/issues/182) -- Use Chalk engine for solving constraints and as a decision engine
*7y old -- 3 comments -- `discussion`*

No Chalk, Datalog, or Prolog engine integration found in the codebase. The constraint solving approach was never implemented.

---

#### [#183](https://github.com/radareorg/radeco/issues/183) -- Api and command to change the function name, arguments and variables names and types
*7y old -- 2 comments -- `enhancement` `high-prio`*

No API or commands for renaming functions, arguments, or variables were implemented. No bidirectional synchronization with radare2's afv/f commands exists.

---

#### [#291](https://github.com/radareorg/radeco/issues/291) -- Radeco commands
*7y old -- 4 comments -- `client`*

The radeco client does not implement pde-namespace commands for renaming functions/variables, adding comments, or changing types. The decompiler output remains read-only.

---

#### [#292](https://github.com/radareorg/radeco/issues/292) -- Add pddi equivalent in radeco
*7y old -- 0 comments -- `radare2`*

No pddi-equivalent debug info dump command found in the radeco client.

---

#### [#294](https://github.com/radareorg/radeco/issues/294) -- Ability to cache intermediate analyses to a file
*7y old -- 2 comments*

No file/database caching mechanism for analysis results was implemented. No serialization of IR or analysis state to persistent storage.

---

#### [#277](https://github.com/radareorg/radeco/issues/277) -- Use falcon-z3
*7y old -- 0 comments -- `rune`*

No falcon-z3 dependency found in any Cargo.toml. The rune crate has its own SMT integration but does not use falcon-z3.

---

#### [#232](https://github.com/radareorg/radeco/issues/232) -- Constrained types support
*7y old -- 0 comments -- `enhancement` `analysis`*

Depends on radare2 issue #11828. No constrained type loading or usage found in radeco-lib. The type system remains very basic.

---

#### [#266](https://github.com/radareorg/radeco/issues/266) -- Use a parsing framework instead of rolling our own
*7y old -- 0 comments -- `esil-rs`*

The esil-rs crate still uses a hand-rolled lexer (lexer.rs) and parser (parser.rs). Neither pest nor nom was adopted.

---

#### [#296](https://github.com/radareorg/radeco/issues/296) -- Support pipes in the shell
*7y old -- 0 comments -- `client`*

The radeco shell (cli.rs) does not implement pipe/redirection support (e.g., 'dot entry0 > entry0.dot').

---

#### [#243](https://github.com/radareorg/radeco/issues/243) -- Decompilation into logic
*7y old -- 0 comments -- `enhancement` `discussion`*

Research-level feature request about decompilation into logic (referencing Cambridge research). Never implemented.

---

#### [#297](https://github.com/radareorg/radeco/issues/297) -- Graphs support for different stages
*7y old -- 0 comments -- `enhancement` `IR`*

No implementation of multi-stage graph visualization (SSA, RadecoIL, AST) was found. Only basic dot output exists for IR.

---

#### [#303](https://github.com/radareorg/radeco/issues/303) -- Implement pde* to print r2's comment commands with the decompiled output
*7y old -- 1 comments -- `client` `radare2`*

No implementation of pde* command found in the codebase. The decompiler output does not include instruction offset annotations needed for this feature.

---

#### [#302](https://github.com/radareorg/radeco/issues/302) -- Use r2 commands in the radeco shell
*7y old -- 0 comments -- `client` `radare2`*

The radeco shell (radeco/src/cli.rs) still uses its own command set (help, load, connect, fn_list, etc.). No r2 command aliases (afl, o, pir, pdd, etc.) were implemented.

---

#### [#306](https://github.com/radareorg/radeco/issues/306) -- Honor Memory mapped devices as hint for the decompiler
*7y old -- 0 comments -- `analysis` `radare2`*

No evidence of memory-mapped device handling in the analysis code. The mmd.* naming convention for IO maps was never implemented.

---

#### [#257](https://github.com/radareorg/radeco/issues/257) -- Implement bounded analysis tracking
*6y old -- 1 comments -- `help wanted` `analysis`*

No evidence of bounded analysis tracking implementation in the codebase. This was a research-level enhancement that was never started.

---

#### [#258](https://github.com/radareorg/radeco/issues/258) -- Rewrite InstCombine and Arithmetic substitution patterns
*6y old -- 0 comments*

The patterns in analysis/patterns and analysis/arithmetic.rs still exist in their original form. No DSL (Prolog/Datalog/LISP) was implemented. No evidence of any work toward this goal.

---

</details>

### Confidence 4/5 (30)

<details>
<summary>Click to expand 30 issues</summary>

#### [#270](https://github.com/radareorg/radeco/issues/270) -- Improve Docs
*10y old -- 0 comments -- `documentation`*

Documentation for esil-rs remains minimal. No Travis-based doc publishing was set up. The README exists but comprehensive API docs were never written.

---

#### [#29](https://github.com/radareorg/radeco/issues/29) -- Memory SSA
*9y old -- 2 comments -- `feature` `GSoC` `high-prio`*

Memory SSA was never fully implemented. The IR has basic memory operations (OpLoad/OpStore) but no memory SSA form with mu/chi nodes as described in the referenced papers.

---

#### [#32](https://github.com/radareorg/radeco/issues/32) -- Missing registers in radeco's register profile
*9y old -- 3 comments -- `bug`*

Float/XMM register support was never added to radeco. The register profile remains incomplete for x86-64 (missing xmm0-15, etc.).

---

#### [#42](https://github.com/radareorg/radeco/issues/42) -- FnIdx (in RModule) should have a corresponding trait
*9y old -- 0 comments -- `enhancement`*

No dedicated FnIdx trait found. Function indexing likely still uses basic integer types.

---

#### [#55](https://github.com/radareorg/radeco/issues/55) -- Attributes to a nodes (not all though)
*9y old -- 2 comments -- `enhancement` `IR`*

The SSAExtra has mark/color attributes used for DCE, but no tainted attribute or general propagation framework was implemented.

---

#### [#70](https://github.com/radareorg/radeco/issues/70) -- Small binaries/tests of other architectures
*8y old -- 0 comments -- `enhancement`*

No ARM, MIPS, or AVR test binaries were found in the repository. Testing remains x86-centric.

---

#### [#77](https://github.com/radareorg/radeco/issues/77) -- Support for custom esil ops in radeco ir
*8y old -- 6 comments -- `IR`*

OpCustom exists in the IR but custom ESIL ops are not properly translated during SSA construction. The integration remains incomplete.

---

#### [#78](https://github.com/radareorg/radeco/issues/78) -- Handling signedness in radeco-ir
*8y old -- 2 comments -- `bug` `IR`*

Signed opcodes were added in PR #96 (referenced in comments), but the actual usage of signed ops during IR generation from ESIL was never completed. Signedness handling remains incomplete.

---

#### [#83](https://github.com/radareorg/radeco/issues/83) -- Add version number for the registers
*8y old -- 0 comments -- `IR`*

No version numbering for register edges found in the SSA representation. The data flow ordering improvements were never implemented.

---

#### [#84](https://github.com/radareorg/radeco/issues/84) -- Consummate information for OpStore
*8y old -- 0 comments -- `enhancement` `IR`*

The OpStore arity and width issues described were not definitively resolved. The IR still has OpStore but the specific improvements (unified arity, width assignment) likely remain incomplete.

---

#### [#105](https://github.com/radareorg/radeco/issues/105) -- Handle syscall in RadecoIL
*8y old -- 2 comments -- `IR` `high-prio`*

OpCustom exists in the IR (ir.rs) and could theoretically be used for syscalls, but no actual syscall handling/recognition was implemented. Syscalls are not represented as pseudo-function calls.

---

#### [#106](https://github.com/radareorg/radeco/issues/106) -- Generics for intra-function analysis passes
*8y old -- 4 comments -- `help wanted` `question` `enhancement`*

While the analysis/engine.rs has a RadecoEngine with some pass infrastructure, there's no LLVM-style pass manager with dependency declaration, scheduling, or clobber tracking. Individual passes are not structured with a uniform trait.

---

#### [#110](https://github.com/radareorg/radeco/issues/110) -- New ESIL ops support
*8y old -- 2 comments -- `esil` `lifter`*

The referenced radare2 PR #9040 added new ESIL ops. The esil-rs lexer does not include the := operator or other newer ops. Some basic ops were added (GOTO, BREAK, etc.) but full sync with r2 3.5+ ESIL was not achieved.

---

#### [#114](https://github.com/radareorg/radeco/issues/114) -- radeco-lib should use structures provided by arch-rs for better compatibility
*8y old -- 16 comments -- `good first issue`*

arch-rs exists as a workspace member but radeco-lib still uses its own SubRegisterFile (in regfile.rs) rather than arch-rs traits. The integration was discussed extensively but never completed.

---

#### [#118](https://github.com/radareorg/radeco/issues/118) -- Simple Type System in IR
*8y old -- 2 comments -- `good first issue`*

The IR has basic scalar/reference marking but no primitive C-like type system. No evidence of integer/float/char/pointer type differentiation in the IR nodes.

---

#### [#155](https://github.com/radareorg/radeco/issues/155) -- Predicates for Conditional Branch Instructions
*7y old -- 3 comments*

No analysis/conditions/ directory exists. Architecture-dependent conditional predicate extraction was discussed but not implemented.

---

#### [#173](https://github.com/radareorg/radeco/issues/173) -- SSASorter order
*7y old -- 1 comments*

No evidence the SSASorter was changed to put constants on the right (LLVM convention). The discussion acknowledged the change should be made but no implementation was found.

---

#### [#184](https://github.com/radareorg/radeco/issues/184) -- Integration with radare2
*7y old -- 9 comments*

The bidirectional editing integration between radeco and radare2 (edit in r2, refresh radeco view and vice versa) was never completed. Basic r2pipe communication exists but not the interactive workflow described.

---

#### [#185](https://github.com/radareorg/radeco/issues/185) -- Document the Radeco library architecture
*7y old -- 3 comments -- `documentation`*

While the README has basic information, no comprehensive architecture documentation (IR description, transformation chain, algorithm references, usage examples) was created. The documentation remains minimal.

---

#### [#207](https://github.com/radareorg/radeco/issues/207) -- Use basic block information from radare
*7y old -- 3 comments -- `enhancement`*

The SSA constructor (ssaconstructor.rs) still appears to manually construct basic blocks from instructions rather than using radare2's afbj output.

---

#### [#211](https://github.com/radareorg/radeco/issues/211) -- IOLI Crackme0x00.exe/Crackme0x00 C output
*7y old -- 1 comments -- `enhancement` `analysis`*

The decompilation quality for simple crackmes was a tracking issue. While the decompiler can produce C output, the quality issues (messy output, unnecessary casts) described in comments likely persist.

---

#### [#213](https://github.com/radareorg/radeco/issues/213) -- Use SDB to determine the number of argument of a given function
*7y old -- 9 comments -- `analysis`*

While the afcfj command was implemented on the radare2 side, radeco-lib does not appear to use it to limit function arguments based on type information from SDB. The decompiler output likely still shows all registers as arguments.

---

#### [#216](https://github.com/radareorg/radeco/issues/216) -- Simplify the conditions
*7y old -- 4 comments -- `enhancement` `high-prio`*

The decompiler output still produces complex unsimplified conditions with casts, masks, and bit operations. No expression simplification pass or SMT-based simplification was implemented.

---

#### [#298](https://github.com/radareorg/radeco/issues/298) -- pde starts webserver in background and hangs
*7y old -- 0 comments*

Related to issue 304. No evidence the r2 plugin integration was reworked to use r_core_task API instead of starting a webserver.

---

#### [#245](https://github.com/radareorg/radeco/issues/245) -- Don't call functions "unknown" - give unique names
*7y old -- 0 comments*

No evidence of automatic unique naming for unknown functions in the codebase. Functions without symbols likely still get 'unknown' names.

---

#### [#299](https://github.com/radareorg/radeco/issues/299) -- Does not identify function signature to pass the arguments
*7y old -- 0 comments -- `analysis`*

Function signature/argument identification remains a known weakness. No major improvements to argument detection were found in the codebase.

---

#### [#304](https://github.com/radareorg/radeco/issues/304) -- pde shouldnt start a webserver
*7y old -- 0 comments -- `radare2`*

No evidence this was addressed. The radeco integration with r2 as a plugin (pde command) was never significantly reworked to avoid starting a webserver.

---

#### [#301](https://github.com/radareorg/radeco/issues/301) -- Decompiler output should honor ec
*7y old -- 1 comments -- `client` `radare2`*

The highlighting module exists (radeco/src/highlighting.rs) which provides syntax highlighting, but there's no evidence it honors radare2's 'ec' (eval color) settings or scr.color. The output formatting issues mentioned (empty else blocks, indentation) were likely not addressed.

---

#### [#265](https://github.com/radareorg/radeco/issues/265) -- Add := operator and make $ vars operators too
*6y old -- 0 comments -- `esil-rs`*

The := operator is not present in the esil-rs lexer. The ESIL parser does not handle these newer ESIL ops. No evidence of implementation in the codebase.

---

#### [#261](https://github.com/radareorg/radeco/issues/261) -- Make radeco universal
*6y old -- 7 comments -- `enhancement` `discussion`*

This was a major design discussion about making radeco-lib independent of radare2 by using a Provider abstraction layer. While arch-rs exists and some discussion happened, the actual implementation of a universal Provider interface was never completed. The project remains tightly coupled to radare2 via r2api/r2pipe. However, given the project is abandoned, this is effectively moot.

---

</details>

### Confidence 3/5 (20)

<details>
<summary>Click to expand 20 issues</summary>

#### [#272](https://github.com/radareorg/radeco/issues/272) -- Error handling
*10y old -- 0 comments -- `esil-rs`*

The parser now returns ParserError enum with variants like InvalidDup, suggesting improved error handling. However, panics may still exist in edge cases (the 'lastsz unset!' panic was one example). Partial improvement.

---

#### [#269](https://github.com/radareorg/radeco/issues/269) -- Default VM implementation
*10y old -- 1 comments -- `esil-rs`*

A vm.rs file exists in esil-rs but it's unclear how complete the default VM/Evaluator implementation is. The basic pattern described in the issue may have been partially addressed.

---

#### [#289](https://github.com/radareorg/radeco/issues/289) -- esil is not parsed properly
*9y old -- 6 comments -- `esil` `esil-rs`*

DUP is now handled in the parser. The 'ds' register issue is about missing segment registers in the register profile, which is a radare2-side issue. Partially addressed but the underlying issue of incomplete register profiles for 16-bit x86 may persist.

---

#### [#268](https://github.com/radareorg/radeco/issues/268) -- Add support for unimplemented esil instructions
*9y old -- 2 comments -- `esil-rs`*

Partial progress: GOTO, TODO, BREAK, CLEAR, DUP, TRAP tokens exist in the lexer. However, LOOP is not in the lexer, and the parser handling for GOTO and other control flow tokens may be incomplete. The '$' token handling is uncertain.

---

#### [#46](https://github.com/radareorg/radeco/issues/46) -- Improvements to DOMTree
*9y old -- 4 comments -- `refactor` `easy` `good first issue`*

The dominator tree code was discussed for refactoring to use petgraph's built-in dominator tree. A PR was started but it's unclear if it was merged. The module likely still exists in some form.

---

#### [#76](https://github.com/radareorg/radeco/issues/76) -- radeco-ir subtree hashing
*8y old -- 0 comments -- `IR`*

The gmatch.rs module has a hash_data function for graph matching, but it's unclear if a standardized subtree hashing was implemented as a general IR utility. Multiple ad-hoc implementations may still exist.

---

#### [#82](https://github.com/radareorg/radeco/issues/82) -- Bug in CFG construction for conditional instructions
*8y old -- 2 comments -- `bug` `IR`*

The CFG construction issue for conditional (non-branch) instructions like cmovge remains a fundamental limitation of the ESIL-to-SSA pipeline. The code may have been partially addressed but the underlying design issue of breaking basic blocks on conditional ESIL sequences likely persists.

---

#### [#85](https://github.com/radareorg/radeco/issues/85) -- Finish SSAVerifier
*8y old -- 12 comments -- `enhancement` `IR` `high-prio`*

The SSA verifier file exists (middle/ssa/verifier.rs) and is referenced from middle/mod.rs. Some verification checks were implemented (basic block edges, selectors, constants). However the checklist shows unchecked items (unreachable blocks, arity checks, width rules) and the verifier was reported to always fail due to SSA bugs.

---

#### [#267](https://github.com/radareorg/radeco/issues/267) -- Support for newer opcodes
*8y old -- 2 comments -- `esil-rs`*

Some opcodes were added to esil-rs (DUP, GOTO, BREAK, CLEAR, TRAP, TODO). However REPEAT, NUM, PICK, RPICK, SWAP, BITS, and arithmetic right shift (>>>>) are still not supported in the lexer/parser.

---

#### [#103](https://github.com/radareorg/radeco/issues/103) -- SSAConstruct should take RadecoFunction rather than SSAStorage
*8y old -- 0 comments -- `enhancement` `breaking`*

The SSA construction code was restructured. SSAConstruct may now interact with RadecoFunction differently, but without deep code analysis of the current API, uncertain if this specific refactoring was done.

---

#### [#120](https://github.com/radareorg/radeco/issues/120) -- Make accessing bindings in RadecoFunction more ergonomic
*8y old -- 4 comments -- `good first issue`*

Some accessor methods may have been added to RadecoFunction (like .arguments()), but the containers.rs no longer has the filter methods with unnecessary braces that were visible in old code. The refactoring may have addressed this partially.

---

#### [#121](https://github.com/radareorg/radeco/issues/121) -- Basic Structure for VSA
*8y old -- 3 comments*

VSA directory (analysis/vsa/) exists with abstract_set module, and analysis/valueset/ has strided interval implementation. Some basic data structures exist but a complete, useable VSA was never finished per the issue's checklist.

---

#### [#154](https://github.com/radareorg/radeco/issues/154) -- phi_placement does not assign a size to the last basic block
*7y old -- 0 comments -- `bug` `high-prio`*

The referenced code at phiplacement.rs line 1008 has been restructured. Without testing, uncertain if the last basic block sizing issue was fixed during refactoring.

---

#### [#180](https://github.com/radareorg/radeco/issues/180) -- phi_placement gets confused by backwards jumps
*7y old -- 0 comments -- `bug` `high-prio`*

The phi placement code was restructured but the specific issue with backwards jumps creating empty phi nodes may still exist. The phiplacement.rs is a complex module and without testing the specific binary, uncertain if resolved.

---

#### [#208](https://github.com/radareorg/radeco/issues/208) -- Phi nodes need to record which value is associated with which predecessor
*7y old -- 1 comments -- `high-prio`*

The phi placement code was reworked but it's unclear if phi nodes now properly record predecessor associations. The Phi node structure in the IR may still lack this mapping.

---

#### [#221](https://github.com/radareorg/radeco/issues/221) -- Several bugs
*7y old -- 6 comments -- `bug` `high-prio`*

Multi-bug issue. OpMov was added (PR #230, confirmed present in codebase), resolving one sub-issue. However, the remaining bugs (conditional edge issues, DCE phi-node selector removal, ESIL value-vs-identifier semantics for push rsp, duplicate imported functions) are likely still present. The checkboxes show only OpEq/OpMov was fixed.

---

#### [#227](https://github.com/radareorg/radeco/issues/227) -- Test ctrl_flow_struct::graph_utils::test::qc_nearest_common_dominator fails
*7y old -- 0 comments -- `bug`*

The test still exists in the codebase (graph_utils/test.rs uses quickcheck). Since the failures are random/intermittent due to quickcheck-generated inputs, this is inherently a flaky test issue that likely persists.

---

#### [#251](https://github.com/radareorg/radeco/issues/251) -- Assertion failed `(left == right)` during SCCP stage on /bin/ls
*7y old -- 3 comments -- `bug` `high-prio`*

The SCCP visit_phi assertion at line 151 (left==right comparison) still exists in the code. The underlying SSA construction issue with ret instructions at certain addresses was identified but the fix status is uncertain without testing.

---

#### [#300](https://github.com/radareorg/radeco/issues/300) -- Panic on mojave's /bin/ls
*7y old -- 2 comments -- `bug` `high-prio` `analysis`*

The SCCP panic at visit_expression (not yet implemented at line 336) may still exist. The sccp.rs still has the visit_phi function with assertions. Without testing the specific binary, can't confirm fix, but the code structure suggests the panic conditions remain.

---

#### [#305](https://github.com/radareorg/radeco/issues/305) -- Panic on <radeco_lib::analysis::matcher::gmatch::GraphMatcher>::hash_data
*7y old -- 0 comments -- `bug` `high-prio` `analysis`*

The hash_data function still exists in analysis/matcher/gmatch.rs. Without being able to test with the specific binary, it's unclear if the panic condition was addressed. The code still uses unreachable!() patterns. Given the project's stagnant state, likely not fixed.

---

</details>
