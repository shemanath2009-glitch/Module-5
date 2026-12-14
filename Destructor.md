# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.

## 🚀 Overview

The program defines a class `Demo` with:

- A **constructor** `__init__` that initializes an instance variable and prints a message.
- A **destructor** `__del__` that prints a message when the object is destroyed.

## 🧠 Algorithm

1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.

## 🧾 Program

```python
class Demo:
    def __init__(self):
        self.status = "Alive"
        print(self.status)

    def __del__(self):
        print("Object is being destroyed")

d = Demo()
del d
```

## 🧪 Output

<img width="1895" height="123" alt="image" src="https://github.com/user-attachments/assets/be7f24d0-126e-42a1-801c-57ee1fe5ac16" />


## Result
The Python program implementing a destructor was executed successfully. The constructor `__init__` initialized `status` to "Alive" and printed it. When the object was deleted with `del`, the destructor `__del__` ran and printed "Object is being destroyed".
