✅ Flask To-Do List App
A simple, functional web application for managing tasks, built using Python's Flask framework and SQLite for data persistence.

💡 Features
CRUD Operations: Fully functional Create, Read, Update (Toggle), and Delete for tasks.

Simple Data Model: Uses flask_sqlalchemy with a local SQLite database (todos.db).

Clean Python Implementation: All core logic and routing are contained in a single file (app.py).

🛠 Built With
Python 3

Flask (Web Microframework)

Flask-SQLAlchemy (ORM for Database)

SQLite (Development Database)

HTML/Jinja2 (Templating)

🚀 Getting Started
Follow these steps to set up and run the application locally.

Prerequisites
You need Python 3.x installed on your system.

Installation
Clone the repository:

Bash

git clone https://github.com/YourUsername/flask-todo-app.git
cd flask-todo-app
Create and activate a virtual environment:

Bash

python3 -m venv venv
source venv/bin/activate  # On macOS/Linux
# .\venv\Scripts\activate # On Windows
Install the dependencies: The required packages are Flask and Flask-SQLAlchemy.

Bash

pip install Flask Flask-SQLAlchemy
Create the templates directory: For the app to run, it needs an index.html file inside a templates directory.

Bash

mkdir templates
# You will need to create a basic index.html inside this directory.
Run the application: The application will automatically create the todos.db file upon its first run.

Bash

python app.py
Usage
Open your web browser and navigate to:

http://127.0.0.1:5000/
You can now:

Type a task into the input field and submit to add it.

Click on a task to toggle its completion status (using the /toggle/<id> route).

Click the delete button/link to remove a task (using the /delete/<id> route).

🤝 Contributing
Contributions are welcome! Please feel free to open an issue or submit a pull request if you have suggestions for features, bug fixes, or code improvements.

Fork the Project.

Create your Feature Branch (git checkout -b feature/AmazingFeature).

Commit your Changes (git commit -m 'feat: Add new amazing feature').

Push to the Branch (git push origin feature/AmazingFeature).

Open a Pull Request.

📄 License
Distributed under the MIT License. See LICENSE for more information.