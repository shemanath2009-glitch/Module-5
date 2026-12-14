# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## 🧾 Program

```python
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        return self.name

    def getAge(self):
        return self.age


class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        print("Employee Name:", self.getName())
        print("Age:", self.getAge())
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print("Patient Name:", self.getName())
        print("Age:", self.getAge())
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


print("Enter Employee details:")
emp_name = input("Name: ")
emp_age = int(input("Age: "))
emp_id = input("Employee ID: ")
emp_dept = input("Department: ")
employee = Employee(emp_name, emp_age, emp_id, emp_dept)

print("\nEnter Patient details:")
pat_name = input("Name: ")
pat_age = int(input("Age: "))
pat_id = input("Patient ID: ")
pat_disease = input("Disease: ")
patient = Patient(pat_name, pat_age, pat_id, pat_disease)

print("\n--- Employee Details ---")
employee.getEmployeeDetails()

print("\n--- Patient Details ---")
patient.getPatientDetails()
```

## Sample Output
<img width="1897" height="787" alt="image" src="https://github.com/user-attachments/assets/9c474f51-c8c3-43cd-9d87-2fa433217aa9" />


## Result
The Python program using hierarchical inheritance was executed successfully. The base class `Details` stored the common `name` and `age` attributes, and the derived classes `Employee` and `Patient` each inherited them and added their own fields. For the sample inputs, the program displayed the employee record for Anita and the patient record for Rahul.
