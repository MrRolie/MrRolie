# Mikael Hillman-Pépin

I build software that automates real work end to end, with checks that prove the results. AI coding agents write much of the code under my design.

Website: [mrrolie.com](https://mrrolie.com)

![Market Board, a stock wallpaper that colours each stock by how unusual today's move is for that stock](https://raw.githubusercontent.com/Monelo-Management/monelo-site/main/assets/img/market-board-960.webp)

## Public repos

- **[straight-through](https://github.com/MrRolie/straight-through)**: the administration desk of a fictional Québec pension plan, automated end to end with n8n. A small language model reads each request; the desk checks it against the member's record, the plan and two public legal rules, calculates, enters the case in a simulated old system through its screens and mails a statement, or sends it to a person with its reasons. On 60 held-out synthetic requests, all 27 clean ones went through with no human touch, all 33 that needed a person reached a reviewer, and none went out wrong.
- **[valiwatt](https://github.com/MrRolie/valiwatt)**: tests a forecast of Québec's hourly electricity demand on months it never saw, checks whether its 90% ranges really hold, and watches for drift. When a check fires, it says what to do and why; it never changes the model on its own. On held-out 2025 data, its hourly error is lower than the version it replaces.
- **[power-markets](https://github.com/MrRolie/power-markets)**: forecasts and validates the hourly electricity price at the Québec–New York border (the zone New York's grid operator calls "H Q"), day-ahead and real-time, with a monitor that says when to stop trusting the forecast. The plan was frozen before any replay of the held-out year; 3 of 10 model-target pairs beat their baseline, and the report says so as plainly as it would say the opposite.
- **[seen-before](https://github.com/MrRolie/seen-before)**: does an AI need a trained model to find the past ticket a new one duplicates? Compared on 124 real GitHub issues: a search agent found the earlier issue a little more often than the trained-model pipeline, 71 times against 59, a narrow margin, and it is slower and costs more per answer. [Watch the comparison](https://mrrolie.github.io/seen-before/showcase/).
- **[lazy-minecraft-server](https://github.com/MrRolie/lazy-minecraft-server)**: a modded Minecraft server for you and your friends, made for an old laptop. Claude Code does the setup; after that the server backs itself up every night and restarts on its own after updates, and you do the handful of steps only a person can do.
- **[bundled-vs-serial-review](https://github.com/MrRolie/bundled-vs-serial-review)**: a pre-registered study. When AI agents review code, is it better to ask one question per review or all five at once? Across three Claude tiers, asking all at once costs less per real defect caught, at every tier.
- **[camunda-claim-triage](https://github.com/MrRolie/camunda-claim-triage)**: one model step inside a Camunda 8 process. Claude reads a synthetic insurance claim and extracts its fields, and deterministic code checks them. A person then approves or rejects the claim in Tasklist; the model has no path to that decision.
- **[housing-decision-engine](https://github.com/MrRolie/housing-decision-engine)**: a present-value engine comparing renting, a condo and a house on a net-wealth basis (Québec/Canada), with seeded Monte Carlo uncertainty. Every default input is sourced and dated, or explicitly marked uncited; when the data cannot decide, the verdict says so.
- **[deskbook](https://github.com/MrRolie/deskbook)**: the book of a fictional currency desk, in C# on .NET 10 and PostgreSQL. Trades go in; positions per currency and a daily profit and loss in Canadian dollars come out, valued at the real exchange rates the Bank of Canada publishes. The desk and its trades are invented; only the market data is real. It refuses to produce a book for a day with no published rates rather than guess.
- **[netjsonmon](https://github.com/MrRolie/netjsonmon)** and **[step_criterion](https://github.com/MrRolie/step_criterion)**: a CLI that discovers and ranks the JSON API endpoints in real browser traffic, and a small published Python package for stepwise model selection, explicit about the method's statistical limits.

Also public, outside GitHub: three of my free wallpapers for Wallpaper Engine on the Steam Workshop. **[Market Board](https://steamcommunity.com/sharedfiles/filedetails/?id=3815397645)** colours each stock by how unusual today's move is for that stock. **[Visual Earth](https://steamcommunity.com/sharedfiles/filedetails/?id=3836502655)** is a night globe drawn from public data: the day/night line, aurora, earthquakes, satellites. **[Current Flows](https://steamcommunity.com/sharedfiles/filedetails/?id=3842272056)** draws a live power grid as flowing threads, each source's share of the light matching its share of the grid's generation.

## Working rules

Most of my attention goes to verification. An agent reporting success is making a claim, not delivering a result, and the distance between those two is where real systems fail quietly. What follows is what I run on. Each rule carries the derivation that would justify retiring it.

**A process cannot certify its own side effect.** If a write matters, confirm it through an independent read path — one the acting process does not control. An exit code and a "written" log line describe intent, not observation.

**A check that cannot fail is not a check.** A new guard gets mutated — broken deliberately — and if no named test goes red, I wrote a comment with syntax rather than a check.

**Absence is data, never proof.** "Nothing found" is at least three states: empty, missing, and unverifiable. Code that returns one value for all three eventually reports a failed lookup as a confirmed absence.

**A gate enforced at one call site is not enforced.** Enumerate every route to the guarded action, including ones added after the gate, and put the check on the boundary they all cross.

**A verifier inside the author's context inherits the author's blind spot.** Anything terminating an irreversible action must be reviewed from fresh context, and a stronger reviewer's findings are hypotheses to check, not verdicts to apply.

Each of these replaced a weaker version of itself. That is the only reason it is written down.

## How the work is organized

A long-lived session holds context and makes rulings. The mechanical work of shipping software — convergence rounds, code review, dispositions, documentation sweeps — runs in delegated processes that hand back only the decisions that need judgment. The design goal is that a human touches the choices a human should make, and nothing else.

Two structural commitments do most of the work:

**Discretion moves from runtime to design time.** *Whether* to run a check is the decision that fails under pressure. So when a gate fires is encoded up front; only what it does is left to judgment in the moment.

**Rules are durable artifacts, not habits.** Each is written to a fixed form — what to do, what makes it fire, and the derivation it came from — so that the derivation doubles as the retirement test. A rule nobody can trace is a rule nobody can delete.

On my largest system, the quantitative infrastructure, every pull request now gets a deterministic verdict computed by code, with no LLM making the call. Since late September 2026, every merge has gone through a command that refuses to merge without that verdict. Over 650 of its pull requests were also reviewed before merging by a model from a different vendor, for the reason in the last working rule: a reviewer sharing the author's context shares the author's blind spots.

## What I'm building

Most of it is private. Listed together because they are the same problem in different domains — where the work divides, how state stays inspectable, and what a system does when it cannot verify something.

- **Quantitative infrastructure** — operated by agents rather than eyeballed by a human, on paths where a wrong all-clear is worse than a stoppage.
- **Agent-behaviour research** — pre-registered experiments with frozen materials and fixed sample sizes, so operating rules get replaced by measurements instead of anecdotes.
- **Evidence analysis** — an investigative scaffold where the working state stays inspectable and contradictions are preserved rather than collapsed into a single story.
- **Actuarial computation** — life-contingency math where the jurisdictional basis is part of the answer, and internal consistency identities must hold before any number is reported.
- **Spreadsheet conversion** — turning opaque workbooks into code, with the original workbook as the oracle: nothing counts as correct until the two agree.
- **Editorial drafting** — nothing is published without my approval of the exact text; the hard part is verifying claims whose readers have no way to check them.

## Background

Mathematics (B.Sc., Université de Montréal), actuarial work (ACIA) and financial engineering (M.Sc., HEC Montréal, in progress). Finance trains you to reason about uncertainty, incentives, evidence, and consequences that are real, which turns out to be reasonable preparation for building systems whose failure modes are not yet charted.

Contact: [LinkedIn](https://www.linkedin.com/in/mikael-hillman-p%C3%A9pin-aica-35250223b/)
