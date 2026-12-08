# Grade Report Programming Project

## Task overview

Write a program that reads students' exam scores from a file, calculates each student's average and letter grade, and writes a neatly formatted grade report to a new file. This project brings together most of what you have learned so far: functions, branches, loops, formatted output, and this week's new topic, reading and writing files.

### What you will practice

- Reading a file with an `ifstream` and checking that it opened (zyBooks section 9.5).
- Writing a file with an `ofstream` (section 9.7).
- Writing and calling functions that return a value (Module 5).
- Choosing a letter grade with an if-else-if chain (Module 3).
- Using a loop with counters, a running total, and highest and lowest tracking (Module 4).
- Formatting columns with `setw`, `left`, `right`, `fixed`, and `setprecision` (section 9.2).

## Before you start

Open the `grade-report` folder in your COSC1030 repository. It contains three files: `instructions.md` (these instructions), `main.cpp` (a starter file with the header comment), and `scores.txt` (the data file your program reads).

If your repository does not have a `grade-report` folder, create one inside your COSC1030 folder, then create `main.cpp` and `scores.txt` inside it. Copy the contents of `scores.txt` exactly as shown below.

**scores.txt**

```
Avery Johnson 92 88 95 91
Blake Martinez 78 85 80 75
Casey Nguyen 65 70 58 73
Dakota Smith 88 91 84 79
Emerson Lee 55 62 49 60
Finley Brown 99 97 100 98
Harper Wilson 72 68 75 81
Jordan Davis 83 79 88 84
```

Each line holds one student: a first name, a last name, and four whole-number exam scores from 0 to 100, all separated by spaces. Your program must work for any number of lines in this format, not just these eight, so do not hard-code the number of students.

## Requirements

1. Start `main.cpp` with the same header comment as every other project: your name, the date, `Grade Report Programming Project`, and `COSC 1030`.
2. Include `<iostream>`, `<fstream>`, `<iomanip>`, and `<string>`, and add `using namespace std;`.
3. Write a function named `computeAverage` with this exact header:
    - `double computeAverage(int score1, int score2, int score3, int score4)`
    - It returns the average of the four scores as a `double`. Divide by `4.0`, not `4`. Dividing an int total by the int 4 would throw away the decimal part (integer division, Module 2).
4. Write a function named `letterGrade` with this exact header:
    - `char letterGrade(double average)`
    - It returns `'A'` for 90 and above, `'B'` for 80 up to but not including 90, `'C'` for 70 up to 80, `'D'` for 60 up to 70, and `'F'` for anything below 60.
5. Put both function definitions above `main()`.
6. In `main()`, open `scores.txt` with an `ifstream`. If it did not open (`!inFS.is_open()`), print exactly `Error: could not open scores.txt` and end the program with `return 1;`.
7. Open `report.txt` with an `ofstream`. If it did not open, print exactly `Error: could not open report.txt` and end the program with `return 1;`.
8. Write the report heading to `report.txt`:
    - The line `COSC 1030 Grade Report`, followed by one blank line.
    - A column heading line: `Student` left-aligned in a width of 20, then `Average` right-aligned in a width of 10, then `Grade` right-aligned in a width of 8.
    - A line of 38 hyphens.
9. Read the file with a loop that stops when the data runs out:
    - `while (inFS >> firstName >> lastName >> score1 >> score2 >> score3 >> score4)`
    - For each student, build the full name as `firstName + " " + lastName`, then call `computeAverage` and `letterGrade`.
    - Write one row to `report.txt`: the full name left-aligned in a width of 20, the average right-aligned in a width of 10 with exactly one decimal place, and the letter grade right-aligned in a width of 8.
10. While the loop runs, keep track of:
    - The number of students.
    - A running total of the averages, so you can compute the class average afterward.
    - The highest average and the name of the student who earned it. Tip: start the highest at -1 so the first student always replaces it.
    - The lowest average and that student's name. Tip: start the lowest at 101.
    - How many students earned each letter grade, A through F.
11. After the loop, close the input file.
12. Write the summary to `report.txt`, with each average shown to one decimal place:
    - A line of 38 hyphens.
    - `Students: ` followed by the number of students.
    - `Class average: ` followed by the class average (the total of the averages divided by the number of students).
    - `Highest average: ` followed by the student's name and their average in parentheses.
    - `Lowest average: ` followed by the student's name and their average in parentheses.
    - A blank line, then `Grade counts:`, then one line each for `A: `, `B: `, `C: `, `D: `, and `F: ` followed by the count.
13. Close the report file.
14. Print exactly two lines to the screen: `Read 8 students from scores.txt.` (using your count, not a hard-coded 8) and `Report written to report.txt.`

## Expected output

With the `scores.txt` file above, your program should print this to the screen:

**Screen output:**

```
Read 8 students from scores.txt.
Report written to report.txt.
```

And `report.txt` should contain exactly this. Open it in VS Code, or type `cat report.txt` in the terminal, to check.

**report.txt:**

```
COSC 1030 Grade Report

Student                Average   Grade
--------------------------------------
Avery Johnson             91.5       A
Blake Martinez            79.5       C
Casey Nguyen              66.5       D
Dakota Smith              85.5       B
Emerson Lee               56.5       F
Finley Brown              98.5       A
Harper Wilson             74.0       C
Jordan Davis              83.5       B
--------------------------------------
Students: 8
Class average: 79.4
Highest average: Finley Brown (98.5)
Lowest average: Emerson Lee (56.5)

Grade counts:
A: 2
B: 2
C: 2
D: 1
F: 1
```

## Test your program

- Compare your `report.txt` with the expected output above, line by line. Spacing counts: the columns should line up exactly.
- Change one student's scores in `scores.txt` so their average crosses a grade boundary (for example, make Blake Martinez's average exactly 80.0) and confirm the letter grade changes from C to B. Then put the original scores back.
- Add a ninth student to the end of `scores.txt`, run the program again, and confirm the count, class average, and grade counts all update. Then remove the extra line.
- Temporarily rename `scores.txt` to something else and run the program. It should print `Error: could not open scores.txt` and stop. Then rename it back.

## Compile, run, and submit

Use the same workflow as every other project. The Quick Lookup Guide in Quick Links has the full list of steps, including working on a branch.

**Compile and run (from the terminal):**

```
cd COSC1030/grade-report
g++ main.cpp -o output
./output
```

**Commit and push:**

```
git status
git add main.cpp scores.txt report.txt output
git commit -m "Ready to grade grade-report"
git push
```

Your push must include the `output` file as well as your source files, or I cannot grade the project. When everything is pushed, open your repository on GitHub, click into the folder to confirm the files are really there, and then submit your GitHub COSC1030 repository URL on this assignment.
