Project Overview: 
    TaskFlow Pro
TaskFlow Pro is a modern, full-stack Task Management Application built using the Flask framework. It bridges the gap between simple CRUD (Create, Read, Update, Delete) functionality and a premium user experience through advanced styling and automated deployment within a Jupyter environment.

1. The Technical Stack

  Layer	                       Technology               Purpose
Backend	Python / Flask	Handles server-side logic, routing, and request handling.
Database	SQLite / SQLAlchemy	Provides persistent storage so data remains after restarts.
Frontend	Tailwind CSS	A utility-first CSS framework for custom, modern UI design.
Animations	Animate.css	Implements smooth entrance and exit transitions for UI elements.
Icons	FontAwesome	High-quality vector icons for intuitive user interaction.

2. System Architecture
The application follows a standard Model-View-Controller (MVC) pattern:

Model: SQLite database defined via SQLAlchemy classes.

View: Jinja2 templates rendered with Tailwind CSS and Glassmorphism effects.

Controller: Flask routes that manage the data flow between the user and the database.

3. Key Advanced Features
Glassmorphism UI: Uses backdrop-filter and semi-transparent layers to create a "frosted glass" aesthetic.

Dynamic UX: Features interactive "Spring-style" animations where tasks scale and shift on hover.

Jupyter Integration: Includes a specialized automation layer using Multithreading to launch the server and the web browser simultaneously from a single cell.

Responsive Design: Fully fluid layout that adapts to mobile, tablet, and desktop screens.



4. Workflow Summary
User Input: Task is entered into the stylish, ring-animated input field.

Processing: Flask receives a POST request and commits the new record to the SQLite todos.db.

Real-time Update: The page refreshes to display the new task with an animate__fadeIn entrance.

State Management: Users can toggle "Done" status or delete tasks, triggering immediate database updates and visual feedback (strikethrough/color shifts).

5. Future Enhancements
User Authentication: Adding login/signup capabilities for private lists.

Categorization: Tagging tasks with priorities (Urgent, Medium, Low).

Due Dates: Integrating a calendar picker and notification system.