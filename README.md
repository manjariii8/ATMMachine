# ATM Interface - CodSoft Task 3

## 📌 Project Overview

This project is a simple **ATM Interface** developed in **Java** as part of the **CodSoft Java Programming Internship (Task 3)**.

The application demonstrates the use of **Object-Oriented Programming (OOP)** concepts such as:

* Interfaces
* Classes and Objects
* Encapsulation
* Method Implementation
* Basic Banking Operations

The ATM allows a user to perform basic banking transactions like checking balance, depositing money, and withdrawing money.

---

## 🚀 Features

* View account details
* Check current account balance
* Deposit money into the account
* Withdraw money from the account
* Display updated account information after transactions

---

## 🛠 Technologies Used

* Java
* Object-Oriented Programming (OOP)

---

## 📂 Project Structure

```
CodsoftTask_3.java
│
├── ATMMachine (Interface)
│     ├── withdraw()
│     ├── deposit()
│     └── checkBalance()
│
├── Bank_Account (Implements ATMMachine)
│     ├── Account Details
│     ├── Withdraw Amount
│     ├── Deposit Amount
│     ├── Check Balance
│     └── Display Account Information
│
└── Main Method
      └── Demonstrates ATM Operations
```

---

## ▶️ How to Run

1. Clone the repository.

```
git clone <https://github.com/manjariii8/ATMMachine.git>
```

2. Open the project in your preferred Java IDE (IntelliJ IDEA, Eclipse, VS Code, etc.).

3. Compile the Java file.

```
javac CodsoftTask_3.java
```

4. Run the program.

```
java CodsoftTask_3
```

---

## 💻 Sample Output

```
***************Account Details********************
Account holder name: Manjari Tripathi
Current Balance: 4500.67

Current balance is: Rs.4500.67

Amount withdrawal successfully!
Updated balance is: Rs.3500.67

Amount deposited successfully!
Updated balance is: Rs.4400.67

***************Account Details********************
Account holder name: Manjari Tripathi
Current Balance: 4400.67
```

---

## 📚 Concepts Demonstrated

* Java Interfaces
* Interface Implementation
* Classes & Objects
* Constructors
* Method Overriding
* Conditional Statements
* Basic Banking Logic

---

## 🔮 Future Improvements

* Menu-driven interface using `Scanner`
* PIN authentication
* Multiple bank accounts
* Transaction history
* Input validation for invalid amounts
* Exception handling
* File-based data storage
* Graphical User Interface (GUI)

---

## 👩‍💻 Author

**Manjari Tripathi**

* Java Developer
* Backend Development Enthusiast
* Passionate about Software Engineering

---

## 📄 License

This project was developed for learning purposes as part of the **CodSoft Java Programming Internship**.
