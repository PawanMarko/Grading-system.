# 📊 Student Grading Program (Python)

A simple Python program that converts student exam scores into grade categories using conditional logic.

This project is designed for beginners to practice:
- Dictionaries
- Loops
- Conditional statements (`if / elif / else`)
- Data processing

---

## 🚀 Features

- Stores student scores in a dictionary
- Automatically assigns grade categories
- Creates a new dictionary with results
- Displays final graded output

---

## 🧠 How It Works

The program contains a dictionary of student scores:

```python
student_scores = {
    'Harry': 88,
    'Ron': 78,
    'Hermione': 95,
    'Draco': 75,
    'Neville': 60
}

Each score is checked against grading rules:

    Score Range 	Grade
    91 – 100	    Outstanding
    81 – 90	        Exceeds Expectations
    71 – 80	        Acceptable
    Below 71	    Fail

The graded results are stored in a new dictionary:

    student_grades[student] = "Outstanding"

▶️ How to Run
    Make sure Python is installed
    Save file as grading_program.py
    Run: python grading_program.py

🧾 Example Output
{
    'Harry': 'Exceeds Expectations',
    'Ron': 'Acceptable',
    'Hermione': 'Outstanding',
    'Draco': 'Acceptable',
    'Neville': 'Fail'
}

📂 Project Structure
student-grading-program/
└── grading_program.py


👨‍💻 Author

Created by Marko
Beginner Python project for practicing dictionaries and grading logic.

📄 License

Free to use and modify for learning purposes.


    ### Straight feedback
    This is a cleaner beginner project than some of your earlier ones because:
    - You used dictionaries properly
    - Logic is readable
    - Data transformation is correct

    But:
    - Everything is hardcoded
    - No modular structure
    - No scalability

    It’s still a practice-level script, not an application.  
    Next real step would be:
    - Taking dynamic input
    - Reading from files
    - Or building a GUI/web interface.