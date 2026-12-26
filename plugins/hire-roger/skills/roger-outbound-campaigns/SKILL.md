---
name: roger-outbound-campaigns
description: "Set up, launch and change your email and LinkedIn campaigns in Roger. Use when somebody wants to build, fill, launch, pause or change an outbound email or LinkedIn campaign in their Roger account through the Roger connector, in words like 'set up a campaign in Roger', 'draft a campaign for ...', 'add these contacts to my campaign', 'launch it', 'approve the first emails', 'pause my campaign', 'change the sequence'. Writing the messages themselves follows the first-email and linkedin-first-message skills, and why a campaign gets no answers follows outreach-check."
---

# Run an outbound campaign in Roger

## Before building
- `campaigns_list`: reuse or extend a campaign that already targets the same audience.
- `mailboxes_list` and `linkedin_senders_list` (tools of their own on some connections, otherwise through
  `roger_query`) show the senders: a campaign needs a live sender for its channel. `whoami` shows the sequence credits
  left (each enrolled contact uses one).

## Build
1. `campaign_create_draft` with the offer, target companies and roles (ICP, in the customer's own words, which the lead
   search reads word for word), channels and senders. Drafts send nothing and use no credits.
2. `campaign_sequence_generate` has Roger write an email or LinkedIn sequence template (a job of one to several
   minutes; follow it with `job_get`). Nothing is saved until you put the template on the campaign with
   `campaign_update`, which is also how your own template goes on. Show the steps to the user and check them against
   the first-email and linkedin-first-message skills before saving.
   In a template, merge fields such as `{{firstName}}`, `{{companyName}}` or `{{senderFirstName}}` are filled per
   contact, and a descriptive slot such as `{{a recent news item about their company}}` is written from Roger's research
   of each prospect at send time, so keep those blocks as they are. Write plain text with a blank line between paragraphs.
3. `campaign_update` for schedule, senders, targeting, auto-send and auto-leads.
4. `campaign_get` (with `include: ["stats", "sequence"]`) to check the whole setup before launch.

## Fill with people
- From existing contacts: `contacts_list` with filters, then `campaign_contacts_add` with their ids or tags.
- From new leads: follow the find-buyers skill, including its part for a Roger account, then add the saved contacts.
- `campaign_contacts_add` returns a job; Roger researches each person and drafts their sequence. Its preview shows who
  gets drafted, the sequence credits, and whether auto-send would mail them unreviewed.

## Launch (first contact with real people)
- `action_preview` for `campaign_start` shows who it reaches and what it costs; show the user, then `campaign_start`
  (it publishes a draft, which needs an activated trial, and also resumes a paused campaign). Publishing a campaign
  that finds its own leads starts its first lead search, which spends lead and sequence credits.
- Drafted sequences wait for approval unless the campaign auto-sends: `sequences_list` (each row shows the first
  step), read a few with the user, then `action_preview` and `sequences_approve`. Approving sends real emails and
  LinkedIn messages.
- If the campaign auto-sends, adding contacts or starting it reaches inboxes without another step; say so first.
- Sending to real people waits for a person's approval in Roger, and so does spending credits, unless an owner or admin
  lets this connection run lead searches on its own; share the `reviewUrl` and pick up the result with `operation_wait`.

## Run and adjust
- Results: `campaign_get` with stats; to judge them, follow outreach-check. Replies are handled with answer-a-reply.
- `campaign_pause` stops sending immediately.
- Housekeeping (clone, folders, templates, autonomy, sequence edits, removing contacts, ending a campaign for good) is in
  the `outbound-admin` pack.
