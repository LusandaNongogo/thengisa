# Thengisa: One Sales Book For Cash And Digital

**Try it:** https://lusandanongogo.github.io/thengisa/

A browser demo for informal traders. Send a payment request, approve it on a simulated customer phone, record a cash sale, and see both in the day's sales book. All payments are simulated.

## The Two-Sale Walkthrough

1. Click **Start With An Empty Book**.
2. Send a **R35** payment request and leave it waiting. Sales today stay at R0,00, with R35,00 shown as waiting for payment.
3. Record **R20** in cash. Sales today: R20,00. Cash to count: R20,00.
4. Tap **Pay** on the customer phone. Sales today: R55,00, split into R20,00 cash and R35,00 digital.
5. Tapping Pay again does nothing. A request can only be recorded once.

There is still only R20 in the till. The R35 went straight to the trader digitally.

The same sequence doubles as the demo's test case.

## What's In It

- **Today So Far:** sales today, cash to count, money received digitally, and any request still waiting.
- **The Day's Book:** every paid sale in order, sales by hour, and CSV export.
- **Fee Comparison:** what it costs to accept one sale with a flat fee versus a percentage fee, across sale sizes from R10 to R350. Fees are illustrative, not quoted prices.

## How It Works

Plain HTML, CSS and JavaScript in one `index.html`, with no build step and no backend. Amounts are stored in cents so totals add up exactly. A payment request only enters the book once it is paid, and each request reference can be recorded only once. Resetting the book cancels any payment still confirming, so it cannot reappear afterwards. Totals, the hourly chart and the ledger cover the current trading day in South Africa (Africa/Johannesburg), while earlier days stay in the browser's local storage.

## Why

In its November 2026 strategy update, the South African Reserve Bank identified wider participation by banks and non-banks, and more affordable digital payments, as priorities. Wider access only helps small traders if the tools fit how they sell: small amounts, a mix of cash and digital, and a quick count at closing time.

## Sources

- [SARB, National Payment System Framework and Strategy Vision Update, 26 Nov 2026](https://www.resbank.co.za/en/home/publications/publication-detail-pages/other-publications/2026/nps-vision-update)
- [EWN, 16 Oct 2026](https://www.ewn.co.za/2026/10/16/sarb-seeks-to-expand-digital-payments-access-and-reduce-transaction-costs)

Built by [Lusanda Nongogo](https://github.com/LusandaNongogo).
