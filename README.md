# Utang Ledger

A credit tracker for sari-sari store owners in the Philippines. Record what customers owe (utang), take partial payments, see who is overdue, and build a repayment record a lender could check.

Built as a Fulminare Winter Cohort capstone (Finance track).

**Live prototype:** https://fulmina.re/site/utang-ledger-5gms

## The problem

Sari-sari stores run on utang: informal credit given to neighbours and regulars. The records live in notebooks or memory, so owners lose track of who owes what, and they have no repayment history to show a lender. Without that history, a store with years of trade in its community is hard to lend to.

## Who it's for

Sari-sari store owners who have a smartphone and no bookkeeping tool. The first user is one owner who wants to stop losing money to forgotten utang.

## Who pays and how it makes money

- **Store owners:** free, so price does not block adoption.
- **Lenders (hypothesis, not yet tested):** microfinance and cooperative lenders pay for verified repayment records or for referrals to qualified borrowers.
- **Later:** a paid tier for inventory and sales tracking.

## What exists already

- **Paper notebooks:** free, but cannot be shared or checked.
- **General bookkeeping apps:** built for registered businesses with bank accounts, which most sari-sari owners lack.
- **E-wallets such as GCash and Maya:** record transactions, but not informal credit given to customers.

Utang Ledger targets the gap between these: a credit record for informal shops.

## What we'd do with funding

1. Accounts and cloud sync, so records survive a lost phone.
2. Real QR Ph payment matching through a payment partner, replacing the simulated Verify step.
3. A pilot with 20 to 30 stores in one barangay, measuring on-time repayment.
4. Data-sharing terms with one lender, with owner consent.
5. Tagalog and Cebuano labels.

## Status

Working prototype. A single page with no backend.

**Works now**
- Add utang, take partial payments, Verify, Remind, Delete
- Open, Paid and Customers views, search, CSV export

**Known limits**
- Data is stored in the browser (localStorage) on one device. Clearing browser data erases it.
- Verify is a simulation. Real QR Ph matching is not built.
- Remind only generates text. It does not send messages.
- There is no pilot data yet. The on-time rate is a demo figure, not a measured result.

## Run it locally

Open `index.html` in a browser. There is no build step.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript)
- `README.md`: this file
