# Country ranking for the plant-microbiome vocabulary survey

Every 15 minutes, GitHub runs `update_leaderboard.py`. It reads the survey's public statistics page on
LimeSurvey (only the country question is published there), draws the ranking and writes a
thank-you page with the chart into `docs/`. LimeSurvey sends participants to that page when they
submit the survey. Nothing has to be done by hand once it is set up.

## Setup (about 15 minutes, once)

1. **Pick the address.** Create a GitHub account if needed, and a new public repository named
   `terminology-ranking`. The page will live at
   `https://<account>.github.io/terminology-ranking/`.
2. **Upload the files** of this folder (Add file > Upload files). If the hidden folder `.github`
   does not come along, use Add file > Create new file, type the name
   `.github/workflows/leaderboard.yml`, and paste the content of that file.
3. **Tell it where the survey is.** Settings > Secrets and variables > Actions > Variables tab >
   New repository variable:
   - `LIMESURVEY` = `https://limesurvey.zhaw.ch`
   - `SURVEY_ID` = the survey ID LimeSurvey shows after import
   - `INVITATIONS_SENT` = number of personal invitations sent from our own address lists so far
     (e.g. `250`). Edit it after each batch of invitations (pencil icon next to the variable);
     the engagement percentage on the page uses it. Leave it out to show the counts without a
     percentage. Sign-ups through the general link or QR code are counted separately and need
     nothing here.
4. **Allow it to save the page.** Settings > Actions > General > Workflow permissions >
   "Read and write permissions".
5. **First run.** The survey must be imported and activated first. Then Actions tab >
   "Update country ranking" > Run workflow. After a minute, `docs/` holds `index.html`,
   `leaderboard.png` and `leaderboard.json`.
6. **Publish the page.** Settings > Pages > Build and deployment > Deploy from a branch >
   branch `main`, folder `/docs` > Save. The page appears at the address from step 1 within
   a few minutes.
7. **Point the survey at it.** In `build_survey.py`, set `RANKING_PAGE_URL` to that address and
   rebuild; or, in LimeSurvey, Survey settings > Text elements > End URL.

## Good to know

- The ranking counts participants per country, including people who have started but not
  finished: that is what LimeSurvey's public statistics provide.
- Every country with at least one participant is shown (`MIN_PARTICIPANTS = 1`).
  `TOP_N = 5` shows only the top five.
- GitHub's own schedule (the `cron` line in `.github/workflows/leaderboard.yml`) is throttled:
  set to every 15 minutes, it actually ran every 5 to 12 hours. It is now only an hourly backup;
  the regular trigger comes from outside (see "Regular updates from the NAS" below). The published
  page is cached for about 10 minutes, so updates more often than every 10 minutes show no gain.
- When the statistics cannot be read (survey inactive or deleted, LimeSurvey unreachable), the run
  ends without error and leaves the page as it is; the run's summary shows a yellow warning
  "Ranking not updated" with the reason. No failure e-mails while the survey is switched off.
- The statistics page itself is not linked anywhere, but anyone who knows its address can open
  it, and it lists every country, including those with one participant.
- If the first run fails with a connection error, the ZHAW server refuses requests from outside;
  the same script can then run on any ZHAW machine with a scheduler and a place to publish
  `docs/`.
- GitHub pauses hourly jobs in a public repository after 60 days without any change to it. The
  job saves the page whenever the ranking changes, so this only matters after a long quiet spell:
  the Actions tab then offers to switch it back on.

## Regular updates from the NAS

A "Run workflow" request through the GitHub API starts within a minute, unlike the throttled
schedule. A Synology NAS (or any always-on computer) sends that request every 10 minutes. The NAS
only sends an outgoing request: nothing on it is opened to the internet, and GitHub keeps doing the
work and hosting the page.

1. **Token (GitHub).** Profile picture > Settings > Developer settings > Personal access tokens >
   Fine-grained tokens > Generate new token. Name: `NAS ranking trigger`; Expiration: after the
   end of the study; Repository access: Only select repositories > `terminology-ranking`;
   Permissions > Repository permissions > Actions: **Read and write** (nothing else). Generate and
   copy the token (it is shown only once).
2. **Token file (NAS).** Put the token alone on one line in a file that only the admin can read,
   e.g. `/volume1/scripts/gh_token` (SSH: `chmod 600 /volume1/scripts/gh_token`). Copy
   `trigger_ranking.sh` next to it.
3. **Task (NAS).** Control Panel > Task Scheduler > Create > Scheduled Task > User-defined script.
   General: user `root`. Schedule: daily, first run 00:00, repeat every 10 minutes, last run 23:50.
   Task settings > Run command: `sh /volume1/scripts/trigger_ranking.sh`. Optionally tick
   "Send run details by email" > "only when the script terminates abnormally".
4. **Check.** Select the task > Run. Within a minute the Actions tab shows a new run marked
   "workflow_dispatch" (or "Manually run by ..."). The script exits with an error and a short
   message if GitHub refuses the request (wrong or expired token, wrong path).

If the NAS is off, the hourly backup keeps the page roughly up to date. Revoke the token at the
end of the study (Settings > Developer settings > Fine-grained tokens > Delete).
# Country ranking for the plant-microbiome vocabulary survey

Every hour, GitHub runs `update_leaderboard.py`. It reads the survey's public statistics page on
LimeSurvey (only the country question is published there), draws the ranking and writes a
thank-you page with the chart into `docs/`. LimeSurvey sends participants to that page when they
submit the survey. Nothing has to be done by hand once it is set up.

## Setup (about 15 minutes, once)

1. **Pick the address.** Create a GitHub account if needed, and a new public repository named
   `terminology-ranking`. The page will live at
   `https://<account>.github.io/terminology-ranking/`.
2. **Upload the files** of this folder (Add file > Upload files). If the hidden folder `.github`
   does not come along, use Add file > Create new file, type the name
   `.github/workflows/leaderboard.yml`, and paste the content of that file.
3. **Tell it where the survey is.** Settings > Secrets and variables > Actions > Variables tab >
   New repository variable:
   - `LIMESURVEY` = `https://limesurvey.zhaw.ch`
   - `SURVEY_ID` = the survey ID LimeSurvey shows after import
4. **Allow it to save the page.** Settings > Actions > General > Workflow permissions >
   "Read and write permissions".
5. **First run.** The survey must be imported and activated first. Then Actions tab >
   "Update country ranking" > Run workflow. After a minute, `docs/` holds `index.html`,
   `leaderboard.png` and `leaderboard.json`.
6. **Publish the page.** Settings > Pages > Build and deployment > Deploy from a branch >
   branch `main`, folder `/docs` > Save. The page appears at the address from step 1 within
   a few minutes.
7. **Point the survey at it.** In `build_survey.py`, set `RANKING_PAGE_URL` to that address and
   rebuild; or, in LimeSurvey, Survey settings > Text elements > End URL.

## Good to know

- The ranking counts participants per country, including people who have started but not
  finished: that is what LimeSurvey's public statistics provide.
- Countries with fewer than 3 participants are left out of the chart (`MIN_PARTICIPANTS`).
  `TOP_N = 5` shows only the top five.
- The statistics page itself is not linked anywhere, but anyone who knows its address can open
  it, and it lists every country, including those with one participant.
- If the first run fails with a connection error, the ZHAW server refuses requests from outside;
  the same script can then run on any ZHAW machine with a scheduler and a place to publish
  `docs/`.
- GitHub pauses hourly jobs in a public repository after 60 days without any change to it. The
  job saves the page whenever the ranking changes, so this only matters after a long quiet spell:
  the Actions tab then offers to switch it back on.
