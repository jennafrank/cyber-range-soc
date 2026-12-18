---
title: "Pacific Watch SOC"
description: "Building and running an advisory-only Security Operations Center on a training cyber range: detection to case pipeline, analyst workflow and shift continuity."
---

![Pacific Watch Security Operations Center: an advisory-only SOC built on the Log(N) Pacific cyber range, running four shifts across security automation, detection engineering, triage and incident response.](assets/banner-pacific-watch.svg)

**Jenna Frank**, Security Operations Manager · [Portfolio](https://www.JennaFrank.co) · [Repository](https://github.com/jennafrank/cyber-range-soc)

---

## In short

**What I built.** Pacific Watch is an advisory-only Security Operations Center on the Log(N) Pacific Cyber Range, a live, intentionally vulnerable Azure training environment of up to 1,500 virtual machines. I led its operational development: the people, the processes and the technology needed to actually run a SOC rather than describe one.

**What I did.** I designed and built the Microsoft Sentinel → Azure Logic Apps → Jira case-management integration, including the API connections and Azure Key Vault credential handling. I designed the Jira case workflow, the escalation procedures, the analyst progression standards and the shift handoff process. I contributed to detection development and to the standard governing when a rule is allowed into an active analyst queue. Across the program I coordinated about 50 builders and 15 leaders across six teams.

**The result.** A SOC that ran roughly one month of live analyst shifts, with a working detection-to-case pipeline and written continuity between shifts. When one untuned rule flooded the queue with 316 cases, I led the response and turned the fix into the build standard.

> **Current status, October 2026.** Pacific Watch completed approximately one month of live analyst shifts. **Operations are currently paused** while the leadership team reviews lessons learned and improves the SOC's workflows, detection quality and case-management processes. The team is also moving case management from Jira to DFIR-IRIS.

---

## The numbers

| | |
|---|---|
| **Range in scope** | Up to 1,500 virtual machines |
| **Team** | About 50 builders and 15 leaders across six teams |
| **Queue flood (July)** | One unthresholded test rule, 1 host. 210 to 292 alerts per day, Jul 8 to 15, 2026 (2,210 in total through Jul 16). 316 Jira cases. |
| **Under the build card** | 17 alerts across 6 rules, 2026-09-25 to 09-26 UTC (09-26 partial): 1 to 9 alerts per rule per day. Not a controlled comparison with July. |
| **Authority** | Advisory only: investigate and recommend, never remediate |

---

## Architecture

The range uses a hub-and-spoke design. The hub subscription holds the shared Log Analytics workspace, Defender for Cloud and Tenable scanning; each spoke subscription forwards its logs back to the hub. Each spoke is its own virtual network of member machines behind a network security group, exposed to the internet on purpose, all reporting into Log Analytics and Microsoft Sentinel.

![Cyber range hub-and-spoke topology: a hub subscription with Log Analytics, Defender for Cloud, VNet and NSG, peered to four spoke subscriptions; Tenable.io scans virtual machines across all subscriptions.](assets/range-hub-and-spoke.png)
*Diagram: Log(N) Pacific Cyber Range.*

---

## From detection to case

Every detection follows one path, from endpoint telemetry to an analyst's queue.

![The detection to case workflow: client endpoints, Microsoft Defender, Microsoft Sentinel, Azure Logic Apps, Key Vault and deduplication, a Jira security case, then analyst investigation and escalation.](assets/00-detection-to-case-workflow.png)
*The path every case takes, from endpoint to analyst. The dedup step is the dedup key the Logic App composes; duplicate suppression is a promotion requirement, not a built Logic App feature.*

The Logic App composes the case, including a dedup key, and pulls its credential from Key Vault. **Every rule must carry a dedup key before it is promoted to SOC-BUILD.**

![The Logic App steps in order: Microsoft Sentinel incident, Compose Alert, Compose Description, Compose DedupKey, Get secret, HTTP.](assets/01-sentinel-to-jira-logic-app.png){: width="320" }
*The Logic App playbook, from Sentinel trigger to Jira request.*

Cases land on the Tier 1 board in New. Tier 1 triages each one, and cases needing deeper work are promoted to Tier 2, whose board runs Intake, Triage, Investigation, Advisory and Done.

![The Tier 1 Jira Alert Cases board with New, Triaged, Promoted and Done columns.](assets/03-jira-alert-case-queue.png)
*The Tier 1 Alert Cases board. One title still shows an unfilled field (`_ShortHost_`); I traced that to the Logic App and the detections not passing host and count values, and fixed both.*

---

## The queue flood, and what it changed

One unthresholded test rule, `SOCBUILD_Test_BruteForce`, scoped to a single host, had **no threshold and no alert grouping** — so every matching event became its own alert, and every alert became its own case.

| Day (2026, UTC) | Flood rule | Other rules | Total |
|---|---|---|---|
| Jul 8 | 228 | 0 | 228 |
| Jul 9 | 210 | 0 | 210 |
| Jul 10 | 285 | 0 | 285 |
| Jul 11 | 284 | 0 | 284 |
| Jul 12 | 288 | 0 | 288 |
| Jul 13 | 288 | 0 | 288 |
| Jul 14 | 286 | 0 | 286 |
| Jul 15 | 292 | 1 | 293 |
| Jul 16 | 49 | 9 | 58 |
| **Total** | **2,210** | | |

Separately, the queue took **316 Jira cases**. That buried real signal until the rule was paused.

The fix became the build standard: a rule reaches SOC-BUILD only with **a measured threshold and a dedup key**. New rules start as SOC-TEST and stay out of the Jira case-creation route until a named release authority promotes them.

---

## Running the floor

**Four shifts** — Alpha, Bravo, Charlie and Delta. An investigation that starts on one shift often finishes on another, so every open case is handed off in writing before the shift ends. The next analyst should be able to continue without rebuilding the work.

Every handoff preserves case status, investigation summary, evidence reviewed, actions taken, open questions, escalations, current owner and next action.

Knowing when to escalate, to whom, and with what context is part of the job: the escalation matrix lists common situations, what a Tier 1 analyst does, who the case goes to, and the context they need to act on it.

> **If there is no ticket, it did not happen.**

---

## What building this taught me

- **A detection is only useful once someone can investigate and act on it.** A rule that fires into a queue nobody can work is noise with a timestamp.
- **The same behavior can be malicious, administrative, simulated, or expected.** The disposition comes from context, not from the alert name.
- **Noise is operational risk.** One unthresholded test rule produced hundreds of alerts a day and 316 Jira cases, burying real work until it was paused.
- **Documentation is part of incident response.** If the next shift has to rediscover what you found, the investigation has stalled.
- **Escalation is a skill.** It means knowing who needs the case and what context they need to act on it.

---

## How I used AI

I used Claude (Anthropic) to help draft, format and build parts of this project. I made the decisions and checked the results.

---

## Read more

- [Case study 01: the 316-case queue flood](https://github.com/jennafrank/cyber-range-soc/blob/main/docs/case-studies/01-queue-flood-316-cases.md)
- [Case study 02: suspicious enumeration that turned out to be an exercise](https://github.com/jennafrank/cyber-range-soc/blob/main/docs/case-studies/02-suspicious-enumeration-exercise.md)
- [Shift handoff process](https://github.com/jennafrank/cyber-range-soc/blob/main/docs/shift-handoff-process.md) · [Escalation matrix](https://github.com/jennafrank/cyber-range-soc/blob/main/docs/escalation-matrix.md) · [Rules of engagement](https://github.com/jennafrank/cyber-range-soc/blob/main/docs/rules-of-engagement.md)
- [Detection engineering standard](https://github.com/jennafrank/pacific-watch-detection-engineering) — the build card, templates and a self-audited worked example
- [Project walkthrough (12 minutes, YouTube)](https://youtu.be/4cYRootWJqc) — recorded before analyst shifts began
- [Repository](https://github.com/jennafrank/cyber-range-soc)

[Back to my portfolio](https://www.JennaFrank.co)

<sub>Pacific Watch is an advisory-only training environment on the Log(N) Pacific Cyber Range. Analysts investigate and recommend; authorized system owners retain responsibility for remediation. Screenshots are redacted as published in the repository.</sub>
