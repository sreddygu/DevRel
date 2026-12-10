# QRAFT first-run evaluation (DevRel)

QRAFT (working name) is Qualcomm's MCP-based agent tool and skill set for setup, build, flash, debug, configuration, drivers and AI model onboarding. Access: https://ceai.qualcomm.com/qraft (Qualcomm developer portal sign-in required).

Goal: use it the way an external developer would on day one, and report problems before launch.
Focus platforms: IQ8, IQ9, IQ10, RB3 Gen 2 (Dragonwing/IoT first).

## Install flow (from the portal "Get started" page)

Each product line ships as a self-contained package (MCP server plus skill files). Ours is **Dragonwing IQ**, package `DragonwingIQ_AI_Skills_1.0`, version 1.0. The other cards are SM8975 and SW6100, which are out of scope.

```
pip install dragonwing_mcp-1.0-py3-none-any.whl   # install the package
dragonwing-mcp install                            # register the MCP server with the agent
dragonwing-skills install                         # optional: unpack skills as plain files
```

No-MCP path: the skills are plain `SKILL.md` files with YAML frontmatter. `dragonwing-skills install` unpacks them into the agent's skills folder, and any agent pointed at that folder works with no server running.

Install into a fresh virtual environment, in an empty directory, so the test starts clean.

## Docs gaps found before installing

| # | Gap | Severity |
|---|-----|----------|
| 1 | The brief says "get the skills from GitHub", but the page gives no GitHub link. Packages are distributed through "your Qualcomm engineering contact". | major |
| 2 | The `.whl` is not on PyPI and the page has no download link, so `pip install` cannot be run as written. An external developer is stuck at step 1 without the contact. | blocker for an outside developer |
| 3 | The page says nothing about prerequisites (Python version, OS support, which clients `dragonwing-mcp install` can register with). | major |
| 4 | The page does not say which agents `dragonwing-mcp install` registers with, or where it writes config. The user cannot review the change first. | major |
| 5 | The tool name and branding are inconsistent: page title QRAFT, package `DragonwingIQ_AI_Skills`, binary `dragonwing-mcp`. The brief also says the name is not final. | minor |
| 6 | The page does not cover offline use, uninstall, or updates. | minor |
| 7 | The page does not say how to verify the install (a smoke test or "hello" skill). | minor |

## Claims on the "How it works" page to verify

| Claim | How to check |
|-------|--------------|
| `dragonwing-mcp install` adds one key to the agent config and touches nothing else | Snapshot the agent config files (for example `~/.claude.json`, Cursor `mcp.json`) and the home dir before and after, then diff. Also check the other clients it detects. |
| Agent flow is `search_skills`, then `get_skill`, then executes the steps | Run the server, list its tools, and call both tools by hand. Check that the exposed tool names match. |
| No prompts are pre-registered | Check the MCP `prompts/list` response is empty. |
| Skills are embedded at build time: no filesystem reads and no network calls at runtime | Run with network disabled (firewall rule or an unplugged adapter). Watch process activity (Process Monitor or `netstat`) while a skill is fetched. |
| Standard MCP over stdio, works in any harness | Test two or more clients, for example Claude Code and Cursor or Codex. |
| Skills are plain `SKILL.md` with YAML frontmatter, with no proprietary format | Run `dragonwing-skills install`, open the files, and check that frontmatter fields and layout load in an agent with no server. |
| Skills state required inputs and validation steps up front | For each skill used, note whether inputs and validation steps are listed, and whether they are accurate. |
| Server and plain files can be enabled at once | Enable both and check for duplicate or conflicting skills. |

Extra gap to note: the page does not say where `dragonwing-skills install` puts the files, or whether it overwrites an existing skills folder. Back up any existing skills folder first.

## Ground rules

- Keep a timestamped log from the first click. Do not read internal docs first. Whatever you had to guess is a docs gap.
- Record the host: OS, version, shell, VS Code version, Python, network (offline/online), proxy.
- Capture screenshots and raw logs for every failure.
- Severity: **blocker** (cannot continue), **major** (workaround needed, or wrong output), **minor** (cosmetic or confusing).

## Test matrix

| # | Workflow | Client | Network | Board | Result | Time | Severity | Notes |
|---|----------|--------|---------|-------|--------|------|----------|-------|
| 1 | First run: sign in, install, prerequisites, connect to IDE/CLI | Claude Code | online | - | | | | |
| 2 | Same first run on a second client (Cursor, Codex, Pi or OpenCode) | | online | - | | | | |
| 3 | Markdown skills with no MCP (raw files from GitHub) | | online | - | | | | |
| 4 | Environment setup | | online | | | | | |
| 5 | Build | | offline | | | | | |
| 6 | Board flashing | | offline | | | | | |
| 7 | Peripheral configuration | | offline | | | | | |
| 8 | Model onboarding: Hugging Face download, quantize, compile, load, test on device | | online then offline | | | | | |
| 9 | Driver: new driver for a sensor on a Dragonwing board | | | | | | | |
| 10 | Connectivity: local tasks offline; downloads and Software Center online | | both | | | | | |
| 11 | Corner cases (see below) | | | | | | | |

Reuse existing material where it fits: model onboarding can reuse the IQ8 NPU flow in `GesturDJ/` (quantization, accuracy gating, export) as a known-good baseline to compare QRAFT's output against.

## Corner cases to try

- Corporate proxy or VPN; expired or revoked sign-in mid-session.
- Board not connected, wrong USB mode, or the wrong board selected.
- Prerequisite missing or the wrong version (Python, adb, QAIRT).
- Model that does not quantize cleanly, or an unsupported op.
- Windows paths with spaces or Dropbox-synced directories.
- Running the same skill twice (idempotence).
- Skill invoked from the wrong client or the wrong working directory.

## Per-workflow report (copy one per workflow)

```
Workflow:
Client / version:
Host and network:
Board:
Result: pass | partial | fail
Time taken (rough):
Errors / hiccups (with logs or screenshots):
Severity: blocker | major | minor
Output accuracy (what was right/wrong, verified how):
Confidence using this on a real project (1-5, why):
Docs / getting-started gaps:
```

## Open questions for the QRAFT team

- Which board(s) can DevRel borrow? Which of IQ8, IQ9, IQ10 and RB3 Gen 2 is needed for each workflow?
- Is there a sensor reference part for the driver test?
- Where do the GitHub skills live, and which release or tag should we test?
- Final product name, so we do not file feedback under the working name.
