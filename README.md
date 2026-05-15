# Bank Account Management System in C

This project is a simple Bank Account Management System developed using the C programming language and random-access file handling.

The program allows users to:

- Add new bank accounts
- Update account balance
- Delete existing accounts
- Store account details in a text file
- Prevent negative balance transactions

---

# Features

## Add New Account
Users can create a new account with:
- Account Number
- First Name
- Last Name
- Phone Number
- Balance

## Update Account
Users can:
- Deposit money
- Withdraw money
- Prevent insufficient balance transactions

## Delete Account
Existing account records can be deleted from the file.

## Generate Text File
Creates `accounts.txt` containing all stored account details.

## Random Access File Handling
Uses:
- `fseek()`
- `fread()`
- `fwrite()`

for direct file access.

---

# Technologies Used

- C Programming
- Structures
- Binary Files
- Random Access Files
- File Handling Functions

---

# File Used

| File Name | Purpose |
|---|---|
| `bank.dat` | Stores account records |
| `accounts.txt` | Stores formatted account details |

---

# Functions Used

| Function | Purpose |
|---|---|
| `fopen()` | Open file |
| `fclose()` | Close file |
| `fseek()` | Move file pointer |
| `fread()` | Read binary data |
| `fwrite()` | Write binary data |
| `fprintf()` | Write formatted text |

---

# Menu Options

```text
1 - Store formatted text file
2 - Update an account
3 - Add a new account
4 - Delete an account
5 - Exit
