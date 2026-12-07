# Slow Sun agent ops

How a very small company in Spain runs day to day with a team of specialized [Grok Bot](https://grok.com) agents, a single source of truth, and a human in the loop.

This repository is a public description of that operating system. It is not a product, a framework, or a dump of our private files. There is no client data here, no credentials, and no internal documents.

**Company:** [Slow Sun](https://slowsun.homes) — homes and life in Southern Europe, for buyers from the United States and Canada. The public face is “Laura and her team.” Slow Sun is not a real estate agency, does not “represent” buyers or sellers, and does not charge a commission.

## Contents

- [What we built](#what-we-built)
- [The operating model](#the-operating-model)
- [The team](#the-team)
- [Architecture](#architecture)
- [Connectors](#connectors)
- [Routines](#routines)
- [Governance](#governance)
- [What the numbers actually are](#what-the-numbers-actually-are)
- [Lessons learned](#lessons-learned)
- [Examples](#examples)
- [License](#license)

## What we built

Slow Sun is a tiny, real company. Two founders run it. One of them, Laura, is the only person who talks to clients. Behind her is a bench of Grok Bot agents, each with one craft, coordinated by a chief of staff named Napoleon.

The agents do the work that would otherwise eat a two-person company: legal research and contract drafts, bookkeeping and tax calendars, a static website on Eleventy and Cloudflare, content and a newsletter, brand and layout, social posts and ads, meeting notes, and sales-call practice. Humans still decide, appear on camera, visit houses, and approve anything that leaves the building.

We did not start with this shape. We added specialists as the work got real, hibernated roles with nothing to do, and retired a separate strategist when it made more sense for the chief of staff to hold that exploratory brief. The point of this repo is to show that stack as it actually runs, not as a slide.

## The operating model

Four layers, on purpose:

1. **Founders decide.** They approve publishes, spending, contracts, and any change to the source of truth. Client-facing work goes out as “Laura and her team.” The founders’ names do not appear in client materials.
2. **One chief of staff coordinates.** Napoleon assigns work, watches for contradictions, brings closed options back to the founders, and is the only agent who edits the reference document and the Kanban board. He is also the only agent who sends email, and only after an explicit yes.
3. **Specialists do the craft.** Legal does not lay out a brochure. The web agent does not write ads. The documentarian does not invent tax advice. Each brief goes to the agent who owns that job.
4. **Shared artifacts keep everyone honest.** A single reference document records what has been decided. A Kanban board tracks work through Proposed, Approved, In progress, Your review, and Done. Only the founders approve a card or mark it done. Agents propose; they do not close.

Exploration is not a decision. When we brainstorm, we say so, we list closed options, and nothing becomes “decided” until a founder writes it down.

## The team

**Nine specialized agents** are loaded and used in daily work. The operating model also names **two further agents** that are not always loaded in every workspace: a research librarian with read-only access to the company Drive, and a partner-relations agent kept dormant until needed. In December 2026 we retired a separate strategist agent and folded that exploratory role into the chief of staff.

### In daily use

| Agent | Craft |
| --- | --- |
| **Napoleon** | Chief of staff. Routes briefs, edits the reference document and the board, sends email (only with a founder’s yes), and now also holds the strategist brief: future options, not commentary on what is already decided or in production. |
| **Otto** | Legal and compliance. Contracts, anti-money-laundering checks, withdrawal rights, privacy, legal copy on the site, trademark filings, and a legal pass on sales material and ads. He cites sources, gives an opinion, and still asks before anything is treated as closed. He does not send email or publish. |
| **Leonardo** | Tax and bookkeeping. Books, filings, the tax calendar, invoice review, and the monthly close. He owns the finance folder. He does not invent policy. |
| **Catalina** | Website, SEO, and analytics. [slowsun.homes](https://slowsun.homes) is an [Eleventy](https://www.11ty.dev/) site on Cloudflare, with consent-aware analytics, structured data, and an `llms.txt`. A request made for the site is not copied to other channels unless a founder says so. She does not run ads. |
| **Juana** | Content. Sales copy, guides, video experiments, and the newsletter in Laura’s voice. She drafts; she does not send the newsletter and does not record or visit houses. Sales copy follows a fixed pipeline: Juana writes, Otto reviews, Isabel lays it out. |
| **Isabel** | Brand and layout. She keeps the brand manual and the Canva kit, and she produces finished sales and marketing layouts, usually as two or three options plus a pass/fail list against the manual. |
| **Teresa** | Social networks and paid ads. Calendars, copy, scheduling, community, and paid campaigns (including Google Ads) once a founder has turned them on. Juana makes the underlying content; Teresa takes it to channel. |
| **Emeterio** | Documentation and meeting records. Clear language in human-facing documents, one living PDF per topic, sync between the working folders and Drive, and minutes from recorded meetings (we use Fathom). He does not overwrite the finance folder or Isabel’s layouts. |
| **Simón** | Sales-call practice. He plays a buyer from the United States or Canada, in English, from written profiles, and scores the call against a rubric when asked. He also draws on real recorded calls so the practice stays close to the conversations Laura actually has. He does not talk to real clients. |

### In the operating model, not always loaded

| Agent | Craft |
| --- | --- |
| **Argon** | Research librarian. Read-only access to the company Drive. He uses that library as a source and flags anything he cannot verify. He does not invent figures. |
| **Felipe** | Partner relations. Identifies and evaluates a short list of trusted partners. Dormant since late October 2026, until the founders wake him. |

A twelfth named role, **Julio**, was the strategist. He was retired on 2 December 2026. Napoleon took the exploratory brief; production work (copy, ads, the live site) stayed with the specialists. We kept a backup of his files and stopped asking him to comment on decisions already made.

We also keep two small group threads for cross-specialist work. Those are rooms, not extra agents.

## Architecture

```mermaid
flowchart TB
  subgraph humans [Humans]
    F[Founders — decide, approve, spend, publish]
    L[Laura and her team — the public face]
  end

  subgraph coord [Coordination]
    N[Napoleon — chief of staff]
    REF[(Reference document)]
    BOARD[Kanban board]
  end

  subgraph daily [Specialists in daily use]
    OT[Otto — legal]
    LE[Leonardo — tax and books]
    CA[Catalina — site, SEO, analytics]
    JU[Juana — content and newsletter drafts]
    IS[Isabel — brand and layout]
    TE[Teresa — social and ads]
    EM[Emeterio — documents and minutes]
    SI[Simon — call practice]
  end

  subgraph sidecar [Named, not always loaded]
    AR[Argon — read-only research]
    FP[Felipe — partners, dormant]
  end

  subgraph tools [Connectors]
    MAIL[Gmail — company and Workspace]
    DRIVE[Google Drive, Docs, Calendar, Slides]
    WEB[Cloudflare, Search Console, Analytics]
    ADS[Google Ads]
    OUT[Brevo]
    MEET[Fathom]
    DES[Canva]
  end

  F -->|approve| N
  F -->|appear as| L
  N -->|only editor| REF
  N -->|only editor| BOARD
  N -->|brief the owner of the job| daily
  REF --> daily
  BOARD --> daily
  daily --> tools
  AR -.->|read-only source| DRIVE
  N -.->|wake when needed| sidecar
  JU -->|drafts newsletter| N
  N -->|sends only with a yes| MAIL
  EM --> MEET
  CA --> WEB
  TE --> ADS
```

Solid arrows are assignment, approval, or a deliverable. Dashed arrows are a source to consult, or a role that stays quiet until there is work.

## Connectors

These are the company connectors actually signed in and used by the team (product names, not account identifiers):

- Gmail, on both the company inbox and the Workspace inbox
- Google Drive, again in two places: the everyday company Drive and the Workspace Drive used for client files
- Google Docs, Calendar, and Slides
- Canva
- Cloudflare
- Google Search Console
- Google Analytics
- Google Ads
- Brevo, over MCP, for transactional mail and the newsletter
- Fathom, for meeting recordings

Client documentation lives in the Workspace Drive. Everyday working files live in the company Drive. Only Napoleon and Emeterio write to Drive; Argon reads. Outbound Slow Sun email goes from the company domain, and only Napoleon sends it.

We also wrote two small internal skills the agents reuse: one for keeping human-facing PDFs clear and non-redundant, and one for assembling talking-head videos from raw takes.

## Routines

Routines exist only when a founder has said yes to that specific routine. Nobody on the team creates or changes one on their own. If a review finds nothing, the agent stays quiet rather than filing noise.

Examples of what actually runs (times are Europe/Madrid):

- **Weekly launch checklist**, Wednesday morning. A short status of what still blocks going public.
- **Weekly authentication report review**, Monday morning. Third-party mailbox providers send daily DMARC reports when mail using our domain reaches them. A filter archives those reports; this routine reads them and writes to a founder only if something looks wrong (mail claiming our domain from outside our real senders, or a message that fails DMARC). With our newsletter provider, it is normal for SPF not to align with our domain and for DMARC to pass on DKIM alone.
- **Twice-monthly agent review**, on the 1st and the 15th. Compare what the Grok Bot directory and guides have added with what each of our agents already does. At most three to five improvements, as closed options. If there is nothing useful, silence.
- **Weekly strategy sweep**, Sunday evening. Look for genuinely new possibilities, including anything the directory review surfaced. Recommend a closed option or stay quiet. This used to belong to the strategist; it now belongs to Napoleon.
- **Inbound mail, by event, not by the clock** (set up on 1 December 2026), four narrow watches on the company inboxes: a delivery failure on outbound mail; a possible client message; an invoice or receipt in the company’s name, handed to Leonardo; and a notice from a tax, social-security, or other official body, handed to Leonardo or Otto. No other agent watches mail.
- **Tax and books reminders** (Leonardo): a quarterly look at the filing calendar; monthly prompts for bank statements and social-security receipts; a one-time official-gazette check later in December.
- **Legal watches** (Otto): a quarterly check on a proposed tax affecting non-EU buyers, and a one-time reminder in 2027 about a trademark deadline.
- **Weekday document sync** (Emeterio), mid-afternoon, between the working folders and Drive, add-only.
- **Weekday backup** of the reference document, the board, skills, and briefs, mid-afternoon, with a short retention window.
- **Monthly export** of the markdown corpus, at the start of the month.

A one-time calendar reminder in mid-December 2026 exists for a defensive domain registration. Social, brand, content, and the call-practice agent do not currently have their own scheduled routines.

## Governance

These rules are boring, and they are why the setup has not gone off the rails:

- **A human approves.** Agents propose. Founders decide. Nothing is “done” until a founder says so.
- **No outbound email without a yes.** Even a draft another agent has prepared is shown again in final form and waits. Delivery is checked; bounces are reported.
- **One editor of the source of truth.** Only Napoleon writes the reference document and the board. Everyone else reads them.
- **Wake only the agent who owns the job.** A legal question does not page the whole bench.
- **Back up before you replace.** Delete only by exact name.
- **No spend, no production publish, and no domain change** without a founder.
- **No new routine, and no change to an existing one,** without a founder.
- **A request for one surface stays on that surface** until someone asks otherwise. A website change is not silently copied to social or ads.
- **One living PDF per human-facing document.** Drafts in markdown live in the working corpus, not in the folders people actually open.
- **Ask before saving a secret, a login, or a personal detail** to the vault.
- **Stay inside the company.** Agents that belong to other projects are out of scope and are not contacted from this team.

Minor wording on a specialist’s own draft can be settled by that specialist. Anything that applies to the whole company goes back to Napoleon, and then to a founder, before it is written into the reference document.

## What the numbers actually are

Every figure below is a count from the workspace used to write this README (7 December 2026, Europe/Madrid). We would rather under-claim than round up.

| Figure | What it is | Where it came from |
| --- | --- | --- |
| 9 agents in daily use | Named Grok Bot profiles for Napoleon, Otto, Leonardo, Catalina, Juana, Isabel, Teresa, Emeterio, and Simón | Agent profiles in the shared workspace |
| 2 further named roles | Argon (research, read-only) and Felipe (partners, dormant since 29 October 2026) | Operating rules and past briefs; their profiles were not loaded in this snapshot |
| 1 retired role | Julio, the strategist, retired 2 December 2026 | Operating decision and a dated backup of his files |
| 2 group threads | Cross-specialist rooms, not extra agents | Workspace group records |
| 12 company connectors, signed in | The list in [Connectors](#connectors) | The live connector catalog on the day this was written |
| 2 internal skills | Human-facing PDF hygiene; talking-head video assembly | The workspace skill library |
| 129 dated briefs, 9 November–3 December 2026 | Files in one shared briefing folder, of 159 items in that folder (118 markdown, 12 PDF, plus images and a few other attachments) | The briefing folder itself. Earlier work lives in other project folders and is not in this count |
| 90 board cards in 10 groups | 43 proposed, 40 done, 5 in progress, 2 still to do | Snapshot of the Kanban board on 1 December 2026. The board has moved since, including the retirement of the strategist two days later |
| 4 event-driven mail watches | Delivery failures, possible clients, invoices, official notices | Inventory dated 1 December 2026 |
| A short set of calendar routines | Weekly, twice-monthly, monthly, quarterly, and a few one-time reminders, as listed above | The 1 December 2026 inventory, plus the authentication and directory reviews added in early December |

We do not publish usage-budget figures, revenue, headcount beyond the two founders, or client counts. As of this writing the company is still in the pre-launch stretch: the site and the materials exist, and going fully public still waits on a founder’s yes and a full dry run of the client process with a trusted contact.

## Lessons learned

1. **One generalist does not run a company.** A single agent that “does everything” contradicts itself, forgets decisions, and burns the usage budget. One craft per agent, plus a coordinator, has been more stable.

2. **A single editor beats a shared doc with many writers.** When every agent can “helpfully” update the source of truth, you get silent drift. One editor, many readers, and a human who closes the loop.

3. **Wake only the agent you need.** Paging the bench is expensive and creates conflicting drafts. The coordinator’s job is to keep the others asleep until there is work in their craft.

4. **Make approval boring and explicit.** Email, publishing, spending, new routines, and production changes all wait for a yes. If “send it” could refer to more than one draft, ask which one. This has prevented more mistakes than it has slowed down.

5. **Backup first, then replace.** We keep dated copies of the reference document, the board, and agent profiles before a swap. We delete only what we can name exactly.

6. **Check real mail headers, not only the provider’s UI.** Authenticating a sending domain takes time to propagate. With a third-party sender, SPF may pass on the provider’s domain and still not align with yours; DMARC can still pass on DKIM. We learned this by sending a test to our own inbox and reading the authentication results, then by reading the daily reports.

7. **Usage caps are part of the architecture.** Recurring reviews fail when the plan is exhausted. Design routines that stay silent when there is nothing to say, and be honest about how much scheduled work the plan can hold.

8. **Do not leak a decision from one channel into another.** A change approved for the website is not automatically a change for Instagram or ads. Ask first.

9. **Write, legally review, then lay out.** Sales material that skips the legal pass, or that is designed before the words are stable, gets redone.

10. **Record the meeting once; write the notes in one place.** A documentarian with the recording is better than every agent “listening in.” Client files and minutes belong in one Drive, not in chat.

11. **Hibernate or retire a role instead of leaving it half-alive.** A partner agent with no partners to call should sleep. A strategist who kept commenting on work already in production was more useful after that brief moved to the coordinator, with a hard line: explore the new, leave the decided alone.

12. **Public description is a discipline.** If we cannot explain a practice without dumping a client name, a credential, or an account number, the practice does not belong in a public repo. That is why this file is specific about roles and rules, and vague about anything private.

## Examples

Generic, anonymized templates you can copy. They are not our live instructions.

- [`examples/agent-role-template.md`](examples/agent-role-template.md) — shape of a specialist agent’s role description
- [`examples/routine-prompt-template.md`](examples/routine-prompt-template.md) — shape of a recurring routine
- [`examples/handoff-brief-template.md`](examples/handoff-brief-template.md) — shape of a brief from the coordinator to one specialist

## License

The text in this repository is released under the [MIT License](LICENSE). Copyright © 2026 Slow Sun.

[slowsun.homes](https://slowsun.homes) and the Slow Sun name are the company’s public site and mark. This repository does not grant any right to use the mark, the site, or any of the company’s private materials.
