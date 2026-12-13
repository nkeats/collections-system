# Debt Collection Ltd: collections system

Working name until the company is registered.

## What this repository is
The three web pages for the system, published by GitHub Pages:

| Page | Address | Who uses it |
|---|---|---|
| Front page | https://nkeats.github.io/collections-system/ | Everyone |
| Staff system | https://nkeats.github.io/collections-system/staff.html | Staff |
| Client portal | https://nkeats.github.io/collections-system/portal.html | Clients (for example Simtec) |

These pages hold no data. Everything (accounts, payments, letters, documents, sign-ins) lives in the cloud database below. Nothing runs on anyone's own computer.

## Where everything lives
- **Database, documents, sign-ins and server functions:** Supabase project `collections-system` (ref `pdugqbanyazydlroqfoo`), Sydney region.
- **Web pages:** this repository, published by GitHub Pages from the `main` branch.
- **Documents library:** inside the system (Documents screen). The agreements and policies are written and stored in the database itself, and admins edit them there. Every saved version is kept permanently with a note of what changed, and none can be altered or deleted. Signed copies and certificates go in the database's private file storage.

## Signing in
- Everyone needs a password and an authenticator app on their phone.
- New staff and client users are created by an admin (Staff and access, or a client's page). The admin gets a sign-in link to send; it works once, within an hour.
- Forgotten password or lost phone: another admin makes a new sign-in link. A lost authenticator can be reset on the database.

## Safety built in
- Every table is locked down by row security; clients only ever see their own accounts.
- Payments, letters and contact records can't be edited or deleted; mistakes are reversed.
- Contact rules (hours, Sundays, holidays, weekly limits) are checked by the database before every contact.
- There must always be at least one active admin.
- The system tests itself every night (about 194 checks). Results are on the System health screen.

## If the person who usually runs this is unavailable
1. Another admin signs in to the staff system and carries on; nothing depends on one person's computer.
2. Changes to these pages can be published by anyone with access to this repository.
3. Accounts that should have a second owner once the company exists: the Supabase organisation, this GitHub repository, and the company email.
