# Build log

## Prompt 1 (v1)
Build a single file called tool.html using plain HTML, CSS and JavaScript, no frameworks, no outside libraries, no internet needed.
[full spec pasted]
Rules panel: account size, max $ per trade, max % of account in one stock, daily loss limit, banned tickers (comma separated).
Trade form: ticker, buy/sell, shares, price, stop-loss.
Each trade gets APPROVED / FLAGGED / BLOCKED with reasons. Show running total of approved dollars and a meter for daily loss limit used if every approved trade hit its stop. Save everything in localStorage. Dark trading-terminal look. Add a button that makes the "agent" propose a random trade so it's fun to demo.
List any assumptions you made that I didn't specify.

### What v1 got right
Opened with no errors. Rules, trade form, 3 statuses with reasons, running totals and the loss meter all worked. Saved after refresh. Changing a rule re-checked every trade.

### Bugs / quiet assumptions found testing v1
1. Typed "TOOLONGX" as a ticker. The box silently cut it to "TOOLON" and accepted it as a real trade (maxlength cut it off before the check ever ran).
2. Money shows wrong: "$5,552.4", "$24.1" instead of $5,552.40 / $24.10.
3. A BLOCKED trade still listed a yellow-level note ("Would use 92% of the daily loss limit") under it, which reads like it counted.
4. Wrong-side stop-loss trade shows "Max loss $0", which is misleading. Should show a dash.
5. Trade count card says "2 · 3 · 3" with no labels. You can't tell which number is which.
6. Assumptions the model made that I never said: a trade is FLAGGED when it uses more than 80% of any limit; FLAGGED trades do NOT count toward the totals; "Sell" means a short sell, with the stop above the price; the % in one stock only counts approved trades.

## Prompt 2 (v2)
Don't change the layout or the rule logic. Only fix these:
- When I type a ticker longer than 6 letters it gets cut off and accepted. Show an error instead, and make tickers start with a letter.
- Show all money with 2 decimals ($24.10).
- If a trade is BLOCKED, only show the reasons that blocked it.
- If the stop-loss is on the wrong side, show "—" for max loss instead of $0.
- Label the trade counts so you can tell approved / flagged / blocked apart.

### Testing v2
All 5 fixes worked. Delete, "Clear day" (click twice) and the refresh all still worked. Tried typing HTML code as a ticker (<img src=x onerror=alert(1)>): it was rejected, and the banned list shows it as plain text, not code.
New problems:
7. On a phone-size screen (390px wide) the trade log is wider than the screen, so the page scrolls sideways and the reasons get squished into one word per line.
8. The "Max % in one stock" error says "between 1 and 100" but the tool actually accepted 0.5. The message and the check don't match.

## Prompt 3 (v3)
Keep everything else the same. On a phone-size screen, the trade log runs off the side of the screen. Make each trade show as its own stacked card on small screens so nothing scrolls sideways. Also, the max % rule says 1 to 100 but accepts 0.5. Make the check match the message.

### Testing v3
Phone layout fixed: each trade is a stacked card, nothing scrolls sideways. Desktop unchanged. All earlier tests still pass.

## Prompt 4 (Part 3 - security review)
Review this as a security tester would. Where could this leak data or be abused? List the biggest risks, then find any problems with the logic or the interface. Test the risky spots, don't just guess.

### What the review found (tested, not guessed)
9. FAILS OPEN: if the saved data is edited (by another local page, a browser extension, or the agent itself), a trade with shares = "lots" came back APPROVED with a value of "$NaN". Bad numbers slip past every rule, because a math check against NaN is never true.
10. Saved account size of 0 shows "Infinity%" and "NaN%".
11. If the saved banned list isn't text, the whole page crashes (error: r.banned.split is not a function) and shows nothing.
12. A saved trade with side "HOLD" was approved.
(Good news: HTML put in a saved ticker shows as plain text and does not run.)

## Prompt 5 (v4)
Fix the fails-open bug first. Any trade with a missing or bad number, or a side that isn't BUY or SELL, should be BLOCKED, never approved. Check the saved data when the page loads: if the rules are bad, go back to the default rules; drop any saved trade that isn't valid. Also add a content security policy so the page can't load or send anything over the internet. Don't change anything else.

### Testing v4
Bad data is now BLOCKED, the network test request was refused, and every earlier test still passes.

## Prompt 6 (v5) - my own words
"make the tool look and work a little better maybe add something"

What got added:
- **Approve anyway** button on yellow (FLAGGED) trades so a person can review and approve them, shown as "APPROVED by you" with an Undo. This fixes review item L1 (flagged trades could never count). Trades with no stop-loss can't be approved, because their max loss is unknown.
- **Let the agent run (5 trades)**: the demo agent proposes and submits 5 trades in a row so you can watch them get checked live. The buttons lock while it runs.
- **Look**: a scrolling price ticker under the header (same idea as the Bull Run site), a banner showing the latest decision, new trades slide in, and the loss meter turns red past 95%.

### Testing v5
- Approve anyway: the AMD trade went from FLAGGED to APPROVED by you, and approved $ went from $0 to $4,511.40. It stayed approved after a refresh, and Undo put it back.
- A human approval can't beat a hard rule. After I approved a trade and then lowered the max per trade to $1,000, it showed BLOCKED.
- Tampered "override" values in saved data get dropped.
- The agent run added 5 trades with the buttons locked, then unlocked them.
- All v1 to v4 tests still pass with no errors.
- Small bug found: extra blank gap above "Undo approval". Fixed.
