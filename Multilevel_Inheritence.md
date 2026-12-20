# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
```
class Person:
    def getname(self):
        self.name = input("Enter Name: ")

class Age(Person):
    def getage(self):
        self.age = int(input("Enter Age: "))

class Location(Age):
    def getlocation(self):
        self.location = input("Enter Location: ")

    def display(self):
        print("Name:", self.name)
        print("Age:", self.age)
        print("Location:", self.location)

p = Location()
p.getname()
p.getage()
p.getlocation()
p.display()
```

## Sample Output

```
Enter Name: Rahul
Enter Age: 20
Enter Location: Chennai
Name: Rahul
Age: 20
Location: Chennai
```
## Result
The Python program was successfully executed using Multilevel Inheritance to input and display a person's name, age, and location.
