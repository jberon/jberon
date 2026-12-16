# Josh Beron

**AI product leader who builds.** I turn messy, high-stakes workflows into working AI products, and I build the first version myself.

I'm not a traditional software engineer. I write the spec, make the product calls, set the guardrails, and direct AI coding agents to ship real, working software. The projects below were built that way.

- **Now:** Analytics at OhioHealth, working on data and AI initiatives
- **Before:** Co-founder and CEO of [Itus AI](https://github.com/jberon/itus-ai-documentation) (2023–2026), a privacy-first AI workspace for small and mid-sized businesses, featured in the [*Charlotte Business Journal*](https://www.bizjournals.com/charlotte/inno/stories/profiles/2024/12/13/itus-ai-launches-transform-business-operations.html) and used in an experiment published in the [*Harvard Journal of Sports and Entertainment Law*](https://journals.law.harvard.edu/jsel/wp-content/uploads/sites/78/2025/02/Volume-16-Issue-1-Max-Oppenheimer.pdf)
- **Earlier:** Business intelligence lead at SmileMD (2021–2023), a pediatric dental anesthesia provider. Built its BI practice from scratch, which found $1.3M in missed billable claims, and helped build the provider and practice apps that cut requests from physicians by 81% and from dental practices by 96%

## Projects

Ten products, grouped by what they prove. Every one has public source code, and most have a live demo.

### Built for regulated industries

*For audits, privacy rules and people who must check the answer.*

- [**VizShift**](https://github.com/jberon/VizShift-source): a Qlik-to-Power BI migration workbench that shows what it translated faithfully and what still needs a human to review. [Live site](https://qlik-power-bi-bridge.replit.app)
- [**Brighthouse Clarity**](https://github.com/jberon/brighthouse-clarity): a concept demo that turns a 90-page annuity contract into three answers: what you have, what changed, what to do next. Synthetic data; not affiliated with Brighthouse Financial. [Live demo](https://brighthouse-demo.replit.app) · [Evaluation](https://github.com/jberon/brighthouse-clarity/tree/main/evals/assistant)
- [**Protocol Companion**](https://github.com/jberon/protocol-companion): IVF clinic protocols, patient schedules and communication, with separate patient, nurse and admin views. [Live app](https://protocol-companion.replit.app)

### Zero-to-one products

*An idea taken to a working product, fast.*

- [**Itus AI**](https://github.com/jberon/itus-ai): workplace intelligence without the surveillance. Employees get an AI assistant, leaders get aggregated themes and trends, and raw messages stay private by default. An MVP I built of the core product from the company I co-founded.
- [**GrantNorth**](https://github.com/jberon/grantnorth): a grant-seeker workspace that helps U.S. cities, towns and counties find funding, draft applications and manage awards. [Live app](https://grant-north.replit.app)
- [**Career Tracker**](https://github.com/jberon/career-tracker): a calm job-search companion for neurodivergent job seekers, with one clear next step at a time. [Live app](https://career-assist.replit.app)
- [**LocalForge**](https://github.com/jberon/LocalForge-AI-Builder): turns plain-English descriptions into working React apps. Privacy-first: it runs on your own computer with local LLMs through LM Studio. My longest-running build, with 850+ commits since February 2026. [Live app](https://local-dev-suite.replit.app)

### Decision tools

*Software that helps one person make one hard call well.*

- [**Manetta Listing Tracker**](https://github.com/jberon/manetta-listing-tracker): scores for-sale homes across 14 New Jersey towns every day for teardown and value-add potential, so real estate investors see a short list instead of scrolling portals. [Live app](https://nj-deal-finder.replit.app)
- [**StockSense AI**](https://github.com/jberon/stocksense): portfolio analysis and stock research in plain English. [Live app](https://stock-insight-engine.replit.app)
- [**Architecture Lab**](https://github.com/jberon/architecture-lab): a guided simulation of enterprise integration decisions: retries, duplicate prevention, and what becomes a shared standard. [Live app](https://architecture-lab.replit.app)

## Open source

I give some of my own time to open-source projects that make AI safer or help the public, like free legal tools. I pick a problem worth fixing, have AI coding agents write the fix, and review every change before it goes out. Each pull request says so.

- [**Free Law Project: X-Ray**](https://github.com/freelawproject/x-ray): Free Law Project is a nonprofit that makes court records free for anyone to read. X-Ray is its tool for catching blacked-out text in court papers that can still be read. More people now use AI to read court filings, and in 2026 someone was caught hiding instructions for those AI tools inside their own filings (this is called prompt injection). I offered to add a check that finds hidden text like that, and asked the team how they want it to work. [Issue #227](https://github.com/freelawproject/x-ray/issues/227). **Status:** waiting on their reply; no pull request yet.
- [**Arize AI: coding-harness-tracing**](https://github.com/Arize-ai/coding-harness-tracing): this tool keeps a step-by-step record of what an AI coding assistant did, so people can check its work. When someone picked a session back up later, the record started counting again from step 1, so it stopped matching what really happened. My pull request keeps the count going and adds tests so it stays fixed. [Pull request #217](https://github.com/Arize-ai/coding-harness-tracing/pull/217), for [issue #174](https://github.com/Arize-ai/coding-harness-tracing/issues/174). **Status:** open, waiting for Arize to review it.

## How I build

- **Start with the decision.** Every project begins with who uses it and what they need to decide, then works back to the data.
- **Show the gaps.** My tools say what they don't know. VizShift flags logic it couldn't translate faithfully, and Manetta never invents a grade when evidence is missing.
- **Earn trust by default.** Synthetic data in demos, privacy-first designs, and audit trails on anything sensitive.
- **Measure it.** Clarity's assistant is [graded on 34 fixed questions](https://github.com/jberon/brighthouse-clarity/tree/main/evals/assistant) against the live demo, with every reply public, misses included.

**Stack I direct:** TypeScript, React, Node/Express, PostgreSQL, OpenAI and local LLMs, built with AI coding agents on Replit.

## Contact

[joshuaberon.com](https://www.joshuaberon.com) · [LinkedIn](https://www.linkedin.com/in/joshua-beron/) · josh@joshuaberon.com
