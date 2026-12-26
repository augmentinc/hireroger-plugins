---
name: outreach-check
description: "Find out why your outreach gets no answers and what to change first. Use when outreach isn't working and somebody wants to know why, in words like 'why does nobody answer my emails?', 'my cold emails get no replies', 'nobody accepts my LinkedIn invitations', 'my campaign isn't working', 'what's wrong with my outreach?', 'is my reply rate normal?', 'review my campaign', 'how are my campaigns doing?', or when they paste their emails, messages or numbers and ask what to change."
---

# Outreach check

Find the most likely reason a campaign gets no answers, say what to change first, and how to tell in two weeks
whether the change helped.

## What to look at

From what they paste, or with the Roger connector from the campaign itself:

- who it went to: the roles, the kind of company, how the list was made;
- the offer: what is offered, to whom, and why now;
- the texts: the first email or LinkedIn message and the follow-ups;
- how it was sent: from which address, how many a day, how many follow-ups;
- the numbers: people reached, answers from people, interested answers. Opens don't count, because they are unreliable.

If something important is missing, ask for it (two questions at most) and give a first reading anyway.

## The order of causes

Go through these in order and name the first one that clearly fails, because it sinks everything after it.

1. **Who it went to.** The wrong people answer nothing, however good the text: titles that don't decide, companies too
   small or too big to buy, a list with no reason to write to these people. People who already know the sender (past
   customers, old enquiries, LinkedIn connections) answer far more often than strangers, so they come first when there
   are any. Writing to more people at a company that never answered brings less each time. On LinkedIn, a campaign that
   sends few invitations can't bring many yeses, whatever the text says.
2. **The offer.** Is there a reason to answer now? Can a reader tell in one sentence what they would get? A request for a
   meeting with nothing in return is the most common weak offer.
3. **The text.** Check the first message against the rules of the first-email and linkedin-first-message skills: about
   them, one question at the end with nothing after it, no "quick question", no link, web address or phone number in a
   first email, no note on LinkedIn invitations, the right names. Name the rules it breaks, at most three.
4. **The sending address.** Emails in spam get no answers. Exception to the order: when not one person has answered,
   not even with "no thanks" or an out-of-office note, check the address first, because the emails probably never
   arrived. Where an email lands usually depends more on the sending address than on its words. Warning signs: a new domain, a domain
   that sent a lot of cold mail lately, a personal Gmail address, a domain ending in .org, .us or .info writing to people
   on Gmail, a domain without SPF, DKIM and DMARC records, many bounces from scraped addresses. The test: send the real
   first email from the same address to a Gmail and an Outlook inbox of your own and see where it lands. Spam checkers
   that score the words say little about whether people answer, so don't rewrite a text because of them.

Things to say when they come up: a sequence that stops after the first email gives up many of its yeses, because a
large share comes after a follow-up; and the day of the week and the hour hardly matter, so timing is rarely the
reason. If the emails carry no way to opt out (and, to people in the US, no postal address), say so, because the law
asks for it. Don't quote typical reply rates, because they differ too much between audiences and offers; compare the
campaign with itself.

## What to change first

One change: the first cause in the order that fails. Write it out in full: the new definition of who to write to, the
new offer in one sentence, the rewritten first message, or what to do about the address. A rewritten message follows
the first-email or linkedin-first-message rules, with a [placeholder] for anything the person didn't give you, their
own name and their company's facts included.

## How to tell in two weeks

- Change that one thing and keep the rest as it was, so the difference has one cause.
- Count answers from people (leave out automatic ones) and interested answers per 100 people who got the first
  message, for the old version and the new one, over the same kind of people.
- Give everybody two weeks before counting them, because many answers come after a follow-up.
- With fewer than about 200 people on each side, a difference of one or two answers is chance: call it a hint.
- Say beforehand which result would count as "it helped", for example the first interested answers after none.

## Example (made up)

"We emailed 250 dental practices over a month about our patient-reminder software and got 9 replies, all saying they're
not interested."

Bad: "Here are 15 ways to improve your cold emails: personalise more, shorten the subject, A/B test, send on Tuesday
mornings ..." A list of tips with no diagnosis, no order and no way to tell whether anything worked.

Good: "Most likely the offer, or who it went to: nine people took the time to say no, so the emails arrive and get read.
The email asks for a demo of software most practices already have in some form, and it doesn't say what yours does that
theirs doesn't. Change first: offer one thing a practice can't get from its current system, [the one thing], and ask
whether reminders are a problem for them today. In two weeks: count interested answers per 100 practices that got the
new email, against none before ..."

## The finished answer

- **Most likely reason**: one sentence, with the evidence for it.
- **Also check**: the next one or two causes in the order, one line each.
- **Change first**: the one change, written out.
- **In two weeks**: what to count, for how many people, and which result means it worked.

With the Roger connector, the campaign's own numbers and texts can be read. Read `references/with-a-roger-account.md`
before calling `campaigns_list`, `campaign_get`, `conversations_list` or `sequences_list`.
