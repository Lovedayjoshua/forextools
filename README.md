# Forex Trading Tools Dashboard

This project is a collection of **forex trading tools** designed to help traders manage risk, calculate pips, track trades, set targets, and access prop firm referral links. All tools are web-based and can run locally in your browser.

---

## Project Structure

### HTML Pages
| Page | Description |
|------|-------------|
| `forex_journal.html` | A trading journal where you can log your trades, calculate pips, and track profit/loss. |
| `pips_calculator.html` | Calculates pip difference and profit/loss for forex pairs, XAUUSD, and indices like US30. |
| `risk_management.html` | Calculates recommended lot size based on account balance, risk %, stop loss, and instrument. |
| `target_creator.html` | Creates trading targets based on account balance, target percentage, and expected profit per trade. |
| `prop_firm.html` / `broker.html` | Displays referral links for prop trading firms with clickable buttons. |

### JavaScript Files
| File | Description |
|------|-------------|
| `risk_manager.js` | Contains functions to calculate lot size and pip value for various instruments. |
| `target_creator.js` | Contains functions to calculate target amount and number of trades needed. |
| `broker_prop_link.js` | Contains broker referral links and functions to dynamically generate buttons. |

### Data Storage
- `journal_entries.json` (or simulated via `localStorage`) stores your journal entries.
- All entries include: date, instrument, position, entry/exit price, lot size, pips gained, profit/loss, and notes.

---

## How to Use

1. **Download or clone** the repository to your local machine.
2. Open any of the HTML pages in a **web browser**.
3. Use the forms on each page to input data:
   - **Pip Calculator:** Enter instrument, entry price, exit price, and lot size to calculate pips and profit/loss.
   - **Risk Management:** Enter account balance, risk %, stop loss, and select instrument to get recommended lot size.
   - **Target Creator:** Enter account balance, target %, and expected profit per trade to calculate target amount and trades needed.
   - **Forex Journal:** Add trade entries, which will be saved in `localStorage`.
   - **Prop Firm Links:** Click buttons to open broker referral links in a new tab.
4. All tools are **responsive** and can be used on **desktop and mobile**.

---

## Notes
- Pip values are approximated for simplicity and may need adjustments for exact broker specifications.
- Journal entries are saved in browser `localStorage` and persist across page reloads.
- You can expand the list of instruments in the JS files as needed.

---

## License
This project is free to use and modify for personal trading purposes.

---

## Author
**Joshua Loveday**
