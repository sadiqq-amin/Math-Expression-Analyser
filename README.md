# Math Expression Evaluator with Lexer and Recursive Descent Parser

This Python project performs lexical and syntax analysis of mathematical expressions using a custom **Lexer** and **Recursive Descent Parser**. It safely evaluates expressions and supports user-defined variables along with standard mathematical functions and constants.

---

## Features

- Tokenizes input expressions (Lexical Analysis)
- Parses expressions using Recursive Descent Parsing (Syntax Analysis)
- Detects variables and prompts the user to enter their values (e.g., `x`, `a`, `b`)
- Supports standard mathematical functions:
  - `sin`, `cos`, `tan`
  - `asin`, `acos`, `atan`
  - `sqrt`, `log`, `log10`, `exp`, `pow`
- Supports mathematical constants:
  - `pi`, `e`
- Handles exponentiation using `^` or `**`
- Safe evaluation using a restricted execution environment

---

## Project Structure

```
.
├── main.py               # Entry point of the program
├── lexicalanalyser.py    # Lexer for tokenizing input expressions
├── parser.py             # Recursive Descent Parser implementation
└── README.md             # Project documentation
```

---

## Requirements

- Python 3.x
- `math` module (built-in with Python)

---

## How It Works

1. The input mathematical expression is tokenized using the Lexer.
2. The Recursive Descent Parser validates the syntax of the expression.
3. Variables are detected and the user is prompted to provide their values.
4. The parsed expression is safely evaluated using a restricted environment.
5. The final computed result is displayed.

---

## How to Run

```bash
python main.py
```

Enter a mathematical expression when prompted, for example:

```
sin(x) + sqrt(a^2 + b^2)
```

The program will request values for variables (`x`, `a`, `b`) before evaluation.

---

## Learning Outcomes

- Understanding lexical analysis and tokenization
- Implementing recursive descent parsing
- Building a safe expression evaluator
- Working with abstract syntax and mathematical functions

---
