# Personal-financial-planner
# Simple Personal Financial Planner

income = []
expenses = []

def add_income(amount, source):
    income.append({'amount': amount, 'source': source})

def add_expense(amount, category):
    expenses.append({'amount': amount, 'category': category})

def summary():
    total_income = sum(i['amount'] for i in income)
    total_expenses = sum(e['amount'] for e in expenses)
    balance = total_income - total_expenses
    print(f'Total Income: {total_income}')
    print(f'Total Expenses: {total_expenses}')
    print(f'Remaining Balance: {balance}')

# Sample usage:
add_income(50000, 'Salary')
add_expense(8000, 'Rent')
add_expense(3000, 'Groceries')
summary()
