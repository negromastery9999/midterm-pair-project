\# Student-Section Management System



\## Description / Overview

This is a simple web-based system built with Laravel to manage students and sections in an educational setting. It allows users to organize, track, and update student records and section assignments efficiently. The project demonstrates basic CRUD operations, database management, and a user-friendly interface for administrative tasks.



\## Objectives

\- To develop a functional system for managing student and section data.

\- To learn and apply Laravel framework concepts, including routing, controllers, models, and views.

\- To implement database migrations and relationships (e.g., students belonging to sections).

\- To practice Git version control and collaboration in a pair project.

\- To create a responsive dashboard for easy navigation and management.



\## Features / Functionality

\- \*\*Dashboard\*\*: Overview with links to manage sections and students.

\- \*\*Manage Sections\*\*: Create, read, update, and delete sections.

\- \*\*Manage Students\*\*: Add, view, edit, and remove student records, including assigning them to sections.

\- \*\*Database Integration\*\*: Uses MySQL or SQLite for storing data.

\- \*\*User Interface\*\*: Simple navigation sidebar with Home, Sections, and Students links.

\- \*\*Copyright Footer\*\*: Displays system name and developer credit.



\## Installation Instructions

1\. \*\*Clone the Repository\*\*:



git clone https://github.com/negromastery9999/midterm-pair-project.git

cd midterm-pair-project/myapp





2\. \*\*Install Dependencies\*\*:

composer install

npm install





3\. \*\*Set Up Environment\*\*:

\- Copy `.env.example` to `.env` and update database details (e.g., DB\_DATABASE=your\_db).

cp .env.example .env





4\. \*\*Generate Key and Migrate Database\*\*:

php artisan key:generate

php artisan migrate

php artisan db:seed  # If you have seeders





5\. \*\*Run the Server\*\*:

php artisan serve



\- Access at `http://127.0.0.1:8000`.



\## Usage

1\. Open the dashboard in your browser.

2\. Click \*\*Manage Sections\*\* to add/edit sections (e.g., "Section A", "Section B").

3\. Click \*\*Manage Students\*\* to add students, assign sections, and view lists.

4\. Example: Add a student named "John Doe" to "Section A" via the form.

5\. Use the sidebar to navigate between Home, Sections, and Students.



\## Screenshots or Code Snippets

\### Dashboard Screenshot

!\[Dashboard Screenshot](dashboard-screenshot.png)  

\*(This shows the main dashboard with navigation and management buttons.)\*



\### Example Code Snippet (StudentController.php)

```php

public function store(Request $request)

{

&nbsp;$student = new Student();

&nbsp;$student->name = $request->name;

&nbsp;$student->section\_id = $request->section\_id;

&nbsp;$student->save();

&nbsp;return redirect()->route('students.index');

}



Contributors

Christopher M. Soliven (Developer, Git Setup)

