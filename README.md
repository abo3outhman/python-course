<p align="center">
  <img src="club-logo.png" alt="Data Space Club" width="180"/>
</p>

<h1 align="center">Python Fundamentals Course</h1>

<p align="center">
  <em>A 7-session beginner course by the IT Department of the Data Space Club — ENSSEA</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/sessions-7-blue" alt="sessions"/>
  <img src="https://img.shields.io/badge/duration-90%20min%20%2F%20session-2ea44f" alt="duration"/>
  <img src="https://img.shields.io/badge/level-beginner-orange" alt="level"/>
  <img src="https://img.shields.io/badge/language-English-yellow" alt="language"/>
</p>

---

## About the Course

This repository contains the complete materials of the **Python Fundamentals Course** proposed by the **Data Space Club** at **ENSSEA** (École Nationale Supérieure de Statistique et d'Économie Appliquée).

The course introduces programming to **complete beginners** using Python. It gives participants a clear foundation they can build on later in areas such as **data analysis, data science, and web development**. No prior programming knowledge is required — every session starts from zero and ends with guided practice.

The full course specification (objectives, teaching method, evaluation) is available in the technical sheet: [`python_basics.pdf`](python_basics.pdf).

## Sessions

| #   | Session                                                         | Content                                                                                                                                                             |
| --- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 01  | [Introduction to Python](Session%2001/session-01.ipynb)         | What programming is, what Python is, and where it is used. Running code: `.py` files, Jupyter Notebook, and the `print()` function. Variables and basic data types. |
| 02  | [Basic Operations](Session%2002/session-02.ipynb)               | Arithmetic, assignment, and comparison operators. Booleans, logical operators, and type conversion.                                                                 |
| 03  | [Strings in Python](Session%2003/session-03.ipynb)              | Creating strings, indexing, slicing, common string methods, and string formatting.                                                                                  |
| 04  | [Conditions and Loops](Session%2004/session-04.ipynb)           | `if` / `elif` / `else`, `for` and `while` loops with `range()`, `break` and `continue`.                                                                             |
| 05  | [Lists in Python](Session%2005/session-05.ipynb)                | List creation, indexing, slicing, common methods, and iterating over lists.                                                                                         |
| 06  | [Tuples, Sets, Dicts in Python](Session%2006/session-06.ipynb)  | Tuples and immutability, sets and basic operations, dictionaries, and when to use each structure.                                                                   |
| 07  | [Functions and Errors in Python](Session%2007/session-07.ipynb) | Defining and calling functions, parameters, return values, scope, and handling errors with `try` / `except`.                                                        |

## Repository Structure

```
python-course/
│
├── club-logo.png                                  # Data Space Club logo
├── python_basics.pdf                              # Technical sheet of the course
│
├── Session 01/
│   ├── session-01.ipynb                           # Course notebook
│   └── How We Talk to Computers.pdf               # Supporting document
│
├── Session 02/
│   ├── session-02.ipynb                           # Course notebook
│   └── serie-01.pdf                               # Exercise series 01
│
├── Session 03/
│   ├── session-03.ipynb                           # Course notebook
│   ├── serie-02.pdf                               # Exercise series 02
│   └── mini-project-01.pdf                        # Mini project 01
│
├── Session 04/
│   └── session-04.ipynb                           # Course notebook
│
├── Session 05/
│   ├── session-05.ipynb                           # Course notebook
│   ├── serie-03.pdf                               # Exercise series 03
│   └── mini-project-02.pdf                        # Mini project 02
│
├── Session 06/
│   └── session-06.ipynb                           # Course notebook
│
└── Session 07/
    ├── session-07.ipynb                           # Course notebook
    └── Functions Practice Series - Problems.pdf   # Extra practice problems
```

## Resources Explained

Each session folder in this repository contains one or more of the following resources:

- **`session-XX.ipynb` — Course Notebooks** : the main material of each session. These are Jupyter Notebooks that combine the explanation, the live-coded examples seen in class, and the outputs in one place, so you can re-run and experiment with every line of code yourself.
- **`serie-XX.pdf` — Exercise Series** : a set of practice exercises given after the session, covering the topics seen in it. They are part of the course evaluation, so try to solve them on your own before checking the solution.
- **`mini-project-XX.pdf` — Mini Projects** : small guided projects that combine the notions of several sessions into one practical problem. They show how the separate pieces of the course come together in a real use case.
- **Supporting documents** (such as *How We Talk to Computers.pdf* and *Functions Practice Series - Problems.pdf*) : extra written material for sessions that benefit from more explanation or additional practice.
- **`python_basics.pdf` — Technical Sheet** : the official specification of the course: objectives, target audience, structure, teaching method, and evaluation criteria.

## How to Use the Materials

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/python-course.git
   cd python-course
   ```

2. **Open the notebooks** with Jupyter Notebook or JupyterLab:

   ```bash
   jupyter notebook "Session 01/session-01.ipynb"
   ```

3. **No Python installed?** Open any notebook directly in your browser with **Google Colab** — upload the file to [colab.research.google.com](https://colab.research.google.com) and start coding.

4. **Follow the order**: the sessions are progressive (operations before strings, data structures before functions), so start with Session 01 and do the exercise series of each session before moving to the next one.

## Course Information

| | |
|---|---|
| **Instructor** | Laabed Safi Eddine — IT Department, Data Space Club |
| **Institution** | ENSSEA (École Nationale Supérieure de Statistique et d'Économie Appliquée) |
| **Format** | 7 sessions × 90 min, short explanation + live coding + practice |
| **Language** | English |
| **Requirements** | Python and Jupyter installed, or Google Colab in the browser |

## Next Steps

This course covers the fundamentals of Python. Natural follow-up topics include **object-oriented programming**, **file handling**, and libraries like **Pandas** and **NumPy** — stay tuned for the next level from the Data Space Club.

---

<p align="center">
  <sub>Built with :blue_heart: by the <b>Data Space Club</b> — IT Department</sub>
</p>
