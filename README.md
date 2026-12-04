# Python Week 1 Project: Basics Toolkit

## Goal

Build a menu-driven command-line program that combines the Week 1 Python basics exercises.

## Requirements

Create `main.py` with a menu offering these five tools:

1. **Circle area** — Ask for a radius and display the area using `math.pi`. Reject negative radii.
2. **Even or odd** — Ask for an integer and report whether it is even or odd.
3. **Factorial** — Calculate the factorial of a non-negative integer using a recursive function. Remember that `0!` is `1`.
4. **Vowel and consonant counter** — Ask for a line of text and count vowels and consonants. Ignore spaces, digits, and punctuation; count letters only.
5. **Fibonacci sequence** — Ask for a positive number of terms and display that many terms starting with `0, 1`.

The menu should repeat until the user chooses **Quit**. Put each tool's logic in its own function. Handle invalid menu choices and invalid inputs with a helpful message instead of crashing. Use only Python's standard library.

## Deliverables

- `main.py` with the completed program
- A short README section describing how to run the program

## Completion checklist

- All five tools work for valid input.
- Factorial uses recursion and handles zero.
- Fibonacci displays exactly the requested number of terms.
- The menu returns after each tool and exits on **Quit**.
- Invalid input is handled clearly.
- Code is organized into readable functions with useful comments.

## Suggested grading

- Five tools work correctly: 50 points
- Menu and input handling: 20 points
- Functions and code readability: 20 points
- Run instructions and example usage: 10 points

## Course reference

[Learn Python - Full Course for Beginners](https://www.youtube.com/watch?v=rfscVS0vtbw)

## How to run

From the project folder, run:

```bash
python main.py
```
