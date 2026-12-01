# 🔐 Password Strength Checker

## 📌 Project Description
Password Strength Checker is a Python-based application that analyzes the strength of a password based on its length, character types, and entropy.

It calculates a score out of 100 and classifies the password into four categories: Weak, Moderate, Strong, and Very Strong.

## 🚀 Features

- Checks password length.
- Detects lowercase letters.
- Detects uppercase letters.
- Checks numeric digits.
- Identifies special characters.
- Calculates password entropy.
- Detects commonly used passwords.
- Generates a password strength score out of 100.
- Displays the final password strength verdict.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Modules:** 
  - `math`
  - `string`

## 📂 Project Structure

```text
Password-Strength-Checker/
│
├── password_checker.py
└── README.md
```

## ⚙️ Installation

1. Install Python 3 on your computer.
2. Download or clone this repository.
3. Open the project folder in VS Code.
4. Run the following command:

```bash
python password_checker.py
```

## 💻 Sample Output

```text
🔐 Password Strength Checker 🔐

Enter a password to check: Nishanth@123

--- Password Analysis ---
Length: 12
Entropy: 72.10 bits
Score: 80 / 100
Verdict: Very Strong
```

*Note: Entropy and score values depend on the entered password and the program's scoring rules.*

## 📊 Password Strength Categories

| Score | Strength |
|---|---|
| Below 40 | Weak |
| 40–59 | Moderate |
| 60–79 | Strong |
| 80–100 | Very Strong |

## 🧠 How It Works

1. The user enters a password.
2. The program checks different character types.
3. It calculates password entropy.
4. It applies rule-based scoring.
5. It checks whether the password is commonly used.
6. It displays the final score and strength.

## 🎯 Project Objective

The main objective of this project is to help users understand password strength and encourage them to create stronger passwords for better online security.

## 🔮 Future Enhancements

- Graphical User Interface (GUI).
- Real-time password strength checking.
- Password generator.
- More comprehensive common-password detection.
- Visual password strength indicator.

## 👨‍💻 Author

**Nishanth S**

---

⭐ If you find this project useful, give it a star!
