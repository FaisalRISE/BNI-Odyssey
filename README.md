# Night of the Champions — Event Hub

The planning and execution hub for **BNI Odyssey · Night of the Champions**, Sunday 13 December 2026, 5 PM onwards, Sofitel BKC, Mumbai.

Six sections, built for a phone:

- **Today**: paid, table turns secured, budget, the next five tasks (filter to your own), decisions waiting, Champions who still owe an answer.
- **Plan**: run of show, tasks, team.
- **People**: Champions (a table seat counts only when they say yes to that round), members and payments, table allocation, sponsors.
- **Money**: budget and the venue contract.
- **Event day**: *Now* (the current cue, the next one, the cut list), *Door* (search a name, see paid and table, check in) and *Tables* (speaking order, mark each turn answered or missed).
- **More**: the playbook and setup.

## What is (and isn't) in this repository

The repository holds **index.html** and this README only. The page carries the plan's structure: itinerary, tasks, roles, decisions and risks.

It does **not** carry budget figures, sponsor amounts, the Sofitel contract terms, or anyone's phone number or email. The Sofitel contract has a confidentiality clause, and a GitHub Pages site is public. Those details live in two private places:

- **notc-private-pack.json**: budget, sponsor amounts, contract terms, deadlines and contacts. Load it once in the hub (Setup & sync → Load the private data pack).
- **The team's Google Sheet**: once sync is on, everything the team enters (including the pack and the member list) is stored there, not here.

**Never upload** `notc-private-pack.json`, `members-PRIVATE.csv`, any backup file, or `Code.gs` once it has your team key in it.

## Put it online (GitHub Pages)

1. **Settings → Pages**. Source: *Deploy from a branch*. Branch: **main**, folder **/ (root)**. Save.
2. After a minute the hub is live at `https://<your-username>.github.io/<repository>/`.

On a free GitHub account, Pages only publishes from a **public** repository; GitHub Pro can publish from a private one. Either way the published site is public, which is why the page holds nothing confidential.

## Turn on team sync (so everyone sees the same plan)

Without sync, each person's edits stay in their own browser. With sync, the hub saves to a private Google Sheet that only the sheet owner can open.

1. Create a new Google Sheet.
2. **Extensions → Apps Script**. Delete what is there and paste the script from the hub's *Setup & sync* tab (Copy the script).
3. Change `CHANGE-THIS-PASSWORD` to a team key and save.
4. **Deploy → New deployment → Web app**. Execute as **Me**. Who has access **Anyone**. Approve the permissions (Advanced → Go to project → Allow).
5. Copy the Web app URL (it ends in `/exec`).
6. In the hub, open **Setup & sync**, enter your name, the URL and the team key, and press **Connect**. The first person uploads the plan; everyone after that loads the team's plan.
7. The first person then loads **notc-private-pack.json** (More → Setup) so the budget and venue details reach everyone. If the hub shows "This hub has an updated plan", press **Update the plan** first, then load the latest pack.
8. Share the hub link, the Web app URL and the team key with the committee privately (not in this repository).

Optional: reload the Google Sheet and use **Event hub → Refresh readable tabs** to see Tasks, Members, Budget, Venue and the rest as ordinary tabs.

## Load the members

In **Members** or **Setup & sync**, choose **Import members** and pick `members-PRIVATE.csv` (name, company, category, industry cluster, contacts) or the MCOM Buddy Report Excel (names only). With sync on, the list goes to the Google Sheet; it never goes to GitHub.

## Export the plan for review

**Playbook → Download the plan** produces one Markdown file with the plan, budget and venue terms. The member list and all phone numbers and email addresses are left out.
