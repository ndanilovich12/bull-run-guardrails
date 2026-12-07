# Part 3 - Security and logic review of tool.html

Prompt used: "Review this as a security tester would. Where could this leak data or be abused? List the biggest risks, then find any problems with the logic or the interface. Test the risky spots, don't just guess."

## Security
| # | Finding | Severity | Status |
|---|---|---|---|
| S1 | Guardrail failed OPEN on bad saved data. A trade with shares = "lots" was APPROVED with value $NaN, because every check against NaN is false. | High | Fixed in v4: bad trades are BLOCKED, and saved data is checked on load |
| S2 | Corrupt saved rules (banned list not text) crashed the page; account size 0 showed Infinity%. | Medium | Fixed in v4: bad rules reset to defaults |
| S3 | The rules sit in the same browser page as the trades. Anyone, or an AI agent driving the browser, can change the limits or clear the log. A guardrail the agent can edit isn't a real guardrail. | High (design) | Not fixable in a single HTML file. A real version would keep rules on a server the agent can't reach |
| S4 | localStorage is plain text, not encrypted, and other local HTML files opened in the same browser can read it. | Low (no passwords, keys or account numbers are stored) | Accepted |
| S5 | Cross-site scripting: tried HTML/script as a ticker, in the banned list, and in tampered saved data. It always showed as plain text and never ran. | - | Passed (all text is set with textContent) |
| S6 | Outside connections: no internet calls, no outside scripts or packages (so no fake "slopsquatted" packages), no API keys or passwords in the code. v4 added a Content Security Policy, and a test fetch to example.com was refused. | - | Passed |
| S7 | No login. Fine for a one-person tool on your own computer, but nothing proves who set the rules. | Low | Accepted (login is out of scope for this lab) |
| S8 | v5's "Approve anyway" button is meant for a person, but an AI agent driving the browser could click it too. That's the same problem as S3. | Medium (design) | Same fix as S3: needs a server and a login |

## Logic
- L1. FLAGGED trades never counted toward the totals and couldn't be approved. **Fixed in v5:** an "Approve anyway" button lets a person approve one. Hard rules still win over a human approval.
- L2. The "80% = FLAGGED" warning line was the model's own choice. I never asked for it.
- L3. "Sell" is treated only as a short sell. Selling shares you already own (closing a position) is checked like a new short, so it needs a stop above the price.
- L4. Long and short trades in the same ticker add together instead of cancelling out.
- L5. Trades are re-checked in order every time. Deleting an earlier trade or changing a rule can flip a later trade from BLOCKED to APPROVED, so the log shows what the rules say now, not what happened at the time. Not an audit trail.
- L6. "Daily" isn't tied to a date. The log only resets when you click Clear day.
- L7. Account size never changes with gains or losses.
- L8. A trade exactly at a limit passes (the check is "over", not "at or over").
- L9. Invalid saved trades are dropped without telling the user.

## Interface
- U1. Fixed: tickers were silently cut to 6 letters.
- U2. Fixed: money showed 1 decimal ($24.1).
- U3. Fixed: blocked trades listed warning-level notes.
- U4. Fixed: unlabeled trade counts.
- U5. Fixed: trade log ran off the screen on phones.
- U6. Clear day has a click-twice confirm but no undo.
- U7. Rule boxes save on every keystroke, so typing 1000 briefly applies 1, 10, 100 (harmless because everything is re-checked).
- U8. The Bull Run fonts (Archivo, IBM Plex Mono, Instrument Serif) aren't bundled, so it falls back to system fonts.
- U9. Demo agent prices are fixed (Bull Run closes from Dec 4, 2026), not live.

## What can and can't be verified
Verified by running it: every bug above was reproduced in a real browser before and after the fix, the XSS attempts, the blocked network call, and refresh persistence.
Not verified: other browsers (only tested in Chrome), how the tool behaves with a real AI agent or broker (it isn't connected to one), and whether there are problems nobody thought to test. "No issues found" only means no issues found in the tests that were run.
