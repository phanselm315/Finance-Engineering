# Obsidian Second Brain

**Status:** 🔄 Active, running daily on a hardened VPS  
**Started:** Apr 13, 2026  
**Repo:** [second-brain-infra](https://github.com/phanselm315/second-brain-infra) (the infrastructure, cleaned of anything personal; the vault itself stays private)

> One store of what I know, reachable from every tool I use, with narrow and controlled ways in and out.

## The operating problem

What a finance team knows lives in inboxes, chat threads and individual laptops. AI assistants make it worse, because every session starts from zero and nothing it learns lands anywhere durable. I wanted one record that my phone, my browser, my desktop and my coding agents all read and write, with the same discipline I'd want over a general ledger: one place where changes land, a review step before anything becomes "fact," and every failure visible.

## How it works

- **The store.** An Obsidian vault of plain markdown, backed by a private git repo that is the source of truth. The server, the desktop and the backups all reconcile through it.
- **Capture.** I email anything to a capture address: a forwarded article, a dictated note, a voice memo. Within five minutes it's a dated note in an intake folder, committed to git. A web clipper, a YouTube transcript template and an X-bookmark ingest feed the same folder.
- **Access.** A remote MCP server on the VPS gives Claude on the phone, in the browser, on the desktop and in Claude Code the same four tools: search, read, append to intake, and status.
- **Review.** An ingest pass, normally weekly, turns intake into the wiki layer under fixed rules: source tiers, a politics filter, and routing stock ideas to their own track. Nothing writes to the wiki directly.
- **The loop.** Every ingest can raise questions for me. A runner on the VPS reconciles my answers every three days, writes each one back to where it belongs, verifies it landed, and emails me whatever is still open.

## Controls

- **Read broadly, write narrowly.** The MCP server has exactly one write tool, and it can only add a new file to intake. No edit, no delete, no arbitrary path.
- **Gated access.** OAuth with GitHub as the identity provider, then a one-person allowlist. TLS on 443 only, with nothing listening on port 80. A per-IP rate limit and a log line per request.
- **Gated capture.** A sender allowlist on the capture address. Anything else is quarantined with subject and sender only; the body is never stored. Idempotent by message ID, with crash-safe writes.
- **Fail closed.** The question loop sends nothing unless the model step explicitly writes a PUSH verdict. A crash means silence, not spam.
- **One writer per ledger.** The question queue has a single owner. Every answer is re-read at its destination before the question is marked answered.
- **Sensitive documents never enter git.** Attachments follow an allowlist enforced twice, in the ingester and in `.gitignore`. Tax and identity documents stay on the server and get a nightly encrypted copy to cloud storage.
- **A hardened host.** Non-root service user, default-deny firewall, fail2ban, keys-only SSH with root login off, and scoped sudo.

## Key Decisions

**Markdown in git over a vector database.** Plain files outlive any vendor, and git gives me history, diffs and a replayable record for free. Searching the markdown directly hasn't failed yet, so there's no embedding layer to maintain.

**Email as the universal capture path.** Every device can send email. That beat building a separate app or shortcut for each surface, and the sender allowlist makes it safe.

**One append-only write path.** Agents can add to intake but can't rewrite knowledge. The review step stays the single gatekeeper of the wiki, the way a controller owns the ledger.

**Self-hosted on a small VPS.** A small monthly bill, fully under my control, and the same stack moves to a firm-owned server or an on-prem box without a rewrite.

**The firm version is a design, not a build.** The repo includes the design for running this inside a company: identity from the firm's provider, access scoped per team or matter, connectors to the existing document store, and a model gateway so sensitive work can stay on a local model. I haven't built it.

## What broke, and what it taught

Every serious failure in this system has been silent, and most of the controls above trace to one.

- **Ten days without captures.** The ingester was healthy. The phone's send step had stopped. Now the quarantine log is checked first: a row means a sender problem, and no row means the mail never arrived.
- **One colon froze the desktop.** Two email subjects became filenames that are legal on Linux and illegal on Windows. Every desktop pull failed, and the desktop fell 19 notes behind. Filenames are now sanitized at capture.
- **Backups that weren't happening.** The nightly sync aborted on conflicts and exited quietly, for weeks, twice. The remote sat stale for about two months. It now merges, parks conflicting work on a separate branch, and raises an alert I can't miss.
- **Expired credentials.** The question loop failed every run for two weeks and nothing told me. It now runs on a long-lived token with a known renewal date.
- **An AI reporting state it hadn't read.** A session reported "no quarantine entry" from an earlier read. The entry was there. The rule now: never assert the state of a file you haven't read this turn.

## Lessons Learned

Make every failure loud. A pipeline that stops quietly is worse than one that crashes, because you keep trusting it.

A knowledge system lives on its review step. Captured notes that are never processed don't compound. The ingest and the question loop are what turn capture into something I can use. The desktop-side schedules (weekly ingest, bookmark sync, the Sunday brief) have been paused since mid-November, and I've been running them by hand. The Sunday brief is the one part that depends on me showing up, and that habit is still a work in progress.

The vault's stock-idea track grew into its own project, the [Twitter Stock Research Pipeline](../24-twitter-stock-research/) (Project 24).

---

*Part of [Finance Engineering](../../README.md)*
