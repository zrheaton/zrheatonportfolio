![Zack Heaton, CISSP · Incident response and operational reliability · Denver, Colorado](./assets/zack-heaton.svg)

**[Résumé (PDF)](https://github.com/zrheaton/zrheatonportfolio/blob/main/ZackHeaton_Resume_Updated_30December2026%20%281%29.pdf)** &nbsp; · &nbsp; [Read online](./Resume.md) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/zrheaton/) &nbsp; · &nbsp; [GitHub profile](https://github.com/zrheaton)

## Engineering portfolio

At Atlassian, Datadog and LogRhythm, I’ve helped enterprise teams investigate production incidents across applications, infrastructure and security systems. These two short studies show how I decide which signal to trust and what to verify before recommending a change.

| Start with a question | What you’ll see |
| --- | --- |
| [**01 · Can I trust a flat temperature chart?**](#monitoring-an-ice-bath) | A monitoring system I built at home and the outage test I’d use to check it. |
| [**02 · Why did a security alert go quiet?**](#following-a-security-event) | A synthetic log example based on my experience troubleshooting SIEM pipelines. |

## Monitoring an ice bath

**Independent hardware project** &nbsp; · &nbsp; Raspberry Pi · Python · InfluxDB · Grafana

I wanted to know how cold the water in my ice bath was. I connected three temperature probes to a Raspberry Pi, set up a Python collector as a Linux service and graphed the readings in Grafana.

A flat chart left me with a question. Had the water temperature held steady, or was I looking at stale data? **I’d check when each probe last reported before trusting the line.**

![Three probes feed a Python service on a Raspberry Pi. Measurements go to InfluxDB for Grafana. A caught write error sends the reading to a local JSON queue for retry.](./assets/sensor-path.svg)

### What happens during a database outage?

When the collector catches a write error, it saves the reading in a local queue. The queue stores the sensor ID, temperature and timestamp. After a later write, the collector attempts to replay queued readings using their saved times. That keeps a delayed sample tied to the time it was recorded.

**How I’d verify recovery** &nbsp; I’d interrupt the database connection, record the samples collected on the Pi and reconnect. Then I’d compare the stored readings against that list, one probe and timestamp at a time. The dashboard can start moving again even if older readings never arrived.

<details>
<summary><strong>Technical detail · Why a write can appear successful</strong></summary>

The collector relies on exceptions from the write call. If the client accepts a batch and reports a failure later, that error can arrive after the local queue logic has run. I’d test that path separately and require confirmation from the database before treating replay as complete.

Lossless recovery under those conditions remains an open test.

</details>

## Following a security event

**Technical walkthrough** &nbsp; · &nbsp; SIEM · Log parsing · Regular expressions

At LogRhythm, I wrote guides on parsing timeouts, rule performance and unidentified logs. This example uses invented events to illustrate one diagnostic step without sharing customer data or internal documentation.

Imagine a device upgrade changes one field name. The collector still receives every event, but the rule that flags denied access stops matching.

![Before the upgrade, result equals denied and the rule matches. After the field changes to outcome, the parsed result is missing and the rule does not match.](./assets/event-path.svg)

### Where the evidence changes

| Check | Observation | Decision |
| --- | --- | --- |
| Raw event | Both messages record a denial. | Trace both events into the parser. |
| Parsed fields | The parser reads `result=denied` but skips `outcome=denied`. | Investigate the field mapping. |
| Alert rule | The rule depends on the missing `result` field. | Test the mapping before changing the rule. |

**How I’d verify the fix** &nbsp; I’d replay denials from both device versions and an allowed event as a control. Both denials should match. The allowed event should stay quiet. That last check catches a fix that makes the alert fire too broadly.

[Back to the portfolio](#engineering-portfolio) &nbsp; · &nbsp; [View my résumé](https://github.com/zrheaton/zrheatonportfolio/blob/main/ZackHeaton_Resume_Updated_30December2026%20%281%29.pdf) &nbsp; · &nbsp; [Connect on LinkedIn](https://www.linkedin.com/in/zrheaton/)
