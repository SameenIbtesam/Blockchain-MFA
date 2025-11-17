Blockchain-Based Multi-Factor Group Authentication in Metaverse

A Django-based secure authentication system using blockchain, public/private key cryptography, and group-based multi-factor authentication for Metaverse applications.

📌 Features

🔐 Multi-Factor Authentication (MFA)
Uses public/private keys, biometrics/device-based validation.

👥 Group Authentication
Only the first user does full authentication; others follow a simplified process.

⛓️ Blockchain Integration
All authentication logs stored on a tamper-proof chain.

🌐 Metaverse Platform Server (MPS)
Redirects authenticated users/groups to a virtual Metaverse platform.

🛡️ Admin Dashboard
User management, activation, and viewing authentication logs.

📂 Project Structure
project_root/
│── app/                 # Django app with views, models, templates
│── templates/           # HTML files
│── static/              # CSS, JS, images
│── blockchain/          # Blockchain class & hashing functions
│── manage.py
│── requirements.txt
└── README.md

🖥️ Installation & Setup
1️⃣ Install Python 3.x (3.8)

Make sure Python is installed:

python --version

2️⃣ Install Django (version used in this project)
pip install Django==4.1.1

3️⃣ Run the Django Server

Navigate to your project folder containing manage.py, then run:

python manage.py runserver

4️⃣ Open the Application

After running the server, Django gives you a link like:

http://127.0.0.1:8000/


Click it or paste it into your browser to open the app.

🧪 Testing the Application

Register a new user

Admin activates the user

Login using public/private keys

Authenticate as a group

View blockchain logs

Access the Metaverse Platform Server (MPS)

🔑 Technologies Used

Python 3.x

Django 4.1.1

SQLite

HTML, CSS, JavaScript

Blockchain (Custom Implementation)

Public/Private Key Cryptography

🛠️ Command Summary
Task	Command
Install Django	pip install Django==4.1.1
Run server	python manage.py runserver
Create migrations	python manage.py makemigrations
Apply migrations	python manage.py migrate

📜 License

This project is developed for academic/research purposes.

👤 Author

SAMEEN IBTESAM
GitHub: SameenIbtesam
