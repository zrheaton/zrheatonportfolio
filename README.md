# Zack Heaton, CISSP

**Enterprise reliability · Incident response · Observability**

[View my résumé (PDF)](https://github.com/zrheaton/zrheatonportfolio/blob/main/ZackHeaton_Resume_Updated_30December2026%20%281%29.pdf) &nbsp; · &nbsp; [Connect on LinkedIn](https://www.linkedin.com/in/zrheaton/)

I help enterprise teams figure out why a system is failing, what they can safely change and how to tell whether the fix worked. At Atlassian, Datadog and LogRhythm, that work has taken me from application threads and database queries to monitoring pipelines and security logs.

## A closer look at how I work

These short examples draw on my independent projects and technical writing. My résumé covers the scale and scope of my work with enterprise customers.

### [How do you spot a gap in a temperature chart?](#monitoring-an-ice-bath)

I wanted to track the temperature of my ice bath. The interesting part was figuring out what to do with readings when the database was unavailable.

### [Why did a security event disappear from a dashboard?](#following-a-security-event)

A source can keep sending logs while a detection loses visibility. The first step is finding where the event stopped looking the way the rule expected.

---

## Monitoring an ice bath

**Raspberry Pi · Python · InfluxDB · Grafana**

I connected three temperature probes to a Raspberry Pi and used Python to collect readings. InfluxDB stores the time series and Grafana displays it. I configured the collector as a Linux service so it starts with the Pi.

The question I wanted to answer was whether a flat line meant steady water temperature or missing measurements. I wrote a local queue for readings that could not reach the database. The design keeps the original measurement time so a delayed reading can go back where it belongs on the chart.

**The check I care about** is a controlled outage. Disconnect the database, record which samples the Pi collected, then reconnect it and compare the stored timestamps with the original samples. That comparison would reveal gaps or duplicate readings that a healthy-looking dashboard could hide.

## Following a security event

**SIEM · Log parsing · Regular expressions**

At LogRhythm, I wrote technical guides on parsing timeouts, rule performance and unidentified logs. Here’s a simplified example of the investigation behind that work.

Imagine a device changes its message format after an upgrade. The collector still receives the expected number of messages, but an alert stops firing.

| Where I look | What I want to establish |
| --- | --- |
| Raw event | Did the device send the event and did it reach the collector? |
| Parser | Does the rule still recognize the message and extract the right fields? |
| Detection | Do those fields still satisfy the alert conditions? |

I’d compare a known good event with a new one, identify the first difference that changes the result, then replay both formats before recommending a rule change. That last check protects devices still running the older version.

[Back to the overview](#zack-heaton-cissp)
