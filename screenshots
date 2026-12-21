
# ==================================================
#              PERSONAL EXPENSE TRACKER
# ==================================================

import json
import os

FILE_NAME = "expenses.json"


# 1. LOAD EXPENSES

def load_expenses():

    if os.path.exists(FILE_NAME):

        try:
            with open(FILE_NAME, "r") as file:
                return json.load(file)

        except (json.JSONDecodeError, OSError):
            print("Warning: Unable to load previous records.")
            return []

    return []


# 2. SAVE EXPENSES

def save_expenses():

    try:
        with open(FILE_NAME, "w") as file:
            json.dump(expensesList, file, indent=4)

    except OSError:
        print("Error: Unable to save expenses!")


expensesList = load_expenses()


# 3. WELCOME SCREEN

def welcome():

    print("\n" + "=" * 50)
    print("          PERSONAL EXPENSE TRACKER")
    print("=" * 50)
    print("          Manage Your Daily Expenses")
    print("=" * 50)


# 4. ADD NEW EXPENSE

def add_expense():

    print("\n---------- ADD NEW EXPENSE ----------")

    date = input("Enter date: ").strip()

    if not date:
        print("Date cannot be empty!")
        return

    category = input("Enter category: ").strip()

    if not category:
        print("Category cannot be empty!")
        return

    try:
        amount = float(input("Enter amount: "))

        if amount <= 0:
            print("Amount must be greater than zero!")
            return

    except ValueError:
        print("Please enter a valid amount!")
        return

    expense = {
        "date": date,
        "category": category.title(),
        "amount": amount
    }

    expensesList.append(expense)
    save_expenses()

    print("\nExpense added successfully!")
    print("Date     :", date)
    print("Category :", category.title())
    print(f"Amount   : Rs. {amount:.2f}")


# 5. VIEW ALL EXPENSES

def view_expenses():

    print("\n================ ALL EXPENSES ================")

    if len(expensesList) == 0:
        print("No expenses added yet!")
        return

    print("-" * 65)

    print(
        f"{'No.':<5}"
        f"{'Date':<15}"
        f"{'Category':<20}"
        f"{'Amount':>15}"
    )

    print("-" * 65)

    for i, expense in enumerate(expensesList, start=1):

        print(
            f"{i:<5}"
            f"{expense['date']:<15}"
            f"{expense['category']:<20}"
            f"Rs. {expense['amount']:>11.2f}"
        )

    print("-" * 65)
    print("Total Records:", len(expensesList))


# 6. VIEW TOTAL EXPENSE

def view_total():

    total = 0

    for expense in expensesList:
        total += expense["amount"]

    print("\n---------- EXPENSE SUMMARY ----------")
    print(f"Total Expenses : Rs. {total:.2f}")
    print("Total Records  :", len(expensesList))


# 7. CATEGORY-WISE SUMMARY

def category_summary():

    if len(expensesList) == 0:
        print("No expenses available!")
        return

    categoryTotal = {}

    for expense in expensesList:

        category = expense["category"]

        if category in categoryTotal:
            categoryTotal[category] += expense["amount"]

        else:
            categoryTotal[category] = expense["amount"]

    print("\n---------- CATEGORY-WISE SUMMARY ----------")

    for category, amount in categoryTotal.items():
        print(f"{category:<20} Rs. {amount:.2f}")


# 8. HIGHEST EXPENSE

def highest_expense():

    if len(expensesList) == 0:
        print("No expenses available!")
        return

    highest = max(expensesList, key=lambda x: x["amount"])

    print("\n---------- HIGHEST EXPENSE ----------")
    print("Date     :", highest["date"])
    print("Category :", highest["category"])
    print(f"Amount   : Rs. {highest['amount']:.2f}")


# 9. LOWEST EXPENSE

def lowest_expense():

    if len(expensesList) == 0:
        print("No expenses available!")
        return

    lowest = min(expensesList, key=lambda x: x["amount"])

    print("\n---------- LOWEST EXPENSE ----------")
    print("Date     :", lowest["date"])
    print("Category :", lowest["category"])
    print(f"Amount   : Rs. {lowest['amount']:.2f}")


# 10. DELETE EXPENSE

def delete_expense():

    if len(expensesList) == 0:
        print("No expenses to delete!")
        return

    print("\n---------- DELETE EXPENSE ----------")

    view_expenses()

    try:
        number = int(input("\nEnter expense number to delete: "))

        if 1 <= number <= len(expensesList):

            deleted = expensesList.pop(number - 1)

            save_expenses()

            print("\nExpense deleted successfully!")
            print("Deleted Category:", deleted["category"])
            print(f"Deleted Amount: Rs. {deleted['amount']:.2f}")

        else:
            print("Invalid expense number!")

    except ValueError:
        print("Please enter a valid number!")


# 11. MAIN MENU

def main():

    welcome()

    while True:

        print("\n")
        print("=" * 45)
        print("                 MAIN MENU")
        print("=" * 45)

        print("1. Add New Expense")
        print("2. View All Expenses")
        print("3. View Total Expense")
        print("4. Category-wise Summary")
        print("5. Highest Expense")
        print("6. Lowest Expense")
        print("7. Delete Expense")
        print("8. Exit")

        print("=" * 45)

        choice = input("Enter your choice (1-8): ").strip()

        if choice == "1":
            add_expense()

        elif choice == "2":
            view_expenses()

        elif choice == "3":
            view_total()

        elif choice == "4":
            category_summary()

        elif choice == "5":
            highest_expense()

        elif choice == "6":
            lowest_expense()

        elif choice == "7":
            delete_expense()

        elif choice == "8":

            print("\n" + "=" * 45)
            print("Thank you for using Personal Expense Tracker!")
            print("Keep tracking your expenses!")
            print("=" * 45)

            break

        else:
            print("Invalid choice! Please select between 1 and 8.")


# 12. PROGRAM EXECUTION

if __name__ == "__main__":
    main()
