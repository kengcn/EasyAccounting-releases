# Easy Accounting

English · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

Bookkeeping software for small companies in Japan (up to 10 people). You do not need to know accounting. On your own computer you can record cash, import bank and company card statements, and keep receipts. At year-end you can prepare the files for your tax accountant.

**This is an internal test version.** It works for 30 days from the day you first open it, with every feature. It is still being tested, so please do not rely on it alone for your real books.

**The app is in English, Japanese and Simplified Chinese.** You can switch at any time. Files for your tax accountant are always in Japanese.

## What it does

- **Cash records**: enter the date, amount and purpose. The app works out the debit and credit sides.
- **Bank and company card CSV import**: duplicates are skipped, and items that come up every month are filled in for you next time.
- **Receipts**: attach photos or PDFs of receipts and invoices to the matching record.
- **Reports**: see income and spending, cash and bank balances, and where the money goes at any time.
- **Year-end files**: export an Excel file and a journal CSV for your tax accountant.
- **Backup**: automatic backups to a place you choose, with optional encryption.

The app does not calculate taxes or file returns.

**Your books stay on your own computer.** The app opens in your browser, but it is not a website. There is no sign-up or login, and your books and company details are never sent anywhere. When it starts, the app checks GitHub for a new version (at most once a day; you can turn this off).

## Download and install

You need Windows 10 or 11 (64-bit). No other software or administrator rights are needed.

1. Download `EasyAccounting-InternalTest-<version>-30d.zip` from [Releases](https://github.com/kengcn/EasyAccounting-releases/releases).
2. Right-click the ZIP, choose "Extract All", then double-click the installer inside.
3. The installer is not digitally signed yet, so Windows may show "Windows protected your PC". Check that you downloaded the file from the link above, then choose "More info" and "Run anyway". If you are not sure, do not install it.
4. Click **Install**, then **Open**. From then on, use the Easy Accounting icon on your desktop.

The release page lists the SHA-256 of the ZIP. To check your download, run `Get-FileHash <file name>` in PowerShell.

To learn how to use it, see the [user guide](GUIDE.md). The app also has a built-in **Guide** at the top right.

## After 30 days

You can no longer add new records, but you can still view, export and back up your existing books. A new version we release will open the same books. Its release notes will say whether and how you can keep adding records.

## Feedback

Email [support@teikencoffee.com](mailto:support@teikencoffee.com) in English, Japanese or Chinese. Tell us the version, what you did and what you saw. If you like, attach the activity log (**Download activity log** at the top of the page).

**Please leave out company names, personal names and amounts**, and do not attach your books, receipts or screenshots of real records. The activity log contains none of these, and you can open it and check before sending.

The source code is not public.
