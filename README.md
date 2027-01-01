![ZH · Zack Heaton, CISSP · Incident response and reliability · When systems fail, I help teams get back to work.](./assets/engineering.svg)

**[Résumé (PDF)](https://github.com/zrheaton/zrheatonportfolio/blob/main/ZackHeaton_Resume_Updated_30December2026%20%281%29.pdf)** &nbsp; · &nbsp; [Read online](./Resume.md) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/zrheaton/) &nbsp; · &nbsp; [GitHub profile](https://github.com/zrheaton)

## Engineering portfolio

**If Jira is back up but your team still can’t find its work, is the incident over?**

I’m Zack Heaton, a Senior Technical Support Engineer at **Atlassian**. When someone tells me Jira search is broken, I like to ask, *“Can you show me what you were trying to do?”*

That’s how I might learn that the morning shift is about to take over and a critical issue is missing from the handoff list. I’ll check what’s happening across the Jira Data Center cluster, but before I call the problem solved, I want the person who reported it to run that same search and find the issue while there’s still time to talk to the night shift.

I learned the value of that question in a middle school classroom. I could ask, *“Does everyone understand?”* and get a room full of nods. Sitting down with one student and asking them to show me where they got stuck told me a lot more.

Over the years I worked with roughly **1,000 students** as an **English Language Teacher (ESL)** in the Denver metro area. Two kids with the same English proficiency could need very different kinds of help, so much of my job involved social work and case management. I spent as much time helping families navigate a new school system and teachers understand each student’s circumstances as I did working with the kids.

In 2020 I switched to cybersecurity, and the people walking me through their work were suddenly security analysts. At **LogRhythm**, I learned to trace a missing alert back to its source as I worked my way from Level 1 support to a senior role in Premier Services. At **Datadog**, I investigated why teams were losing visibility into their applications and infrastructure. Today, that same curiosity takes me from a morning handoff into the systems behind Jira.

### Results from my support work

| Team | Cases | Results and recognition |
| --- | --- | --- |
| **Atlassian** | **150+** enterprise cases handled in FY26 | **100%** customer satisfaction across returned surveys |
| **Datadog** | **186** Premier cases resolved in three months | **99.5%** SLA compliance, **100%** customer satisfaction and **7.3 days** mean time to resolution |
| **LogRhythm** | **1,100+** cases resolved from 2020 to 2024 | **3 promotions** and the **2020 Customer Success MVP** award |

At LogRhythm, I also led four teams and mentored several colleagues who went on to earn promotions of their own.

### Examples from my career and personal projects

The first two examples use fictional data to show how I investigate problems at work. The third comes from my own shop.

- [**01 · Jira Data Center**](#the-missing-handoff-issue) — Where did the morning shift’s issue go?
- [**02 · Windows security logs**](#following-a-security-event) — Why can the browser connect when the backup job can’t?
- [**03 · DIY chiller**](#monitoring-an-ice-bath) — Which design cools the water faster?

## The missing handoff issue

*“I can open OPS-42 from yesterday’s email. Why isn’t it on our list?”*

I’d ask the shift lead to open the issue and the saved search side by side. In this example, the team recently added a review step. The issue moved to **In Review** overnight, but the search still lists only **Open** and **In Progress**.

![Simulated Jira handoff. OPS-41 is visible in both searches. OPS-42 is in review and appears only in the proposed search. OPS-43 is done and stays off both lists.](./assets/handoff.svg)

Before changing the shared search, I’d ask **who’s responsible for an issue while it’s in review?** If the morning shift still owns it, I’d test a copy of the filter with that status included. If a separate review team owns it, I’d want to know whether it appeared in their queue.

<details>
<summary><strong>Compare the two searches in Jira Query Language</strong></summary>

The original filter lists the two statuses the team used before adding a review step.

```text
project = OPS AND status IN ("Open", "In Progress")
```

If the morning shift owns reviews, I’d test this version with the same user.

```text
project = OPS AND status IN ("Open", "In Progress", "In Review")
```

I’d check all three issues. The open item should stay visible, the review item should appear and the completed item should stay off the list. I’d also review any other results that changed with the filter owner before updating a shared search.

</details>

I’d finish where we started, with the shift lead running the agreed search. **Can they find OPS-42 and tell the next person what needs to happen?** That’s how I’d know the handoff works again.

## Following a security event

**The backup job failed. A teammate opens the backup portal from the same Windows machine and it loads. Can we rule out the firewall?**

At LogRhythm I wrote guides on log parsing and rule performance. When I monitor my own firewall and home servers, I use a habit I picked up there. Before I trust a dashboard, I read the original event.

In this simulated Windows Security log, two programs try the same address and port six seconds apart.

![At 09:14:06 the Windows Filtering Platform permitted msedge.exe, event 5156. At 09:14:12 it blocked backup.exe, event 5157. Both requested 198.51.100.18 on TCP port 443.](./assets/windows.svg)

**The browser test covered the wrong program.** Windows permitted the Edge connection ([5156](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-5156)) and blocked the backup agent’s attempt ([5157](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-5157)). If my monitoring tool groups these events by destination alone, I lose the detail that explains why both observations can be true.

<details>
<summary><strong>Read the blocked event with me</strong></summary>

Selected fields from a simulated Windows Security event, with direction shown in plain English.

```text
Provider       Microsoft-Windows-Security-Auditing
Event ID       5157
Computer       LAB-PC
Time           09:14:12 UTC
Application    \device\harddiskvolume3\apps\backup.exe
Direction      Outbound
SourceAddress  192.0.2.24
SourcePort     50318
DestAddress    198.51.100.18
DestPort       443
Protocol       6
FilterRTID     76241
```

- **Application** identifies the executable involved. I’d check that the path matches the installed agent and the time matches its failed job.
- **Direction and ports** show a request leaving this computer from local port `50318` toward remote port `443`. Protocol `6` means TCP.
- **FilterRTID** identifies the Windows Filtering Platform filter at runtime. I’d use it to investigate which policy applied while the relevant filter state is still available.

If the raw event has the application path but the security dashboard shows an empty field, I’d check the parser’s field mapping before changing the alert.

</details>

**What I’d tell the team.** “Windows blocked the backup process on this host. I’m checking which policy applied and whether that block was intentional. We’ll rerun the job and restore a test file before we call it fixed.”

## Monitoring an ice bath

**Which of my homemade chiller designs cooled the tank faster?** My floating thermometer gave me one reading at a time. I wanted the whole cooling curve.

I was experimenting with parts I had around the house and shop. My plan was to put probes in the tank, the filter and the chiller to measure how long it took a change at the chiller to reach the tank.

![Chiller design with planned probe locations in the tank, water filter and chiller. Three probes feed a Raspberry Pi running Python, InfluxDB stores the results and Grafana displays them. Additional measurements and phone controls were planned.](./assets/chiller.svg)

**What I built.** I connected three probes to a Raspberry Pi and ran a Python collector as a Linux service. InfluxDB stored the readings so I could compare the temperature curves in Grafana.

**What I planned next.** I’d add air temperature, water pressure and power readings, collect the data with OpenTelemetry and control the system from my phone. Then I could compare how much electricity each design used to cool the same volume of water by five degrees under similar conditions.

<details>
<summary><strong>What if the database missed the fastest part of the cooldown?</strong></summary>

Suppose the Pi keeps measuring while it loses contact with InfluxDB. The last reading in the database was 18 °C at minute 10. The next was 13 °C at minute 50. If my target was 15 °C, how long did I wait?

![Simulated cooldown. Both curves fit the same stored readings. One reaches 15 °C at minute 20 and the other at minute 40. No database readings between minutes 10 and 50 distinguish them.](./assets/cooldown.svg)

Both curves fit the readings I have, yet they put the tank at my target **20 minutes apart**. That’s enough to change which chiller I’d choose. I’d want the missing samples back before comparing the designs.

I wrote a fallback that saves the probe ID, temperature and time to a local JSON file when the write call raises an error. A later write triggers a replay attempt. The timestamp marks when I queued the reading. A batched write can also fail after the call returns, bypassing that fallback.

**How I’d test it.** I’d keep a second record of the samples on the Pi, interrupt the connection and then restore it. I’d compare the database against that record probe by probe, looking for missing, duplicate or mistimed readings before using the run in a comparison.

</details>

---

[**Explore Rhizophora and my home lab →**](https://github.com/zrheaton#in-my-home-lab) &nbsp; · &nbsp; [Résumé (PDF)](https://github.com/zrheaton/zrheatonportfolio/blob/main/ZackHeaton_Resume_Updated_30December2026%20%281%29.pdf) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/zrheaton/)
