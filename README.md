# DPU Monitor — Setup

A public website that tracks the Massachusetts DPU File Room: what the DPU did since yesterday, your watchlist dockets, every docket's full filing history and key dates, new dockets, and news headlines. GitHub runs the updates on its servers every day, so your laptop does not need to be on.

The site and the repository are public: anyone can see them. Everything on the site comes from public DPU records and public news headlines. Your personal list of dockets is kept as stars in your own browser, not on the site. Do not put personal notes in this project.

Setup takes about 30 minutes. The first data appears within about an hour, and the site fills in completely on its own within about a day.

---

## Step 1. Create a GitHub account

Go to https://github.com and sign up (free). Your username becomes part of the site's address: `https://USERNAME.github.io/dpu-monitor/`, and it shows on the repository. Choose a username that doesn't identify you if you'd rather the site not be tied to your name.

## Step 2. Create the repository

1. Click the **+** at the top right, then **New repository**.
2. Repository name: `dpu-monitor`
3. Choose **Public**.
4. Check **Add a README file**.
5. Click **Create repository**.

## Step 3. Upload the files

1. Unzip `dpu-monitor.zip` on your computer.
2. In the repository on GitHub, click **Add file** → **Upload files**.
3. Open the unzipped `dpu-monitor` folder. Select **everything inside it** (Ctrl+A), including the `.github` folder, and drag it into the browser window. Drag the contents, not the folder itself.
4. Click **Commit changes**.
5. Check that the repository now shows a `.github` folder. Click into it: it should contain `workflows/update.yml`. If the `.github` folder is missing, see "If the .github folder did not upload" at the end.

## Step 4. Two settings

1. **Settings** → **Actions** → **General**. Under **Workflow permissions**, choose **Read and write permissions**. Click **Save**.
2. **Settings** → **Pages**. Under **Build and deployment** → **Source**, choose **GitHub Actions**.

## Step 5. Start the first update

1. Click the **Actions** tab. If GitHub asks, click the button to enable workflows.
2. Click **Update DPU Monitor** on the left, then **Run workflow** → **Run workflow**.
3. The first run takes about 45 minutes. When it shows a green check, open `https://USERNAME.github.io/dpu-monitor/`.

The first run reads the newest dockets first. After that, it runs every 6 hours on its own until the whole File Room is covered (about a day), then once a day. A banner on the site says "Still building" until then.

**If the run fails with a red X:** click it and look at the log. If it says the DPU sent back its web page instead of data, the DPU is refusing requests from GitHub's servers. Send that message to Claude; there are other ways to run the update.

---

## Everyday use

**Your watchlist (private).** Click the ☆ next to any docket number: on the Overview, in Activity, in All dockets, or on a docket's page. A small panel opens where you tick the lists the docket belongs in, make a new list, and give the docket your own short name. Your lists appear under **My watchlist** on the Overview; **Edit lists** renames, reorders, or deletes them. Everything is saved in your browser only: it is not in the repository, and no visitor can see it. To use your lists on another device, choose **Edit lists → Move to another device**, which copies a link; open it on the other device and confirm. Send that link only to yourself. Clearing your browser data erases your lists, so keep the link somewhere private as a backup.

**Daily rechecks (optional, public).** `watchlist.txt` is no longer shown on the site. Dockets listed in it are rechecked every day even when they've been quiet (active dockets already are). It is public, so list only dockets you don't mind anyone seeing, or leave it empty.

**Upcoming dates (public).** `dates.txt` holds dates to show on the site, one per line: `26-62 | 2026-11-23 | Proposed information requests due`. Like everything in the repository, these are visible to anyone.

**News.** `news.txt` lists news searches. Only headlines and links are shown, with the source.

**Getting a docket's files.** Use the Docket Downloader (a separate small tool on your computer): it saves every file in a docket to C:\Dockets plus one text file for Claude.

## What the site shows

- **Since yesterday:** DPU orders, new dockets, appeals and reconsideration requests, notices, hearing officer memos, and approvals.
- **My watchlist:** your own lists, one card per docket with its estimated stage, last DPU action, upcoming dates, and latest filings.
- **DPU activity:** the last 45 days of DPU actions across all dockets, with filters.
- **All dockets:** every docket in the File Room, searchable by number, company, or topic.
- **Docket index:** from any docket page, a sortable, filterable table of every file in the docket, with a button to download it as an Excel spreadsheet with clickable links.
- **Docket pages:** every filing with its files, a filter, and a Key dates timeline (opening, notices, procedural schedule, technical conferences, hearings, briefs, orders, appeals, compliance).

**Stages are estimates.** The site infers Opened → Discovery → Hearings → Briefs → Order → Closed from filing types. Check the docket itself before relying on a stage.

## Good to know

- **How current it is.** Active dockets (any filing in the last 120 days, or open and opened in the last 3 years) and your watchlist are rechecked daily, along with new dockets. Every other docket is rechecked about once a month.
- **The DPU's server.** The update waits one second between requests to avoid burdening it. A daily run makes a few thousand requests.
- **If GitHub pauses the schedule.** GitHub may pause scheduled runs in a repository with no activity for 60 days and send you an email. The daily updates should count as activity; if it does pause, open the Actions tab and click **Enable workflow**.
- **Cost.** GitHub Actions and Pages are free for public repositories.

## If the .github folder did not upload

1. In the repository, click **Add file** → **Create new file**.
2. In the name box, type `.github/workflows/update.yml` (the slashes create the folders).
3. Open `update.yml` from the unzipped folder in Notepad, copy everything, and paste it into the large box.
4. Click **Commit changes**.
