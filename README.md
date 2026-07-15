# Python Basics — Week 1 Project

**Submitted by:** Ashwini (Pune) — Electrical Engineer, Data Analyst Fresher
**Environment:** Anaconda / Jupyter Notebook

## 📌 Project Overview

This submission covers the Week 1 Python fundamentals: printing
output, variables, basic math operations, lists, and an interactive
program that greets the user using their own input. Each concept is
demonstrated in its own notebook, with a final project that ties
`input()`, variables, and f-strings together into a personalized
welcome message.

## ⚙️ Setup Instructions

1. **Install Anaconda** (includes Python + Jupyter Notebook)
   - Download from [anaconda.com/download](https://www.anaconda.com/download)
2. **Open Jupyter Notebook**
   - Launch **Anaconda Navigator** → click **Launch** under Jupyter Notebook
   - Or run `jupyter notebook` from the Anaconda Prompt / terminal
3. **Open the notebooks**
   - Navigate to the folder containing these `.ipynb` files and open each one
4. **Dependencies**
   - None required — all notebooks use only the Python standard library

## ▶️ How to Run

Open each notebook and select **Kernel → Restart & Run All**:

| Notebook | What it does |
|---|---|
| `1_hello_world.ipynb` | Prints `Hello, World!` |
| `2_Variable.ipynb` | Stores personal info in variables and lists, then prints them |
| `3_Math_Operation.ipynb` | Addition, subtraction, multiplication, division, floor division, modulus, exponents |
| `4_Biodata.ipynb` | Combines variables and lists into a formatted bio-data card |
| `5_personal_info.ipynb` | **Main Project** — asks for name, age, hobby, and city via `input()`, prints a personalized welcome message |

## 📁 Code Structure

```
week1_project/
├── README.md
├── 1_hello_world.ipynb
├── 2_Variable.ipynb
├── 3_Math_Operation.ipynb
├── 4_Biodata.ipynb
├── 5_personal_info.ipynb
├── requirements.txt
└── screenshot.png
```

## ✅ How the Technical Requirements Were Met

| Requirement | How it's met |
|---|---|
| Use `input()` to get user information | `5_personal_info.ipynb` uses `input()` to collect name, age, hobby, and city |
| Use variables to store the answers | Each answer is stored in its own variable |
| Use `print()` to display the welcome message | The welcome message is printed using an f-string |
| Add at least 3 questions | Four questions are asked (name, age, hobby, city) |
| Make the output friendly and welcoming | Message uses emoji and warm phrasing: `🎉 Welcome {name}! 🎉` |

## 🧠 Technical Details

- **Variables** (`2_Variable.ipynb`): text (`str`) and number (`int`) data stored under lowercase, consistent names.
- **Basic math operations** (`3_Math_Operation.ipynb`): `+`, `-`, `*`, `/`, `//`, `%`, `**` demonstrated on two numbers.
- **Lists** (`4_Biodata.ipynb`): `hobbies` and `favorite_foods` store multiple items, accessed by index.
- **f-strings** (`5_personal_info.ipynb`): used to insert variable values directly into the printed welcome message.

## 🧪 Testing Evidence

Each notebook was tested with **Kernel → Restart & Run All** to confirm it runs cleanly from a fresh state, with no leftover variables from previous runs.

Sample output — `4_Biodata.ipynb`:
```
==================================================
               MY BIO-DATA
==================================================
Name             : Ashwini
Age              : 22
City             : Pune
Education        : Electrical Engineer
Profession       : Data Analyst Fresher

My Hobbies:
1. Coding
2. Reading
3. Cricket

My Favorite Foods:
1. Pani Puri
2. Pizza
3. Momos
4. Milk Shake
5. Guava
6. Burger

==================================================
        Thank you for viewing my bio-data.
```

Sample output — `5_personal_info.ipynb`:
```
What is your name? Ashwini
How old are you? 22
What is your favorite hobby? Coding
Which city are you from? pune

🎉 Welcome Ashwini! 🎉
You are 22 years old and love Coding.
It's great to have someone from pune here!
```

See `screenshot.png` for a visual example.

## 💭 What I Learned

Working through this project helped me practice:
- Printing output and running my first Python program
- Storing personal data in variables of different types
- Performing basic arithmetic in Python
- Using lists to group related items
- Building an interactive program with `input()` and f-strings
- Testing notebooks with a full kernel restart to catch hidden bugs
