<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/poster-night.svg">
  <img src="assets/poster-day.svg" width="100%" alt="Mountains over water, printed in four flat inks; the water moves slowly. By day in the light theme, by night in the dark one.">
</picture>

### Fernando Gutiérrez Pardo

AI systems engineer in Concepción, Chile. I run a production multi-agent platform by myself. It builds, tests and secures software that real organizations use. Most of that work is private, so this page says only what it can show.

## What I run

<img src="assets/sheet.svg" width="100%" alt="An engineering sheet. On top, the path of a change: request, ticket, agent, cheap checks, tests, a second agent, a person, deploy, a check of what runs, and the watch; each step lights up in turn. Below, four details: memory, tools and isolation, how a rule is made, and the person and the watch.">

- Agents write and change the software. A second agent checks each change, and a person approves the release.
- Agents reach their tools through one gateway. A new or changed tool stays blocked until a person approves it.
- Memory comes from five sources that are merged on every turn and tested every week against known answers.
- Mistakes that have already happened are written as rules that stop a command before it runs.

Each detail of the sheet, at a size you can read:

<details>
<summary>Detail A · Memory</summary>
<br>
<img src="assets/detail-a.svg" width="100%" alt="Detail A: memory. The same statements are in the table of claims below.">
</details>

<details>
<summary>Detail B · Tools and isolation</summary>
<br>
<img src="assets/detail-b.svg" width="100%" alt="Detail B: tools and isolation. The same statements are in the table of claims below.">
</details>

<details>
<summary>Detail C · How a rule is made</summary>
<br>
<img src="assets/detail-c.svg" width="100%" alt="Detail C: how a rule is made. The same statements are in the table of claims below.">
</details>

<details>
<summary>Detail D · The person and the watch</summary>
<br>
<img src="assets/detail-d.svg" width="100%" alt="Detail D: the person and the watch. The same statements are in the table of claims below.">
</details>

## Check it yourself

<img src="assets/terminal.svg" width="100%" alt="A terminal with two commands and their real output. The first asks GitHub's public API for the advisory and gets back fernandogzp as reporter. The second is this repository's own check of every claim on the page.">

Both commands are real, and the picture shows their output exactly as it came out. A scheduled job in this repository ([`check.yml`](.github/workflows/check.yml)) runs them again every day and redraws the picture with [`terminal.py`](terminal.py). If a proof stops answering, the picture shows the failure. The first command needs only `curl` and `jq`. The second is in this repository: every claim on this page is listed in [`claims.json`](claims.json) with its proof, and [`check.py`](check.py) checks them.

<img src="assets/proof.svg" width="100%" alt="One mark for each claim on this page. Filled marks have a public proof, outlined marks are shown on request, the hatched mark is pending in coordinated disclosure. The table below lists them.">

<details>
<summary>Every claim on this page, with its proof</summary>
<br>

| # | Claim | Proof |
|--:|---|---|
| 1 | I run a production multi-agent platform by myself. | on request: 30 minutes, screen-shared, on the live system |
| 2 | It builds, tests and secures software that real organizations use. | on request: references on request; client names are not published |
| 3 | Agents write and change the software. A second agent checks each change, and a person approves the release. | on request: a change going through that path, live |
| 4 | Agents reach their tools through one gateway. A new or changed tool stays blocked until a person approves it. | on request: the gateway holding a tool, live |
| 5 | Memory comes from five sources that are merged on every turn and tested every week against known answers. | on request: a live turn, and the weekly test's output |
| 6 | Mistakes that have already happened are written as rules that stop a command before it runs. | **public**: [github.com](https://github.com/fernandogzp/cc-guard) |
| 7 | I reported a heap buffer overflow in libOSDP, the open-source library for a door-access protocol. The maintainer fixed it and published the advisory with credit. | **public**: [github.com](https://github.com/osdp-dev/libosdp/security/advisories/GHSA-6932-rfw2-j286) |
| 8 | Three more reports in two other open-source libraries are in coordinated disclosure, so I can't describe them yet. | pending: no identifiers until the maintainers publish |
| 9 | A paper from my chemical engineering thesis, written inside a copper smelter, was published by Springer in 2025. | **public**: [doi.org](https://doi.org/10.1007/978-3-032-00102-3_224) |
| 10 | I reported to Ubuntu that its firejail package still has a startup race that the firejail project already fixed, with a script that reproduces it. I did not find the bug; the report asks Ubuntu to carry the fix. | **public**: [bugs.launchpad.net](https://bugs.launchpad.net/ubuntu/+source/firejail/+bug/2185802) |
| 11 | Rules that stop a known mistake before a command runs. Each rule carries examples, and the set is tested before it is installed. | **public**: [github.com](https://github.com/fernandogzp/cc-guard) |
| 12 | One gate for heavy jobs on one machine: slots, a queue and a memory cap. | **public**: [github.com](https://github.com/fernandogzp/heavy) |
| 13 | The method of this page as a template: claims in one file, a check, and its real output. | **public**: [github.com](https://github.com/fernandogzp/proof-profile) |
| 14 | A cheap gate for commits. It blocks only what the change adds, so old debt never stops an unrelated fix. | **public**: [github.com](https://github.com/fernandogzp/ci-fast) |
| 15 | A read-only scorecard: can a coding agent check its own work in this repository? | **public**: [github.com](https://github.com/fernandogzp/agent-readiness) |
| 16 | Tells you when a machine starts publishing something new through Tailscale. | **public**: [github.com](https://github.com/fernandogzp/tailscale-serve-watch) |
| 17 | A PAM hook that records who asked for each sudo, with secret-looking values removed. | **public**: [github.com](https://github.com/fernandogzp/sudo-lineage) |
| 18 | Keeps the usage events Claude Code exports and adds them up by kind of request. Prompts and identity are dropped before they reach the disk. | **public**: [github.com](https://github.com/fernandogzp/cc-usage-sink) |
| 19 | A reproducer and a workaround for a known firejail 0.9.72 race that makes every sandbox start slow. The bug was fixed upstream in 2024; Ubuntu 24.04 still ships it. | **public**: [github.com](https://github.com/fernandogzp/firejail-mount-pileup) |
| 20 | I trained as a chemical engineer and wrote my thesis inside a copper smelter. That work became a paper, published by Springer in 2025. | **public**: [doi.org](https://doi.org/10.1007/978-3-032-00102-3_224) |
| 21 | Today I build and run AI systems from Concepción, Chile. | on request: 30 minutes, screen-shared, on the live system |
| 22 | Anthropic approved me into its Cyber Verification Program in July 2026. | on request: the approval message |
| 23 | The scope and the files it may touch are written first. | on request: the live system, screen-shared |
| 24 | The agent works in its own copy of the repository. | on request: the live system, screen-shared |
| 25 | Lint, parsing, secret shapes and conflict markers. | **public**: [github.com](https://github.com/fernandogzp/ci-fast) |
| 26 | The full suite runs at night, in a throwaway copy with no network. | on request: the live system, screen-shared |
| 27 | A second agent that did not write the change. | on request: the live system, screen-shared |
| 28 | A person approves every release. | on request: the live system, screen-shared |
| 29 | After a deploy, the running system itself is checked. | on request: the live system, screen-shared |
| 30 | Then the monitors take over. | on request: the live system, screen-shared |
| 31 | GUARD RULES: a hook runs before every command and file edit, and answers deny, ask or warn. | **public**: [github.com](https://github.com/fernandogzp/cc-guard) |
| 32 | Five sources: facts, documents (qmd), conversation history (LCM), a vector index and a wiki. | on request: the live system, screen-shared |
| 33 | They are merged and reranked on every turn, inside a fixed time budget. | on request: the live system, screen-shared |
| 34 | Recall is tested every week against questions with known answers. | on request: the live system, screen-shared |
| 35 | A watcher alerts when one source stops answering. | on request: the live system, screen-shared |
| 36 | Conversation records are copied offsite every hour and never deleted. | on request: the live system, screen-shared |
| 37 | Every tool server sits behind one MCP gateway, with a profile per agent. Unknown callers are refused. | on request: the live system, screen-shared |
| 38 | A new tool, or one whose description changed, is held until a person enables it. | on request: the live system, screen-shared |
| 39 | Each tool server runs sandboxed, under firejail or in its own container. | on request: the live system, screen-shared |
| 40 | Code execution and the security lab run under gVisor. The lab has no network. | on request: the live system, screen-shared |
| 41 | The browser for untrusted pages runs in its own container and reaches only the public internet. | on request: the live system, screen-shared |
| 42 | The hook covers shell commands, file reads and file edits. | **public**: [github.com](https://github.com/fernandogzp/cc-guard) |
| 43 | For agents running with no person present, ask becomes deny. | **public**: [github.com](https://github.com/fernandogzp/cc-guard) |
| 44 | Every rule carries examples that must be blocked and examples that must pass. The set is tested as a whole. | **public**: [github.com](https://github.com/fernandogzp/cc-guard) |
| 45 | When a new mistake happens, it becomes a rule. | on request: the live system, screen-shared |
| 46 | Heavy jobs wait in one queue for the whole machine, under a memory cap. | **public**: [github.com](https://github.com/fernandogzp/heavy) |
| 47 | A decision an agent cannot take is pushed to my phone and stays open until I answer. | on request: the live system, screen-shared |
| 48 | Monitors page me on a failed service, a stalled gateway, a full disk or a lost provider login. | on request: the live system, screen-shared |
| 49 | Wazuh for host events, Suricata on the network, and a weekly scan of the server from outside. | on request: the live system, screen-shared |
| 50 | Backups go offsite every day and are verified by size and hash. A restore drill runs every month. | on request: the live system, screen-shared |
| 51 | One operator. | on request: the live system, screen-shared |
| 52 | Client names and internal addresses are not on this sheet. | on request: the live system, screen-shared |

</details>

<details>
<summary>How this page is built</summary>
<br>

The text of this page is generated from `claims.json`, so it cannot say something that file does not list. The build runs `check.py` first and stops if it fails. A check that can never fail proves nothing, so each build also adds one claim with no proof, "I have 99 customers.", to a scratch copy and runs the check there. The page is built only if the check refuses it. This is what it printed the last time:

```text
$ python3 check.py; echo "exit code: $?"
checked 2026-12-03 16:47 UTC
claims: 52  public=20  on_request=31  pending=1
FAIL: what_i_run[4]: no proof (status is None)
RESULT: FAIL
exit code: 1
```

The build script that draws the pictures runs on my machine and is not in this repository. A list of names I may not publish is checked against every file before the page is written.

</details>

## Public proof

<a href="https://github.com/osdp-dev/libosdp/security/advisories/GHSA-6932-rfw2-j286">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-dark.svg">
  <img src="assets/card-light.svg" width="100%" alt="Security advisory GHSA-6932-rfw2-j286, high severity: heap buffer overflow in libOSDP, reported by fernandogzp, fixed.">
</picture>
</a>

- I reported a heap buffer overflow in libOSDP, the open-source library for a door-access protocol. The maintainer fixed it and published the advisory with credit. [Proof](https://github.com/osdp-dev/libosdp/security/advisories/GHSA-6932-rfw2-j286).
- Three more reports in two other open-source libraries are in coordinated disclosure, so I can't describe them yet.
- A paper from my chemical engineering thesis, written inside a copper smelter, was published by Springer in 2025. [Proof](https://doi.org/10.1007/978-3-032-00102-3_224).
- I reported to Ubuntu that its firejail package still has a startup race that the firejail project already fixed, with a script that reproduces it. I did not find the bug; the report asks Ubuntu to carry the fix. [Proof](https://bugs.launchpad.net/ubuntu/+source/firejail/+bug/2185802).

## Tools I published

- [**cc-guard**](https://github.com/fernandogzp/cc-guard): Rules that stop a known mistake before a command runs. Each rule carries examples, and the set is tested before it is installed.
- [**heavy**](https://github.com/fernandogzp/heavy): One gate for heavy jobs on one machine: slots, a queue and a memory cap.
- [**proof-profile**](https://github.com/fernandogzp/proof-profile): The method of this page as a template: claims in one file, a check, and its real output.
- [**ci-fast**](https://github.com/fernandogzp/ci-fast): A cheap gate for commits. It blocks only what the change adds, so old debt never stops an unrelated fix.
- [**agent-readiness**](https://github.com/fernandogzp/agent-readiness): A read-only scorecard: can a coding agent check its own work in this repository?
- [**tailscale-serve-watch**](https://github.com/fernandogzp/tailscale-serve-watch): Tells you when a machine starts publishing something new through Tailscale.
- [**sudo-lineage**](https://github.com/fernandogzp/sudo-lineage): A PAM hook that records who asked for each sudo, with secret-looking values removed.
- [**cc-usage-sink**](https://github.com/fernandogzp/cc-usage-sink): Keeps the usage events Claude Code exports and adds them up by kind of request. Prompts and identity are dropped before they reach the disk.
- [**firejail-mount-pileup**](https://github.com/fernandogzp/firejail-mount-pileup): A reproducer and a workaround for a known firejail 0.9.72 race that makes every sandbox start slow. The bug was fixed upstream in 2024; Ubuntu 24.04 still ships it.

## Background

I trained as a chemical engineer and wrote my thesis inside a copper smelter. That work became a paper, published by Springer in 2025.

Today I build and run AI systems from Concepción, Chile.

## On request

Half an hour, screen-shared, on the live system. Anthropic approved me into its Cyber Verification Program in July 2026.

<img src="assets/engraving.png" width="100%" alt="The same mountains over water, as a line engraving in copper ink.">

<p align="center"><sub>Work requests go through Reflejo AI · reflejo@reflejo.ai</sub></p>
