# Find and save leads in a Roger account

For a connection whose Roger account has a plan. An account without one can only run `people_search` and
`companies_search` and read its own records; every other tool answers `plan_required` with the address of Roger's
plans page. Pass that on as it is, without describing plans or prices.

## Free research first
- `companies_search` and `people_search` search Roger's database (no emails or phones, no credits). `people_search`
  also finds people at one company (`companyDomain`, `companyLinkedinUrl`, or a saved `companyId`).
- `leads_preview_start` previews up to 20 people who match a company ICP and a role ICP; follow the job with `job_get`.
  It is free, and each user can run a limited number per hour. Agree the target with the user before spending credits.
- `contacts_list` shows who is already in the account; avoid adding people twice.

## Spending lead credits
- `whoami` shows the plan and its usage limits. `action_preview` shows what a call would cost before `leads_find`,
  `contacts_import` or `contact_email_reveal`; tell the user before a large run.
- Spending credits waits for a person's approval in Roger, unless an owner or admin lets this connection run lead
  searches on its own: give the user the `reviewUrl` from the receipt, then pick up the result with `operation_wait`.
- `leads_find` finds the best people for a role at each listed company (up to 20 per company), with contact details
  where Roger finds them; `contacts_import` imports a list of people (each with a first name and an email, LinkedIn URL
  or company website) or CSV text and fills in what is missing. Both run as a job: follow it with `job_get`, then save
  the people with `contacts_upsert` and `fromJob` (200 per call).
- `contact_email_reveal` finds work emails for up to 50 saved contacts that have a LinkedIn URL and no email. Save what
  it found with `contacts_upsert` and `fromJob`, which also returns the credits for contacts it found no email for.

## Save and organize
- `contacts_upsert` creates or updates up to 100 contacts (title, company, stage, tags) or saves a finished lead job's
  people (`fromJob`). A new person needs a first name plus an email or LinkedIn URL, which is also how duplicates are
  matched. `contacts_tags_update` adds or removes tags.
- `do_not_contact_add` blocks people or whole companies from every campaign.
- Then hand the contact ids or the tag to the `roger-outbound-campaigns` skill.
