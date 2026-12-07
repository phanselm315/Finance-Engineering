# Build Log & Full Project Index

The chronological record behind [Finance Engineering](./README.md) — every build, in order, kept for transparency. The README curates the work that matters most to institutional finance; this is the full cadence and the complete index, including the early foundations and the personal and nonprofit projects where the method got tested on real, messy data.

I started in March 2026 with basic Python and no API or agent experience, and built in public week over week. The early work is basic; it's kept visible so the progression is checkable.

---

## Roadmap

| Month | Focus | Milestone |
|-------|-------|-----------|
| 1 | **Foundation**: prompt engineering, first API calls, daily tools | First working API script + system prompt library |
| 2 | **Master the API**: CLI tools, PDF automation, scoring tools | 3 CLI tools in active use |
| 3 | **Tools & Agents**: web scraping, external APIs, data pipelines | Scraper-agent + parish bookkeeping system |
| 4 | **Real Products**: apps used by real people in real life | Family Flow App + Wacker Advisors OS + four-agent PE value-creation suite + Forge fund-accounting ERP |
| 5 | **Advanced Architecture**: multi-agent, ML training, trading systems | 007 paper-trading run · Kalshi calibration study · Sass Factory |
| 6 | **Deploy & Apply**: put the toolkit to work on real engagements | Capabilities deployed for portfolio companies and funds — as an advisor or in a finance-transformation role |

---

## Finance & PE Index

The work most directly tied to fund accounting, PE and asset-management operations, compliance, and trading.

| Project | What it is |
|---------|------------|
| [Remit-to-Cash](./projects/31-remit-to-cash/) | Cash application for a synthetic PE-backed PT rollup: deterministic 835 parsing, model-read paper remits with code-checked cites, rules for matching and dispositions, a 48-case golden set with six gates and a once-run holdout. v1 released; scanned-paper v2 blocked by its own gate; v3 in flight. |
| [Office of the CFO Skill Suite + Agent Rollout](./projects/30-office-of-the-cfo-skill-suite/) | Fourteen finance-deliverable skills (statements, 13-week cash, debt and borrowing base, board tie-out, closing statement, opening balance sheet) built at my current firm: judgment once in a reviewed file, deterministic after; gated against an independent engine within $0.01. Ten in production across a delivery team of about 45. Described, not linked. |
| [Forge — AI-Native Fund Accounting Platform](./projects/26-forge-fund-erp/) | From-scratch fund-administration platform with a replayable, attestation-backed accounting core that reproduces byte-identical. ASC 946 statements, distribution waterfalls, per-class LP reporting — built via gated Claude Code phases and adversarial multi-agent review. |
| [Value-Creation Suite](./projects/20-value-creation-suite/) | Four diagnostics for PE portfolio companies — working capital, freight, inventory, procurement — each a deterministic engine with a narrow LLM layer, each rolling a single-portco EBITDA bridge up to a fund-level play. Four public repos. |
| [Wacker Advisors OS](./projects/16-wacker-advisors-os/) | The operating layer for an AI-native fractional CFO + CCO practice: compliance calendars, deliverable tracking, document automation. Paused while I'm full-time at a consulting firm. |
| [007 Trading Agent](./projects/17-007-trading-agent/) | Multi-agent equities system: ~10 agents ingest data, debate each trade, clear it against an independent risk veto. |
| [Kalshi Calibration Study](./projects/06-kalshi-trading/) | Academic question → trading bot → research finding: BTC daily binaries are well-calibrated with no directional edge. A negative result, reported. |
| [Business Prompt Library](./projects/04-business-prompt-library/) | Claude skills in daily use for CFO/CCO advisory, SEC private-fund compliance, and ASC 946 investment-company accounting. |
| [Monthly Financials Builder](./projects/09-monthly-financials-builder/) | Python CLI that assembles the full monthly board financial package from raw QuickBooks Online exports in one command. In monthly use for a nonprofit board. |
| [Parish Bookkeeping System](./projects/11-parish-bookkeeping-system/) | Documented 30 years of undocumented month-end process and automated QuickBooks Online workflows across multiple entities — two churches, a school, and ministries. |

---

## Full Chronological Index

Every build, in order.

| #  | Project | Month | Description | Started |
|----|---------|-------|-------------|---------|
| 01 | [Tax Prep with Claude](./projects/01-tax-prep-with-claude/) | 2 | Used Claude alongside Free Tax USA to work through a full personal tax filing. First high-stakes real-world AI use. | Apr 2026 |
| 02 | First API Call | 1 | Node.js script making a live Claude API call. The foundational proof of concept. | Mar 9, 2026 |
| 03 | [Municipal Meeting Scanner](./projects/03-municipal-meeting-scanner/) | 1–2 | Node.js + Playwright + Claude API: scrapes ~20 gov websites weekly, extracts housing/zoning items into a formatted HTML report. | Mar 9, 2026 |
| 04 | [Business Prompt Library](./projects/04-business-prompt-library/) | 1–2 | 6 production Claude skills: CFO/CCO advisory, SEC compliance, investment accounting, email drafting, website copy, resume. | Mar 2026 |
| 05 | [Workforce Housing Analyzer](./projects/05-workforce-housing-analyzer/) | 2 | Iterative Excel + AI parcel analysis tool for a Leelanau County land acquisition campaign (v3 → v102+). | Mar 2026 |
| 06 | [Kalshi Trading](./projects/06-kalshi-trading/) | 2–3 | Academic paper → trading bot → research finding: a paper-trading cohort and a 1,274-market calibration study both showed Kalshi's BTC binaries are well-calibrated with no directional edge. | Apr 2, 2026 |
| 07 | [Obsidian Second Brain](./projects/07-obsidian-second-brain/) | 2–3 | Self-hosted second brain on a hardened VPS: email capture, a remote MCP server every Claude surface can use, one append-only write path, and a question loop. Infrastructure public as [second-brain-infra](https://github.com/phanselm315/second-brain-infra). | Apr 13, 2026 |
| 08 | [Aether Advisors](./projects/08-aether-advisors/) | 2–3 | AI-powered marketing company build: AI image generation, marketing program design, brand strategy, SEO/GEO audits. | Apr 23, 2026 |
| 09 | [Monthly Financials Builder](./projects/09-monthly-financials-builder/) | 2–3 | Python CLI: auto-assembles board financial package from QBO exports. | Apr 23, 2026 |
| 10 | [Email Scoring Tool](./projects/04-business-prompt-library/) | 3 | Single-file HTML tool scoring AI-drafted community emails against strict brand voice rules. Folded into the Business Prompt Library page. | Apr 2026 |
| 11 | [Parish Bookkeeping System](./projects/11-parish-bookkeeping-system/) | 3 | Documenting 30-year undocumented processes, automating QBO workflows for 2 churches + school + ministries. | Apr 2026 |
| 12 | [Resume Builder Skill](./projects/04-business-prompt-library/) | 3 | Claude skill that ingests any job description and produces a tailored version of a formatted master resume. Folded into the Business Prompt Library page. | May 2, 2026 |
| 13 | [Public-Records Relationship Mapper](./projects/13-fraud-finder/) | 3 | Public-data pipeline linking Illinois contract awards, entity registrations, and political contributions; Claude scores which connections merit human review. | May 2, 2026 |
| 14 | [Claude Audit](./projects/14-claude-audit/) | 3 | Python script to audit and clean up a computer's file system using AI. | May 7, 2026 |
| 15 | [Family Flow App](./projects/15-family-flow-app/) | 3 | Personal app: shared calendar aggregation, grocery hidden-API integration, financial dashboard, Plaid. | Mar 2026 |
| 16 | [Wacker Advisors OS](./projects/16-wacker-advisors-os/) | 3 | Operating layer for a one-man outsourced CFO/CCO/COO firm. | Mar 2026 |
| 17 | [007 Trading Agent](./projects/17-007-trading-agent/) | 3–5 | Multi-agent equities trading system: a from-scratch clone of the "TradingAgents" framework (arXiv:2412.20138). ~10 agents debate the call and clear it against an independent risk veto; paper-trading runs began June 2026. | May 16, 2026 |
| 18 | Grok Brain Export | 3 | Export and clean Grok outputs and conversation history for structured integration into the Obsidian second brain. | May 2026 |
| 20 | [Working Capital Diagnostic](./projects/20-value-creation-suite/) | 3–4 | AR diagnostic + collections tool for PE portfolios with a human approval queue and fund-level treasury rollup. | May 22, 2026 |
| 21 | [Freight Carrier Optimization](./projects/20-value-creation-suite/) | 3–4 | Re-prices shipment history against live carrier rates and rolls a single-portco EBITDA bridge to a fund-level play. | May 22, 2026 |
| 22 | [Inventory Diagnostic](./projects/20-value-creation-suite/) | 3–4 | ABC × XYZ catalog segmentation, safety-stock and EOQ sizing, dead-SKU surfacing, fund-wide pooling play. | May 2026 |
| 23 | [Procurement Spend Diagnostic](./projects/20-value-creation-suite/) | 3–4 | Vendor-master cleanup, spend classification, tail/maverick/concentration risk, fund-wide negotiation playbook. | May 2026 |
| 24 | [Twitter Stock Research Pipeline](./projects/24-twitter-stock-research/) | 3–4 | Near-zero-touch pipeline from X bookmarks to a stock-research system: scheduled scrape + AI classification into Obsidian, a 500+-ticker tracker with weekday price refresh (FMP), and on-demand Claude valuation sessions. | May 17, 2026 |
| 25 | Taste Interview: Voice Profile | 3–4 | 100-question Claude-conducted interview extracting a personal writing voice into a profile any AI writing task can load. | May 28, 2026 |
| 26 | [Forge: AI-Native Fund Accounting Platform](./projects/26-forge-fund-erp/) | 4–5 | From-scratch AI-native fund administration platform: replayable, attestation-backed accounting core built via a two-tier Claude workflow (architect sessions → gated Claude Code phases → adversarial multi-agent review). | Jun 3, 2026 |
| 27 | [SBGC CLT — STORM Research Synthesis](./projects/27-sbgc-clt-storm/) | 3–4 | Test of Stanford's STORM / Co-STORM multi-perspective article generation over a built corpus, used to review a community group's community-land-trust research. Rebuild planned. | Jun 2026 |
| 28 | [Sass Factory](./projects/28-sass-factory/) | 5 | Gated software factory: spawns coding agents in isolated git clones, streams their work live, and gates every change at the merge boundary (deterministic `check-all` + an adversarial review agent that votes merge/block), proposing merges as PRs so nothing merges unchecked. The gated build-loop pattern generalized into a reusable system. | Jun 25, 2026 |
| 29 | [AI-Native Consulting OS](./projects/29-ai-native-consulting-os/) | 4 | Portable operating system for an AI-native Office of the CFO / value-creation consulting practice: versioned, stewarded capabilities instead of prompts; three separated layers (orientation kit, never-forked firm library, per-client engagement workspaces); environment/evidence/authority boundaries with task-level risk tiers; a two-minute close review that compounds each engagement back into the library; and a coach mode that builds judgment instead of replacing it. | Aug 9, 2026 |
| 30 | [Office of the CFO Skill Suite + Agent Rollout](./projects/30-office-of-the-cfo-skill-suite/) | 6–9 | Fourteen skills across financial statements, cash and liquidity, board reporting, and transactions, built at my current firm on one pipeline: inventory and stop on bad sources, extract terms with source and confidence into a reviewed file, build deterministically, gate against an independent engine. In production use by a delivery team; part of a wider firm agent rollout. | Aug 2026 |
| 31 | [Remit-to-Cash](./projects/31-remit-to-cash/) | 9 | Remittance-to-cash reconciliation and exception workflow for a synthetic PE-backed physical therapy rollup. The model reads paper remits only, with every value's cite checked in code; matching, balancing, and dispositions are rules; the exception taxonomy is the human-review boundary. Versioned golden set, six gates, frozen holdout run once, independent verifier, $20 spend cap. | Nov 24, 2026 |

---

## Weekly Cadence

**Month 1 — Foundation (March 2026)**
- First live Claude API call (a six-line Node.js script); kicked off the Municipal Meeting Scanner the same session.
- Built the Business Prompt Library: six Claude skills (CFO/CCO advisory, SEC compliance, ASC 946 accounting, community email, website copy, resume). Lesson: a structured system prompt with hard rules beats a generic one decisively.

**Month 2 — Master the API (March–April 2026)**
- Municipal Meeting Scanner: Playwright pulls ~20 government sites into a scored housing/zoning report.
- Workforce Housing Analyzer: iterative AI parcel analysis (v102+); extracted county tax-parcel data in minutes versus a $2,500 quote.
- Kalshi Trading begins as an academic question and becomes a BTC paper-trading bot.
- Obsidian Second Brain matures from capture into a Claude-assisted synthesis workflow.
- Monthly Financials Builder and Aether Advisors launch the same day.
- Email scoring tool: first structured brand-voice scoring layer.
- Tax Prep with Claude: first high-stakes use — a full personal filing.

**Month 3 — Tools & Agents (May 2026)**
- Parish Bookkeeping: stepped in as interim bookkeeper; documented 30 years of undocumented process and automated QuickBooks workflows across multiple entities.
- Resume Builder skill and Claude Audit.
- Family Flow App: shared family calendar, unofficial grocery API integration, Plaid spending dashboard.
- Wacker Advisors OS: the operating layer for a one-person CFO/CCO practice.
- Kalshi: the edge didn't hold — a 1,274-market calibration study found no directional edge. The negative result is the finding.
- 007 Trading Agent: a from-scratch multi-agent equities system, ~20 hardening sprints into a paper-trading run.
- PortCo Value-Creation suite — working capital, freight, inventory, procurement — shipped as one body of work.
- Twitter Stock Research pipeline, Grok Brain Export, and the Taste Interview voice profile.

**Month 4 — Real Products (June 2026)**
- Forge: eleven gated phases in a few days; a replayable, byte-identical core. Then ASC 946 statements, distribution waterfalls, per-class LP reporting, and byte-exact seed surgery — ~580 tests with adversarial review green.
- Kalshi calibration study finalized.
- Wacker OS built out ahead of client work.

**Month 5 — Advanced Architecture (June 2026)**
- Sass Factory: the gated-loop pattern generalized into a reusable software factory — gated at the merge boundary, now driving its own (human-defined) backlog through its gates.

**Month 6 — Deploy & Apply**
- Underway: the repositioning above, outreach, and first paid work.
- Repositioned the portfolio's front matter to a "Finance Engineering" thesis — the top-level README now leads with the operating-model-first argument and three carrying builds.
- **Status sweep (Jul 3):** Forge came off "at rest" — the value-creation layer advanced with a further CI-green increment and a larger test suite. Sass Factory ran a full end-to-end self-advancing cycle and tightened its gate chain with a new check. The 007 paper-trading run is still live into early July. Obsidian's synthesis/structural-linking layer got another upgrade. Wacker OS runs the firm's own back office, with the public website in final design — still pre-launch, no client engagements yet. SBGC STORM unchanged. Repo housekeeping: recovered three project READMEs (Wacker OS, Twitter Stock Research, Forge) that a bad snapshot had truncated mid-file.
- **Status sweep (Jul 13):** Forge grew a web front end — a Next.js 15 / React 19 / TypeScript-strict / Tailwind app wired straight to the FastAPI attested core, already serving live ASC 946 statements, the waterfall, ingest tie-out/queue, and a value-creation demo with per-cell provenance color; the "command center" landing view was designed in Claude Design (Fable) and is being ported in by hand (working prototype). Two accounting increments also landed off the attested log: an ASC 946 / ASC 230 Statement of Cash Flows (read-only, anchor-neutral, tri-reviewed) and a portfolio-company chart-of-accounts v2 reseed. The Obsidian second brain gained a hosted layer — capture and intake now run on a VPS with an email-to-intake path (voice notes next) and the vault reachable from my phone; a vault MCP bridge is the next piece. The Workforce Housing Analyzer got a clean-slate rebuild in Claude Design that landed in a presentation-ready deliverable. 007's live paper-trading run continues into mid-July. Wacker OS unchanged — still pre-launch, no client engagements.
- **Status sweep (Jul 15):** Forge kept expanding attested surfaces rather than the front end. The net-working-capital rollforward was promoted to an attested surface (`AttestedNwcRollforward`) as a reseed-class anchor move and merged via PR #5, CI green; an LP-surface audit added whole-fund Financial Highlights tiers, an IRR ruling, and LP-inputs tier badges; and the valuation-source scope (F5) was tri-reviewed, reclassified HEAVY → predicted-LIGHT with rulings of record and FINAL ready to build. The command-center front-end port stays the pending front-end step — the accounting surfaces took priority. The Obsidian second brain's vault MCP bridge went live (direct agent access to the notes), the voice-note intake path landed, and a daily brief now reaches my phone when I don't get to the vault at my desk. Aether shipped its first real deliverable — a couple of SEO/GEO audits packaged with implementation instructions — though it stays paused. 007, Wacker OS, Sass Factory, the value-creation suite, Workforce Housing, and Twitter Stock Research unchanged since Jul 13.
- **Status sweep (Jul 25):** Forge was the mover. The valuation-source scope (F5) that was "FINAL ready" on Jul 15 got built, independently verified, and merged to main (PR #6). The command-center front end — designed in Claude Design and pending a hand-port — landed on main (PR #7), and its tables gained filter, sort, and column-drag across the portfolio, key-figures, LP-roster, ingest-queue, tie-out, and fund-detail views. Two more surfaces followed off the attested log: A3 side pockets (LP × instrument participation with an attested cash-flow ledger) and nested/parallel vehicles, where co-invest was widened into a general primitive with two worked examples. Wacker Advisors OS repositioned around a single audience — private companies entering institutional complexity, owner-led work as the front door, fund CFO/CCO as proof — and its public site was reworked into a single-page one-pager, copy locked and rebuilding in Claude Design, close to launch; still pre-revenue, no client engagements. 007, Sass Factory, and the rest unchanged since Jul 15.
- **AI-Native Consulting OS (Aug 9–25):** New build — an operating system for how a consulting practice uses AI day to day, written against a hypothetical Office of the CFO / value-creation firm. The unit is a versioned, stewarded *capability* rather than a prompt; three layers stay apart (a portable orientation kit, a never-forked firm library, per-client engagement workspaces); every task carries its own risk tier and evidence labels; and a two-minute close review turns each engagement into a scrubbed contribution that a steward — not the author — publishes. A coach mode asks a developing consultant for their own read before revealing the firm's. Design locked at v2 after two independent model critiques and a simulated new-hire walkthrough that produced eight fixes; two capabilities ship built and a fully fictional worked engagement runs the whole loop. Promoted into the README's Selected Work as the fourth carrying build. Still pre-deployment — next step is one real engagement.
- **Forge status (Aug 31):** Forge has been at rest since Aug 3. The last work of the arc was small and closing: a page-scoped sort on the Journal view (Jul 24), and housekeeping — four safely-merged branches deleted after re-verification, and the ingest map-book gate re-counted honestly from the logs at zero portfolio companies rather than the one that had been carried forward. Everything scoped in July shipped; the remaining backlog is queued behind attention going elsewhere, not blocked. Nothing else in the portfolio changed since the Aug 28 entry above.

**November 2026**
- **Status sweep (Nov 24):** First sweep since August, and the center of gravity moved. New entry: the [Office of the CFO Skill Suite + Agent Rollout](./projects/30-office-of-the-cfo-skill-suite/) — thirteen finance-deliverable skills built at the PE-focused consulting firm I joined in August, ten in production across a delivery team of about 45, all on one rule: judgment once in a reviewed file, deterministic after, gated against an independent engine. Described rather than linked, because the code is the firm's. Promoted into Selected Work as the first carrying build — the only one with a team depending on it. The AI-Native Consulting OS didn't deploy as a kit, but its pattern did: the capability unit, stewarded library, and risk tiers now shape how the firm builds and promotes those skills, alongside engagement hubs, project-tracking and ERP sync, and a data boundary that keeps the document store outside the agent harness. Wacker Advisors OS is paused — the practice is dormant while I'm full-time at the firm, no engagements taken. Forge, 007, Sass Factory, and the rest unchanged since August.

- **Remit-to-Cash (Nov 24–27):** New build, and the first one outside private capital. Cash application for a synthetic PE-backed physical therapy rollup, built as a gated Claude Code orchestration where I set the gates and made every call they escalated. v1 (835s and text-layer paper) shipped the day after I started: on its single holdout run all six gates passed, with zero false AUTO_CLEARs and 1,869 of 1,870 fields correct, and an independent verifier reproduced the scorecard. The scanned-paper extension (OCR v2) never produced a false AUTO_CLEAR but failed three gates, so my own release gate blocked it. A v3 round with four targeted fixes passes every gate on dev and waits on its one holdout run. Total model spend $7.35 against a $20 cap. Promoted into Selected Work.


**December 2026**
- **Status sweep (Dec 6):** The Obsidian second brain came back from an outage and got rewritten as what it actually is: infrastructure. The VPS was down for a stretch; bringing it back surfaced three silent failures (the question loop failing every run on expired credentials since late November, the email ingester failing its mail login, and the desktop's nightly sync aborting on conflicts for weeks so the remote sat about two months stale). All three are fixed, and the sync failure now raises an alert instead of exiting quietly. A hardening pass followed: root SSH login off, scoped sudo, OS patched, and a nightly encrypted copy of the attachments that never enter git. The infrastructure is now public as [second-brain-infra](https://github.com/phanselm315/second-brain-infra), cleaned of anything personal, with a design note for running the same pattern inside a firm (a design, not a build). The project README now leads with the controls and the failure record instead of note-taking. Promoted into Selected Work as the seventh carrying build, the one about where knowledge lives and who can touch it. Everything else unchanged since Nov 27.

---

*Started: March 1, 2026 · Updated: December 6, 2026 · Inspired by [@cyrilXBT's roadmap](https://x.com/cyrilXBT).*
