# Student Data Management System Lab

## Overview

This project is a Python-based Student Data Management System. The goal of the lab is to practice using common Python data structures to store, filter, process, and organize student records.

The system stores student information using lists and tuples, filters students by major using list comprehensions, formats student records for display, tracks unique majors using set comprehensions, and processes filtered student records lazily using generator expressions.

An additional dictionary comprehension helper is included to create a student ID-to-name lookup table.

---

## Learning Goals

This lab demonstrates how to:

- Store structured student records using lists and tuples.
- Filter student records using list comprehensions.
- Create lookup data using dictionary comprehensions.
- Track unique student attributes using sets and set comprehensions.
- Process student records lazily using generator expressions.
- Organize Python code across multiple modules.
- Verify functionality using pytest.

---

## Project Structure

```text
course-7-module-1-python-data-structures-lab/
├── lib/
│   ├── __init__.py
│   ├── student_data.py
│   ├── filters.py
│   ├── data_processing.py
│   ├── set_operations.py
│   └── data_generator.py
├── testing/
│   ├── __init__.py
│   ├── test_filters.py
│   ├── test_data_processing.py
│   ├── test_set_operations.py
│   └── test_data_generator.py
├── Pipfile
├── Pipfile.lock
├── pytest.ini
└── README.md

git clone https://github.com/amacken3/course-7-module-1-python-data-structures-lab.git

cd course-7-module-1-python-data-strucutres-lab

pipenv install

pytest