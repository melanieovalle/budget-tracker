# Budget Tracker PWA: Version 1 Spec

A personal finance tracker that installs on a phone's home screen. Each person has their own private budget stored on their own phone, with no account or login.

## 1. Goals

- Log a transaction in a few seconds, including from an iPhone Back Tap shortcut.
- See each month's income, expenses, savings, and debt as actual vs. budget, like the original spreadsheet.
- Each month, prompt the user to confirm or change the budget, add categories, and update goals.
- Work for more than one person, with fully separate data per phone.

## 2. Users and data

- Two users to start: the owner and their mom. Each installs the app on their own phone.
- No accounts, no login, no server. All data stays on the device.
- Because there is no sync, v1 must include **Export backup** and **Import backup** (a single JSON file) so data can be saved and restored.
- Money is stored as whole cents (integers) to avoid rounding errors. Dates are stored as ISO strings (YYYY-MM-DD).

## 3. Platform and tech stack

- Progressive Web App (PWA), installed via Safari > Share > Add to Home Screen.
- Suggested stack: React + Vite, IndexedDB through Dexie (not localStorage), Chart.js for charts, and vite-plugin-pwa for the manifest and offline support.
- Hash-based routing (for example `#/add`) so it works on GitHub Pages.
- Hosting: GitHub Pages (free).
- The app must work offline after the first load.
- Mobile-first layout. Safe-area padding for the iPhone notch and home bar.

## 4. Screens

Bottom tab bar: **Dashboard, Transactions, Add (center), Budget, Goals**. Settings is a gear icon on the Dashboard.

### Dashboard

- Month switcher at the top (previous / next month).
- Summary cards: Income, Expenses, Savings, Debt Paid, each showing actual vs. budget.
- Total Left to Spend (actual income minus actual expenses, savings, and debt) and Total Left to Budget (budgeted income minus budgeted outflows).
- Actual vs. Budget bar chart, Spending Breakdown pie (fixed vs. variable), and Payment Methods chart.

### Add

- Large amount field with number pad, category chips grouped by type, payment method picker, optional note, date defaulting to today.
- Opens directly at `#/add` so a Shortcut can launch it.
- Save returns a quick confirmation and clears the form.

### Transactions

- List grouped by day for the selected month. Search and filter by category or payment method.
- Tap to edit or delete.

### Budget

- Sections: Income, Savings, Fixed Expenses, Variable Expenses, Debts.
- Each category row shows Actual, a progress bar, and Budget. The percentage turns red when over budget.
- Tap a row to edit the budget amount. Add, rename, and archive categories here.

### Goals

- Each goal has a name, target amount, optional deadline, optional monthly saving target, and a progress bar.
- A goal can be linked to a savings category (progress comes from transactions in that category) or tracked with manual contributions.

### Settings

- Edit payment methods, export and import backup, and a button to re-run the monthly review.

## 5. Visual style

Soft pastel palette from the original spreadsheet:

- Peach `#FCDDB8` (title, debts)
- Pink `#F8C8CF` (charts, headers)
- Green `#C9E8D2` (income, savings)
- Lavender `#D9D4F7` (fixed and variable expenses)
- Yellow `#FFEBB0` (summary cards)
- Blue `#C9DCF5` (totals)

Light pastel fills with thin borders, rounded corners, and a dark readable text color. Support dark mode if time allows.

## 6. Monthly review flow

On the first app open in a new month (when `lastReviewedMonth` is earlier than the current month), show a short guided flow:

1. **Budget:** "Is your budget the same as last month?" Yes copies every amount forward. No opens the budget list so only the changes need to be made.
2. **Categories:** "Any new categories?" Add, rename, or archive categories.
3. **Goals:** ask "Do you have a goal for saving?" If yes, set or update it (name, target amount, optional deadline, and a monthly saving target). Also show progress on existing goals.
4. **Confirm:** save, set `lastReviewedMonth`, and go to the Dashboard.

The user can tap "Remind me later" to skip, and the prompt appears again on the next open. The flow should never block logging a transaction.

## 7. Data model

- **Category:** id, name, type (income | savings | fixed | variable | debt), archived (boolean), sortOrder
- **MonthBudget:** month (YYYY-MM), categoryId, amountCents
- **Transaction:** id, date, amountCents (always positive), categoryId, paymentMethod, note
- **Goal:** id, name, targetCents, deadline (optional), monthlyTargetCents (optional), linkedCategoryId (optional), manualContributions (list of date + amountCents)
- **Settings:** paymentMethods (list), lastReviewedMonth

Rules:

- Archiving a category hides it from pickers but keeps old transactions and past budgets intact. Archived categories still appear in past months' budgets.
- Renaming a category updates it everywhere, because transactions reference the category id, not its name.
- Actual amounts are always calculated from transactions, never stored.
- Payment Methods chart counts expenses only (fixed and variable).

## 8. Default categories

- **Income:** Job 1, Interest Gained
- **Savings:** Savings Account 1
- **Fixed:** Rent, Internet, Phone Bill, Utilities
- **Variable:** Groceries, Shopping, Travel, Transportation, Gifts, Health, Donations, Dining Out, Misc.
- **Debts:** Credit Card
- **Payment methods:** Credit Card, Debit Card, Cash

All of these are placeholders and fully editable. Default budget amounts are zero.

## 9. Back Tap logging

The PWA cannot create its own Back Tap action. Instead:

1. In the iPhone Shortcuts app, create a shortcut with one action: **Open URL** pointing to the app's `#/add` address.
2. In Settings > Accessibility > Touch > Back Tap, set Double Tap to that shortcut.

Acceptance test: double-tapping the back of the phone opens the Add screen with the amount field focused.

## 10. Out of scope for v1

Bank connections, accounts and cloud sync, recurring transactions, receipts and photos, multi-currency, native iOS app, push notifications, daily reminders.

## 11. Build order

1. Project skeleton, PWA manifest, offline support, and the data layer (IndexedDB).
2. Add screen and Transactions list.
3. Categories and the Budget screen.
4. Dashboard with charts.
5. Monthly review flow.
6. Goals.
7. Export and import backup.
8. Deploy to GitHub Pages, set up the Back Tap shortcut, and test on a real iPhone.
9. Give it to the second user, collect feedback, and fix the rough edges.
