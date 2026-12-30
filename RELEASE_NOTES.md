# Easy Accounting 0.2.3 (internal test)

English · [简体中文](RELEASE_NOTES.zh-CN.md) · [日本語](RELEASE_NOTES.ja.md)

Bookkeeping software for small companies in Japan. **This is an internal test version. It works for 30 days from the day you first open it, with every feature.** It is still being tested, so please do not rely on it alone for your real books.

**The app itself is in Japanese and Simplified Chinese only.** There is no English interface yet.

## Download

| File | SHA-256 |
|---|---|
| [`EasyAccounting-InternalTest-0.2.3-30d.zip`](https://github.com/kengcn/EasyAccounting-releases/releases/download/v0.2.3-internal-test/EasyAccounting-InternalTest-0.2.3-30d.zip) | `5bcc5fb48682b072125b198c75bc798408fd404fcdf0c1b5bb63a00c3912e9fc` |

You need Windows 10 or 11 (64-bit). Extract the ZIP and double-click the installer. No administrator rights or sign-up needed. The installer is not digitally signed yet, so Windows may show a warning: see [Download and install](README.md#download-and-install).

## What changed since 0.2.2

- **Pay and tax accountant fees**: the app asks how much tax you withheld, so the full amount and the tax you still owe are both recorded.
- **Loan repayments**: the app asks for the interest and records it separately from the principal.
- **Social insurance**: a payment made before the first month's pay is entered now waits for that pay.
- **Cash**: you can now record paying back a director, money a director puts in, expensive equipment and deposits.
- **Refunds to customers** now reduce your sales.
- **Paying back a director** who paid for something is no longer filled in as director's pay.

**Already using 0.2.2?** Quit the app from the top right, then run the new installer. Your books and settings stay. The 30 days still count from the day you first opened the app; they do not start again. Records you already made are not changed.

## After 30 days

You can no longer add new records. You can still view, export and back up your existing books.

## Known limitations

- Each bank and card company has its own CSV format, and we have not yet tested with real files from each of them. If a file cannot be read, tell us the bank name and the column headings. Please do not send real statements.
- The format of the year-end files has not been reviewed by a tax accountant yet. The app does not calculate taxes or file returns.
- If your backups are in a cloud folder that stops responding, choosing a folder or looking for backups may take a while.

## Feedback

Email [support@teikencoffee.com](mailto:support@teikencoffee.com). Please leave out company names, personal names and amounts, and do not attach your books or receipts.
