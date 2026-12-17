# Python Calculator

A simple Python calculator project with a `Calculator` class that provides
methods to add, subtract, multiply, and divide two numbers.

Create a calculator instance and call its arithmetic methods:

```python
from calculator import Calculator

calculator = Calculator()
product = calculator.multiply(6, 7)  # 42
quotient = calculator.divide(12, 3)  # 4.0
```

Dividing by zero raises Python's built-in `ZeroDivisionError`.

Run the demonstration from this directory with:

```bash
python main.py
```
