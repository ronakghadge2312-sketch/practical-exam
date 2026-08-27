# practical-exam
# 💰 Bill Splitter

A simple **Python Bill Splitter** program that calculates the total bill including tip and divides the final amount equally among multiple people.

## 📌 Project Description

The Bill Splitter is a beginner-friendly Python project designed to make splitting a restaurant bill easy.

The program asks the user for:

* Total bill amount
* Number of people
* Tip percentage

It then calculates the **tip amount**, **final bill**, and **amount each person should pay**.

## ✨ Features

* 💵 Accepts the total bill amount
* 👥 Accepts the number of people
* 💯 Supports tip percentages of **0%, 5%, 10%, 15%, and 20%**
* 🧮 Automatically calculates the tip
* 📊 Calculates the final bill including tip
* 👤 Calculates the amount each person should pay
* ⚠️ Validates incorrect inputs
* 🔄 Allows the user to calculate multiple bills

## 🛠️ Technologies Used

* **Python 3**
* Python `while` loop
* `if-else` conditions
* User input
* Basic mathematical calculations
* Formatted output

## ▶️ How to Run

### 1. Install Python

Make sure Python 3 is installed on your computer.

### 2. Open the Project

Open the Python file:

```text
py practical exam.py
```

### 3. Run the Program

You can run it using **IDLE**, VS Code, or the command prompt.

For command prompt:

```bash
python "py practical exam.py"
```

## 🧮 How It Works

The program first takes the bill amount, number of people, and tip percentage from the user.

The tip is calculated using:

```text
Tip Amount = Bill × (Tip Percentage / 100)
```

Then:

```text
Final Bill = Bill + Tip Amount
```

Finally:

```text
Amount Per Person = Final Bill / Number of People
```

## ⚠️ Input Validation

The program checks that:

* Bill amount is not negative.
* Number of people is greater than 0.
* Tip percentage is not negative.
* Tip percentage must be **0, 5, 10, 15, or 20**.

If an invalid value is entered, the program displays an error message and asks for the input again.

## 🔄 Repeat Calculation

After calculating a bill, the program asks whether the user wants to calculate another bill.

Enter:

```text
y
```

to continue.

Enter anything other than `y` to exit the program.

## 📷 Example

```text
WELCOME TO BILL SPLITTER

Enter total bill amount: ₹1000
Enter number of people: 4
Enter tip percentage (0/5/10/15/20): 10

Tip Amount: ₹100.00
Total Bill (with tip): ₹1100.00
Each person should pay: ₹275.00

Would you like to calculate another bill? (y/n): n

Thank you for using Bill Splitter!
Program ended.
```

## 🎯 Learning Objectives

This project helps beginners understand:

* Variables
* `input()` function
* `float()` and `int()`
* Arithmetic operations
* `if` conditions
* `while` loops
* Lists
* Error handling through conditions
* Formatted strings (`f-strings`)

## 👨‍💻 Author

**Ronak Ghadge**

### 📄 License

This project is created for **educational and learning purposes**.
