# Night of the Champions — Event Hub

This hub moved here from the main address on 24 December 2026. Live at https://faisalrise.github.io/BNI-Odyssey/night-of-the-champions/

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

- **notc-private-pack.json**: budget, sponsor amounts, contract terms, deadlines and contacts. Load it once in the hub (More → Setup → Load the private data pack).
- **The team's Google Sheet**: once sync is on, everything the team enters (including the pack and the member list) is stored there, not here.

**Never upload** `notc-private-pack.json`, `members-PRIVATE.csv`, any backup file, or `Code.gs` once it has your passwords in it.

## Put it online (GitHub Pages)

1. **Settings → Pages**. Source: *Deploy from a branch*. Branch: **main**, folder **/ (root)**. Save.
2. After a minute the hub is live at `https://<your-username>.github.io/<repository>/`.

On a free GitHub account, Pages only publishes from a **public** repository; GitHub Pro can publish from a private one. Either way the published site is public, which is why the page holds nothing confidential.

## Team access: two passwords

The hub saves to a private Google Sheet. People open the team link and type a password:

- **Committee password**: sees and edits everything.
- **Volunteer password**: sees only Event day (door check-in and table ticks). The Google Sheet never sends a volunteer the budget, the contract, sponsors, tasks or anyone's phone number, and ignores any change they try beyond check-in and table ticks.

**Set up or update the script (once)**

1. In the Google Sheet: **Extensions → Apps Script**. Delete everything and paste the script from the hub (**More → Setup → Copy the script**).
2. Change `CHANGE-ME-COMMITTEE` and `CHANGE-ME-VOLUNTEER` to two different passwords. Save.
3. Already deployed: **Deploy → Manage deployments → pencil → Version: New version → Deploy** (the link stays the same). First time: **Deploy → New deployment → Web app**, Execute as **Me**, access **Anyone**, approve the permissions (Advanced → Go to project → Allow).
4. In the hub's **More → Setup**, paste the Web app URL and the committee password and press **Connect** (first time only).
5. Send the hub link with the right password, privately on WhatsApp. The sheet's address is built into the page (`SYNC_URL` in index.html), so every visitor is asked for a password. The address alone gives no access.

To change a password: edit it in the script and deploy a new version. Everyone is asked for the new one at their next sync.

On a shared or borrowed phone, use **Log out** when done: it removes the hub's data from that phone.

## Member details form

Members fill in their own company, category, top 3 clients, payment reference, table question, photo and logo. No password: it is a Google Form.

1. Import the member list into the hub first (with sync on).
2. In Apps Script, choose **buildMemberForm** at the top and press **Run**. Approve the permissions.
3. In the Google Sheet, open the **Member form** tab and click **Edit the form**.
4. Add two questions of type **File upload**: **Your photo** and **Company logo** (images only, 1 file, 10 MB). Google cannot add upload questions by script.
5. In the hub, **Sync now**, then **Copy the form link** (Members or Setup) and share it with members.

Answers appear in **People → Members** by themselves, with Photo, Logo, Clients and Question ticks. Photos and logos are saved in a Drive folder only the sheet owner can open; share it with the creatives team. Uploading a file needs the member to be signed in to Google; anyone who is not can send theirs on WhatsApp.

Optional: **Event hub → Refresh readable tabs** in the sheet shows Tasks, Members, Budget and the rest as ordinary tabs.

## Load the members

In **Members** or **Setup & sync**, choose **Import members** and pick `members-PRIVATE.csv` (name, company, category, industry cluster, contacts) or the MCOM Buddy Report Excel (names only). With sync on, the list goes to the Google Sheet; it never goes to GitHub.

## Export the plan for review

**Playbook → Download the plan** produces one Markdown file with the plan, budget and venue terms. The member list and all phone numbers and email addresses are left out.
