# ATM-machine-project
🏦 A JavaScript-based Smart ATM simulator that dispenses cash using mixed denominations — ensuring realistic note combinations, not just large or small notes. 💸

# 💰 Smart ATM — Mixed Denomination Dispenser

A JavaScript-based ATM simulator that dispenses cash using **mixed denominations** — ensuring realistic note combinations instead of only large or small ones.

---

## 🧠 Overview

The **Smart ATM** intelligently distributes currency notes based on the user’s withdrawal amount while following logical banking rules.

It ensures:
- Exact amount dispensing (no remainder).
- Balanced denomination mix (not all large or all small notes).
- Realistic behavior like a real ATM machine.

---

## ⚙️ Features

✅ Supports denominations:  
`5000, 1000, 500, 100, 50, 20, 10`

✅ Implements smart note-mixing logic:
- Prefers larger notes first, but ensures smaller ones are included where possible.  
- Always provides a variety of notes if the amount allows.  
- Displays “Cannot dispense exact amount” for invalid inputs.

✅ User-friendly output:
- Clearly shows how many notes of each denomination are dispensed.  
- Displays total number of notes.

---

## 💡 Example Outputs

### Example 1
Input: 7000
Output:
5000: 1
1000: 1
500: 1
100: 4
50: 1
20: 2
10: 1
Total notes: 10

### Example 2
Input: 12430
Output:
5000: 2
1000: 2
500: 0
100: 4
50: 1
20: 1
10: 1
Total notes: 11

### Example 3
Input: 6000
Output:
5000: 1
1000: 0
500: 1
100: 4
50: 1
20: 2
10: 1
Total notes: 10

------


## 🧮 Formula Logic

The program uses:
- `Math.floor()` → for integer division (number of notes)
- `%` (modulus) → to calculate remaining amount
- A small “reserve logic” → to leave enough amount for smaller denominations

---

## 🛠️ Technologies Used

- **HTML** (optional: if you added UI)  
- **CSS** (for styling, if used)  
- **JavaScript (ES6)** — Core logic and ATM operations

