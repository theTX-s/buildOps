# BuildOps Finance App: Feature List

> **Purpose:** a master list of every feature the finance app could have, so we can pick from it and build gradually.
> **Status key:** `Done` · `Planned` (next up) · `Idea` (not yet prioritised) · `Later` (after the core is stable)
> **Note:** this is a proposal. Nothing here is committed scope. Each feature gets its own short design before it is built.

---

## 1. Accounts and access

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 1.1 | Sign up | Create an account with name, email, phone, and password | Done |
| 1.2 | Sign in / sign out | Log in and log out securely | Done (logout is broken, see ARCHITECTURE §9) |
| 1.3 | Session persistence | Stay logged in across visits via refresh token | Done |
| 1.4 | Forgot / reset password | Reset by email link or OTP | Idea |
| 1.5 | Change password | Update password while logged in | Idea |
| 1.6 | Email verification | Confirm email address on sign-up | Idea |
| 1.7 | Phone verification (OTP) | Confirm phone number by one-time code | Idea |
| 1.8 | Two-factor authentication | Authenticator app or SMS second factor | Later |
| 1.9 | Edit profile | Change name, phone, avatar, currency, time zone | Idea |
| 1.10 | Active sessions list | See logged-in devices and revoke any of them | Later |
| 1.11 | Account deletion | Delete account and all data, with confirmation and export first | Later |
| 1.12 | Social sign-in | Sign in with Google or Apple | Later |
| 1.13 | Biometric / PIN lock | Lock the app on mobile or inactivity | Later |
| 1.14 | Account lockout | Lock after repeated failed sign-ins | Idea |

## 2. Household and sharing (if we target families or teams)

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 2.1 | Workspaces / households | One space that holds shared finances | Idea |
| 2.2 | Invite members | Invite others by email to a workspace | Idea |
| 2.3 | Roles and permissions | Owner, editor, viewer | Idea |
| 2.4 | Shared accounts | An account visible and editable by several members | Idea |
| 2.5 | Private vs shared items | Keep some accounts or transactions private to one member | Idea |
| 2.6 | Activity log | Who added, edited, or deleted what, and when | Idea |
| 2.7 | Split expenses | Divide a bill between members and track who owes whom | Idea |
| 2.8 | Settle up | Record repayments between members | Idea |

## 3. Money accounts

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 3.1 | Create accounts | Bank, cash, wallet, card, savings, investment, loan | Planned |
| 3.2 | Opening balance | Set starting balance with a date | Planned |
| 3.3 | Current balance | Calculated from opening balance plus transactions | Planned |
| 3.4 | Multiple currencies | Hold accounts in different currencies | Idea |
| 3.5 | Exchange rates | Convert to a base currency for totals | Later |
| 3.6 | Credit card details | Credit limit, statement date, due date, available credit | Idea |
| 3.7 | Loan details | Principal, interest rate, term, EMI, outstanding balance | Idea |
| 3.8 | Archive / close account | Hide an account without deleting its history | Idea |
| 3.9 | Transfers between accounts | Move money so both sides stay balanced | Planned |
| 3.10 | Reconcile balance | Compare app balance with the bank statement and fix differences | Idea |
| 3.11 | Bank statement import | Upload CSV/OFX/QIF statements from the bank | Idea |
| 3.12 | Bank feed connection | Automatic transaction sync through an open-banking provider | Later |

## 4. Transactions

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 4.1 | Add income | Record money received with date, amount, source, and account | Planned |
| 4.2 | Add expense | Record money spent with date, amount, merchant, category, and account | Planned |
| 4.3 | Edit transaction | Change any field, with the change kept in history | Planned |
| 4.4 | Delete transaction | Remove a transaction (soft delete, can be restored) | Planned |
| 4.5 | Transaction list | Searchable, sortable, and paginated list | Planned |
| 4.6 | Filters | Filter by date range, account, category, amount, type, tag | Planned |
| 4.7 | Full-text search | Search by merchant, note, or tag | Idea |
| 4.8 | Notes and attachments | Add a note and attach a receipt photo or PDF | Idea |
| 4.9 | Tags | Free-form labels such as "work trip" or "gift" | Idea |
| 4.10 | Split transactions | One payment spread across several categories | Idea |
| 4.11 | Multi-currency transactions | Record a purchase in a foreign currency with the converted amount | Later |
| 4.12 | Bulk edit | Change category or tag on many transactions at once | Idea |
| 4.13 | Duplicate detection | Warn when a transaction looks like an existing one | Idea |
| 4.14 | Refunds and reversals | Link a refund to the original purchase | Idea |
| 4.15 | Cash flow direction | Mark transactions as money in, out, or transfer | Planned |

## 5. Categories and merchants

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 5.1 | Default categories | Food, transport, housing, utilities, health, entertainment, and so on | Planned |
| 5.2 | Custom categories | Create, rename, archive, and nest categories | Planned |
| 5.3 | Sub-categories | Two-level category tree | Idea |
| 5.4 | Auto-categorisation | Suggest a category from the merchant name | Idea |
| 5.5 | Learned rules | Remember the user's corrections and apply them next time | Idea |
| 5.6 | Merchant directory | Standard names and logos for common merchants | Later |
| 5.7 | Category icons and colours | Visual identity for each category | Idea |

## 6. Budgets

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 6.1 | Monthly budget per category | Set a spending limit for a category and month | Planned |
| 6.2 | Budget progress | Spent vs limit, with remaining amount and days left | Planned |
| 6.3 | Rollover | Unused budget carries into next month (optional) | Idea |
| 6.4 | Zero-based budgeting | Give every rupee or dollar a job before the month starts | Idea |
| 6.5 | Envelope budgeting | Set aside money into named envelopes | Idea |
| 6.6 | Copy last month's budget | One-tap starting point | Idea |
| 6.7 | Budget templates | Start from a 50/30/20 or similar template | Idea |
| 6.8 | Overspend warnings | Alert at 80% and 100% of a budget | Idea |
| 6.9 | Budget vs actual report | Compare planned and actual per category | Idea |

## 7. Income and cash flow

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 7.1 | Income sources | Salary, freelance, rent, dividends, and other sources | Idea |
| 7.2 | Monthly surplus or deficit | Income minus expenses per month | Planned |
| 7.3 | Cash flow forecast | Projected balance for the next 30, 60, or 90 days | Idea |
| 7.4 | Upcoming bills view | What is due in the next two weeks | Idea |
| 7.5 | Low-balance warnings | Alert when an account is projected to go negative | Idea |
| 7.6 | Paycheck planner | Split a salary across bills, savings, and spending | Idea |

## 8. Recurring items

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 8.1 | Recurring transactions | Salary, rent, EMI, and subscriptions repeat on a schedule | Idea |
| 8.2 | Subscription tracker | List active subscriptions with cost and renewal date | Idea |
| 8.3 | Subscription cancel reminder | Remind before a free trial or renewal | Idea |
| 8.4 | Bill reminders | Notify before a bill is due | Idea |
| 8.5 | Auto-post or confirm | Choose whether recurring items post automatically or need confirmation | Idea |
| 8.6 | Price change detection | Flag when a subscription price goes up | Later |

## 9. Savings and goals

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 9.1 | Savings goals | Target amount, target date, and progress | Idea |
| 9.2 | Goal contributions | Put money towards a goal from an account | Idea |
| 9.3 | Required monthly saving | How much per month to hit a goal on time | Idea |
| 9.4 | Emergency fund tracker | Months of expenses covered by savings | Idea |
| 9.5 | Sinking funds | Save monthly for irregular costs such as insurance or travel | Idea |
| 9.6 | Milestones and celebrations | Acknowledge progress to keep users motivated | Later |

## 10. Debt management

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 10.1 | Debt list | All loans, credit cards, and money owed, in one place | Idea |
| 10.2 | Payoff plan | Snowball and avalanche strategies with payoff date | Idea |
| 10.3 | Interest cost | Total interest paid and projected | Idea |
| 10.4 | Extra payment simulator | Effect of paying more each month | Idea |
| 10.5 | Debt-to-income ratio | Monthly debt payments as a share of income | Idea |
| 10.6 | Money owed to you | Track loans given to friends or family and repayments | Idea |

## 11. Net worth, assets, and investments

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 11.1 | Net worth | Total assets minus total liabilities, over time | Idea |
| 11.2 | Asset list | Property, vehicles, gold, and other assets with estimated values | Idea |
| 11.3 | Investment holdings | Stocks, funds, bonds, and crypto with quantity and cost basis | Later |
| 11.4 | Portfolio value and return | Current value, gain or loss, and annualised return | Later |
| 11.5 | Asset allocation | Breakdown by asset class | Later |
| 11.6 | Market price updates | Refresh investment values from a price feed | Later |
| 11.7 | Manual valuation update | Update property or other values by hand | Idea |
| 11.8 | Retirement planner | Projection based on savings rate and assumed return | Later |

## 12. Dashboard and visualisation

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 12.1 | Home dashboard | Total balance, this month's spend, budget status, upcoming bills | Planned |
| 12.2 | Spending by category | Pie or donut chart for a chosen period | Planned |
| 12.3 | Income vs expense trend | Bar or line chart by month | Planned |
| 12.4 | Net worth over time | Line chart of net worth | Idea |
| 12.5 | Balance over time per account | Line chart per account | Idea |
| 12.6 | Category trend | How one category changes month to month | Idea |
| 12.7 | Top merchants | Where the money goes most often | Idea |
| 12.8 | Spending heatmap | Spending by day of week and time of month | Later |
| 12.9 | Sankey money flow | Income into categories and savings | Later |
| 12.10 | Period comparison | This month vs last month, or this year vs last year | Idea |
| 12.11 | Customisable widgets | Users choose which tiles appear on the dashboard | Later |
| 12.12 | Drill-down | Click a chart slice to see its transactions | Idea |

## 13. Financial metrics and insights

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 13.1 | Savings rate | Share of income saved each month | Planned |
| 13.2 | Expense ratio | Share of income spent, by category | Idea |
| 13.3 | Burn rate | Average monthly spend over the last 3 to 6 months | Idea |
| 13.4 | Runway | Months the current savings would last at current spend | Idea |
| 13.5 | Emergency fund ratio | Savings divided by monthly essential expenses | Idea |
| 13.6 | Financial health score | Single score from savings, debt, and budget adherence | Later |
| 13.7 | Plain-language insights | "Dining out rose 35% this month" | Later |
| 13.8 | Anomaly alerts | Unusual spend or a duplicate charge | Later |
| 13.9 | Benchmarks | Compare to typical spending for similar profiles (anonymised) | Later |

## 14. Decision support

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 14.1 | "Can I afford this?" check | Enter a purchase and see its effect on budget, balance, and goals | Idea |
| 14.2 | Purchase impact preview | Show how a planned expense changes the next 3 months | Idea |
| 14.3 | Wait-before-buying prompt | Optional cooling-off period for non-essential purchases | Idea |
| 14.4 | Buy vs save comparison | What a purchase would cost in future value if invested | Later |
| 14.5 | Loan comparison | Compare offers by total cost and monthly payment | Later |
| 14.6 | Scenario planner | "What if I save 10% more?" with projected outcomes | Later |
| 14.7 | Recommendations | Suggested next actions, such as moving money to savings | Later |
| 14.8 | Decision journal | Record a big financial decision and review it later | Later |

## 15. Alerts and notifications

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 15.1 | In-app notifications | Notification centre inside the app | Idea |
| 15.2 | Email notifications | Weekly summary, bill due, budget exceeded | Idea |
| 15.3 | Push notifications | Mobile or browser push | Later |
| 15.4 | Notification preferences | Choose which alerts to receive and how | Idea |
| 15.5 | Quiet hours | Suppress non-urgent alerts at night | Later |

## 16. Reports and export

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 16.1 | Monthly summary | Income, expenses, savings, and budget results for one month | Planned |
| 16.2 | Yearly summary | Annual totals, trends, and highlights | Idea |
| 16.3 | Custom date-range report | Any period, any filter | Idea |
| 16.4 | CSV export | Transactions and balances as CSV | Idea |
| 16.5 | PDF report | Shareable formatted report | Later |
| 16.6 | Tax summary | Totals grouped by tax-relevant categories | Later |
| 16.7 | Data backup export | Full export of the user's data | Idea |

## 17. Data entry and convenience

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 17.1 | Quick add | Add a transaction in two taps or fewer | Idea |
| 17.2 | Receipt scanning (OCR) | Read amount, date, and merchant from a photo | Later |
| 17.3 | Voice entry | "Spent 450 on groceries" | Later |
| 17.4 | Recent and favourite entries | Reuse common transactions | Idea |
| 17.5 | Keyboard-first entry | Fast entry on desktop | Idea |
| 17.6 | Import from spreadsheet | Map columns from a CSV or Excel file | Idea |
| 17.7 | Templates for entries | Save a repeatable entry as a template | Idea |

## 18. Customisation and settings

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 18.1 | Base currency | Set the currency used for totals | Planned |
| 18.2 | Date and number formats | Locale-aware formats | Idea |
| 18.3 | Start of month | Set the day the budget month begins (for example, salary day) | Idea |
| 18.4 | Fiscal year settings | Custom financial year start | Later |
| 18.5 | Theme | Light, dark, and system | Idea |
| 18.6 | Language / localisation | Multiple UI languages | Later |
| 18.7 | Accessibility | Screen reader support, keyboard navigation, colour-safe charts | Idea |

## 19. Security and privacy

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 19.1 | Encryption at rest | Protect sensitive financial data in the database | Idea |
| 19.2 | Field-level encryption | Extra protection for account numbers and notes | Later |
| 19.3 | Audit trail | Record reads and changes to financial data | Idea |
| 19.4 | Data privacy controls | Clear settings for what is stored and shared | Idea |
| 19.5 | Rate limiting | Protect sign-in and API endpoints | Idea |
| 19.6 | Masked account numbers | Show only the last four digits | Idea |
| 19.7 | Compliance review | Check against applicable data-protection rules before launch | Later |

## 20. Platform, operations, and quality

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 20.1 | Automated tests | Unit and integration tests in CI | Idea |
| 20.2 | Migration step in deploy | Apply database migrations as part of release | Idea |
| 20.3 | Multiple environments | Separate dev, uat, and production | Idea |
| 20.4 | Error monitoring | Capture and report unhandled errors | Idea |
| 20.5 | Usage analytics | Privacy-respecting product analytics | Later |
| 20.6 | Health check endpoint | Report API and database status | Idea |
| 20.7 | Mobile app | Native or responsive mobile experience | Later |
| 20.8 | Offline support | Add transactions without a connection and sync later | Later |
| 20.9 | Onboarding | Guided setup of accounts, categories, and first budget | Idea |
| 20.10 | Help and tooltips | In-app guidance on finance terms | Idea |

---

## Suggested first slice

These items together make a useful first release and depend on each other in this order:

1. Money accounts: 3.1, 3.2, 3.3, 3.9
2. Categories: 5.1, 5.2
3. Transactions: 4.1 to 4.5, 4.15
4. Dashboard basics: 12.1, 12.2, 12.3
5. Budgets: 6.1, 6.2
6. Metrics: 13.1, 7.2
7. Platform: 20.1, 20.2

## Open decisions

- Primary users: individuals, households, or small businesses. This decides whether section 2 comes early or late.
- Base currency and whether multi-currency matters for the first release.
- Whether to connect to banks (section 3.12) or rely on manual entry and statement import.
- Mobile first, or web first.
