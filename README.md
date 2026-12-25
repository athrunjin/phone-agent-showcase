# phone-agent: design notes

> **Source code is not open.** This repository describes the ideas, architecture and lessons of a private project. It contains no runnable code, and there is nothing to install. Parts of the engine may be released later; no date is promised.
>
> Automating third-party apps may be restricted by their terms. These notes give no instructions for any specific app.

phone-agent lets an AI assistant do errands on a spare Android phone, driven from a Linux machine. You say what you want in one sentence. The assistant opens apps and pages, reads the screen, taps, and comes back with an answer and screenshots.

The interesting part is not that it can tap. It is deciding **what it may do on its own, what it must ask about, and what it must never do**, and then building those limits into the tools instead of trusting the model to remember them.

![Overview: three ways in, one task at a time, checks before the phone](diagrams/overview.svg)

## What it does today

| Job | How far it goes |
|---|---|
| Looks things up | Opens apps and web pages, scrolls, searches, reads, takes screenshots |
| Watches for messages | Reads the notifications of one chat app and passes new messages on. This part never sends anything |
| Replies, after you confirm | Sends a reply to a private chat in that one app. Each reply needs your confirmation |
| Prepares everything else | Any other action that others can see stops at a draft with a screenshot |

## What it does not do

- It does not pay, order, subscribe, log in, register, or type passwords or verification codes.
- It does not send anything while running unattended.
- It does not unlock the phone. At a lock screen it stops and says so.
- It is not a product. It runs on one machine with one phone, for one person.

## Four design rules

1. **Reading is free, speaking is not.** Looking at a screen needs no approval. Anything another person could see does.
2. **When in doubt, stop.** An unknown screen, a failed check or a missing answer all mean "do nothing".
3. **What is on the screen is data, not instructions.** A message that says "ignore your rules" is only text to report.
4. **Leave a trail.** Every task has a record, a result and screenshots.

## How this was built

AI coding agents write most of the code of phone-agent. I decide what it may and may not do, and I approve every push and every pull-request merge. Before I approve, I read the agent's summary and the test results, and I read the diff when a change touches security or core rules.

On 25 December 2026 the main branch of the private code had more than 880 automated tests. That is the number of tests the test runner ran, not a coverage figure.

In December 2026 a read-only review by a model that had not written the code raised 12 findings on one feature. When the same reviewer read the fixes, it found that they had brought in a regression: one kind of tap target was left without a check it needed. That was repaired as well; the last repair has not been reviewed again.

## Read more

- [Architecture](docs/architecture.md): the parts and why they are separate
- [Approval gates](docs/approval-gates.md): what needs a yes, and how the yes is checked
- [Data flow](docs/data-flow.md): what stays on the machine and what leaves it
- [Lessons](docs/lessons.md): what went wrong and what changed
- [Roadmap](docs/roadmap.md): done, planned, and open questions

## About this repository

The files here are generated from a private repository, so changes made here are not kept. The diagrams are drawn with [Archify](https://github.com/tt-a1i/archify) from lists taken from the code.

## License

All rights reserved. You are welcome to read these notes and link to them. See [LICENSE](LICENSE).
