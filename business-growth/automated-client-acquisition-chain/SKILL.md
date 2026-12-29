---
name: automated-client-acquisition-chain
description: >
  An end-to-end, maximally-automated chain that finds buyers, drafts outreach,
  qualifies and proposes on freelance platforms, and produces the actual
  consulting deliverable once a client signs - for digital transformation,
  cybersecurity, applied-AI, process automation, finance transformation and
  process optimization services. Built around Irab Technologies' service
  catalog and freelance/consulting income. Two steps stay manual by design
  (final cold-email send, final proposal submit) because removing them trades
  a few seconds of approval for real account-ban and deliverability risk.
  Use when the user wants customers/leads found, outreach drafted or sent, or
  Upwork/LinkedIn pursuits run without doing the legwork by hand.
version: 1.0.0
author: borghei
category: business-growth
tags: [lead-generation, outreach-automation, upwork, sellbird, consulting, irabtech]
---

# Automated Client-Acquisition Chain

## What this chain sells

Two overlapping offerings, both covered by the same chain:

1. **Irab Technologies** (irabtech.com) - digital transformation, cyber
   defense/pentesting, RAG/LLM systems, data analytics & BI, cloud app
   modernization, IoT platforms, PoC/MVP builds, applied R&D.
2. **Independent consulting** - process automation, finance transformation,
   process optimization. Overlaps Irab Tech's digital-transformation and
   data-analytics lines; positioned as the hands-on/faster-turnaround variant.

Target buyer signals for both: manual/paper-based finance processes, no
in-house automation or AI team, recent hiring for ops/finance roles, a
security incident or compliance deadline (pentesting/cyber defense), a stated
want for "AI strategy" or "digital transformation" without execution capacity.

## The chain

| Stage | What runs | Tool | Automated? |
|---|---|---|---|
| 1. Discover | Find companies matching the buyer signals above | Sellbird (`discover`, `signals`) + `sales:account-research` | Fully automatic |
| 2. Enrich & verify | Find the decision-maker, verify their email | Sellbird (`enrich`, address checker) | Fully automatic |
| 3. Draft outreach | Write the personalized email/DM | Sellbird draft step + `sales:draft-outreach` + `linkedin-posts` for visibility content | Fully automatic |
| 4. **Approve to send** | Human reviews the drafted batch | Sellbird Outbox / your own read | **Manual - by design** |
| 5. Upwork sourcing | Pull matching job posts, score fit | `upwork-job-qualifier` | Fully automatic |
| 6. Upwork proposal draft | Write the cover letter/bid | `upwork-proposal-writer` | Fully automatic |
| 7. **Submit proposal** | Post the bid on Upwork | You, manually | **Manual - by design** |
| 8. Win the work | Price and scope the engagement | `management-consulting:engagement-pricing` + `proposal-development` | Fully automatic (drafts the SOW/pricing; you confirm the number) |
| 9. Deliver | Produce the actual consulting artifact | `connected-gaps-transformation`, `transformation-architect`, `operations:process-optimization`, `finance:*`, `management-consulting:*` (process-excellence, financial-modeling, client-deliverables) | Fully automatic (first draft); you review before client sees it |
| 10. Build (if the engagement is a SaaS/PoC/MVP) | Spec -> code -> ship | `vibe-coding-pipeline` | Fully automatic within its own gates |
| 11. Nurture / repeat | Re-run discovery on a cadence, track replies | Sellbird reply-handling + `sales:renewal-radar` equivalent cadence | Fully automatic |

## Why stages 4 and 7 stay manual

Not a gap to close - a deliberate floor:

- **Stage 4 (send):** an email sent on full autopilot that lands as spam or
  violates CAN-SPAM/GDPR burns the sending domain and creates real legal
  exposure. Sellbird's own design holds every email in an Outbox until
  approved; nothing in this chain removes that gate.
- **Stage 7 (submit):** Upwork's Terms of Service treats automated proposal
  submission as a bannable offense. Automating the draft captures ~95% of the
  manual effort without that risk; automating the click does not.

Everything else in the chain runs with zero manual steps once set up.

## Setup still required before this runs end-to-end

1. **Sellbird** - needs to run on the user's own computer (dashboard is
   loopback-only by design). Blocked as of this writing on Remote Control
   folder access to computer `HQ-10067237-L` not being granted to cloud
   sessions - likely an app-update or cloud-session-permission setting on
   that machine, not yet resolved. See `docs/how-it-works.md` in
   `ethanplusai/sellbird` once set up.
2. **management-consulting** and **finance** catalog plugins - surfaced to
   the user as an install card; not yet confirmed enabled.
3. **Mailbox + warmup + verifier** for Sellbird - Google Workspace or
   Microsoft 365 mailbox, TrulyInbox (warmup), Reoon or ZeroBounce
   (verification). Not yet set up.
4. **Upwork account** - the 5 `upwork-*` skills are installed; an actual
   Upwork profile/account is assumed but not confirmed.

Until (1)-(3) are done, stages 1-4 of the chain can still run in *draft-only*
mode by substituting `sales:account-research` + `sales:draft-outreach` for
Sellbird's discovery/send pipeline - slower and more manual on the research
side, but needs no new installs.

## Artifact contract

Each full pass through the chain should leave behind:
- A target list (company, contact, signal, source) - stage 1-2 output
- A batch of drafted outreach, labeled pending/approved/sent - stage 3-4
- A batch of drafted Upwork proposals, labeled pending/submitted - stage 5-7
- One SOW/pricing draft per won engagement - stage 8
- One deliverable draft per engagement - stage 9 (or a SPEC.md/DESIGN.md pair
  per `vibe-coding-pipeline` artifact contract if the engagement is a build)

## Common pitfalls

- Don't let "fully automated" become "unreviewed" - stage 4 and 7 approval is
  cheap insurance against account bans and spam-trap burns that cost far more
  than the few seconds saved.
- Don't point this chain at targets outside Irab Tech's and the user's actual
  service lines - a mismatched pitch wastes the enrichment/verification cost
  even when it's nominally "free."
- Don't skip stage 9's human review before a deliverable reaches a client -
  the chain drafts the first pass; it doesn't replace the consultant's sign-off.
