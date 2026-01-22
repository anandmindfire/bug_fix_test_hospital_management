# 🧪 Hospital Management System – Bug Finding Challenge

## 📌 Overview

This project is a **frontend debugging and logic assessment challenge** built using **HTML, CSS, and Vanilla JavaScript**.

Candidates are provided with a partially functional **Hospital Management System** that contains **15+ intentional bugs**. The objective is to **identify, debug, and fix** all issues within the given time.

This test evaluates:

* JavaScript logic
* Date & time calculations
* State management
* DOM manipulation
* Validation logic
* Business rule enforcement
* Edge case handling

---

## ⏱ Time Limit

**40–50 minutes**

---

## 🧩 Features Implemented (Buggy)

The application allows hospital staff to manage patient records and track hospital statistics.

---

### Patient Entry Fields

Each patient record contains:

* Patient Name
* Age
* Patient ID
* Doctor Name
* Department (Cardiology, Neurology, Orthopedics, General, etc.)
* Admit Date
* Discharge Date
* Room Number
* Daily Charge

---

### Displayed Per Patient

Each patient row should display:

* Name
* Patient ID
* Age
* Doctor
* Department
* Admit Date
* Discharge Date
* Number of Days Stayed
* Total Bill
* Current Status (Admitted / Discharged)

---

### Dashboard Statistics

The system displays:

* Total number of patients
* Currently admitted patients
* Discharged patients
* Total hospital revenue
* Average stay duration

---

## 📜 Business Rules (Must Be Enforced)

The following rules must be implemented correctly:

1. Patient name must not be empty
2. Patient ID must be unique
3. Age must be a valid positive number
4. Doctor name must not be empty
5. Department must be selected
6. Admit date must be valid
7. Discharge date must be after admit date
8. Stay duration must be calculated correctly
9. Total bill = number of days × daily charge
10. Daily charge must be positive
11. Discharging a patient must update all stats
12. Deleting a patient must update all stats
13. No NaN or undefined values should appear in UI
14. Table must not break on edge cases
15. Statistics must always be accurate

---

## 🧠 Candidate Tasks

Candidates must:

1. Identify all bugs
2. Fix incorrect calculations
3. Enforce all validation rules
4. Fix delete and discharge logic
5. Fix date handling
6. Ensure UI stability
7. Handle edge cases
8. Maintain consistent state
9. Ensure accurate statistics
10. Prevent invalid data entry

---

## 🚫 Restrictions

* ❌ No external libraries
* ❌ No frameworks
* ❌ No backend
* ❌ No UI frameworks

Use only:
✔ HTML
✔ CSS
✔ Vanilla JavaScript

---

## ✅ Bonus (Optional Enhancements)

If time permits, candidates may implement:

* Search by patient name or ID
* Filter by department
* Sorting by admit date
* Status color coding
* Edit patient record
* LocalStorage persistence
* Revenue charts
* Export to CSV

---

## 📂 Project Structure

```
/project-root
│
├── hospital.html
└── README.md
```

---

## 📢 Important Note

This is a **logic-first debugging challenge**, not a UI design test.

Focus on:
✔ Correctness
✔ Edge cases
✔ Business rule enforcement
