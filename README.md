# Kharcha — Expense Tracker

A full stack expense tracking web app to manage daily spending. Built as a personal project to learn Java, Spring Boot, and REST APIs.

## Features
- Add expenses with title, category, amount, date and note
- View all expenses in real time
- Delete any expense
- Total spending and transaction count on dashboard
- Category breakdown with top spending category
- Clean landing page with smooth animation

## Tech Stack
- **Backend** — Java, Spring Boot
- **Database** — MySQL
- **Frontend** — HTML, CSS, JavaScript
- **API Testing** — Postman

## How to Run
1. Clone the repository
2. Start MySQL and create a database named `expense_tracker`
3. Update `application.properties` with your MySQL credentials
4. Run `ExpenseTrackerApplication.java`
5. Open `http://localhost:8080` in your browser

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/expenses | Get all expenses |
| POST | /api/expenses | Add new expense |
| GET | /api/expenses/{id} | Get expense by ID |
| PUT | /api/expenses/{id} | Update expense |
| DELETE | /api/expenses/{id} | Delete expense |

## Built By
Sudhanshu — [GitHub](https://github.com/sudhanshu-codes)
