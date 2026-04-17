# WavePilot

A free, browser-based tool for posting recurring expenses and one-off invoices directly into [Wave Accounting](https://www.waveapps.com/) — no installation, no server, no subscription required.

Built for small business owners who have predictable monthly expenses (subscriptions, memberships, phone bills, etc.) and want to avoid entering them manually every month.

---

## What it does

**Recurring Entries tab** — Set up templates for expenses that happen every month: vendor name, amount, currency (CAD or USD), which day of the month, which bank account or credit card to pay from, and which expense category to post to.

**Post Recurring tab** — Choose a date range (e.g. January–December 2026) and post all your recurring entries for those months in one click. USD entries are automatically converted to CAD using historical exchange rates from [Frankfurter](https://www.frankfurter.app/). Safe to run multiple times — duplicates are detected and skipped automatically.

**Post Invoice tab** — Download a PDF receipt or invoice from your email, drop it into the app, and it reads the vendor name, date, and amount for you. Confirm the details, pick your expense category, and post it straight to Wave.

---

## Getting started

### 1. Download the app

Download `wave-recurring-entries.html` and open it by double-clicking the file in Finder (Mac) or File Explorer (Windows). No installation needed — it runs directly in your browser.

### 2. Get a Wave API token

1. Go to the [Wave Developer Portal](https://developer.waveapps.com/hc/en-us/articles/360019762711-Manage-Applications)
2. Sign in with your Wave account
3. Create a new application (name and description can be anything; Redirect URI can be `http://localhost`)
4. Copy the **Full Access Token**

> ⚠️ Treat this token like a password. Anyone with it can access your Wave account. Do not share it or commit it to version control.

### 3. Connect and go

Paste your token into the app and click **Connect to Wave**. Your entries and settings are saved in your browser — you won't need to reconnect each time.

---

## Currency & exchange rates

Entries and invoices can be set to **CAD** or **USD**. When posting USD amounts, the app fetches the historical exchange rate for each transaction date from Frankfurter (a free, open exchange rate API). You can review and manually override any rate before posting.

---

## Security & privacy

- Your API token is stored only in your own browser's local storage. It is never sent anywhere except Wave's API.
- No data is stored on any server. Everything stays on your computer.
- The source code is open — you can read exactly what it does before using it.

---

## Requirements

- Any modern browser (Chrome, Firefox, Safari, Edge)
- A Wave account with at least one business
- A Wave Full Access Token (see above)
- Internet connection (to reach Wave's API and fetch exchange rates)

---

## PDF invoice limitations

The invoice reader works best with **digital PDFs** — the kind emailed to you by businesses. Scanned PDFs (photographed paper receipts) are not supported. If the vendor name isn't detected automatically, renaming the file before uploading (e.g. `Anthropic March 2026.pdf`) will fill it in correctly.

Wave's API does not support attaching files to transactions, so PDFs cannot be linked to entries inside Wave directly.

---

## License

MIT — free to use, modify, and share. See [LICENSE](./LICENSE) for details.
