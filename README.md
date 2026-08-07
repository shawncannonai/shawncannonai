# Shawn Cannon

I build the operational infrastructure behind lead generation, outbound, and AI voice, then run my own business on top of it. Most of what I know came from having to fix it at 2am when nobody else was going to.

Independent contractor. I own and operate every system below.

---

### What I actually run

**Outbound infrastructure.** Nine sending mailboxes across dedicated domains, warmed and in rotation through Instantly at a 325 sends/day cap. SPF, DKIM and DMARC configured at the registrar on every domain. Email verification and MX validation sit upstream of the send, so nothing enters a sequence unchecked. Bounce rate holds under one percent and is zero on most sending days.

**Data pipeline.** Over a million business records sourced through Serper and the Google Maps API, with 89,610 verified and in active campaign. A separate multi-vertical pool of 379,413 records runs the same normalization, dedupe, and verification path.

**AI voice.** A Retell agent over a Telnyx SIP trunk handling inbound and outbound calls, qualification, and booking. Post-call webhooks write transcripts, dispositions, and extracted fields back to the originating CRM record.

**Integration layer.** Self-hosted n8n behind a Cloudflare tunnel, connecting the pieces above. Webhooks, error branches, scheduled triggers, and a local LLM endpoint so classification runs at zero marginal cost.

**Custom CRM.** I ran a rented CRM as the primary system for a lead gen operation, hit the ceiling of what it would bend to, and wrote my own. It models leads, accounts, calls, and campaigns the way the business actually works rather than the way a generic pipeline assumes.

**Trading and risk software.** Automated execution and risk-oversight systems, including position monitoring and exposure management, built to support real capital rather than as a backtest exercise.

---

### How I work

Scripts do everything mechanical. Models do only the part that needs judgment. Dedupe, validation, scheduling, sending, and record-keeping are code, because code is cheaper, testable, and does not have opinions. Classification, generation, and reasoning go to the model.

Any AI step in a production path either succeeds or halts. It never degrades quietly. I learned that one the expensive way, when an API balance ran dry mid-campaign and the workflow fell back to generic copy instead of stopping. Fifty emails went out before anything alerted.

When two systems disagree, reconcile at the record level by stable ID. Aggregate numbers hide compensating errors, and a rate that looks wrong is usually two bugs rather than one.

---

### Stack

`Python` `SQL` `SQLite` `PostgreSQL` `Supabase` `TypeScript` `n8n` `Retell` `Telnyx SIP` `Instantly` `Google Workspace API` `Claude API` `Serper` `Electron` `MQL5` `Cloudflare Tunnel`

---

### Elsewhere

[callbobai.com](https://callbobai.com) · [LinkedIn](https://www.linkedin.com/in/shawn-cannon-63461334/)

Most of my repositories are private because they hold live credentials and customer data. Public ones are extracted, self-contained pieces.
