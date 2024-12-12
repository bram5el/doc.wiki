[Самоучитель Python](https://pythonworld.ru/samouchitel-python)

## How To Retrieve Environment Variables in Python’s os Module
To retrieve existing environment variables in your system, you can use the os module. It has the .getenv function to retrieve variables:
```python
import os
os.getenv("USER")
```
If you try to retrieve a variable that doesn't exist the .getenv() function doesn't return anything, but we can change that behavior. You can use its default parameter to return a custom value if a variable doesn't exist:
```python
os.getenv("COMPUTER_PASSWORD", default="Nope!")
```