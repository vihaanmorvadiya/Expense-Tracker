<h1 align="center">💸 Expense Tracker</h1>

<p align="center">
  Log your income and expenses, see your balance at a glance, and find out where your money goes with category charts.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white" alt="Chart.js" />
</p>

---

## ✨ Features

- **Accounts:** sign up and log in; passwords are hashed with bcrypt and sessions use JSON Web Tokens
- **Transactions:** add, edit and delete income or expense entries with a title, amount, category and date
- **Dashboard:** total income, total expenses and your current balance (in ₹)
- **Charts:** income by category and expenses by category, drawn with Chart.js
- **Private by default:** every transaction route is protected, and users only ever see their own data

## 🗂️ Project structure

```text
Expense-Tracker/
├── server.js            Express app entry point
├── backend/
│   ├── config/          MongoDB connection
│   ├── models/          User and Transaction (Mongoose)
│   ├── controllers/     Auth and transaction logic
│   ├── middleware/      JWT "protect" middleware
│   └── routes/          /api/auth and /api/transactions
└── frontend/
    ├── index.html       Login / sign-up
    ├── dashboard.html   Balance, transactions and charts
    ├── css/
    └── js/
```

## 🔌 API

| Method | Endpoint | Auth | What it does |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | – | Create an account |
| `POST` | `/api/auth/login` | – | Log in and get a token |
| `GET` / `POST` | `/api/transactions` | ✅ | List your transactions / add one |
| `GET` / `PUT` / `DELETE` | `/api/transactions/:id` | ✅ | Get, update or delete one transaction |

## 🚀 Running it locally

You need Node.js and a MongoDB database (local or Atlas).

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env` file in the project root:
   ```env
   PORT=5000
   MONGO_URI=your-mongodb-connection-string
   JWT_SECRET=any-long-random-string
   ```
3. Start the API on port 5000:
   ```bash
   npm run dev
   ```
4. Open `frontend/index.html` with a static server, such as the Live Server extension in VS Code, and sign up.
