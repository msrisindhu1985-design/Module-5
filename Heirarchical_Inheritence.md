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

## Program
```
# Base Class
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        return self.name

    def getAge(self):
        return self.age

# Derived Class 1
class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        print("\n--- Employee Details ---")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)

# Derived Class 2
class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print("\n--- Patient Details ---")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)

# Get user input for Employee
print("Enter Employee Details:")
emp_name = input("Name: ")
emp_age = int(input("Age: "))
emp_id = input("Employee ID: ")
emp_dept = input("Department: ")

# Get user input for Patient
print("\nEnter Patient Details:")
pat_name = input("Name: ")
pat_age = int(input("Age: "))
pat_id = input("Patient ID: ")
pat_disease = input("Disease: ")

# Create objects and display collected information
emp = Employee(emp_name, emp_age, emp_id, emp_dept)
pat = Patient(pat_name, pat_age, pat_id, pat_disease)

emp.getEmployeeDetails()
pat.getPatientDetails()
```

## Sample Output
Enter Employee Details:
Name: Arun
Age: 32
Employee ID: EMP101
Department: IT

Enter Patient Details:
Name: Meena
Age: 45
Patient ID: PAT202
Disease: Fever

--- Employee Details ---
Name: Arun
Age: 32
Employee ID: EMP101
Department: IT

--- Patient Details ---
Name: Meena
Age: 45
Patient ID: PAT202
Disease: Fever

## Result
Thus, the Python program to demonstrate Hierarchical Inheritance using the base class Details and derived classes Employee and Patient has been executed successfully, and the output was verified.


