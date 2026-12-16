# 💰 MoneyBuddy — Personal Finance Planner

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open_App-2563EB?style=for-the-badge&logo=githubpages&logoColor=white)](https://liorvo98.github.io/MoneyBuddy-Finance-Planner/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)

## 📖 Overview
**MoneyBuddy** is a responsive, client-side personal finance web application designed to help users log daily income and expenses, track real-time balances, and analyze spending habits through interactive charts — with all financial data stored locally on the user's device for maximum privacy.

## 👨‍💻 My Role & Key Contributions (Team of 3)
* 💳 **Transactions Page (`transaction.html` / `transaction.js` / `transaction.css`):** Designed and built the responsive transaction entry screen, live summary cards (Current Balance, Income, Expenses), instant Toast feedback, automatic negative-balance alerts, and **SweetAlert2** confirmation modals.
* ℹ️ **About Page (`about.html`):** Built the responsive product overview page, core system pillars, action progress counter, and team charter layout.
* 💾 **Client-Side Data Architecture (`LocalStorage`):** Implemented browser persistence using `localStorage` (`moneyBuddyData`), baseline data initialization from `data.json`, and real-time cross-tab synchronization via `storage` event listeners.
* ✅ **Quality & Accessibility:** Achieved Lighthouse scores of **94–100** across Accessibility, Best Practices, and SEO on desktop and mobile viewports.

## ✨ Core Features
* ⚡ **Real-Time Balance Tracking:** Immediate recalculation of balance, income, and expenses upon adding or deleting transactions.
* 📊 **Interactive Analytics Dashboard:** Category mix doughnut chart, top categories horizontal bar chart, and 6-month expense trend chart powered by **Chart.js**.
* 🔍 **Search, Filtering & Export:** Multi-mode transaction history filtering (daily, monthly, yearly, custom date range) with one-click **CSV export**.
* 📱 **Mobile-First Responsive Design:** Adaptive navigation and layouts optimized for desktop, tablet, and mobile viewports.

## 🛠️ Tech Stack
* **Frontend:** HTML5, CSS3 (Grid, Flexbox, Media Queries), Vanilla JavaScript (ES6+)
* **Libraries & APIs:** LocalStorage API, Chart.js, SweetAlert2, Google Fonts (Inter, Lora)

## 🚀 Local Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/LiorVo98/MoneyBuddy-Finance-Planner.git
   ```
2. Open the project folder in VS Code and launch `src/html/index.html` using **Live Server**.
