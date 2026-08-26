# AIM Quotation & Invoice Generator

A self-contained, offline-first quotation and invoice generator. No server, no
database, no login — everything runs in your browser and saves to your
device automatically. Works on desktop and mobile.

## Deploy to GitHub Pages (free hosting)

1. Create a new GitHub repository (e.g. `aim-quotes`).
2. Upload `index.html` from this folder to the root of that repository.
   - On GitHub: **Add file → Upload files**, drop in `index.html`, commit.
3. Go to the repo's **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Branch: `main`, folder: `/ (root)` → **Save**.
6. Wait a minute, then GitHub shows your live URL, something like:
   `https://<your-username>.github.io/aim-quotes/`
7. Open that link on your phone or laptop and use it like any website — you
   can even "Add to Home Screen" on mobile for an app-like icon.

That's it — no build step, no dependencies to install. It's a single HTML
file.

## First-time setup

Open the app and click **Business Settings** in the sidebar to enter your
business name, address, phone, email, GSTIN, contact person, quotation/
invoice numbering, default terms and conditions, and upload your logo, hero
photo, and seal/signature images. These are saved in your browser and used
on every quote paper automatically.

## Using it

- **Quotations & Invoices** — see every document you've created, search,
  filter by type/status, sort columns, and open, edit, or delete any of them.
- **New Quotation** — build a quotation or invoice: fill in client details
  and line items on the left, and the exact A4 quote-paper preview updates
  live on the right. Add discount, GST, adjustments, round-off, and advance
  payment as needed.
- From the form or the preview screen you can **download a PDF**, **print**,
  or **send via Gmail** (this downloads the PDF and opens a pre-filled Gmail
  compose window so you can attach it).
- Every client you save is remembered, so their name, address, phone, and
  email auto-fill next time you start typing their name.

## Backing up your data

Everything (quotations, invoices, saved customers, and your business
settings) lives only in this browser, on this device. If you clear your
browser data, switch browsers, or move to a new phone/computer, that data
won't follow automatically — so back it up:

1. Click **Backup & Restore** in the sidebar.
2. Click **Download full backup (.json)** — save this file somewhere safe
   (Google Drive, email to yourself, a USB drive, etc.). Do this regularly.
3. To move your data to another device/browser: open the app there, go to
   **Backup & Restore**, choose your saved `.json` file, and click
   **Restore & overwrite current data**.

There is no cloud account and no server — the backup file itself *is* your
database. Anyone with that `.json` file can see all your quotations and
customer details, so store it somewhere you control.

## Notes

- Works fully offline once the page has loaded once (except sending PDFs
  through Gmail, which needs an internet connection).
- The visual design, quote-paper layout, fonts, and colors are unchanged
  from the original template.
- This is a single-user tool — there's no login and no staff/technician
  accounts. If you need multi-user access control down the line, that would
  require an actual backend, which this static version intentionally
  doesn't have (so it can be hosted for free on GitHub Pages).
