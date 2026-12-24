# Bank Book & Daily Expense – Version 2.0

Offline-first Android app starter for personal and small-business bookkeeping.

## Included in V2
- Cash and multiple bank / wallet accounts
- Income, expense and opening-balance entries
- Personal / Business transaction tagging
- Account-to-account transfers (paired debit and credit records in one DB transaction)
- Customer / supplier party name on entries and basic party activity view
- Edit transactions by tapping; delete by long-press
- Current-month income / expense summary
- CSV export through Android share sheet
- Manual offline database backup and restore using Android document picker
- English, Gujarati and Hindi UI labels
- SQLite local storage; no network permission and Android cloud backup disabled

## Build
1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Open this folder (`BankBookExpenseV2`) in Android Studio.
3. Let Gradle sync. Use JDK 17.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Debug APK output: `app/build/outputs/apk/debug/app-debug.apk`.

## Important notes
- This is a source-code delivery; an APK is not included because this environment cannot run the Android SDK/Gradle build and sign/verify an APK.
- Before relying on it for formal accounts, test it with sample records and keep backup copies in a safe location.
- The party ledger is a basic transaction activity view, not a full double-entry receivables/payables ledger.
- Transfers are represented as equal expense/income entries in different accounts, so consolidated balance remains unchanged. For a production accounting release, use a dedicated transfer table and reconciliation tests.
- Backup is a raw SQLite database file. Restore only a backup created by this app; restoring replaces the current local database.
- The app does not connect to bank accounts or fetch transactions automatically.
