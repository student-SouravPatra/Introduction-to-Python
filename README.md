# Introduction to Python – Semester V | ADAMAS UNIVERSITY

**Semester 4 · Lab assignments** &nbsp; | &nbsp; [Sourav Patra](https://github.com/student-SouravPatra)

[Quick start](#quick-start) · [Assignment index](#assignment-index) · [Library setup](#library-setup) · [Titanic dataset](#titanic-dataset) · [Run notes](#run-notes)

These 17 labs move from Python fundamentals to statistical analysis and visualization. Student marks provide a recurring example. Start by finding tied scores in a [list](./Assignment-02/01_student_marks.py), sort [nested records](./Assignment-05/01_student_dictionary_lambda.py) with a lambda function, then [plot two students’ results](./Assignment-18/question_3_matplotlib.py) across four subjects.

## Quick start

Assignments 01–08 use only the Python 3 standard library. With Git and Python installed, run the following commands in a terminal. If your system uses `python3`, substitute it for `python`.

```bash
git clone https://github.com/student-SouravPatra/Introduction-to-Python-Semester-V-Adamas-University.git
cd Introduction-to-Python-Semester-V-Adamas-University
python Assignment-02/01_student_marks.py
```

The program reads ten names and scores from two lists. Check this excerpt against your output.

```text
Maximum Marks: 91
Students scoring maximum marks:
Priya
Rohan

Minimum Marks: 65
Students scoring minimum marks:
Suman
```

**Try it yourself.** Change Rahul’s score from `85` to `91` and run the program again. Which names appear under the maximum score? Does the list of duplicate marks change?

## Assignment index

Select a lab number to open its folder. The numbering follows the repository, which skips 09.

### Python fundamentals

| Lab | Topic | Exercise |
| :-- | :---- | :------- |
| [01](./Assignment-01/) | Arithmetic and control flow | Build a calculator, check leap years and prime numbers, and compute factorials and digit sums. |
| [02](./Assignment-02/) | Lists | Identify tied scores, sort marks, and find duplicates. |
| [03](./Assignment-03/) | Lists and tuples | Count above-average scores and work with employee records. |
| [04](./Assignment-04/) | Sets and dictionaries | Compare fruit sets and look up employee details. |
| [05](./Assignment-05/) | Nested dictionaries and lambdas | Rank students by marks and identify those above the class average. |
| [06](./Assignment-06/) | Strings | Count words and character frequencies, change case, and remove spaces. |
| [07](./Assignment-07/) | Inheritance | Model transport classes, initialize objects, and override methods. |
| [08](./Assignment-08/) | Classes and geometry | Calculate measurements for circles, spheres, and triangles. |

### Numerical computing and data analysis

| Lab | Topic | Exercise |
| :-- | :---- | :------- |
| [10](./Assignment-10/) | NumPy arrays | Analyze a marks matrix, compute determinants, and solve linear equations. |
| [11](./Assignment-11/) | Linear algebra | Find matrix rank and eigenvalues, perform LU and singular value decompositions, and solve least-squares problems. |
| [12](./Assignment-12/) | pandas Series | Assign index labels, select values, and calculate summary statistics. |
| [13](./Assignment-13/) | Statistics | Calculate normal probabilities and run one-sample and independent two-sample t-tests as well as a chi-square test. |
| [14](./Assignment-14/) | Labeled data | Represent student marks and grocery prices as Series. |
| [15](./Assignment-15/) | DataFrames | Create employee and student tables and handle missing departments. |
| [16](./Assignment-16/) | Titanic data analysis | Fill missing values, filter passengers, remove duplicate IDs, and calculate family size. |
| [17](./Assignment-17/) | Reshaping data | Convert between long and wide tables with `pivot`, `melt`, `stack`, and `unstack`. |
| [18](./Assignment-18/) | Analysis and visualization | Rank students with NumPy, query dictionaries, and compare marks with a Matplotlib line chart. |

## Library setup

For labs 10–18, create a virtual environment from the repository root.

```bash
python -m venv .venv
```

Activate it using the command for your shell.

| Shell | Command |
| :---- | :------ |
| Windows PowerShell | `.\.venv\Scripts\Activate.ps1` |
| macOS or Linux (Bash/Zsh) | `source .venv/bin/activate` |

Install the libraries and run the chart example in a desktop session.

```bash
python -m pip install numpy scipy pandas matplotlib
python Assignment-18/question_3_matplotlib.py
```

The lines cross between DBMS and Network. Student A scores higher in Python and DBMS, while Student B leads in Network and Statistics.

## Titanic dataset

[Lab 16](./Assignment-16/Titanic_data_analysis.py) reads `titanic.csv` from the current working directory. The dataset is not included. Save a compatible passenger dataset as `Assignment-16/titanic.csv` with these case-sensitive column names.

```text
PassengerId,Pclass,Sex,Age,SibSp,Parch,Fare,Cabin,Embarked
```

Run the script from inside its folder so Python can find the CSV.

```bash
cd Assignment-16
python Titanic_data_analysis.py
cd ..
```

The script counts the passenger when calculating `FamilySize = SibSp + Parch + 1`. A passenger traveling alone has a family size of 1.

## Run notes

Some files include lab write-ups alongside the code. If Python reports a `SyntaxError`, make a local copy and comment out the plain text with `#` before running it.

- **Question headings** appear on the first line of [Lab 10 matrix operations](./Assignment-10/01_matrix_operations.py) and [Lab 11 SVD and least squares](./Assignment-11/06_svd_lstsq_inverse.py).
- **Sample output** follows the code in labs 13, 14, 15, 17, and questions 1–2 of lab 18. Keep the `print(...)` statements and remove the pasted results below the program.

[Back to top](#introduction-to-python--semester-v--adamas-university)
