# Healthproject
A simple GUI-based Login and Registration System built using Python Tkinter. This project allows users to register and login with basic file-based authentication.

📌 Features

User Registration

User Login

Password Verification

Error Handling:

Invalid Password

User Not Found

GUI pop-up messages

Simple file-based data storage

🛠️ Technologies Used

Python 3

Tkinter (GUI Library)

OS Module (for file handling)

📂 Project Structure
📁 Project Folder
 ├── newlogin.py
 ├── README.md
 └── (User files created after registration)
🚀 How It Works
🔹 Registration

User enters username and password.

A file is created with the username as the filename.

Username and password are stored inside the file.

🔹 Login

The system checks if the username file exists.

Password is verified from stored file.

Displays:

✅ Login Success

❌ Invalid Password

❌ User Not Found

▶️ How to Run

Install Python (3.x recommended)

Save the file as newlogin.py

Open terminal or command prompt

Run:

python newlogin.py
🖥️ Application Interface

Main Screen:

Login Button

Register Button

Popup Windows:

Success Message

Error Messages

⚠️ Limitations

Passwords are stored in plain text (not secure)

No database used (only file storage)

No password encryption

No input validation

🔐 Future Improvements

Add password hashing (using hashlib)

Add input validation

Use database (SQLite / MySQL)

Add modern UI styling

Add logout functionality



