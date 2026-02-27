# 🎓 CGPA-COUNTER

## 📌 About

**CGPA-COUNTER** is a console-based CGPA and SGPA calculator built using **C++**.

This project is designed for students to easily calculate:

* 📘 Present Semester SGPA  
* 🎓 Overall CGPA  

The program ensures proper input validation and accurate calculation based on credit-weighted grade points.

It is specially structured for BSc in CSE academic semesters but can be adapted for any department.

---

## 🚀 Features

* ✅ Calculate Present Semester SGPA  
* ✅ Calculate Overall CGPA  
* ✅ Credit-weighted grade calculation  
* ✅ Input validation and error handling  
* ✅ User-friendly console interface  
* ✅ Supports incomplete semesters (enter -1 to skip)

---

## 🧮 How It Works

### 🔹 Present Semester SGPA
- Enter number of courses
- Enter credit for each course
- Enter grade point (0.0 – 4.0)
- Program calculates weighted SGPA

### 🔹 Overall CGPA
- Enter SGPA for each semester
- Program multiplies SGPA × semester credits
- Calculates total weighted CGPA
- Skips semesters not completed

---

## 🛠 Technologies Used

* **C++**
* Standard Template Library (STL)
* iostream
* vector
* iomanip
* limits

---

## ▶️ How to Run

Make sure you have **G++ compiler** installed.

### Compile the Program

```bash
g++ cgpa.cpp -o cgpa