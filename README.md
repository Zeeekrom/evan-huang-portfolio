# Evan.H Portfolio

**English** · [简体中文](README.zh-CN.md)

![Next.js 16](https://img.shields.io/badge/Next.js-16-000000)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6)
![Live](https://img.shields.io/badge/live-evanh.dev-2F855A)

A personal portfolio written once and rendered three ways — a page, a sixty-slide WebGL deck and a Chinese summary — with a voice guide in the corner that talks you through it, answers only from the homepage, and shows you what it is talking about: the page scrolls there, and a project's card opens. An answer you can check beats an answer you have to believe. **Has real readers**: live at evanh.dev.

**[Open the site](https://evanh.dev/)** · **[The canvas deck](https://evanh.dev/explore/)** · **[中文摘要](https://evanh.dev/zh/)**

| | |
|---|---|
| **Problem** | A portfolio is read two ways: a recruiter has thirty seconds and wants facts, an engineer wants to look around. Write it twice and the copies drift apart within a week; add an AI assistant and it usually answers from a third copy in its prompt. |
| **What I built** | One set of content rendered three ways: a page, a canvas you can pan and zoom, and a Chinese page. An AI voice guide talks you through the page and answers questions, scrolling to what it is describing and opening that project's card. Built on Next.js and the open-source PixiJS. |
| **Key choice** | The guide may only answer from the homepage; never the invite-only reading room, the résumé or private repositories. Whether I am available for work is quoted word for word, never left to the model to reason out, because it would reason its way to a wrong answer. |
| **Results** | On 19 real questions, the guide gave the model the right slide every time (the first version managed 7 of 16). A live answer takes 4.4 to 5.3 seconds, down from 1.6 to 16.3. Both measured on the live site on 15 November 2026. |
| **My part, AI's part** | AI coding agents (Claude Code, a little Codex) wrote the code. I set the spec and the rules, decided how each result is checked, and accepted or rejected every change. Here, every release waits for my yes, and the build stops if the English and Chinese pages fall out of step. |
| **What went wrong, and limits** | After the move to a new domain, the host was adding an analytics script to every page while the terms page said there was none. A stricter security policy caught it three days later, and it was switched off. On 26 December 2026 the whole projects section turned out to be blank on phones, while every check was green, because none of them had a screen; it was fixed that night, and every release is now looked at on four phone and desktop screens first. Limits: the canvas and the guide are English only. The tour is a fixed recording, so it never says more than the page does; answers to a question asked with Ask are spoken live by a model and are not checked before you hear them. |
| **Tools** | Next.js · PixiJS · Cloudflare Pages · Azure Functions · Claude Code |

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/p7/)

## What you can check, in two minutes

- **Press the button in the corner and ask about one project.** The page scrolls to it and the guide opens its card; ask it to turn the card over. [Try it](https://evanh.dev/).
- **Turn JavaScript off, or read the page source.** The content is in the exported HTML, not drawn into the canvas. The canvas goes over the top.
- **Open a deep link.** [`/explore#how-i-work`](https://evanh.dev/explore#how-i-work) lands on that slide rather than playing the opening at you. There are twenty-six of them in the sitemap.
- **Read the Chinese page.** [`/zh`](https://evanh.dev/zh/) states no fact of its own: every line is keyed to the same record as the English, and the build fails when the two fall out of step.
- **Read why it is built this way.** [The decisions](docs/DECISIONS.md) that were hard to walk back, each with what it costs and what would make it wrong.

An independent personal project. Evan's own material only: no third-party personal data, no client work, nothing behind a login. **Source, architecture and a code walkthrough are available on request** — [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

## The problem

A portfolio is read in two incompatible ways. A recruiter has thirty seconds and wants facts: what was built, what changed, is he available. Another engineer wants to wander around and see how it works.

Serve the first and the site is a résumé in HTML. Serve the second and the facts are buried in an experience. Write it twice and it works for a week — then one copy gets a new project and the other does not, and the visitor is the one who finds out.

Three things go wrong after that. Text drawn into a canvas is pixels: no crawler, no screen reader, no Ctrl+F. A number written in prose goes stale, and a claim nobody checks is decoration. And an assistant bolted onto a portfolio answers from a hand-written summary in its prompt — a second copy of the content, which drifts from the first within a release or two.

## Who it is for

Recruiters and hiring managers who want facts quickly. Engineers who want to see how it is put together. Visitors who read Chinese. And anyone arriving with a screen reader, a crawler, or JavaScript switched off — for whom the semantic HTML is the artifact, not a fallback.

## One question, start to finish

A visitor opens the panel in the corner and asks *what is Rivulet LocalOps?*

1. **The panel wakes the broker** with a preflight that makes no model call and costs nothing, so the function is warm by the time the question is typed. Cold start measured 14.1 seconds against 2.6 warm.
2. **Retrieval picks the passages** — the top six of about 330 for this question: 66 from the homepage, 265 from the public READMEs it links to. The homepage comes first, and a README passage only gets in when it clearly matches, at most two. Ask something with no subject, like "hello", and it falls back to a spine that answers *who is this* and *how do I reach him*, rather than the top six of a meaningless ranking.
3. **Only those passages go in the prompt**, with the persona. Not the whole catalogue.
4. **The answer names its source**, chosen from the passages the model was actually shown — so it cannot cite one it never read.
5. **The page moves** to that place on the homepage and marks it. A README source also links to that section on GitHub.

Measured on the live site: 4.4 to 5.3 seconds, consistently.

## What it guarantees

Boundaries, rather than features — what the thing will and will not do.

- **The guide answers from the site, or not at all.** Its whole knowledge is generated from the exported homepage, so it cannot describe a version of the site that no longer exists.
- **Availability is quoted, never reasoned about.** It is the first question a recruiter asks, and a model reasoning from *he is studying and interning* arrives at *he is not available*, which is false.
- **The source line is a fact about the request, not about the reply.** Retrieval happens first; the passage named underneath is one the model was handed.
- **The guide is read-only.** Nothing it says can reach the content. Content changes go through the build like any other change.
- **The build refuses, not the page.** A link that resolves to nothing, a status nobody defined, a stray second language, or a test count that no longer matches the suite stops the build.
- **The voice guide is opt-in, and the ceiling that matters is enforced server-side.** The tour itself is a recording and costs nothing to play; the live call starts only when a visitor presses Ask during it, after the browser has asked for the microphone. It is capped at twenty sessions a day, counted before a session is minted. The per-call length cap runs in the browser and a determined visitor could defeat it — that is a courtesy, and it is labelled as one rather than glossed.
- **Nothing reaches the site that has not passed the same checks twice.** Every change is built, type-checked, tested, scrolled from top to bottom at the size of an iPhone, an Android phone and a desktop, and audited for known vulnerabilities in what it depends on — on the machine it was written on, and again before it is allowed to deploy. A failure stops the release rather than the visitor.
- **The page runs only the scripts its own policy already names, and can reach nothing but this site's own interface.** A script that somehow got in would have nowhere to send anything. A test holds the policy in place, because this kind of protection fails quietly: the page still loads, it is simply no longer defended.
- **What becomes public is named in advance, not tidied up afterwards.** This repository is published from a list of files allowed to leave; anything new stays private until someone adds it to that list. The site itself sets no cookie that follows anyone.

## What works today, and what does not

Working: one content source behind a typed loader, with the page, the deck, the menu, the search index, the sitemap, the Chinese page and the guide's catalogue all derived from it. Both renderers, with the DOM left in the accessibility tree. The opt-in voice guide, which opens project cards as it talks. 140 unit tests for the site and 51 for the broker.

Not finished: there is no recommendations section — it needs real quotes from people Evan has worked with, and placeholders would be worse than the gap. The Chinese page's share card is still drawn in English, because `next/og` needs an embedded CJK font. And there is no authentication anywhere; everything here is public by design.

## Want to see more?

The code is not in this repository, and that is deliberate rather than coy. A portfolio site is the one thing every graduate is short of, and with the source attached this one is a few hundred files away from being someone else's with the names swapped. Reading about how it works should cost nothing; taking it wholesale is a different thing.

Offered on request, over a call: the source, the architecture — the grid and camera parameters, the routing, the notes backend, the voice broker — the retrieval work behind the guide, the bilingual content model and the build check that holds the two languages equal, the test suite and the evidence behind the numbers above, and the problems that became rules.

**[Message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/)**, or email **[yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)**. For both of us that is a better half hour than a `git clone`.

## Status, copyright and terms

Live at **[evanh.dev](https://evanh.dev)**, maintained — a personal site, not a product and not for reuse. This repository holds the writing and the reasoning: this README in both languages, the decision record, and the licence.

© 2026 Evan Huang. All rights reserved; see [LICENSE](LICENSE). Published to be read, and sharing links is welcome. Not licensed for reuse: the code, design, written content, images and CV may not be republished, copied or adapted without written permission.
