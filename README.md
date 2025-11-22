Calculator
==========

Simple safe calculator REPL and evaluator.

Run the REPL on Windows PowerShell:

```powershell
python Main.py
```

Run tests:

```powershell
python -m unittest test_calc.py
```

Simple interactive calculator (single-file).

What it does
- Prompts for a first number, an operator, and a second number.
- Supported operators: +  -  *  /
- Handles division-by-zero with a friendly error message.
- Validates numeric input and reports invalid entries.

How to run (PowerShell)

```powershell
python Main.py
```

Example session

```
Simple Python Calculator (+, -, *, /)
Enter first number: 12
Enter operator (+, -, *, /): *
Enter second number: 3
Result: 36.0
```

Notes
- This is intentionally minimal and interactive. No extra dependencies required.
- If you want a non-interactive evaluator (expression parsing) or unit tests added back, I can add them.
