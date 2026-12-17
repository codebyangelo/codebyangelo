<div align="center">

<!-- HEADER WAVE BANNER (BLACK & LIME GREEN) -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,50:0A2F1D,100:00FF66&height=220&section=header&text=Angelo%20Ayton&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Systems%20Security%20%26%20Open-Source%20Contributor%20%7C%20C%20%C2%B7%20eBPF%20%C2%B7%20Memory%20Safety%20%C2%B7%20AI%20Tooling&descAlignY=55&descSize=16" width="100%"/>

<!-- DYNAMIC TYPING SUBTITLE (CYBER LIME) -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=1000&color=00FF66&center=true&vCenter=true&width=720&lines=Binary+Parsers+%7C+Memory+Safety+%7C+radare2+%26+angr;Kernel+Tracing+%7C+eBPF-LSM+%26+XDP+Containment;AI+Agent+Security+Tooling+%7C+Fail-Closed+MCP+Proxies;Empirical+Verification+%7C+ASan+%7C+UBSan+%7C+KVM+Harnesses" alt="Typing SVG" />
</a>

<br/><br/>

<!-- VERIFIED CONTRIBUTOR BADGES -->
<a href="https://github.com/radareorg/radare2/pulls?q=is%3Apr+author%3Acodebyangelo+is%3Amerged">
  <img src="https://img.shields.io/badge/radare2-Upstream%20Contributor-7c3aed?style=for-the-badge"/>
</a>
<a href="https://github.com/iovisor/bcc/pulls?q=is%3Apr+author%3Acodebyangelo+is%3Amerged">
  <img src="https://img.shields.io/badge/Linux%20BCC-Upstream%20Contributor-0284C7?style=for-the-badge"/>
</a>
<a href="https://github.com/angr/angr/pulls?q=is%3Apr+author%3Acodebyangelo+is%3Amerged">
  <img src="https://img.shields.io/badge/angr-Upstream%20Contributor-D97706?style=for-the-badge"/>
</a>
<a href="https://hub.xerj.org/contributors/codebyangelo">
  <img src="https://img.shields.io/badge/XERJ-Corpus%20Contributor-00FF66?style=for-the-badge&labelColor=0B0F19"/>
</a>

</div>

<br/>

## Engineering Focus

Systems Security & Open-Source Contributor (alongside on-site Layer 1 / SD-WAN network field engineering) focused on **low-level boundary hardening** (C binary parsers, memory safety, Linux eBPF tracing) and **verification-driven security tooling for AI agents** (Model Context Protocol proxies, deterministic pre-filters, and fail-closed containment).

Operating principle:
> *"Audit the system. Patch the boundary. Test the behavior. Preserve the semantics. Submit the smallest defensible change. Then repeat."*

---

## Merged Upstream Contributions

<table width="100%">
<tr>
<td width="33%" valign="top">

<h4><a href="https://github.com/radareorg/radare2">radareorg / radare2</a></h4>
<p><strong>UNIX Reverse Engineering Framework</strong><br/><em>Credited in v6.2.2, v6.2.4, and v6.2.6 release notes</em></p>
<ul>
  <li><a href="https://github.com/radareorg/radare2/pull/27618"><strong>PR #27618</strong></a>: Added shared Go <code>.go.buildinfo</code> and <code>.gopclntab</code> parser to <code>libr/bin/format/go/</code>.</li>
  <li><a href="https://github.com/radareorg/radare2/commit/f66f472399"><strong>f66f472399</strong></a>: Validated PDB filenames and fixed download result handling in <code>libr/bin</code>.</li>
  <li><a href="https://github.com/radareorg/radare2/pull/27584"><strong>PR #27584</strong></a>: Fixed heap OOB read, <code>pa2va</code> off-by-one/wraparound, and terminal bounds checks in CoreSymbolication cache parser.</li>
  <li><a href="https://github.com/radareorg/radare2/commit/77c148e842"><strong>77c148e842</strong></a>: Fixed TE parser section name reads and stripped-header address underflow.</li>
  <li><a href="https://github.com/radareorg/radare2/pull/27270"><strong>PR #27270</strong></a>: Fixed multi-page PDB <code>stream_file_get_size</code> sizing and OOB read defect.</li>
  <li><a href="https://github.com/radareorg/radare2/pull/27060"><strong>PR #27060</strong></a>: Fixed <code>rabin2</code> ELF section resize (<code>-O r</code>) and permission patching boundaries (#15449).</li>
  <li><a href="https://github.com/radareorg/radare2/pull/26852"><strong>PR #26852</strong></a> / <a href="https://github.com/radareorg/radare2/pull/26862"><strong>#26862</strong></a> / <a href="https://github.com/radareorg/radare2-testbins/pull/146"><strong>testbins #146</strong></a>: Fixed PDB enum modifier type confusion segfault (#12924), added unit tests, and upstreamed minimal MSF 7.00 fixture.</li>
  <li><a href="https://github.com/radareorg/radare2/pull/26606"><strong>PR #26606</strong></a> / <a href="https://github.com/radareorg/radare2/pull/26617"><strong>#26617</strong></a> / <a href="https://github.com/radareorg/radare2/commit/704e2e853e"><strong>704e2e853e</strong></a>: Enforced <code>RNumMath</code> error handling across <code>cmd_seek</code> and write commands (#23362).</li>
</ul>
<p><img src="https://img.shields.io/badge/Status-MERGED-success?style=flat-square"/> <img src="https://img.shields.io/badge/Commits-11%20Upstream-purple?style=flat-square"/></p>

</td>
<td width="33%" valign="top">

<h4><a href="https://github.com/angr/angr">angr / angr</a></h4>
<p><strong>Symbolic Execution &amp; Binary Analysis</strong></p>
<ul>
  <li><a href="https://github.com/angr/angr/pull/7353"><strong>PR #7353</strong></a>: Resolved unhandled <code>IndexError</code> in <code>UltraPage</code> during symbolic memory state merging across 4096-byte page boundaries (Fixes #6314, #3807).</li>
  <li>Clamped candidate offsets in <code>_ultra_changed_candidates</code>, aligned concrete chunk stepping, and hardened <code>_contains</code> with page-boundary guards.</li>
  <li><strong>Test Suite:</strong> Multi-page regression coverage in <code>tests/storage/test_memory_merge.py</code>.</li>
</ul>
<p><img src="https://img.shields.io/badge/Status-MERGED-success?style=flat-square"/> <img src="https://img.shields.io/badge/Engine-Symbolic-blue?style=flat-square"/></p>

</td>
<td width="33%" valign="top">

<h4><a href="https://github.com/iovisor/bcc">iovisor / bcc</a></h4>
<p><strong>BPF Compiler Collection &amp; Kernel Tracing</strong></p>
<ul>
  <li><a href="https://github.com/iovisor/bcc/pull/5546"><strong>PR #5546</strong></a>: Migrated <code>tools/killsnoop</code> from brittle <code>sys_kill</code> kprobes to stable kernel tracepoints (<code>sys_enter_kill</code>, <code>tkill</code>, <code>tgkill</code>).</li>
  <li>Resolved breakage on Linux 5.11+ (Issue #3592) and brought Python tooling into parity with modern libbpf CO-RE tracepoint hooks.</li>
  <li><strong>Verification:</strong> Tracepoint attachment and signal capture verified across modern Linux kernels.</li>
</ul>
<p><img src="https://img.shields.io/badge/Status-MERGED-success?style=flat-square"/> <img src="https://img.shields.io/badge/Subsystem-eBPF%20Tracing-0284c7?style=flat-square"/></p>

</td>
</tr>
</table>

---

## Selected Boundary & Memory-Safety Fixes

* **CoreSymbolication Cache Parser (`radare2` PR #27584):** Fixed heap out-of-bounds read, `pa2va` off-by-one/64-bit wraparound, and replaced redundant overflow checks with a terminal monotonic bounds gate.
* **TE Binary Parser (`radare2` `77c148e842`):** Fixed section name reads and unsigned subtraction underflow on stripped TE headers.
* **PDB Type & Stream Engine (`radare2` PRs #26852, #26862, #27270, `f66f472399`):** Fixed PDB enum modifier type confusion segfault (`eLF_MODIFIER`), multi-page `stream_file_get_size` OOB sizing calculation, and PDB filename validation.
* **ELF Section Resizing (`radare2` PR #27060):** Hardened `rabin2 -O r` section resize and permission patching boundaries with fail-closed validation.
* **Paged Symbolic Memory (`angr` PR #7353):** Fixed 4096-byte page-crossing offset desynchronization in `UltraPage` state merging.

---

## Independent Security Tooling (Open-Source R&D)

<table width="100%">
<tr>
<td width="50%" valign="top">

<h4><a href="https://github.com/codebyangelo/project-moray">Project Moray</a></h4>
<p><strong>Linux Ring 0 eBPF Workload Containment Daemon</strong></p>
<ul>
  <li>Enforces process execution, socket, and wire-level network boundaries in kernel space via BPF-LSM, cgroup v2 isolation, and XDP packet drops.</li>
  <li>Pinned VFS map architecture linking user-space detections to Ring 0 enforcement with fail-closed contracts.</li>
  <li>Validated with <strong>185 unit tests</strong> and a <strong>120/120 live KVM microVM</strong> kernel integration suite.</li>
</ul>
<p><code>C</code> <code>eBPF</code> <code>BPF-LSM</code> <code>XDP</code> <code>cgroup v2</code> <code>KVM</code></p>

</td>
<td width="50%" valign="top">

<h4><a href="https://github.com/codebyangelo/project-lobster">Project Lobster</a></h4>
<p><strong>Fail-Closed stdio MCP Security Proxy &amp; Sidecar</strong></p>
<ul>
  <li>Intercepts and validates Model Context Protocol (MCP) JSON-RPC tool invocations using per-session tracking and strict <code>ALLOW / BLOCK / ERROR</code> fail-closed semantics.</li>
  <li>Deterministic local "Iron Dome" rules with input normalization, SSRF/path-traversal guards, and allowlist hardening.</li>
  <li>Verified with concurrency load tests, AST sandboxes, and Trivy container CI.</li>
</ul>
<p><code>MCP stdio</code> <code>AI Agent Security</code> <code>Fail-Closed</code> <code>Python</code></p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h4><a href="https://github.com/codebyangelo/project-mantis">Project Mantis</a></h4>
<p><strong>DFIR Triage &amp; Verification Agent for SIFT Workstations</strong></p>
<ul>
  <li>Orchestrates Volatility 3 memory forensics and The Sleuth Kit (<code>fls</code>) through a multi-agent state machine (indexed in the XERJ Corpus Hub).</li>
  <li>Uses deterministic regex pre-filtering, bounded artifact reads, and programmatic citation checks to constrain LLM hallucinations against raw disk/memory evidence.</li>
  <li>Produces traceable MITRE ATT&amp;CK incident reports with audit logs.</li>
</ul>
<p><code>DFIR</code> <code>Volatility 3</code> <code>Citation Grounding</code> <code>MITRE ATT&amp;CK</code></p>

</td>
<td width="50%" valign="top">

<h4><a href="https://github.com/codebyangelo/project-octopus-core">Project Octopus Core</a></h4>
<p><strong>Repository Security Profiler &amp; Verification Harness</strong></p>
<ul>
  <li>Automated codebase profiling and AST fallback sandboxing harness emitting compliant SARIF 2.1.0 telemetry.</li>
  <li>Audits C, native binary, and Python targets against NIST AI RMF, OWASP LLM Top 10, and CWE baselines.</li>
  <li>Tested empirically against <code>radare2</code> and <code>angr</code> execution payloads.</li>
</ul>
<p><code>SARIF 2.1.0</code> <code>AST Profiling</code> <code>NIST AI RMF</code> <code>OWASP LLM</code></p>

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<h4><a href="https://github.com/codebyangelo/project-hermit">Project Hermit</a></h4>
<p><strong>Constrained-Host Optimization Daemon &amp; Dynamic MCP Tool Host</strong></p>
<ul>
  <li>Profiles, mutates, and verifies Python routines inside isolated RAM-disk sandboxes using AST mutators, rollback guardrails, and dynamic MCP tool serving—engineered to run under tight mobile/POSIX memory ceilings.</li>
</ul>
<p><code>POSIX Daemon</code> <code>RAM-Disk Sandbox</code> <code>MCP Host</code> <code>Python</code></p>

</td>
</tr>
</table>

---

## Technical Stack

<div align="center">

| Domain | Systems, Standards &amp; Toolchains |
| :--- | :--- |
| **Languages &amp; Kernel** | **C (C99)** (radare2 parsers, libbpf, POSIX tools), **eBPF / BPF C** (BCC tracepoints, BPF-LSM, XDP), **Python 3** (AST, ctypes, stdio JSON-RPC), **Bash / POSIX**, **x86-64 Assembly** (`pt_regs`, System V ABI) |
| **Security &amp; Auditing** | **Memory Safety &amp; Bounds Hardening** (Heap OOB reads, type confusion, integer underflow/wraparound), **ASan / UBSan**, **Reverse Engineering** (radare2, rabin2), **Symbolic Execution** (angr), **Fail-Closed Contracts** |
| **AI Tooling &amp; MCP** | **Model Context Protocol (MCP)** stdio / JSON-RPC 2.0, Deterministic Pre-Filters, Citation Grounding, AST Sandboxes, **NIST AI RMF**, **OWASP LLM Top 10** |
| **Forensics &amp; Systems** | **Linux Internals** (Debian, Alpine, SIFT, cgroup v2, PRoot), **Kernel Tracing** (iovisor/bcc), **Memory/Disk Forensics** (Volatility 3, TSK `fls`/`icat`), **Binary Formats** (ELF, PDB / MSF 7.00, TE, CoreSymbolication, Go `pclntab`/`buildinfo`), **QEMU/KVM**, **Layer 1 / SD-WAN Network Ops** |
| **Verification &amp; CI/CD** | **SARIF 2.1.0**, **Toolchains** (GCC, Clang, TCC, Meson, Ninja, Make), **CI &amp; Static Analysis** (Pytest, Ruff, Pylint, Pyright, Trivy, GitHub Actions) |

</div>

---

## Live Activity &amp; Velocity

<div align="center">
  <img src="https://raw.githubusercontent.com/codebyangelo/codebyangelo/output/streak-stats.svg" alt="GitHub Streak Stats" width="60%"/>
  <br/><br/>
  <img src="https://raw.githubusercontent.com/codebyangelo/codebyangelo/output/github-contribution-grid-snake-dark.svg" alt="GitHub Contribution Snake" width="85%"/>

<br/><br/>

<p align="center">
  <em>Open to Systems Security, AppSec, Vulnerability Research, and Security Tooling roles (Remote / South Africa) — reach out via <a href="mailto:security@angeloayton.co.za">Email</a>, <a href="https://www.angeloayton.co.za/">Website</a>, or <a href="https://www.linkedin.com/in/angelo-ayton/">LinkedIn</a>.</em>
</p>

<br/>

<!-- FOOTER WAVE BANNER (BLACK & LIME GREEN) -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,50:0A2F1D,100:00FF66&height=110&section=footer&animation=fadeIn" width="100%"/>

</div>
