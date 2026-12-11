# Squidward’s Brewery: fictional craft brewery survey

> **Current edition:** The Qualtrics skill now has its own [`qualtrics` repository](https://github.com/nikbearbrown/qualtrics). [Open the complete report, PDF, and Colab notebook](https://github.com/nikbearbrown/qualtrics/blob/main/references/squidwards-brewery-example.md).

![Squidward’s Brewery: a painted blue squid badge and navy letterpress wordmark on cream](../assets/squidwards-brand/brewery-lockup.svg)

> **Worked example.** The brewery and all 100 records are fictional. [Reproduce the analysis](squidwards-brewery-example.md).

## Findings at a glance

- **Keep favorites and rotate new options.** 51 of 88 (58.0%) preferred a mix. Test a small rotating menu alongside the core options.
- **Pilot one live-music event before expanding.** 40 of 88 (45.5%) were interested but had not attended. Stated interest does not establish future attendance.
- **Check for friction.** 88 of 96 normal records were marked Finished. Their median elapsed time was 349 seconds, versus 32 seconds for the eight unfinished records. This does not explain why they stopped.

Survey version: FICTIONAL-1

Finished normal/offline records; counts are records, not necessarily unique attendees.

Source SHA-256: `d48661b65a3bcc1fde538988f968ea2187e695656c4bbf02ebf283785e81cf2b`

## What people answered
Percentages use each item's valid denominator. Multi-select percentages can exceed 100% in total.

### visits: How often do you visit a craft brewery?
Valid responses: 88.

![Percentage of valid item responses by choice; exact counts follow.](../assets/squidwards-charts/item-1.svg)

- Yearly or less: 20 (22.7%)
- Monthly: 40 (45.5%)
- Weekly or more: 28 (31.8%)

### experience: What mix would make you most likely to return?
Valid responses: 88.

![Percentage of valid item responses by choice; exact counts follow.](../assets/squidwards-charts/item-2.svg)

- Mostly familiar: 19 (21.6%)
- A mix of new and familiar: 51 (58.0%)
- Mostly new: 18 (20.5%)

### music: Which best describes your interest in live music?
Valid responses: 88.

![Percentage of valid item responses by choice; exact counts follow.](../assets/squidwards-charts/item-3.svg)

- Not interested: 24 (27.3%)
- Interested, have not attended: 40 (45.5%)
- Have attended: 24 (27.3%)

### snacks: How important are snacks to your taproom visit?
Valid responses: 88.

![Percentage of valid item responses by choice; exact counts follow.](../assets/squidwards-charts/item-4.svg)

- Not at all: 11 (12.5%)
- Slightly: 21 (23.9%)
- Moderately: 19 (21.6%)
- Very: 27 (30.7%)
- Extremely: 10 (11.4%)

### ai_interest: How interested are you in an assistant for local brewery recommendations?
Valid responses: 88.

![Percentage of valid item responses by choice; exact counts follow.](../assets/squidwards-charts/item-5.svg)

- Not at all: 23 (26.1%)
- Slightly: 13 (14.8%)
- Moderately: 19 (21.6%)
- Very: 14 (15.9%)
- Extremely: 19 (21.6%)

### barriers: What made it harder to finish the experience?
Valid responses: 88.

![Percentage of valid item responses by choice; exact counts follow.](../assets/squidwards-charts/item-6.svg)

- Audio or captions: 13 (14.8%)
- Access issue: 8 (9.1%)
- None: 69 (78.4%)

### comment: What could we improve?
Valid responses: 18.
Non-substantive or missing: blank unspecified (70).
Comments counted, not copied or interpreted by the script.

### Interpretation and follow-up
These fictional results illustrate what the workflow can support. For a real report, distinguish what people say they want from what they subsequently do. Compare comparable waves, report missingness and verify disclosure risk before sharing.

## How the survey was taken

### Coverage and quality
- Eligible finished response records: 88.
- Exclusions: withheld for small counts.
- Response rate not reported: comparable attendance and one response per attendee were not established or a count was withheld.

### Burden
Durations measure elapsed time, not necessarily active time. No responses were excluded based on elapsed time.

![Median elapsed time and the middle half of durations, by completion flag.](../assets/squidwards-charts/elapsed-time.svg)

- Valid durations: 88; missing or invalid: 0.
- Median: 349.0 s; 25th percentile: 214.5 s; 75th percentile: 470.5 s.
- Duration bands: withheld for small counts.

### Completion, progress and distribution
Normal/offline response records, including unfinished records. Finished can include early exits.

![Counts and shares of normal or offline records by Finished flag.](../assets/squidwards-charts/completion.svg)

- Operational fields present: DistributionChannel, Progress, UserLanguage.
- Completion: finished: 88, unfinished: 8.
- Channel: anonymous: 96.
- Language: EN: 96.
- Finished: median 349.0 s (P25 214.5 s; P75 470.5 s); timing n=88.
- Unfinished: median 32.0 s (P25 26.75 s; P75 45.25 s); timing n=8.
Rows or categories with inadequate disclosure-safe evidence are omitted. IP geography does not establish device type or residence.


### Approximate network origin

![Map of fictional network origin: Massachusetts 42, Connecticut 21, Rhode Island 15. Other regions are not shown as zeros.](../assets/fictional-network-origin.svg)

The map shows broad network regions, not homes, devices, or proof of a respondent’s physical location. Gray means unavailable or withheld, not necessarily zero. [Accessible region table and source](../assets/fictional-network-origin-table.md).
