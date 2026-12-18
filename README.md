# Job Application Tracker

A small AI-powered organiser for job hunting. Paste a job advert and the AI fills in the company, role, closing date, documents needed and key skills. Then keep track of every application in one place.

I built it because I'm applying for several internships and graduate programmes at once, and I kept losing track of deadlines and which documents each one needed.

## What it does

- **Fill in with AI:** paste a job ad and the AI pulls out the company, role, closing date, documents required and key skills. You check and edit the boxes before saving, so the AI is a helper, not the boss.
- **Track status:** To apply, Applied, Interview, Offer or Rejected.
- **Deadlines:** each application shows how many days are left, sorted with the nearest deadline first.
- **Document checklist:** tick off CV, ID copy, transcript and so on for each application.
- **Filter** the list by status.
- **Works without AI:** if there's no API key, you can type everything in by hand.
- Your data stays in your browser (localStorage). There is no server and no account.

## How the AI part works

1. The page sends the job ad text to the Anthropic Messages API with one instruction: reply with only a JSON object containing `company`, `role`, `deadline`, `documents` and `skills`.
2. The reply is parsed, and the values are placed into the form fields.
3. If anything fails (wrong key, no connection, unreadable reply), the page shows a short message and you fill the boxes in yourself.

## Run it

It's a single file with no build step.

1. Download `index.html` and open it in a browser, or visit the GitHub Pages link below.
2. Open **Settings: AI key** and paste your Anthropic API key (create one in the Anthropic Console).
3. Paste a job ad and click **Fill in with AI**.

## Deploy with GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings > Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
3. Your site will appear at `https://<your-username>.github.io/<repo-name>/`.

## About the API key

- The key is typed into the page and stored only in your own browser. It is never written into the code, so never commit a key to the repository.
- The page calls the API directly from the browser, which is fine for a personal tool but not for a public product. For a public version, move the call into a small backend that holds the key.
- The model name is a constant at the top of the script (`MODEL`), so it's easy to change.

## Built with

HTML, CSS and plain JavaScript (no framework), browser localStorage, and the Anthropic Messages API.

## Notes

- This project was built with help from an AI assistant (Claude), then reviewed and adapted by me.

## Ideas for next steps

- Export the list to CSV.
- Add notes and an interview date to each application.
- Remind me when a deadline is within 3 days.
- Move the API call into a small Node backend so the app can be shared safely.
