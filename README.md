# GEM — Privacy Policy & Delete Account

Static pages for GEM (`com.groupeight.gem`), hosted on Render from this repository.

## Pages

| File | Purpose | URL on Render |
|---|---|---|
| `index.html` | Privacy Policy | `https://<your-render-domain>/` |
| `delete-account.html` | Delete Account request page | `https://<your-render-domain>/delete-account.html` |

The two pages are kept separate and link to each other.

## Configure before deploying

In `delete-account.html`, set `SUPPORT_EMAIL` near the bottom in the `<script>` block to the inbox that should receive account deletion requests (currently `epraise527@gmail.com`).

## Deploy on Render

1. Create a **Static Site** in Render connected to this repository.
2. Build Command: *(leave blank)*
3. Publish Directory: `.` (or `./`)
4. Use the site URL as:
   - **Privacy policy URL** (Google Play) → `https://<your-render-domain>/`
   - **Account deletion URL** (Google Play) → `https://<your-render-domain>/delete-account.html`
