# Incident Report: SEO-Spam Cloaking Kit Found in Seven Hosting Accounts

An investigation of an SEO-Spam cloaking incident found on the website of one client of a web agency. The same kit turned out to be in seven accounts under the same WHM.

This is my first report of a real incident. I learned a lot while doing it, both technical (the investigation itself) and how to document it and write a report.

## What happened

During a routine AppSec audit that I run on all the accounts under the agency's WHM, I found a cloaking kit live in 6 accounts and the same kit in a backup of a 7th. I also found an open directory listing on a server linked from the kit, with 296 folders named after websites.

## Read the report

- [Full incident report](incident-report.md)
- [Executive summary only (a quick read)](incident-report.md#1-executive-summary)

## What the report shows

- Evidence collected from File Manager, screenshots, tests with a Googlebot `User-Agent` and an old backup of a site that looked clean.
- Method, evidence handling (SHA-256 hashes) and limitations of the investigation. 
- Analysis of how the kit works: It shows spam to crawlers and the normal site to visitors.
- Root cause analysis: the root cause is still unknown, so each explanation is labelled *Confirmed*, *Likely*, *Hypothesis* or *Unknown*.
- Recommendations: rotate cPanel and CMS credentials, enforce MFA and scan regularly for cloaking kits.

## About the evidence

Client and organisation names and domains are removed or covered. The original evidence is not published, only the hashes are included (Appendix A of the report). I have written permission from my manager to publish this report (9 Dec 2026).

## Author
Damian Lopez Runco