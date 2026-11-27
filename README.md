# Mailroom Router

A phone-first mail scanning app for a mail center that serves **Anytime Mailbox**, **iPostal1** and **PostScan Mail** customers from one counter. Scan a batch of mail, and each piece is read by AI, matched to the right service and box, and given a mail ID.

Live app (private claude.ai artifact): https://claude.ai/artifact/QxxZjQgQRhTsntbcuCxHET

## How it works

1. **Scan.** Snap one piece with the camera, or select a whole batch of photos from the camera roll. Up to 4 pieces laid flat in one photo also works.
2. **Read.** Photos go to Claude (fastest model tier) in groups of up to 4, two groups at a time. It returns the recipient name, company, suite/PMB/box number, sender, mail type, an urgent flag (checks, IRS, legal, certified) and the piece's position in the photo.
3. **Route.** The reading is matched locally against your box lists for the three services:
   - The box number picks the service. If the same box number exists at two services, the name breaks the tie, then any address words you configured (e.g. `PMB`).
   - With no box number, a strong name match routes the piece.
   - Boxes not on any list fall back to per-service box-number ranges you configure.
   - Anything uncertain goes to **Review**, where one tap on a suggested box assigns it.
4. **Mail ID.** Routed pieces get an ID like `ATM-1125-7KQ2` (service prefix, month and day, 4 random characters with no look-alike characters), shown with the box holders, box notes and today's count for that box.
5. **Upload.** The Upload tab groups ready pieces by service. Export a `.zip` of cropped photos named `box_mailID.jpg` plus a CSV, then upload them in that service's operator portal.
6. **Pull the service's mail IDs.** Tap **Pull mail IDs**. For each service, the app opens that portal's received-mail page in the Claude desktop app's built-in browser, where you're already signed in, and reads the page text. Claude then matches the portal's rows to your scans by box number, recipient and time order, and saves each service's real mail ID on the piece. You can also type or correct an ID on any piece.

## Why pulling IDs works this way

None of the three services offers an operator API that creates or lists mail items:

- **Anytime Mailbox:** the [Operator API](https://docs.anytimemailbox.com/operator-api/) (v1.2.0) covers renters, mailboxes, authorized recipients and service plans, but has no mail-item endpoints.
- **PostScan Mail:** the [Developer API](https://github.com/PostScanMail/api-docs) lists items with a `mail_id`, but it uses a customer's own account key, not an operator key.
- **iPostal1:** has no public API.

So the app reads the IDs from the same portal pages you use, instead of an API.

## Limits

- Uploading into the portals is still manual, through the per-service export.
- **Pull mail IDs** works only when the page is opened in the Claude desktop app by the artifact's owner, and you need to sign in to each portal once in that app's browser. Set each portal's received-mail page in **Service settings**. On a phone, the button is replaced by a note.
- A piece can only be matched once it appears on the portal page you set, so use a page that shows recent mail.
- AI reading uses the viewer's own Claude usage, and the first scan asks for permission.
- Photos are stored with the artifact for Editors and Owners. For other viewers they stay on the device until exported.

## Setup

1. Export each service's customer list as CSV from its operator portal.
2. On the **Boxes** tab, tap **Import CSV** once per service. Columns are detected by header: a `Box`, `Suite` or `PMB` column is required; `Name` (or `First` + `Last`), `Company`, `Additional recipients`, `Notes` and `Service` are used if present.
3. In **Service settings**, enter your store's street address so the AI never reads the building number as a box number. Optionally add box ranges, address words and portal links per service.

## Code

Everything is in [`mailroom-router.html`](mailroom-router.html): one file of HTML, CSS and vanilla JS, with JSZip loaded from cdnjs. It's built to run as a claude.ai artifact and uses these runtime capabilities:

| Capability | Used for |
|---|---|
| `sample` (images) | Reading envelopes with Claude vision |
| `db` | Box lists (`roster/<service>`), settings (`config/settings`), scanned mail (`mail/<id>`) |
| `assets` | Storing cropped envelope photos |
| `downloads` | Exporting the per-service `.zip` and `.csv` |
| `user` | Write permissions and who scanned each piece |
| `mcp` (`host:claude_browser`: `navigate`, `get_page_text`) | Reading each portal's received-mail page to pull the service's mail IDs |

Opened outside claude.ai, the page runs in preview mode with example boxes and no AI or saving.

To update the live artifact, edit the file and republish it to the same artifact URL.
