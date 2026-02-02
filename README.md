 Task 11: Regular Expressions for Data Validation

## 📌 Overview
This task demonstrates how to use **regular expressions (regex)** in Python to validate real-world user inputs such as **email addresses, Indian mobile numbers, and passwords**.  
It centralizes validation logic into reusable functions and handles edge cases gracefully.

---

## 🛠 Tools Used
- Python  
- Built-in `re` module  
- VS Code / Jupyter / PyCharm  

---

## 📂 Project File
- `regex_validation.py` – Script for validating email, phone, and password

---

## 🔑 Key Concepts Covered
- Regex pattern matching with `re`
- Input validation for real-world data
- Reusable validation functions
- Edge case handling
- Clean error and success messages

---

## ▶ How to Run
```bash
python regex_validation.py
🧾 Source Code (regex_validation.py)
# TASK 11: Regular Expressions for Data Validation
# This script validates email, Indian phone numbers, and passwords using regex

import re

# -----------------------------
# Email validation
# -----------------------------
def validate_email(email):
    """
    Validates an email address using regex.
    """
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return re.match(pattern, email)

# -----------------------------
# Indian mobile number validation
# -----------------------------
def validate_phone(phone):
    """
    Validates Indian mobile numbers (10 digits, starting with 6–9).
    """
    pattern = r'^[6-9]\d{9}$'
    return re.match(pattern, phone)

# -----------------------------
# Password validation
# -----------------------------
def validate_password(password):
    """
    Password must:
    - Be at least 8 characters
    - Contain at least one digit
    - Contain at least one special character
    """
    pattern = r'^(?=.*\d)(?=.*[@$!%*#?&])[A-Za-z\d@$!%*#?&]{8,}$'
    return re.match(pattern, password)

# -----------------------------
# User input and validation
# -----------------------------
def main():
    email = input("Enter email: ")
    phone = input("Enter Indian mobile number: ")
    password = input("Enter password: ")

    print("\n--- Validation Results ---")

    if email and validate_email(email):
        print("Email: Valid")
    else:
        print("Email: Invalid")

    if phone and validate_phone(phone):
        print("Phone: Valid")
    else:
        print("Phone: Invalid")

    if password and validate_password(password):
        print("Password: Strong")
    else:
        print("Password: Weak")

if __name__ == "__main__":
    main()
📦 Deliverables
Python script validating email, phone, and password (regex_validation.py)

🎯 Learning Outcome
After completing this task, the intern understands:

How to use regex for real-world input validation

Pattern matching and edge case handling

Writing reusable validation functions

Building secure and user-friendly input systems
