# Hi, I'm Alex

I'm a senior IT project manager in the ITT department at NYC Parks. On my own time, I build tools that turn meetings and email into project records you can check against the source.

I came to IT from mechanical engineering and aerospace manufacturing, with a few years of college teaching along the way.

## The problem I'm working on

In my early tests, local AI models wrote useful meeting notes but credited some statements to the wrong person. For a project manager, a wrong name on a decision or deadline is a real problem.

So I built a workflow that removes names, drafts the notes on my own hardware, checks each quote against the transcript, and then restores the names.

| Step | Project | What it does | Built with |
|---|---|---|---|
| Collect | [outlook-To-MD](https://github.com/lyakov/outlook-To-MD) | Exports Outlook mail to Markdown. Name removal for email is not built yet. | Python, Outlook on Windows |
| Protect | [pm-sanitizer](https://github.com/lyakov/pm-sanitizer) | Replaces names in Teams transcripts, stops on possible leaks, and restores the names later. | Python, standard library only |
| Draft and check | [trashcan-ai](https://github.com/lyakov/trashcan-ai) | Drafts PMO notes on a 2013 Mac Pro, then a script checks each quote and its speaker. | Bash, Python, llama.cpp |
| Evaluate | [mac-mini-ai-lab](https://github.com/lyakov/mac-mini-ai-lab) | Tests how well a small local model finds decisions, owners and deadlines. | Python, llama.cpp |
| Write | [ste](https://github.com/lyakov/ste) | Rewrites text in Simplified Technical English. Adopted voluntarily by 8 project managers. | AI skill |

**[Start with pm-sanitizer](https://github.com/lyakov/pm-sanitizer#readme)**, or read [how the notes are checked](https://github.com/lyakov/trashcan-ai/blob/main/docs/10-notes-pipeline.md).

## What I've learned so far

- **Checking helps:** 244 of 247 extracted items matched their source line in [five runs of one sanitized meeting](https://github.com/lyakov/trashcan-ai/blob/main/docs/11-quality-next-performance-assessment.md). The other three were set aside for review.
- **Small models still need a reviewer:** only 18 of 33 synthetic meetings [passed strict review](https://github.com/lyakov/mac-mini-ai-lab/blob/main/docs/releases/v0.8.0.md).

I publish the failed tests too.

## About me

- More than 30 years of technical project work, first in aerospace manufacturing and now in government IT.
- Before my current role, I was a mechanical engineer at NYC Parks. I started and led a remote monitoring program with sensors in more than 60 buildings and over 75 million data points collected.
- Founded an engineering and IT consulting firm for small aerospace manufacturers, ran it for 14 years, and trained more than 200 engineers and CNC programmers.
- Taught college mathematics, programming, data structures and database design for nearly four years.
- I work in English, Russian and Ukrainian.

## Beyond project management

I also build property research tools: [Property Buy / No Buy](https://github.com/lyakov/property-buy-no-buy), used by Brooklyn real estate firms advising Florida buyers, and [NYC Property Due Diligence](https://github.com/lyakov/nyc-property-due-diligence), which works from free public records.

## Get in touch

If you manage projects and want AI notes you can check, or you want to improve one of these tools, open an issue in its repo or find me on [LinkedIn](https://www.linkedin.com/in/alexanderlyakhovich/).

*Views here are my own. The projects above are personal, built on my own time, and not affiliated with or endorsed by NYC Parks or the City of New York.*
