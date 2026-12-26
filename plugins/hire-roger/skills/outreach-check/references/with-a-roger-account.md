# Campaign numbers and reviews in a Roger account

For a connection whose Roger account has campaigns. Call the read tools directly, together where you can; where
`roger_query` is listed, one script may gather several reads instead.

## One campaign: why it gets no answers

- `campaigns_list` (`limit: 50`) to find it; each row has its channels, whether it sends approved drafts by itself,
  and its saved contact and sequence counts (not deliveries or replies).
- `campaign_get` with `include: ["stats", "sequence"]`: its targeting (the company and role ICPs in the customer's own
  words), its messaging, each mailbox with whether it can send now, its LinkedIn senders, the email and LinkedIn
  templates, and its results: `totalReached`, `totalReplied`, `emailReached`, `emailReplies`, `linkedinReached`,
  `linkedinAccepted`, `linkedinReplies`, `linkClicks`, `sequencesReached`, `totalContacts`.
- `conversations_list` with the campaign's id in `campaignIds`: its first page counts the answers by classification,
  so the interested ones (`interested`) and the automatic ones (`out_of_office`, `auto_reply`, `bounce`) can be told
  apart. Automatic answers and bounces say whether emails arrive at all.
- `sequences_list` shows each person's sequence with a preview of its first drafted step, which is close to the text
  people actually get.

Then follow the order of causes in this skill: who it went to (the targeting), the offer (the messaging), the text
(the templates and drafted steps), the sending address (the mailboxes and whether they can send).

## Everything at once: a weekly or monthly review

- `campaigns_list` (`limit: 50`), then `campaign_get` with `include: ["stats"]` for the active ones;
- `conversations_list` (`limit: 20`, `needsReply: true`), then `conversation_get` for replies that need a look;
- `sequences_list` for sequences waiting for approval.

Report, in this order:
1. What changed since last time: replies (especially interested ones), meetings, results.
2. What needs a decision now: sequences waiting for approval, replies waiting for an answer.
3. Two or three concrete next steps, each tied to a tool the user can run or preview.

Use Roger's numbers exactly. Where a figure is missing (null), say it is not measured rather than estimating it.
