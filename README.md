# Auto-Everything

A family of agent skills that refuse to let a project be called finished before it demonstrably is.

Each one takes a different definition of "done" and holds the line on it: the code actually runs, the
dependencies are actually licensed, the interface actually works, the docs actually match, the
infrastructure actually agrees with the repo. They work standalone, and `/auto-everything` runs the
whole set in dependency order.

They exist because agents — and people on a deadline — are good at producing work that *looks*
finished. A feature that compiles and moves zero bytes. A button that renders and does nothing. A
README describing a flag that was renamed two releases ago. Nothing is broken enough to file, and the
whole thing quietly isn't done.

## The skills

| Skill | Refuses to let you ship |
|---|---|
| **auto-audit** | A feature that compiles but moves zero bytes. Iterative audit → fix → build → verify → review, across every platform the project targets — the machine the agent runs on included — until a pass finds nothing. The review is run from each seat of the InfoSec colour wheel, because a breaker, a defender and a builder find different defects and none of them finds the others' |
| **auto-rewrite** | Code that came from somewhere else. Duplication sweep, provenance search against the archives that actually hold the world's source, git forensics — then a remediation ladder where rewriting is the fifth option, not the first |
| **auto-license-check** | A dependency whose license nobody read. Asks how you actually release before it scans, opens the shipped artifact rather than trusting metadata, and treats an unknown license as a blocker |
| **auto-ui-ux** | An interface built in phases that never got unified — and controls that render beautifully while doing nothing. Drift, WCAG 2.2 AA in every theme, the full state matrix, and a wiring pass that traces every control to a real effect |
| **auto-doc** | Documentation, changelogs, wikis and feature claims the code has outrun — including the in-product copy and the forty locales still promising a removed feature |
| **auto-web** | Deployed infrastructure that has drifted from the repo. Read-only first, and it never touches production on its own |
| **auto-brand-parity** | Icons, logos and brand assets that disagree across Windows, macOS, Linux, iOS, Android and the web |
| **auto-media-maker** | Onboarding, tutorial and launch video that silently went stale when the product moved — and hands the onboarding video and the stinger to the two skills below |
| **auto-media-onboarding** | A welcome video that teaches a first run the product no longer has — a step reordered, a permission prompt that now comes first, an email verification nobody filmed. Re-walks signup, install and permissions on a clean account rather than trusting the diff, because a sequence can break without a single file changing |
| **auto-media-stinger** | A launch ad selling last quarter's product: the retired tagline, the old price, a hero screen that no longer exists. Holds one deliverable to advertising craft instead of tutorial craft, checks every line against the banned-claims list before a credit is spent, and confirms the music plan actually grants paid advertising |
| **auto-balance** | Sessions that fight each other for the machine. Carries the platform truth a CLI cannot express — the resource controls that silently do nothing, the device and remote-host costs, the account limits — and delegates admission to [agent-awareness](https://github.com/mr-tbot/agent-awareness) and hardware to auto-device-lock |
| **auto-device-lock** | Two windows driving one phone. A device lease every session on the machine can see — taken before the first `adb` call, proven live by the holder's own process rather than a heartbeat that a thinking agent stops sending, fenced so a session that was declared dead cannot wake up and write to hardware it no longer owns, and sticky so a project's screenshots keep coming from the same device |
| **auto-issue-fix** | Reported bugs sitting unread across GitHub, Jira, Linear, Slack, ClickUp and your crash reporter. Finds them, fixes them with a regression test, replies with the fix, updates the tracker — reading freely, writing only under gates |
| **auto-audit-security** | A system called secure because the scan was clean. Red, blue, yellow, purple, orange, green, white and black passes over access control route by route, licensing and paywall bypass, secrets in shipped artifacts — plus an honest compliance-readiness assessment that never claims a certification only an auditor can issue, and a report that states which seats were never occupied |
| **auto-comment** | Comments that contradict the code after successive passes by different hands. Resumable: it records where it stopped, picks up from the commits since, and never touches the directives, pragmas and license headers that are load-bearing |
| **auto-skill-update** | Skills and plugins quietly running a version behind the repo they came from. Most are bare directories with no version and no remote, so it establishes provenance first — manifests, on-disk source repos, then content fingerprint search for the ones that aren't obvious — and never calls a skill it could not identify up to date |
| **auto-agent-eco** | Subagent fan-out that defaults every worker to the heaviest model. Caps subagents strictly below the orchestrator's tier so the expensive model routes and merges while cheaper ones do the legwork — and refuses to economise on adversarial verification, where a cheap "verified" is the failure mode |
| **auto-agent-max** | The opposite ceiling, for when the answer matters more than the bill: peer-tier subagents are allowed, but a grep is still a grep. Treats peer agreement as correlation rather than verification, because two agents given the same brief are confidently wrong together |
| **auto-everything** | All of the above as one pass, in dependency order — issues in, code fixed, docs and media caught up, nothing shipped without your say-so |

## What they have in common

**Evidence, not assertion.** "Finished" means the runtime path demonstrably works, with the log line,
the hash, or the screenshot to prove it. Not that it compiles, not that a comment says so.

**Exact commands, verified.** Every command, threshold and API shape in these skills was checked
against the tool or the spec — several were executed against real endpoints — and then put through an
adversarial pass whose only job was to refute them. That pass caught fabricated case citations, a
parity recipe with a 100% false-positive rate, resource limits that silently do nothing, and mutating
commands documented as read-only. An invented flag is the entire failure mode for skills like these.

**They stop before shipping.** Every one of them reports ready and hands the decision back. None
pushes, tags, submits, deploys, or posts publicly on its own.

**"It's impossible" is a research task, not a conclusion.** Each skill has an explicit section on what
to try before reporting a limit, and requires evidence — the specific missing API, the entitlement not
granted — rather than an assumption.

## Install

Either install the whole family through
[BOT-CODE-MODS](https://github.com/mr-tbot/BOT-CODE-MODS), which also sets up a persistent system
prompt across Claude Code and VS Code Chat:

```bash
git clone https://github.com/mr-tbot/BOT-CODE-MODS.git
cd BOT-CODE-MODS && bash install.sh          # Windows: powershell -ExecutionPolicy Bypass -File .\install.ps1
```

Or install these skills alone:

```bash
git clone https://github.com/mr-tbot/Auto-Everything.git
cd Auto-Everything
for s in skills/*/; do ln -sfn "$PWD/$s" ~/.claude/skills/$(basename "$s"); done
```

Runtimes using the cross-runtime alias take `~/.agents/skills/` instead. Skills load when a session
starts, so restart your agent afterwards.

## Usage

Invoke any of them by name:

```
/auto-audit          /auto-doc            /auto-balance
/auto-rewrite        /auto-web            /auto-issue-fix
/auto-license-check  /auto-brand-parity   /auto-everything
/auto-ui-ux          /auto-media-maker    /auto-audit-security
/auto-comment        /auto-skill-update   /auto-agent-eco
/auto-agent-max      /auto-device-lock    /auto-media-stinger
/auto-media-onboarding
```

Or let them trigger themselves. Each description fires on the moment it applies — when an agent is
about to declare a feature done, wave through a license it never read, call a UI finished without
looking at it, or report documentation current without checking.

## Structure

```
skills/<name>/SKILL.md    # one self-contained skill per directory
skills/<name>/*           # optional helper scripts shipped beside it
```

Most skills are a single `SKILL.md`. A few ship a helper next to it — `auto-device-lock` ships
`devlock`, the lease tool the skill drives, and `selftest.sh`, which exercises it. The installer
copies the whole directory, so adding a skill is still just adding a directory.

## License

MIT
