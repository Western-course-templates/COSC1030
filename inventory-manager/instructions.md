# Inventory Manager, Part 1

## Task overview

The Inventory Manager is the course's final project, built in two parts. In Part 1, you write an `Item` class that represents one product in a small hardware store, load the store's inventory from a file into a vector of `Item` objects, sort it by name, and print a formatted inventory report with totals. In Part 2 (Module 15), you will turn it into a full menu-driven program.

### What you will practice

- Writing overloaded constructors (zyBooks section 7.11) with constructor initializer lists (section 7.12).
- Overloading the `<` operator and sorting a vector of objects with `sort()` (section 7.15, especially Figure 7.15.2).
- Splitting a class into `Item.h` and `Item.cpp` (section 7.8).
- Reading a file into a vector (Modules 6 and 7).
- Passing a vector to a function by reference and by `const` reference (section 6.11).
- Formatting a table with `setw`, `left`, `right`, `fixed`, and `setprecision` (section 9.2).

## Before you start

Open the `inventory-manager` folder in your COSC1030 repository. It contains `instructions.md`, `inventory.txt` (the data file), and three starter files with header comments: `Item.h`, `Item.cpp`, and `main.cpp`. If your repository does not have an `inventory-manager` folder, create it inside your COSC1030 folder, create those files, and copy the contents of `inventory.txt` exactly as shown below.

**inventory.txt**

```
Claw-Hammer 12 14.99
Tape-Measure 8 9.49
Cordless-Drill 3 89.99
Wood-Screws-100 40 6.25
Safety-Glasses 15 4.75
Work-Gloves 4 12.50
Utility-Knife 20 7.99
Level-24in 2 19.95
Paint-Roller 9 8.49
Extension-Cord 6 21.00
```

Each line holds one product: a name, the quantity on hand (a whole number), and the price of one unit, separated by spaces. Item names never contain spaces; they use hyphens instead, like `Claw-Hammer`. That lets you read a whole line with one `>>` statement.

## Part A: the Item class (Item.h)

Put the class definition in `Item.h`, inside an include guard (`#ifndef ITEM_H`, `#define ITEM_H`, and `#endif`), after `#include <string>` and `using namespace std;`. Use exactly these member names:

**Item.h (class definition):**

```
class Item {
   public:
      Item();
      Item(string itemName, int itemQuantity, double itemPrice);
      string GetName() const;
      int GetQuantity() const;
      double GetPrice() const;
      void SetQuantity(int newQuantity);
      void SetPrice(double newPrice);
      double GetTotalValue() const;
      bool operator<(const Item& other) const;

   private:
      string name;
      int quantity;
      double price;
};
```

## Part B: the member functions (Item.cpp)

In `Item.cpp`, add `#include "Item.h"` and define each member function:

1. **Default constructor** `Item()`: use a constructor initializer list to set `name` to `"none"`, `quantity` to `0`, and `price` to `0.0`. The function body is empty: `Item::Item() : name("none"), quantity(0), price(0.0) { }`
2. **Second constructor** `Item(string itemName, int itemQuantity, double itemPrice)`: use a constructor initializer list to set all three data members from the parameters.
3. **Accessors** `GetName`, `GetQuantity`, and `GetPrice`: return the matching data member.
4. **SetQuantity(int newQuantity)**: change `quantity` only if `newQuantity` is 0 or more. If it is negative, leave `quantity` unchanged.
5. **SetPrice(double newPrice)**: change `price` only if `newPrice` is 0 or more.
6. **GetTotalValue()**: return `quantity * price`, the total value of this item's stock.
7. **operator<(const Item& other)**: return `true` if this item's name comes before the other item's name, that is, `return name < other.name;`. This is what lets `sort()` put items in alphabetical order.

## Part C: the program (main.cpp)

In `main.cpp`, include `<iostream>`, `<fstream>`, `<iomanip>`, `<string>`, `<vector>`, `<algorithm>`, and `"Item.h"`, and add `using namespace std;`. Then write these two functions above `main()`:

1. `bool LoadInventory(string fileName, vector<Item>& items)`
    - Open the file with an `ifstream`. If it did not open, return `false`.
    - Read the file with `while (inFS >> name >> quantity >> price)`. For each line, create an `Item` with the second constructor and add it to the vector with `push_back`.
    - Close the file and return `true`.
    - The vector is passed by reference (`&`) so the items you add are still there after the function returns.
2. `void PrintReport(const vector<Item>& items)`
    - The vector is passed by `const` reference: the function can read the items but not change them (section 6.11).
    - Print `Inventory Report` and a blank line.
    - Print the column headings: `Item` left-aligned in a width of 20, then `Qty` right-aligned in a width of 6, `Price` right-aligned in a width of 10, and `Value` right-aligned in a width of 12.
    - Print a line of 48 hyphens.
    - For each item, print its name left-aligned in a width of 20, then its quantity (width 6), price (width 10), and total value (width 12), all right-aligned. Show the price and value with exactly two decimal places.
    - Add up the total units (all quantities) and the total value as you go.
    - Print another line of 48 hyphens, then `Number of items: ` with the vector's size, `Total units: ` with the total quantity, and `Total inventory value: $` with the total value to two decimal places.

Then, in `main()`:

1. Declare an empty `vector<Item>`.
2. Call `LoadInventory("inventory.txt", items)`. If it returns `false`, print exactly `Error: could not open inventory.txt` and end the program with `return 1;`.
3. Sort the vector by name with `sort(items.begin(), items.end());`. This uses your `operator<`.
4. Call `PrintReport(items)`.

## Expected output

With the `inventory.txt` file above, your program should print exactly this. Notice that the items are now in alphabetical order, even though they are not in that order in the file.

```
Inventory Report

Item                   Qty     Price       Value
------------------------------------------------
Claw-Hammer             12     14.99      179.88
Cordless-Drill           3     89.99      269.97
Extension-Cord           6     21.00      126.00
Level-24in               2     19.95       39.90
Paint-Roller             9      8.49       76.41
Safety-Glasses          15      4.75       71.25
Tape-Measure             8      9.49       75.92
Utility-Knife           20      7.99      159.80
Wood-Screws-100         40      6.25      250.00
Work-Gloves              4     12.50       50.00
------------------------------------------------
Number of items: 10
Total units: 119
Total inventory value: $1299.13
```

## Test your program

- Compare your output with the expected output above, line by line. The columns should line up exactly.
- Check one row by hand: Claw-Hammer has 12 units at $14.99, so its value should be $179.88.
- Add a line for a new item to the end of `inventory.txt`, such as `Duct-Tape 7 5.50`, and run the program. The new item should appear in alphabetical order, and the totals should update. Then remove the line.
- Temporarily rename `inventory.txt` and run the program. It should print `Error: could not open inventory.txt` and stop. Then rename it back.

## Compile, run, and submit

Use the same workflow as every other project. The Quick Lookup Guide in Quick Links has the full list of steps, including working on a branch.

**Compile and run (from the terminal):**

```
cd COSC1030/inventory-manager
g++ main.cpp Item.cpp -o output
./output
```

**Commit and push:**

```
git status
git add main.cpp Item.cpp Item.h inventory.txt output
git commit -m "Ready to grade inventory-manager"
git push
```

Your push must include the `output` file as well as your source files, or I cannot grade the project. When everything is pushed, open your repository on GitHub, click into the folder to confirm the files are really there, and then submit your GitHub COSC1030 repository URL on this assignment.

Part 2 builds directly on this code, in the same folder. Make sure Part 1 is committed and pushed before you start Part 2.

---

# Inventory Manager, Part 2

## Task overview

In Part 2 of the final project, you turn your Inventory Manager into a complete menu-driven program. The user can list the inventory, search for an item, add a new item, update an item's quantity after a sale or a restock, see which items are running low, and save the changes back to the file. You will keep your `Item` class from Part 1 exactly as it is, and add new functions to `main.cpp`.

There is no new zyBooks reading for this project. It uses only what you have already learned, and it pulls together almost the whole course: classes and objects, vectors, files, functions, loops, branches, linear search, and formatted output.

### What you will practice

- Writing a linear search function that returns an index or -1 (Module 9).
- Modifying objects stored in a vector through their member functions (Modules 12 and 13).
- Writing a file with an `ofstream` so the next run can read it back (Module 7).
- Validating input with a loop (Module 4).
- Breaking a larger program into small, single-purpose functions (Module 5).

## Before you start

Work in the same `inventory-manager` folder you used for Part 1. Make sure your Part 1 code is committed and pushed, and that your Part 1 program produces the expected report. Do not change `Item.h` or `Item.cpp`. Everything new goes in `main.cpp`.

Your program will rewrite `inventory.txt` every time you save. While you are testing, it is a good idea to keep a copy of the original file. In the terminal, `cp inventory.txt inventory-original.txt` makes one, and `cp inventory-original.txt inventory.txt` puts the original back.

## New functions to add to main.cpp

Keep your `LoadInventory` and `PrintReport` functions from Part 1. Add a constant above all the functions: `const int LOW_STOCK_LIMIT = 5;`. Then add these functions above `main()`:

1. `int FindItem(const vector<Item>& items, string name)`
    - A linear search: loop through the vector and compare each item's `GetName()` with `name`.
    - Return the index of the matching item, or `-1` if no item has that name. Names must match exactly, including capital letters and hyphens.
    - The search, add, and update functions below all use `FindItem`.
2. `bool SaveInventory(string fileName, const vector<Item>& items)`
    - Open the file with an `ofstream`. If it did not open, return `false`.
    - Write one line per item in the same format as `inventory.txt`: the name, a space, the quantity, a space, and the price with exactly two decimal places.
    - Close the file and return `true`.
3. `void SearchForItem(const vector<Item>& items)`
    - Print `Enter item name: ` and read the name with `cin >>`.
    - If `FindItem` returns -1, print `No item named ` followed by the name and ` was found.`
    - Otherwise, print the item in this format, with prices to two decimal places: `Claw-Hammer: 12 on hand at $14.99 each (value $179.88)`
4. `void AddNewItem(vector<Item>& items)`
    - Print `Enter new item name (no spaces): ` and read the name.
    - If an item with that name already exists, print `An item named ` followed by the name and ` already exists.` and return without adding anything.
    - Print `Enter quantity: ` and read it. While the quantity is negative, print `Quantity cannot be negative. Enter quantity: ` and read it again.
    - Print `Enter price: ` and read it. While the price is negative, print `Price cannot be negative. Enter price: ` and read it again.
    - Create the new `Item`, add it to the vector with `push_back`, sort the vector again so it stays in alphabetical order, and print `Added ` followed by the name and a period.
5. `void UpdateQuantity(vector<Item>& items)`
    - Print `Enter item name: ` and read the name. If it is not found, print the same not-found message as the search and return.
    - Print `Current quantity: ` followed by the item's quantity.
    - Print `Enter change (positive to restock, negative for a sale): ` and read a whole number.
    - Add the change to the current quantity. If the result would be below zero, print `Not enough stock. Only ` followed by the current quantity and ` on hand.` and leave the quantity unchanged.
    - Otherwise, update the item with `items.at(index).SetQuantity(newQuantity)` and print `New quantity for ` followed by the name, a colon and space, and the new quantity.
6. `void ShowLowStock(const vector<Item>& items)`
    - Print `Low-stock items (fewer than 5 on hand):` using the `LOW_STOCK_LIMIT` constant for the number.
    - For each item whose quantity is less than `LOW_STOCK_LIMIT`, print two spaces, the name, and the quantity in parentheses, for example `  Work-Gloves (4)`.
    - If no items are low, print `  None. Every item has at least 5 on hand.` instead.

## The main function

1. Declare an empty `vector<Item>` and load `inventory.txt` with `LoadInventory`. If loading fails, print `Error: could not open inventory.txt` and end the program with `return 1;`.
2. Sort the vector by name, then print `Loaded ` followed by the number of items and ` items from inventory.txt.`
3. Use a loop that shows the menu and handles the user's choice until they choose 6. Print a blank line before each menu, then print the menu exactly like this:
    - `Inventory Menu`
    - `1 - List inventory`
    - `2 - Search for an item`
    - `3 - Add a new item`
    - `4 - Update an item's quantity`
    - `5 - Show low-stock items`
    - `6 - Save and quit`
    - `Enter choice: `
4. After reading the choice, print a blank line, then call the matching function: 1 calls `PrintReport`, 2 calls `SearchForItem`, 3 calls `AddNewItem`, 4 calls `UpdateQuantity`, and 5 calls `ShowLowStock`.
5. **Choice 6:** call `SaveInventory("inventory.txt", items)`. If it returns `true`, print `Inventory saved to inventory.txt. Goodbye!` Otherwise print `Error: could not save inventory.txt`.
6. **Any other number:** print `Invalid choice. Please enter a number from 1 to 6.`

You can assume the user always types a number at the menu and a whole number when asked for a quantity or a change. Keep `main()` short: its job is to show the menu and call the right function.

## Sample run

This sample run starts from the original `inventory.txt` from Part 1. The user's input appears after each prompt. The menu prints before every choice; after the first time, it is left out here to save space.

```
Loaded 10 items from inventory.txt.

Inventory Menu
1 - List inventory
2 - Search for an item
3 - Add a new item
4 - Update an item's quantity
5 - Show low-stock items
6 - Save and quit
Enter choice: 1

Inventory Report

Item                   Qty     Price       Value
------------------------------------------------
Claw-Hammer             12     14.99      179.88
Cordless-Drill           3     89.99      269.97
Extension-Cord           6     21.00      126.00
Level-24in               2     19.95       39.90
Paint-Roller             9      8.49       76.41
Safety-Glasses          15      4.75       71.25
Tape-Measure             8      9.49       75.92
Utility-Knife           20      7.99      159.80
Wood-Screws-100         40      6.25      250.00
Work-Gloves              4     12.50       50.00
------------------------------------------------
Number of items: 10
Total units: 119
Total inventory value: $1299.13

Enter choice: 2

Enter item name: Claw-Hammer
Claw-Hammer: 12 on hand at $14.99 each (value $179.88)

Enter choice: 2

Enter item name: Hammer
No item named Hammer was found.

Enter choice: 3

Enter new item name (no spaces): Sandpaper-Pack
Enter quantity: -4
Quantity cannot be negative. Enter quantity: 10
Enter price: 3.25
Added Sandpaper-Pack.

Enter choice: 3

Enter new item name (no spaces): Claw-Hammer
An item named Claw-Hammer already exists.

Enter choice: 4

Enter item name: Level-24in
Current quantity: 2
Enter change (positive to restock, negative for a sale): 10
New quantity for Level-24in: 12

Enter choice: 4

Enter item name: Cordless-Drill
Current quantity: 3
Enter change (positive to restock, negative for a sale): -5
Not enough stock. Only 3 on hand.

Enter choice: 4

Enter item name: Cordless-Drill
Current quantity: 3
Enter change (positive to restock, negative for a sale): -2
New quantity for Cordless-Drill: 1

Enter choice: 5

Low-stock items (fewer than 5 on hand):
  Cordless-Drill (1)
  Work-Gloves (4)

Enter choice: 9

Invalid choice. Please enter a number from 1 to 6.

Enter choice: 6

Inventory saved to inventory.txt. Goodbye!
```

After that run, `inventory.txt` contains:

**inventory.txt after saving:**

```
Claw-Hammer 12 14.99
Cordless-Drill 1 89.99
Extension-Cord 6 21.00
Level-24in 12 19.95
Paint-Roller 9 8.49
Safety-Glasses 15 4.75
Sandpaper-Pack 10 3.25
Tape-Measure 8 9.49
Utility-Knife 20 7.99
Wood-Screws-100 40 6.25
Work-Gloves 4 12.50
```

Notice that the new item is in alphabetical order, the two updated quantities changed, and the prices are written with two decimal places.

## Test your program

- Start from the original `inventory.txt` and repeat the sample run above with the same inputs. Compare your output and your saved file line by line.
- Run the program a second time and choose 1. The report should show the changes you saved in the first run, which proves your save and load work together.
- Search for a name with different capitalization, such as `claw-hammer`. It should not be found, because names must match exactly.
- Try to sell exactly all of an item's stock. The new quantity should be 0, and the item should appear in the low-stock list.
- When you are done testing, restore the original file with `cp inventory-original.txt inventory.txt` before your final commit, or leave your test changes in. Either is fine.

## Compile, run, and submit

Use the same workflow as every other project. The Quick Lookup Guide in Quick Links has the full list of steps, including working on a branch.

**Compile and run (from the terminal):**

```
cd COSC1030/inventory-manager
g++ main.cpp Item.cpp -o output
./output
```

**Commit and push:**

```
git status
git add main.cpp Item.cpp Item.h inventory.txt output
git commit -m "Ready to grade inventory-manager"
git push
```

Your push must include the `output` file as well as your source files, or I cannot grade the project. When everything is pushed, open your repository on GitHub, click into the folder to confirm the files are really there, and then submit your GitHub COSC1030 repository URL on this assignment.
