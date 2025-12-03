# **Introduction**

The Model–View–Controller (MVC) architectural pattern is chosen for the Progganwesh web application because it provides a clear separation of responsibilities and ensures scalable, maintainable, and organized development. As the platform contains multiple user roles (Student, Instructor, Admin), real-time chat, quizzes, course management, and payment processing, MVC helps control complexity by dividing the system into well-structured layers.

![MVC](https://github.com/user-attachments/assets/a32318e3-a6dc-44d0-99ce-7cdf5f39d624)

# **Model**

The Model layer handles:

Database operations (MySQL)

Data validation and schema representation

CRUD operations related to:

Users

Courses

Materials

Quiz, quiz attempts

Messages

Payments

Reviews & ratings

Certificates

Business logic independent of UI

### **Example (Node.js + MySQL):**

/models/userModel.js

/models/courseModel.js

/models/quizModel.js

# **View**

The View layer is responsible for the user interface components of the system.
Depending on usage, the view can be:

Static HTML/CSS + JavaScript + Bootstrap/Tailwind

React-based dynamic components (optional)

### **The view renders:**

Student dashboard

Instructor dashboard

Admin panel

Course pages, material downloads

Quiz interface

Receipt & certificate download pages

Category and search result pages

The View layer receives data from controllers and displays it to the user without direct access to the database.

# **Controller**

The Controller layer acts as the intermediary between the Model and View.
It handles:

User input requests

Session management

Authentication & authorization

Routing (Express.js)

Triggering business logic in the Model

Sending processed data to the View

File uploads (course videos, materials)

Payment validation workflow

Chat request handlers (with Socket.IO)

Example Controller Files:

/controllers/authController.js

/controllers/studentController.js

/controllers/instructorController.js

/controllers/adminController.js

# **Why MVC Is the Best Fit for Progganwesh**
1. Multiple User Roles

Separate controllers for Student, Instructor, Admin prevent logic mixing and reduce complexity.

2. Scalable

New modules (e.g., AI Suggest System) can be added without disturbing existing layers.

3. Maintainability

As different team members work on separate modules, MVC avoids conflicts:

Backend developers work on Models & Controllers

Frontend/UI team works on Views