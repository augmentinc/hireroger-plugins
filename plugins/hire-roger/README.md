# Find Leads & Write Cold Emails by Hire Roger

This plugin helps you find the people who would buy from you, write to them by cold email and on LinkedIn, answer the
ones who write back, and work out why a campaign gets no answers. Its five skills do that work in Claude without any
account, and when you add the Hire Roger connector, Claude can also look up real people for you and, with a Roger
plan, run your outreach in Roger.

## What you can ask

- "We install solar panels on warehouse roofs in Ohio. Who should we sell to, and can you find me ten of them?"
- "Write a first email to practice managers at dental clinics, because we sell an online booking tool that fills
  cancelled appointments."
- "A prospect wrote back 'Looks interesting, but we already work with an agency.' What should I answer?"

You can also ask for a LinkedIn connection request and the first message after it is accepted, or paste a campaign's
emails and numbers and ask why nobody answers.

## The five skills

- **find-buyers** names the kinds of company that buy what you sell, why they would buy now, how to recognise them and
  who decides there. With the connector it runs one search and gives you ten real people with a reason for each.
- **first-email** writes one first email to a stranger, and it asks you for at most two things it needs.
- **linkedin-first-message** writes the connection request, which usually goes without a note, and the first and
  second messages after it is accepted.
- **answer-a-reply** says what kind of reply a prospect sent and what they really asked, and drafts an answer that ends
  on one question. It never sends anything by itself.
- **outreach-check** finds the most likely reason a campaign gets no answers, looking at who it went to, the offer, the
  text and the sending address in that order, and says how to tell in two weeks whether a change helped.

Two more skills, roger-getting-started and roger-outbound-campaigns, explain Roger's own tools (approvals, credits, tool
packs and campaigns) to Claude, so they only come into play once your Roger account is connected.

## Where the writing rules come from

The rules for emails and LinkedIn messages come from what our customers sent through Roger in 2026, first emails and
LinkedIn invitations, compared inside the same campaigns. First LinkedIn messages that ended on their question got more interested answers than those that went on after it, for example, and a
note on the connection request brought no extra yeses, so the skills write that way.

## What works without an account, and what needs a plan

- Without any account, all five skills work. find-buyers does the thinking and tells you which search to run, and the
  other four write and judge your texts from what you tell them.
- With a free Roger account, the connector's people and company searches work five times a day and twenty times in
  all, which turns the answer of find-buyers into real names, titles, companies and LinkedIn pages. Search results never
  include email addresses or phone numbers.
- With a Roger plan, Roger also finds the email addresses of the people you pick, writes and sends your email and
  LinkedIn campaigns, and reads and answers replies. Sending to real people and deleting always wait for your approval
  in Roger, and so does spending lead credits, unless an owner or admin of your account lets the connection run lead
  searches on its own.

## Install

- In Claude on the web, on the desktop and in Cowork, open Plugins, choose Add, then Add marketplace, and enter
  `augmentinc/hireroger-plugins`. Once the plugin is listed in Claude's directory you can add it from there. On the
  plugin's page you can then add the Hire Roger connector under Connectors and sign in to Roger, or make an account.
- In Claude Code, run `/plugin marketplace add augmentinc/hireroger-plugins` and then
  `/plugin install hire-roger@hireroger`. When you want the connector as well, run `/mcp` and sign in to Roger.

## What data goes where

The plugin runs no code and fetches nothing, because it holds only the skills, which are instructions that Claude
reads, and the address of Roger's server, https://mcp.hireroger.com/mcp/directory. Until you sign in there, the server
gets nothing from your chats; Claude may only ask it how to sign in. Once it is connected, Claude sends Roger what a tool needs and nothing
else: for a search, the words of the search, such as a job title, a kind of company and a place, go to
mcp.hireroger.com. Roger keeps the words of the searches that an account without a plan makes in that account, but not
the people they found. With a Roger plan, Claude also sends Roger what you ask it to read or change in your account,
such as a campaign, a contact or the text of a reply. Roger acts only in the organization you sign in to and with the
access level you choose. Roger's privacy policy is at https://www.hireroger.com/privacy and its terms are at
https://www.hireroger.com/terms.

## Data sources, removal and opt-outs

**Where the data comes from.** Roger finds business contacts with Exa (search over public web pages and professional
profiles) and, for campaigns built on a company's LinkedIn followers, Followerli. Work emails are found with Wiza and
AnyMailFinder and checked with MillionVerifier. Customers also add their own contacts.

**Removal.** To be removed, email support@hireroger.com. We add you to one do-not-contact list shared across every Roger
account, and every campaign email Roger sends (first emails and follow-ups), from any account, is checked against the
list before it goes out.

**Opt-outs.** When someone unsubscribes, or asks to stop in a reply by email or on LinkedIn, Roger stops every message to them from that customer and adds them to that
customer's do-not-contact list, which later campaigns skip.

**Legal basis.** We hold business contact details under legitimate interests, for relevant business-to-business
outreach to people in their professional role.

## Support

Write to support@hireroger.com, which reaches the people who build Roger and the plugin.
