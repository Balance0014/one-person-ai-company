# One-Person AI Company: a playbook for running a company on AI agents

**English** · [中文](README.zh-CN.md) · by [Balance Zhao](https://x.com/balance0014)

**Eight lessons from running a one-person company on 18 Claude Code sessions and about 20 scheduled AI jobs. Each one came from something that broke.**

```bash
npx skills add https://github.com/Balance0014/one-person-ai-company
```

Then tell your agent: *"Set up the one-person AI company structure in this repo."* More in [Use it in your own repo](#use-it-in-your-own-repo).

This playbook is for solopreneurs and indie hackers who want to run a one-person company with Claude Code sessions and scheduled AI jobs, and who have already been burned by an agent calling something "done" when it hadn't shipped, or by a session dying and taking its context with it.

I run a one-person company. On October 28, 2026, the date of the snapshot this repo documents, my agents were 18 long-running Claude Code sessions (one coordinating session I call HQ, four lead sessions that each run an area, and one session per project under them) and about 20 scheduled jobs, each with its own prompt. They wrote crypto and AI research briefs, did data and product research, and built and monitored GapMine, a data product I was building at the time (since discontinued). Most of their output landed in a group chat I read every morning.

This repo is the setup I ended up with: how the agents are organized, how work survives a cleared session, how I know what actually shipped, and which rules a machine enforces. It's eight short chapters, templates, four Python checks with no dependencies, and an agent skill that helps you set it up in your repo.

[![CI](https://github.com/Balance0014/one-person-ai-company/actions/workflows/ci.yml/badge.svg)](https://github.com/Balance0014/one-person-ai-company/actions/workflows/ci.yml) ![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat) ![Python 3.9+ standard library](https://img.shields.io/badge/python-3.9%2B%20stdlib%20only-3776AB?style=flat)

---

## What broke first


- An agent reported a task as done because it found no errors. Nothing had shipped.
- A session hit the weekly limit mid-task, and everything it knew disappeared with the chat.
- A few days of heavy development burned through my weekly limit, and my morning briefs stopped for four days.
- The job that tells me about missing jobs ran on the same account as the jobs. When the quota ran out it went quiet too, and I heard nothing for five days.
- A rule lived in a scheduled job's prompt and in the repo, and the two copies drifted apart.
- My own monitor sent me 28 messages in one week, and I couldn't act on any of them.

## How it's organized

<p align="center"><img src="docs/org-chart.svg" alt="Org chart: me at the top, HQ below, four leads, and their projects. HQ can read every project's records but gives work only to the leads." width="760"></p>

HQ is one agent session that owns the shared rules, the ledgers, the quota, and the reconciler that answers "did it arrive?" It gives work only to the four leads, and each lead runs its own projects. Agents come to me for six things only: bad news, product calls, spending, irreversible deletes, changes to my rules, and publishing. [Chapter 1](playbook/01-org-chart.md) has the rest.

## The chapters

| Chapter | The problem it fixes | Comes with |
|---|---|---|
| [1 · Org chart and who talks to whom](playbook/01-org-chart.md) | Every agent reports to you, and every rule is pasted into every prompt | Role card and decision log templates |
| [2 · The dispatch ledger](playbook/02-dispatch-ledger.md) | Tasks get lost in chat | `scripts/dispatch.py` |
| [3 · Handoff records](playbook/03-handoff-records.md) | A session dies and takes its context with it | `scripts/handoff_check.py` |
| [4 · One judge per question](playbook/04-one-judge-per-question.md) | Agents grade their own homework | `scripts/reconcile.py` |
| [5 · The definition of done](playbook/05-definition-of-done.md) | "Fixed" means "worked once" | `dispatch.py done` |
| [6 · Quota budgets](playbook/06-quota-budget.md) | Development starves the jobs that matter | Budget template |
| [7 · Rules become gates](playbook/07-rules-become-gates.md) | Rules quietly stop being enforced | `scripts/rules_check.py` |
| [8 · Alerts that remember](playbook/08-alerts-that-remember.md) | Alert fatigue, and alerts nobody can act on | Three questions to answer before an alert ships |

## My setup, as of October 28, 2026

| | |
|---|---|
| Agents | 18 long-running Claude Code sessions (HQ, the four leads, and their projects) plus 6 paused ones, and about 20 scheduled jobs |
| Org | HQ, 4 leads, and 45 role cards (one per role, including scheduled jobs and paused projects) |
| Scheduled deliveries | 21 daily and weekly deliveries from those jobs, checked twice a day by a plain script (no model calls) on a separate small server |
| Rules | 170 registered: 82 name the script that blocks them, 41 are checked on a schedule, 47 rely on discipline |
| Dispatch ledger | 67 tasks in six weeks: 33 closed with all five pieces of evidence ([chapter 5](playbook/05-definition-of-done.md)), 8 rejected, 26 still open |
| Handoff records | 24, one per agent session, including paused ones. I've run the drill on 15: hand the repo to a fresh session with no chat history, ask where things stand, and compare its answer with what's actually true |

The failures are in here too, with dates, including the ones that still aren't fixed.

## Try it in 30 seconds

You only need Python 3.9+. Nothing to install.

```bash
git clone https://github.com/Balance0014/one-person-ai-company
cd one-person-ai-company/examples
python3 ../scripts/reconcile.py --date 2026-10-27
python3 ../scripts/handoff_check.py
python3 ../scripts/rules_check.py
```

```
| | Delivery | Due | Result |
|---|---|---|---|
| ❌ | Morning brief | 2026-10-27 09:00 | missing, nothing by 09:40 |

✓ content.md
✗ research.md
    - missing section "## In progress"
    ...
✗ R-06: enforcer scripts/link_gate.py does not exist — Posts with broken links never ship
```

The example data is set up to fail, so you can see what each check catches.

## Use it in your own repo

**As an agent skill.** You'll need Node.js 22.20 or newer for this command:

```bash
npx skills add https://github.com/Balance0014/one-person-ai-company
```

Then tell your agent: *"Set up the one-person AI company structure in this repo."* It copies the templates, asks who your leads are, writes role cards and handoff records with you, and runs the four checks. CI installs the skill this way on every push. The skill uses the open `SKILL.md` format, but I've only used it with Claude Code.

**By hand:**

```bash
cp -r templates/ops templates/ops.config.json /path/to/your/repo/
cp -r scripts /path/to/your/repo/
```

Then run the checks from your repo root:

```bash
python3 scripts/dispatch.py overdue
python3 scripts/handoff_check.py
python3 scripts/reconcile.py
python3 scripts/rules_check.py
```

Each one exits 1 when something is missing, overdue, or broken (a late delivery is only a warning), so you can run them from cron or CI. Claude Code treats exit code 2 as a block (other non-zero codes don't block), so to use a check in a hook, wrap it so a failure exits 2: `python3 scripts/handoff_check.py --record content.md --repo . >&2 || exit 2`.

## The four checks

| Script | What it tells you | Model calls |
|---|---|---|
| `dispatch.py` | What's open, who owns it, and what's late. Won't close a task that was never acked, or while any of the five evidence fields is empty | 0 |
| `handoff_check.py` | Whether each handoff record has a timestamp and all seven section headings, and (with `--record` and `--repo`) whether the project has a commit more than 15 minutes newer than the record. It can't tell whether what's written is true; that's what the drills are for | 0 |
| `reconcile.py` | Whether every scheduled delivery arrived on time, according to what the sender logged | 0 |
| `rules_check.py` | Whether every rule marked as enforced still points to a script that exists and still contains the marker string you chose | 0 |

All paths come from `ops.config.json`, so nothing's hard-coded. The tests check both directions (good input passes, bad input fails): `python3 -m unittest discover tests`.

## Two tools that came out of this

- [**claim-check**](https://github.com/Balance0014/claude-code-claim-check): a Claude Code hook for [chapter 5](playbook/05-definition-of-done.md). Your agent can't say "fixed" until something has run after its last edit.
- [**when-to-clear**](https://github.com/Balance0014/claude-code-when-to-clear): for [chapter 3](playbook/03-handoff-records.md) and [chapter 6](playbook/06-quota-budget.md). It shows how much of your usage goes to re-reading long conversations, and writes the handoff note so you can start fresh.

## Limits

- The method is the one I use. The scripts aren't my production code, which is tied to my own servers and accounts. They're small rewrites.
- The checks only see what you write down. A delivery that isn't in `EXPECTATIONS.json` never gets reported missing.
- `rules_check.py` only checks that a gate's script exists and contains your marker string. It can't prove the script is wired into a hook.
- Nothing runs on its own. You wire the checks into your hooks, cron jobs, or CI. The rule registry template starts every rule as `advisory` until you do, except R-01, which `dispatch.py` enforces itself.
- Times use a fixed UTC offset (`timezone_offset_hours`), so update it when daylight saving time changes.

## FAQ

**What is a one-person AI company?**  
Here it means one person running the business while AI agents do the recurring work: research, writing, building and monitoring. On October 28, 2026, mine was 18 long-running Claude Code sessions and about 20 scheduled jobs. This repo is how that setup is organized and checked.

**How do I build a one-person AI business?**  
This repo won't help you pick the business. It covers running it once agents do the work: who gives each agent its tasks ([chapters 1](playbook/01-org-chart.md) and [2](playbook/02-dispatch-ledger.md)), how work survives a cleared session ([3](playbook/03-handoff-records.md)), how you know what actually shipped ([4](playbook/04-one-judge-per-question.md) and [5](playbook/05-definition-of-done.md)), and how to keep a shared plan limit from starving the jobs that matter ([6](playbook/06-quota-budget.md)).

**How do I manage multiple Claude Code sessions at once?**  
Give them an org chart instead of having every session report to you: one coordinating session, a few lead sessions that each own an area, and one session per project under them ([chapter 1](playbook/01-org-chart.md)). Tasks go in a ledger, not chat ([chapter 2](playbook/02-dispatch-ledger.md)), and each session keeps a handoff record so a fresh session can take over ([chapter 3](playbook/03-handoff-records.md)).

**How do I know my scheduled AI jobs actually delivered?**  
Don't ask the agent. `reconcile.py` compares a list of what should arrive and when with a log written by whatever sends the output, and reports what's late or missing. It makes no model calls.

**Who is this for?**  
People running, or about to run, a one-person company with AI agents — especially Claude Code sessions and scheduled jobs. You only need Python 3.9+ to try the checks; the agent skill also needs Node.js 22.20 or newer.

**Is this a product I install, or a method I copy?**  
Both. The repo is eight short chapters, templates, four Python checks with no dependencies, and an agent skill that helps you set the structure up in your own repo. The scripts are small rewrites of the author's setup, not the production code tied to his servers.

**Do the checks call a model?**  
No. `dispatch.py`, `handoff_check.py`, `reconcile.py`, and `rules_check.py` make zero model calls.

**Will this run on its own after I copy it?**  
No. You wire the checks into your hooks, cron jobs, or CI. The rule registry template starts every rule as `advisory` until you do, except R-01, which `dispatch.py` enforces itself.

## About me

I'm [Balance Zhao](https://github.com/Balance0014). I spent years in growth marketing before I started building. This repo is the method I run on, with everything company-specific taken out. I'll be open-sourcing more of it; [follow me on X](https://x.com/balance0014) if you want to see what's next.

## License

MIT

---

<!-- more-from:start -->
## More from Balance Zhao

Open-source tools by [Balance Zhao](https://github.com/Balance0014), an AI and crypto creator who researches post-quantum blockchains. New tools are posted on [X @balance0014](https://x.com/balance0014).

- **Crypto research:** [Post-quantum blockchain map](https://github.com/Balance0014/post-quantum-blockchains) · [Rug-pull and honeypot checker bot for Telegram](https://github.com/Balance0014/telegram-rug-checker) · [Bitcoin and economic cycle dashboard](https://github.com/Balance0014/cycle-board-public)
- **Claude Code and AI agents:** [Claude Code Stop hook that checks "done" claims](https://github.com/Balance0014/claude-code-claim-check) · [Claude Code token usage report and /clear reminder](https://github.com/Balance0014/claude-code-when-to-clear) · **One-person AI company playbook** (this repo)
- **AI video and content:** [Explainer video skill for coding agents](https://github.com/Balance0014/source-to-explainer-video) · [AI pet video storyboard skill](https://github.com/Balance0014/ai-pet-short-video-director) · [Translate English videos to Chinese subtitles](https://github.com/Balance0014/video-translation-x-post) · [Trending GitHub projects to X posts](https://github.com/Balance0014/github-to-x-posts)
- **Finding users:** [Reddit lead finder Chrome extension](https://github.com/Balance0014/reddit-lead-finder)
<!-- more-from:end -->
