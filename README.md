# Alex Lyakhovich

Senior IT project manager in Brooklyn, NY. I build tools that turn meetings and email into project records you can check against the source.

## PM workflow: from transcript to checked notes

Transcript > remove names > draft notes on a local model > check quotes > restore names

| Step | Repo | What it does |
|---|---|---|
| Collect | [outlook-To-MD](https://github.com/lyakov/outlook-To-MD) | Exports Outlook mail to Markdown, with filters and scheduled runs. Name removal for email is not built yet. |
| Protect | [pm-sanitizer](https://github.com/lyakov/pm-sanitizer) | Replaces names in Teams transcripts with role labels, stops on possible leaks, and restores real names afterward. Runs offline. |
| Draft and check | [trashcan-ai](https://github.com/lyakov/trashcan-ai) | Runs local models on a 2013 Mac Pro. Drafts 10-section PMO notes, then a script checks each quote and its speaker. |
| Evaluate | [mac-mini-ai-lab](https://github.com/lyakov/mac-mini-ai-lab) | Tests how well a small local model extracts decisions, owners and deadlines. |
| Write | [ste](https://github.com/lyakov/ste) | AI skill that rewrites text in Simplified Technical English. Adopted voluntarily by 8 project managers. |

### What testing shows

- **Notes pipeline:** 244 of 247 extracted items matched their source line across [five runs of one sanitized meeting](https://github.com/lyakov/trashcan-ai/blob/main/docs/11-quality-next-performance-assessment.md).
- **Small-model extraction:** 18 of 33 synthetic meetings [passed strict review](https://github.com/lyakov/mac-mini-ai-lab/blob/main/docs/releases/v0.8.0.md). A person still needs to confirm owners, dates and decisions.

### Where to start

**If you manage projects:** read the [pm-sanitizer guide](https://github.com/lyakov/pm-sanitizer#readme), then see [how the notes are checked](https://github.com/lyakov/trashcan-ai/blob/main/docs/10-notes-pipeline.md).

**If you write code:**

| Repo | Built with | Worth a look |
|---|---|---|
| [pm-sanitizer](https://github.com/lyakov/pm-sanitizer) | Python 3.11+, standard library only | [Design rules](https://github.com/lyakov/pm-sanitizer/blob/main/DESIGN.md) and the leak check that blocks output |
| [outlook-To-MD](https://github.com/lyakov/outlook-To-MD) | Python 3.11+, Outlook desktop on Windows | One adapter module holds all Outlook access, so tests run without Outlook |
| [trashcan-ai](https://github.com/lyakov/trashcan-ai) | Bash, Python, llama.cpp on Vulkan | [Decision log](https://github.com/lyakov/trashcan-ai/blob/main/docs/decisions.md) and [benchmarks](https://github.com/lyakov/trashcan-ai/blob/main/docs/benchmarks.md) |
| [mac-mini-ai-lab](https://github.com/lyakov/mac-mini-ai-lab) | Python, llama.cpp on Metal | Published scores you can recalculate without running a model |

All of these repos use the MIT license.

### How I build

- Names come out of a transcript before it reaches a model machine. Private inputs stay out of these repos.
- Scripts check the evidence. People approve the notes.
- Failed tests are published with the passes.

## Other work

- [Property Buy / No Buy](https://github.com/lyakov/property-buy-no-buy): due-diligence skill used by Brooklyn real estate firms advising Florida buyers.
- [NYC Property Due Diligence](https://github.com/lyakov/nyc-property-due-diligence): researches NYC properties from free public records.

## Background

Founded two consulting firms serving NY small businesses (1999, 2013). Taught math and computer science for 4 years. I teach in English and Russian.

*Personal projects, built on my own time. Not affiliated with or endorsed by my employer.*
