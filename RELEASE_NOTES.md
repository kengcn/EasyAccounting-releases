# Easy Accounting 0.2.4 (internal test)

English · [简体中文](RELEASE_NOTES.zh-CN.md) · [日本語](RELEASE_NOTES.ja.md)

Bookkeeping software for small companies in Japan. **This is an internal test version. It works for 30 days from the day you first open it, with every feature.** It is still being tested, so please do not rely on it alone for your real books.

**The app is now in English, Japanese and Simplified Chinese.** Files for your tax accountant are always in Japanese.

## Download

| File | SHA-256 |
|---|---|
| [`EasyAccounting-InternalTest-0.2.4-30d.zip`](https://github.com/kengcn/EasyAccounting-releases/releases/download/v0.2.4-internal-test/EasyAccounting-InternalTest-0.2.4-30d.zip) | `3ad25aa8e488be3254b1ed3452796f1580f92299e8b0ed77795edad55ee35be7` |

You need Windows 10 or 11 (64-bit). Extract the ZIP and double-click the installer. No administrator rights or sign-up needed. The installer is not digitally signed yet, so Windows may show a warning: see [Download and install](README.md#download-and-install).

## What changed since 0.2.3

- **English interface**: screens, messages, the built-in guide and the installer are now in English as well as Japanese and Chinese. Files for your tax accountant are still in Japanese.
- **Go back to the previous version**: if a new version causes trouble, you can return to the one before it from Settings. Your books, receipts and settings stay as they are.
- **New version notice**: the app checks GitHub when it starts, at most once a day, and tells you if there is a new version. It does not download or install anything by itself, and never sends your books. You can turn this off.
- **Outsourcing fees**: you can enter the tax you withheld, so the full fee and the tax you still owe are both recorded. If the app already remembers an outsourcing payment, it asks you once more.
- **Summary page**: fixed an unrelated message shown in the totals by tax rate when the consumption tax setting was "not sure". No amounts were affected.

**Already using an earlier version?** Quit the app from the top right, then run the new installer. Your books and settings stay. The 30 days still count from the day you first opened the app; they do not start again. Records you already made are not changed.

## After 30 days

You can no longer add new records. You can still view, export and back up your existing books.

## Known limitations

- Each bank and card company has its own CSV format, and we have not yet tested with real files from each of them. If a file cannot be read, tell us the bank name and the column headings. Please do not send real statements.
- The format of the year-end files has not been reviewed by a tax accountant yet. The app does not calculate taxes or file returns.
- If your backups are in a cloud folder that stops responding, choosing a folder or looking for backups may take a while.

## Feedback

Email [support@teikencoffee.com](mailto:support@teikencoffee.com). Please leave out company names, personal names and amounts, and do not attach your books or receipts.
