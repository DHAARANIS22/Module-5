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
class Person:
    def getdata(self):
        self.name = input("Enter Name: ")
        self.age = int(input("Enter Age: "))
 
class Employee(Person):
    def getemp(self):
        self.getdata()
        self.salary = int(input("Enter Salary: "))
 
    def displayemp(self):
        print("Employee Name:", self.name)
        print("Age:", self.age)
        print("Salary:", self.salary)
 
class Patient(Person):
    def getpatient(self):
        self.getdata()
        self.disease = input("Enter Disease: ")
 
    def displaypatient(self):
        print("Patient Name:", self.name)
        print("Age:", self.age)
        print("Disease:", self.disease)
 
e = Employee()
e.getemp()
e.displayemp()
 
p = Patient()
p.getpatient()
p.displaypatient()
```
## Sample Output
```
Enter Name: Rahul
Enter Age: 25
Enter Salary: 30000
Employee Name: Rahul
Age: 25
Salary: 30000

Enter Name: Priya
Enter Age: 30
Enter Disease: Fever
Patient Name: Priya
Age: 30
Disease: Fever
```
## Result
The Python program was successfully executed using Hierarchical Inheritance to input and display Employee and Patient details.
