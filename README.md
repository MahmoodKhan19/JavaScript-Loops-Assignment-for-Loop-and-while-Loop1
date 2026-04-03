# JavaScript-Loops-Assignment-for-Loop-and-while-Loop1

## Overview
This assignment contains solutions for JavaScript loop tasks, including both `for` and `while` loops.

## Files
- **index.html** - Interactive web interface to run and test all tasks
- **loops.js** - Console-based solutions for all tasks

## How to Use

### Interactive Browser Version (Recommended)
1. Open `index.html` in your web browser
2. Click the "Run" button next to each task to see the output
3. For the password checker task, enter "admin123" and click "Check Password"

### Console Version
1. Open `loops.js` in your editor
2. Run it with Node.js: `node loops.js`

---

## For Loop Tasks

### Task 1: Print numbers from 1 to 10
Displays numbers 1 through 10, one per line.

### Task 2: Print all even numbers from 1 to 20
Displays all even numbers (2, 4, 6, 8, etc.) between 1 and 20.

### Task 3: Display the multiplication table of 5
Shows the multiplication table for 5 (5×1=5, 5×2=10, etc.).

### Task 4: Calculate the sum of numbers from 1 to 50
Computes the total: 1+2+3+...+50 = **1275**

### Task 5: Print numbers in reverse order (10 to 1)
Displays numbers from 10 counting down to 1.

---

## While Loop Tasks

### Task 6: Print numbers from 1 to 10
Uses a while loop to display numbers 1 through 10.

### Task 7: Print all odd numbers from 1 to 20
Displays all odd numbers (1, 3, 5, 7, etc.) between 1 and 20.

### Task 8: Calculate the sum of numbers from 1 to 100
Computes the total: 1+2+3+...+100 = **5050**

### Task 9: Print numbers in reverse order (10 to 1)
Uses a while loop to display numbers from 10 down to 1.

### Task 10: Password Checker
Creates a password validation system that:
- Prompts the user to enter a password
- Keeps asking until the correct password ("admin123") is entered
- Tracks the number of attempts
- Grants access when correct password is provided

---

## Key Concepts

### For Loop
```javascript
for (let i = 1; i <= 10; i++) {
    console.log(i);
}
```
- **Initialization**: Set starting value
- **Condition**: Check if loop should continue
- **Increment**: Update the counter
- Best for: When you know how many iterations are needed

### While Loop
```javascript
let i = 1;
while (i <= 10) {
    console.log(i);
    i++;
}
```
- **Condition**: Checked before each iteration
- **Manual increment**: Done inside the loop
- Best for: Unknown number of iterations (like password validation)