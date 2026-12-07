# Bull Run · Agent Guardrails

A one-file tool that checks an AI trading agent's trades against your rules before they go through. Every trade comes back **APPROVED**, **FLAGGED** or **BLOCKED**, with the reason why.

Built for MGS 430 (AI Management Consulting, UB) as a vibe coding lab. I wrote the spec and the prompts, and the AI wrote all the code. It's also a first piece of [Bull Run](https://bullrunsoftwares.pages.dev/lab), my market analysis tool.

## Run it
Download `tool.html` and double-click it. No install, no login, no internet needed. Everything saves in your browser.

## What it does
1. **Set the rules:** account size, max $ per trade, max % of the account in one stock, daily loss limit, banned tickers.
2. **Enter a trade the agent wants** (ticker, buy/sell, shares, price, stop-loss), or click **Agent proposes** to have the demo agent suggest one.
3. **Let it run (optional):** click **Let the agent run** and the agent fires off 5 trades in a row.
4. **See the result:** each trade is checked in order. The top cards show approved dollars, counts, how much of the account is in trades, and how much of the daily loss limit would be used if every approved trade hit its stop.
5. **Review the yellow ones:** a FLAGGED trade can be approved by you with **Approve anyway**, but a hard rule still blocks it.

The agent proposes and the rules decide. There's no AI inside the tool on purpose, because a guardrail should give the same answer every time.

## Files
- `tool.html`: the tool
- `SPEC.md`: the spec, written before building
- `ITERATIONS.md`: every prompt, plus the bugs found after each version
- `REVIEW.md`: Part 3 security, logic and interface review
- `screenshots/`: the working tool

Demo prices are Bull Run watchlist closes from Dec 4, 2026, not live. Not investment advice.
