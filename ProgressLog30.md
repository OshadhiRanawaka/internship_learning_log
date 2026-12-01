# Progress Log 30

## Overview
Continuing my internship at ProLab R, I moved on to **Chapter 3** of the **Google Data Analysis with Python Specialisation** and worked through **While Loops** and **For Loops**.

## Resource
- **Course:** Google Data Analysis with Python Specialisation
- **Chapter:** Chapter 3, Loops and Strings

## Daily Progress Log

**Monday - 16.11.2026**
- Completed the Lab Test and Chapter Quiz of Chapter 2 : Functions and Conditional Statements
- Started **Chapter 3** and **While Loops**
- Went through the **introduction to loops and strings**:
  - **Loops**, such as `while` and `for` loops, repeat actions automatically until a process is complete
  - Automating repetitive tasks saves time, reduces human error, and increases productivity in data analysis projects
  - **Strings** are sequences of characters used for textual data like product descriptions or customer feedback
  - Indexing and slicing allow quick selection, filtering, and editing of string data
- Learned the **basics of while loops**:
  - A `while` loop repeatedly runs a block of code as long as a specified condition stays True
  - It differs from an `if` statement because the loop body can run multiple times, avoiding redundant code
- Worked through a **while loop example**.
- Learned about **logical operators and complex conditions**:
  - `and`, `or`, and `not` can combine multiple conditions in a `while` loop
  - The condition must always evaluate to a Boolean, which can involve comparison operators or function calls

**Tuesday - 17.11.2026**
- Completed the **number guessing game** example:
  - Generates a random number and gives the user five chances to guess it using a `while` loop
  - Tracks the number of guesses, takes user input, and converts it to an integer
  - Uses `if`, `elif`, and `else` to check each guess
  - Breaks out of the loop when the user guesses correctly or runs out of attempts
  - Shows how loops, conditionals, and user input work together
- Started **For Loops**
- Learned **for loops and iteration**:
  - A `for` loop iterates over a sequence of values and runs a block of code for each one
  - The syntax uses the `for` and `in` keywords, a variable for each value, and a colon to start the indented block
- Learned the **`range()` function**:
  - Generates a sequence of numbers starting from zero up to, but not including, a specified number
  - Commonly used with `for` loops to repeat actions a fixed number of times
- Looked at **practical applications**: reading files line by line and processing elements in multi-dimensional arrays, as fundamental tools for repeated procedures on objects with fixed lengths

**Wednesday - 18.11.2026**
- Completed **loops with multiple `range()` parameters**
- Learned **using the `range()` function with parameters**:
  - It can start from a specified value instead of zero
  - A **step** parameter sets the interval between numbers, such as counting by tens
- Worked through **`range()` examples**
- Learned **choosing between `for` loops and `while` loops**:
  - `for` loops suit iterating over a sequence of elements, such as records in a dataset, and improve readability
  - `while` loops suit repeating actions until a Boolean condition changes, without rewriting the same code
  - Both can be used depending on preference

## Key Takeaways
- Completed While Loops and  For Loops of Chapter 3
- `while` loops repeat code as long as a condition is True, and combine well with logical operators and conditionals
- `for` loops with `range()` handle fixed-length repetition, and the start and step parameters give control over the sequence
- Picking the right loop type makes code more readable and avoids repetition

## Next Steps
- Move on to  the Topic - **Strings** in Chapter 3
- Practise `while` and `for` loops with `range()` in Jupyter Notebook
