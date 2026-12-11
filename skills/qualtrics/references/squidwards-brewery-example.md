# Squidward’s Brewery: fictional New England example

> **Current edition:** The Qualtrics skill now has its own [`qualtrics` repository](https://github.com/nikbearbrown/qualtrics). [Open the complete report, PDF, and Colab notebook](https://github.com/nikbearbrown/qualtrics/blob/main/references/squidwards-brewery-example.md).

![Squidward’s Brewery: a painted blue squid badge and navy letterpress wordmark on cream](../assets/squidwards-brand/brewery-lockup.svg)

Squidward’s is an invented small craft brewery. This repository uses fictional inputs, not any real brewery’s results. The software works with an authorized survey export and its verified codebook.

![Painted wooden squid figurine beside a miniature blue New England taproom](../assets/squidwards-brand/taproom-hero.webp)

The brewery and its artwork are an unofficial teaching example. [Brand assets and typography](../assets/squidwards-brand/README.md).

**Try the import:** Download [the ready-to-upload TXT](../assets/squidwards-qualtrics-import.txt) and import it into a new, unpublished Qualtrics Survey. Use the [instrument JSON](../assets/squidwards-survey.json) to regenerate it. The TXT doesn’t carry builder settings. Make None exclusive, check the preview, and do not collect actual responses with this demo.

## What people answered

Run the notebook or analyzer with the [fictional CSV](../assets/squidwards-fictional-export.csv) and [analysis plan](../assets/squidwards-analysis-plan.json). Inspect the ordered response distributions, barrier counts, and optional-comment count. Each question has its own applicable denominator; “Not sure,” “Not applicable,” and blanks are not the same. Use the output to pick one programming or service change to test, not to claim that a preference caused visits or spending.

[See the illustrated report, with inline charts and map](squidwards-example-report.md).

## How the survey was taken

Compare recorded status and Finished (separate fields), and look at elapsed time and progress independently of the answers. A Finished row can be a routed early exit; a long elapsed time need not be active completion time. The fictional fixture includes preview/test, synthetic and unfinished records that do not become real customer answers.

[Sample network-origin map](../assets/fictional-network-origin.svg) · [Accessible count table](../assets/fictional-network-origin-table.md). The map uses the fictional broad-region field in the same invented response fixture. With a real study report IP-derived location only when authorized and only as **approximate network origin**, not as a home or device location. VPNs, campus networks, and mobile carriers can change the apparent source. Unreleased gray regions do not necessarily mean zero.

## Design reference

The original painted wooden figurine supplied by Nik Bear Brown inspired the mascot, painted-wood palette, and generated taproom illustration above.

<img src="../assets/squidwards-brand/figurine-reference.png" alt="Original painted wooden squid figurine with a blue head, green shirt, and pink feet" width="360">
