# Bank Account Programming Project

## Task overview

Write your first class: a `BankAccount` class that keeps its balance private and only lets it change through member functions that enforce the rules. Then write a menu-driven program that lets the user make deposits and withdrawals and view an account summary. You will split the program across three files, the way professional C++ code is organized.

### What you will practice

- Defining a class with private data members and public member functions (zyBooks sections 7.3 and 7.4).
- Writing mutators, accessors, and a private helper function, and marking accessors `const` (section 7.5).
- Writing a default constructor that initializes every data member (section 7.6).
- Splitting a class into a `.h` file and a `.cpp` file (section 7.8).
- Using a menu loop and branches to drive a program (Modules 3 and 4).

## Before you start

Open the `bank-account` folder in your COSC1030 repository. It contains `instructions.md` and three starter files with header comments: `BankAccount.h`, `BankAccount.cpp`, and `main.cpp`. If your repository does not have a `bank-account` folder, create it inside your COSC1030 folder and create those three files yourself.

## Part A: the class definition (BankAccount.h)

Put the class definition in `BankAccount.h`. Use exactly these member names and parameter lists so your class works with the rest of the program:

**BankAccount.h (class definition):**

```
class BankAccount {
   public:
      BankAccount();
      void SetOwner(string ownerName);
      void SetAccountNumber(string number);
      string GetOwner() const;
      string GetAccountNumber() const;
      double GetBalance() const;
      int GetNumTransactions() const;
      bool Deposit(double amount);
      bool Withdraw(double amount);
      void PrintSummary() const;

   private:
      string owner;
      string accountNumber;
      double balance;
      int numTransactions;
      bool IsValidAmount(double amount) const;
};
```

- Above the class, add `#include <string>` and `using namespace std;`.
- Wrap the whole file in an include guard: `#ifndef BANKACCOUNT_H` and `#define BANKACCOUNT_H` at the top, and `#endif` at the very bottom. Section 7.8 explains why. It keeps the class from being defined twice.

## Part B: the member functions (BankAccount.cpp)

In `BankAccount.cpp`, add `#include <iostream>`, `#include <iomanip>`, `#include "BankAccount.h"`, and `using namespace std;`. Then define each member function using the scope resolution operator, for example `bool BankAccount::Deposit(double amount)`.

1. **Constructor** `BankAccount()`: set `owner` to `"Unknown"`, `accountNumber` to `"000000"`, `balance` to `0.0`, and `numTransactions` to `0`.
2. **Mutators** `SetOwner` and `SetAccountNumber`: store the parameter in the matching data member.
3. **Accessors** `GetOwner`, `GetAccountNumber`, `GetBalance`, and `GetNumTransactions`: return the matching data member. They are `const` because they never change the object.
4. **Private helper** `IsValidAmount(double amount)`: return `true` if the amount is greater than 0, and `false` otherwise.
5. **Deposit(double amount)**: if `IsValidAmount(amount)` is false, return `false` and change nothing. Otherwise, add the amount to the balance, add 1 to `numTransactions`, and return `true`.
6. **Withdraw(double amount)**: if the amount is not valid, or the amount is greater than the balance, return `false` and change nothing. Otherwise, subtract the amount from the balance, add 1 to `numTransactions`, and return `true`.
7. **PrintSummary()**: print these four lines, with the balance shown to exactly two decimal places (use `fixed` and `setprecision(2)`):
    - `Owner: ` followed by the owner
    - `Account: ` followed by the account number
    - `Balance: $` followed by the balance
    - `Transactions: ` followed by the number of transactions

Notice that only `Deposit` and `Withdraw` can change the balance, and both check the rules first. That is the whole point of keeping `balance` private: no other code can set it to something impossible.

## Part C: the program (main.cpp)

In `main.cpp`, add `#include <iostream>`, `#include <string>`, `#include "BankAccount.h"`, and `using namespace std;`. Then, in `main()`:

1. Declare a `BankAccount` object.
2. Print `Enter account owner name: ` and read the whole line with `getline(cin, ownerName)`, so a first and last name both fit.
3. Print `Enter account number: ` and read it with `cin >>`.
4. Store both values in the object with `SetOwner` and `SetAccountNumber`.
5. Use a loop that shows the menu and handles the user's choice until they choose 4. Print a blank line before each menu, then print the menu exactly like this:
    - `Menu`
    - `1 - Deposit`
    - `2 - Withdraw`
    - `3 - Show account summary`
    - `4 - Quit`
    - `Enter choice: `
6. **Choice 1:** print `Enter deposit amount: `, read the amount, and call `Deposit`. If it returns `true`, print `Deposit successful.` Otherwise print `Deposit denied. The amount must be greater than 0.`
7. **Choice 2:** print `Enter withdrawal amount: `, read the amount, and call `Withdraw`. If it returns `true`, print `Withdrawal successful.` Otherwise print `Withdrawal denied. The amount must be greater than 0 and no more than the balance.`
8. **Choice 3:** call `PrintSummary`.
9. **Choice 4:** print `Final account summary:`, call `PrintSummary`, and then print `Goodbye!`
10. **Any other number:** print `Invalid choice. Please enter 1, 2, 3, or 4.`

You can assume the user always types a number at the menu.

## Sample run

In this sample run, the user's input appears after each prompt. The menu prints before every choice; after the first time, it is left out here to save space.

```
Enter account owner name: Jordan Rivera
Enter account number: 482915

Menu
1 - Deposit
2 - Withdraw
3 - Show account summary
4 - Quit
Enter choice: 1
Enter deposit amount: 250
Deposit successful.

Enter choice: 1
Enter deposit amount: -20
Deposit denied. The amount must be greater than 0.

Enter choice: 2
Enter withdrawal amount: 75.50
Withdrawal successful.

Enter choice: 2
Enter withdrawal amount: 500
Withdrawal denied. The amount must be greater than 0 and no more than the balance.

Enter choice: 3
Owner: Jordan Rivera
Account: 482915
Balance: $174.50
Transactions: 2

Enter choice: 7
Invalid choice. Please enter 1, 2, 3, or 4.

Enter choice: 4
Final account summary:
Owner: Jordan Rivera
Account: 482915
Balance: $174.50
Transactions: 2
Goodbye!
```

## Test your program

- Repeat the sample run above with the same inputs and compare your output line by line.
- Try to deposit 0 and a negative amount. Both should be denied, and the transaction count should not change.
- Try to withdraw exactly the full balance. That should succeed and leave a balance of $0.00.
- Try to withdraw one cent more than the balance. That should be denied.
- Enter a choice of 7 at the menu. The program should print the invalid choice message and show the menu again.

## Compile, run, and submit

Use the same workflow as every other project. The Quick Lookup Guide in Quick Links has the full list of steps, including working on a branch.

**Compile and run (from the terminal):**

```
cd COSC1030/bank-account
g++ main.cpp BankAccount.cpp -o output
./output
```

**Commit and push:**

```
git status
git add main.cpp BankAccount.cpp BankAccount.h output
git commit -m "Ready to grade bank-account"
git push
```

Your push must include the `output` file as well as your source files, or I cannot grade the project. When everything is pushed, open your repository on GitHub, click into the folder to confirm the files are really there, and then submit your GitHub COSC1030 repository URL on this assignment.
