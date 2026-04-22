# 💰 Spendly – Personal Expense Tracker

A clean, dark-themed personal finance web app to track your income and expenses in real time — no backend, no login, just open and use.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

---

## 🖥️ Preview

> Dark themed UI with yellow accents, animated transaction list, and a live spending chart.

---

## ✨ Features

- ➕ **Add Transactions** — Log income or expenses with a description, amount, category, and date
- 💹 **Live Balance Summary** — Net balance, total income, and total expenses update instantly
- 📊 **Spending Chart** — Bar chart showing top spending categories automatically
- 🗂️ **Categories** — 11 built-in categories (Food, Salary, Transport, Bills, Health, etc.)
- 🔍 **Filter History** — View All, Income only, or Expenses only
- 🗑️ **Delete Transactions** — Remove any entry with one click
- 💾 **Persistent Storage** — All data saved in browser LocalStorage (survives page refresh)
- 📱 **Responsive** — Works on mobile and desktop

---

## 🚀 How to Run

No installation or internet connection needed.

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/expense-tracker.git

# 2. Open the file in your browser
cd expense-tracker
open index.html      # macOS
start index.html     # Windows
xdg-open index.html  # Linux
```

Or just **double-click** `index.html` — that's it!

---
📁 Project Structure

```
expense-tracker/
└── index.html       ← Complete app (HTML + CSS + JS in one file)
```

---

🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| HTML5 | Page structure |
| CSS3 | Styling, animations, responsive layout |
| Vanilla JavaScript | Logic, DOM manipulation, data handling |
| LocalStorage API | Client-side data persistence |
| Google Fonts | Syne + DM Sans typography |

---

 Dashboard
- 3 summary cards: Net Balance, Total Income, Total Expenses
- Add transaction form with type toggle (Income / Expense)
- Transaction history with filter buttons

Spending Chart
- Auto-generated bar chart grouped by category
- Updates in real time as you add transactions

---

 💡 How It Works

1. Click **Income** or **Expense** to set the transaction type
2. Fill in description, amount, category, and date
3. Click **Add Transaction** — it appears instantly in the history
4. The balance cards and chart update automatically
5. All data is saved to LocalStorage — refresh the page and your data is still there

---

🔮 Future Improvements

- [ ] Monthly view / calendar filter
- [ ] Export transactions to CSV
- [ ] Budget limits per category with alerts
- [ ] Dark/Light theme toggle
- [ ] Chart using Chart.js for more visuals

---

 👩‍💻 Author

Namra Riaz
- 📧 namrariaz18@gmail.com
