Table of contents

About

Features

Requirements

Database schema & sample SQL

Setup & Run (local)

Usage (walkthrough)

Security & Notes

Recommended .gitignore

License

1. About

City Bank is a CLI (command-line) banking mini-project written in Python. It connects to a MySQL database and supports Admin and User operations such as account creation, PIN generation, deposits/withdrawals, balance enquiry, and transaction history.

2. Features

Admin flow: create new account, view all users, view user transactions, view transactions by date, view user details.

User flow: create/regen PIN, credit (deposit), debit (withdraw), balance enquiry, view statement.

Transaction logging (credit & debit entries).

Basic input validation (phone length, Aadhar length, etc.).

Console / terminal based — simple to extend into GUI or web app.

3. Requirements

Python 3.8+

mysql-connector-python package (or any MySQL driver compatible with your environment)

MySQL server (local or remote)

Basic shell (Windows PowerShell / macOS / linux terminal)

Install Python dependencies:

pip install mysql-connector-python

4. Database schema & sample SQL

The uploaded script expects two tables (bank and transaction_table). Below are sample DDL statements (adapted from the script comments) to create the schema used by the program.

-- Create bank table
CREATE TABLE bank (
  account_number VARCHAR(30) PRIMARY KEY,
  acc_name VARCHAR(100),
  account_type VARCHAR(20),
  amount FLOAT,
  mobile_number VARCHAR(15),
  alternative_number VARCHAR(15),
  addhar_card_number VARCHAR(20),
  gender VARCHAR(10),
  pin_number VARCHAR(10),
  account_created_date DATETIME
);

-- Create transaction_table
CREATE TABLE transaction_table (
  transaction_id INT AUTO_INCREMENT PRIMARY KEY,
  account_number VARCHAR(30),
  acc_name VARCHAR(100),
  amount FLOAT,
  transaction_date DATETIME,
  credite_amount FLOAT,
  debit_amount FLOAT,
  FOREIGN KEY (account_number) REFERENCES bank(account_number)
);


Note: adjust column lengths and types as per your requirements and MySQL configuration.

5. Setup & Run (local)

Create a MySQL database (example name used in script: bhargav) and run the SQL above to create tables.

Place the Python script in a project folder. The uploaded file is named b71c78af-8466-4366-b854-ff515a08b318.py — rename it to something clearer like city_bank.py. 

b71c78af-8466-4367-b854-ff515a0…

Update DB credentials inside the script (host, user, password, database). Do not commit secrets (see Security & Notes).

Run:

python city_bank.py

6. Usage (quick walkthrough)

On startup the script shows a menu: choose User, Admin, or Exit.

Admin credentials in the script are currently user='bhargav' and password='1234' (change these before using). 

b71c78af-8466-4367-b854-ff515a0…

Admin menu: create accounts, search users, view transactions, see transactions on a particular date.

User menu: generate PIN, deposit (credit), withdraw (debit), balance enquiry, read statement.

7. Security & Notes

Do not store plaintext database credentials or admin passwords in the repository. Use environment variables or a config file excluded from git.

Validate and sanitize all inputs to avoid SQL injection and unexpected crashes. Prefer parameterized queries (the script already uses parameterized queries in many places). 

b71c78af-8466-4367-b854-ff515a0…

Use hashed PINs instead of storing PINs in plaintext for production-level code.

Add error handling for DB connectivity issues and unexpected exceptions.

8. Recommended .gitignore

Create a .gitignore file in your repo root to avoid committing sensitive or unnecessary files:

# Python
__pycache__/
*.pyc
*.pyo
*.pyd
*.env

# Virtualenv
venv/
env/
.venv/

# MySQL dumps / DB files
*.sql

# IDE files
.vscode/
.idea/

# OS files
.DS_Store
Thumbs.db

9. How to push to GitHub (basic commands)

Initialize repo and commit:

git init
git add .
git commit -m "Initial commit: City Bank CLI mini-project"


Create repository on GitHub (via web) and then push:

git remote add origin git@github.com:<your-username>/<repo-name>.git
git branch -M main
git push -u origin main

10. Possible improvements (ideas)

Move DB credentials to environment variables and read them in the script.

Use a config file (config.yaml or .env) and load with python-dotenv.

Replace PIN storage with salted hashing.

Add unit tests for core functionality.

Build a web UI (Flask / FastAPI) and REST endpoints.

Add pagination/filtering for transaction history.
