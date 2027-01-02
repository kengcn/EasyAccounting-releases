# User guide

English · [简体中文](GUIDE.zh-CN.md) · [日本語](GUIDE.ja.md)

[Back to the home page](README.md)

This guide covers the main steps from installation to year-end. Button names are given as they appear in English. To use English, click **English** at the top right of the app. For detailed examples, open **Guide** at the top right.

## The first time you open it

1. Click **Create new books**. The company name and the month your fiscal year ends are enough to start. You can skip the rest and fill it in later under **Settings**.
2. **Accounts**: add the company's bank accounts and cards. Enter only the bank name, not the account number.
3. **Opening balances**: what the company had and owed before the first transaction on the day you start. Leave blank anything you do not know. You can still keep records.
4. **Backup**: choose where to keep backups. See "Where your data is kept" below.

## Day to day

- **Cash**: on the same day, record cash received, cash paid, company card purchases and anything a director paid for the company. Do not record bank account transactions here.
- **Receipts**: you can add a photo or PDF of a receipt or invoice while recording. If you have no time to record it now, press **Save receipt, record later**. Keep the paper originals as you do now.
- **Mistakes**: open the record in **Books**, write a reason and press **Void this entry**. The original stays visible but no longer counts in the totals.

## Once a month

1. Download the CSV files from your bank and card company websites, then choose them under **Import**. If you import the wrong file, you can undo the whole batch.
2. Under **To confirm**, say what each item was. Cash withdrawals, transfers between your own accounts and card repayments are not income or expenses. Follow the choices on the screen.
3. Check that the balance on the Import page matches your bank, then look at **Summary**.

## Year-end

Under **Year-end**, export the Excel file and the journal CSV and give them to your tax accountant. You can then enter the accountant's adjustments and lock the year. Always follow your tax accountant on tax questions.

## Where your data is kept

The app and your data are kept separately. Reinstalling, updating or uninstalling the app does not touch your data.

| | Recommended place | Note |
|---|---|---|
| Books | This computer's drive, in the default folder | Synced folders such as OneDrive, iCloud or Dropbox, and network drives, cannot be used |
| Backups | Another drive or a cloud folder | In the cloud, turn on encryption and write the password down somewhere else. Without it, the backup cannot be opened |
| Receipts | A folder on this computer | A cloud folder also works, but anyone with access to it can see the receipts |

## Updating and uninstalling

- **Update**: click **Quit** at the top right, then double-click the new installer. Your books, backups and settings stay.
- **Checking for a new version**: the app checks when it starts, at most once a day, and shows a line at the top of the screen if there is one. You download and install it yourself. At the bottom of **Settings** you can check right away or turn this off. It only reads the public version list on GitHub and never sends your books or company details.
- **Going back**: if a new version causes trouble, click **Go back to …** at the bottom of **Settings** to return to the previous version. Only the program changes; everything you recorded after updating stays. If the previous version cannot read your current books, the app says so and does not go back.
- **Uninstall**: Windows Settings → Apps → Easy Accounting. Your books and backups stay. If you no longer need them, delete the `EasyAccounting` folder in your user folder yourself.

## If something goes wrong

| Problem | What to do |
|---|---|
| Windows blocks the installer and there is no "Run anyway" | Do not turn off your protection and do not install. Email [support@teikencoffee.com](mailto:support@teikencoffee.com) |
| The app says a backup has not finished | You can keep recording. Check that the backup drive or cloud folder is connected |
| The books will not open | Follow the instructions on the screen. If needed, you can restore from a backup |
| A bank CSV cannot be read | Email the bank name and the column headings to [support@teikencoffee.com](mailto:support@teikencoffee.com). Do not send real statements |
| The page does not open and you need the activity log | Look for `EasyAccounting-log.txt` in the `EasyAccounting` folder in your user folder |
