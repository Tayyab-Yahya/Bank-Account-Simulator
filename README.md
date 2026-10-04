# 🏦 Bank Account Simulator

A **C++ Bank Account Simulator** developed as the **final project for the Object-Oriented Programming (OOP) course during the 2nd semester**.

The project simulates fundamental banking operations while demonstrating core **Object-Oriented Programming concepts in C++**, including **abstraction, inheritance, polymorphism, encapsulation, operator overloading, friend functions, constructors, copy constructors, static members, and virtual functions**.

---

## 📌 Project Overview

The **Bank Account Simulator** models different types of bank accounts and their respective behaviors.

The application supports two account types:

* 💰 **Savings Account**
* 🏦 **Checking Account**

Each account maintains information such as:

* Account Number
* Account Holder Name
* Account Balance

The simulator implements different rules and behaviors for each account type, making it a practical demonstration of how **OOP can be used to model real-world entities and their relationships**.

---

## ✨ Features

### 👤 Account Management

The simulator supports the creation and management of different bank accounts.

Each account contains:

* Unique account number
* Account holder name
* Current balance

---

### 💰 Savings Account

The `SavingsAccount` class extends the base `Account` class and introduces savings-specific functionality.

Features include:

* Depositing money
* Depositing money with a bonus
* Withdrawing money
* Monthly withdrawal limit
* Interest calculation
* Withdrawal counter
* Account information display

The simulator currently implements a maximum of **3 withdrawals** before the monthly withdrawal limit is reached.

An **11% interest rate** is applied when interest is calculated.

---

### 🏦 Checking Account

The `CheckingAccount` class provides checking-account-specific behavior.

Features include:

* Depositing money
* Depositing money with a bonus
* Withdrawing money
* Overdraft support
* Account information display

The checking account allows withdrawals beyond the current balance up to the configured **overdraft limit**.

---

### 💸 Fund Transfer

The project implements a dedicated `transfer()` friend function that allows money to be transferred between accounts.

The transfer operation:

1. Validates the transaction amount.
2. Checks whether the sender has sufficient funds.
3. Withdraws the amount from the sender.
4. Deposits the amount into the receiver.
5. Displays the transaction result.

---

## 🧠 Object-Oriented Programming Concepts

One of the main purposes of this project is to demonstrate practical implementation of fundamental **OOP concepts in C++**.

### 🔹 Abstraction

The `Account` class acts as an abstract base class through pure virtual functions such as:

```cpp
virtual void deposit(double amount) = 0;
virtual void withdraw(double amount) = 0;
virtual void display() = 0;
```

This forces derived account classes to provide their own implementations.

---

### 🔹 Inheritance

The project uses inheritance to create specialized account types from the common `Account` base class.

```text
                Account
                   │
          ┌────────┴────────┐
          │                 │
          ▼                 ▼
   SavingsAccount     CheckingAccount
```

This allows common account properties to be reused while giving each account type its own behavior.

---

### 🔹 Polymorphism

Runtime polymorphism is demonstrated through **base-class pointers** and virtual functions.

For example:

```cpp
Account* A1;
A1 = &S1;

A1->deposit(100);
A1->withdraw(100);
```

The appropriate derived-class implementation is called through the base-class pointer.

---

### 🔹 Encapsulation

Account information and operations are grouped together inside classes.

The base `Account` class maintains important attributes such as:

```cpp
int AccountNumber;
string HolderName;
double Balance;
```

Access to these attributes is controlled through class methods and appropriate access specifiers.

---

### 🔹 Constructors

The project demonstrates:

* Default constructors
* Parameterized constructors
* Copy constructors
* Destructors

For example, account objects can be initialized directly with:

```cpp
SavingsAccount S1(1001, "Jacob", 500);
```

---

### 🔹 Copy Constructors

Both the base and derived account classes implement copy constructors to demonstrate object copying and inheritance-aware initialization.

---

### 🔹 Function Overloading

The `deposit()` operation is overloaded to support different types of deposits:

```cpp
deposit(double amount);
deposit(double amount, double bonus);
```

This allows the same operation to behave differently depending on the supplied arguments.

---

### 🔹 Operator Overloading

The project overloads several operators to make account operations more intuitive.

#### Addition Operator

```cpp
account + amount;
```

Used to deposit money.

#### Subtraction Operator

```cpp
account - amount;
```

Used to withdraw money.

#### Comparison Operators

The project also overloads:

```cpp
>
<
==
```

to compare accounts based on their balances.

---

### 🔹 Friend Functions

A friend function is used to perform transfers between accounts:

```cpp
friend void transfer(Account& sender,
                     Account& receiver,
                     double amount);
```

Friend functions are also used for stream input/output operations.

---

### 🔹 Static Members

The `SavingsAccount` class uses static members for rules shared across all savings accounts.

For example:

```cpp
static int withdrawalLimit;
static double interestRate;
```

Current values:

* Withdrawal Limit: **3**
* Interest Rate: **11%**

---

## 🏗️ Class Structure

The overall class hierarchy is:

```text
                    ┌──────────────────┐
                    │     Account      │
                    │   Abstract Base  │
                    └────────┬─────────┘
                             │
                 ┌───────────┴───────────┐
                 │                       │
                 ▼                       ▼
      ┌──────────────────┐    ┌──────────────────┐
      │ SavingsAccount   │    │ CheckingAccount  │
      ├──────────────────┤    ├──────────────────┤
      │ Withdrawal Limit │    │ Overdraft Limit  │
      │ Interest Rate    │    │                  │
      │ Interest         │    │                  │
      └──────────────────┘    └──────────────────┘
```

---

## 🔄 Program Flow

The program demonstrates a complete sequence of banking operations:

```text
                    Start
                      │
                      ▼
             Create Account Objects
                      │
                      ▼
              Display Account Data
                      │
          ┌───────────┴───────────┐
          │                       │
          ▼                       ▼
       Deposit                 Withdraw
          │                       │
          └───────────┬───────────┘
                      ▼
                 Transfer Funds
                      │
                      ▼
              Apply Interest
                      │
                      ▼
              Display Results
                      │
                      ▼
                     End
```

---

## 💻 Technologies Used

| Technology                     | Purpose                                 |
| ------------------------------ | --------------------------------------- |
| **C++**                        | Core programming language               |
| **OOP**                        | Application architecture and modeling   |
| **C++ STL / Standard Library** | Input/output and formatting             |
| **Object-Oriented Design**     | Account hierarchy and behavior modeling |

---

## 📂 Repository Structure

The repository currently contains:

```text
Bank-Account-Simulator/
│
├── Bank Account Simulator (OOP Final Project).cpp
├── Project Report.docx
└── README.md
```

The C++ source file contains the complete implementation, while the project report documents the project as part of the OOP course.

---

## 🚀 Getting Started

### Prerequisites

You need a C++ compiler installed on your system.

Recommended options include:

* GCC / MinGW
* Microsoft Visual C++
* Code::Blocks
* Dev-C++
* Visual Studio
* VS Code with a C++ compiler

---

### 1. Clone the Repository

```bash
git clone https://github.com/Tayyab-Yahya/Bank-Account-Simulator.git
```

```bash
cd Bank-Account-Simulator
```

---

### 2. Compile the Program

Using `g++`:

```bash
g++ "Bank Account Simulator (OOP Final Project).cpp" -o BankAccountSimulator
```

---

### 3. Run the Program

On Windows:

```bash
BankAccountSimulator.exe
```

On Linux/macOS:

```bash
./BankAccountSimulator
```

---

## 🧪 Demonstrated Operations

The current implementation demonstrates:

* Creating Savings Accounts
* Creating Checking Accounts
* Displaying account information
* Depositing money
* Depositing money with bonuses
* Withdrawing money
* Enforcing savings withdrawal limits
* Applying savings-account interest
* Checking overdraft limits
* Transferring money between accounts
* Comparing account balances
* Using overloaded input/output operators
* Using overloaded arithmetic operators
* Using base-class pointers for polymorphic behavior

---

## 🎓 Academic Context

This project was developed as the **final project for the Object-Oriented Programming course in the 2nd semester**.

The primary objective was to apply the theoretical concepts of OOP to a practical real-world scenario.

Rather than implementing banking functionality as a collection of unrelated functions, the project models **accounts as objects with their own properties and behaviors**, demonstrating how object-oriented design can be applied to a real-world problem.

The repository also includes the accompanying **Project Report**.

---

## 📚 Learning Outcomes

Through this project, the following concepts were practiced:

* Object-Oriented Programming
* Class Design
* Abstract Classes
* Pure Virtual Functions
* Inheritance
* Runtime Polymorphism
* Encapsulation
* Function Overloading
* Operator Overloading
* Friend Functions
* Constructors
* Copy Constructors
* Destructors
* Static Data Members
* Virtual Functions
* Base-Class Pointers
* Real-world Object Modeling

---

## 🔮 Possible Future Improvements

Although this project was created as an academic OOP project, it can be extended into a more complete banking simulation.

Potential improvements include:

* Persistent data storage
* User authentication
* PIN/password protection
* Transaction history
* Multiple-user support
* File/database integration
* Improved input validation
* Administrative functionality
* Graphical User Interface (GUI)
* More account types
* Detailed transaction statements
* Exception handling
* Unit testing

---

## ⚠️ Disclaimer

This project is an **educational banking simulation** created for learning and demonstrating C++ Object-Oriented Programming concepts.

It is **not intended for handling real financial transactions or sensitive banking information**.

---

## 👨‍💻 Author

### Tayyab Yahya

**BS Computer Science Student | Software Developer | DSA & OOP Enthusiast**

GitHub:
https://github.com/Tayyab-Yahya

Project Repository:
https://github.com/Tayyab-Yahya/Bank-Account-Simulator

---

## ⭐ Support

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.

---

> **Built to turn Object-Oriented Programming concepts into a practical real-world simulation. 💻🏦**
