# 🎓 RWTH AIIA – My First Steps in Python and Machine Learning

Hi! These are my notebooks from the initial part of the RWTH AIIA course. 

## 🗺️ Where to start

Work through the notebooks in this order. Each step builds on the one before.

| Step | Notebook | You'll practise |
|---|---|---|
| 1 | `Exercise_StudentDictionary.ipynb` | Lists and dictionaries |
| 2 | `Calculator.ipynb` | Functions, loops, user input and writing files |
| 3 | `Exercise_1.ipynb` | Loading and exploring data (the Iris flowers) |
| 4 | `exercise1.ipynb` | Merging two tables |
| 5 | `exercise2.ipynb` | Dealing with missing values |
| 6 | `exercise1-2.ipynb` | Scatter plots |
| 7 | `exercise2 copy.ipynb` | Histograms, density (KDE) plots and violin plots |
| 8 | `Session_06_..._Exercise_1.ipynb` | Your first classification model |
| 9 | `Session_06_..._Exercise_2.ipynb` | Tuning a model's settings |

The `.csv` files hold the data the notebooks use. `calculator.txt` stores the calculator's results.

## 🚀 How to run it

You need Python (I used 3.13) and Git. In a terminal:

```bash
git clone https://github.com/cathmarkert/RWTH-AIIA-Initialcodes.git
cd RWTH-AIIA-Initialcodes
pip install notebook numpy pandas scipy matplotlib seaborn scikit-learn pydataset
jupyter notebook
```

Then open a notebook and run the cells from top to bottom with **Shift + Enter**. In the calculator, type `-1` to stop.


## 🧩 Challenges - Improvements

1. **Fix the path.** `exercise1-2.ipynb` points to a folder on my computer. Change it so it runs on yours.
2. **Find the hidden gap.** In `exercise2.ipynb`, one `machine` value stays empty when you re-run the code. Why? *Hint: check what `.mode()` returns.*
3. **Finish the plots.** The advanced violin plots and the KDE-over-histogram plot are still open.

## 🚧 Work in progress

This is a learning repository, so some exercises are unfinished and some codes can be optimized.
