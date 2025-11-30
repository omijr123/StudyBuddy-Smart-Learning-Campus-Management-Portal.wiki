## Use Case Diagram Visualization

![Extended Use Case Diagram](https://i.postimg.cc/R0KpqPwR/Screenshot-2025-11-30-210231.png)

*Extended Use Case Diagram - Visual representation of system functionalities and user interactions*

---

## Complete Use Case Documentation

### Use Case: Register
**Actor(s):** Visitor  
**Goal:** To create a new account on the educational platform.  
**Preconditions:** Visitor is not yet registered.  
**Postconditions:** A new user account is created successfully.  

**Main Flow:**
1. Visitor selects "Register"
2. System shows registration form
3. Visitor enters required details (name, email, password)
4. System validates data and creates a new account
5. Confirmation message displayed

**Alternative Flow:**
- If entered data is invalid, system prompts correction

**Includes:** None  
**Extends:** None

---

### Use Case: Login
**Actor(s):** Student, User_Admin, Visitor  
**Goal:** To authenticate and grant access to authorized users.  
**Preconditions:** User must be registered.  
**Postconditions:** User is logged into the system.  

**Main Flow:**
1. Actor opens login page
2. Enters username and password
3. System verifies credentials
4. User successfully logs in

**Alternative Flow:**
- Invalid credentials → show error message

**Includes:** Register (if new user)  
**Extends:** None

---

### Use Case: Edit Profile
**Actor(s):** Student, User_Admin  
**Goal:** To update user profile details.  
**Preconditions:** User must be logged in.  
**Postconditions:** Updated profile information is saved.  

**Main Flow:**
1. User opens profile settings
2. Updates personal information
3. System validates and saves data

**Alternative Flow:**
- Invalid data → error shown

**Includes:** None  
**Extends:** None

---

### Use Case: Manage Courses
**Actor(s):** User_Admin  
**Goal:** To add, edit, or remove courses.  
**Preconditions:** Admin must be logged in.  
**Postconditions:** Course list updated in the database.  

**Main Flow:**
1. Admin selects "Manage Courses"
2. Adds, edits, or deletes a course
3. System updates course information

**Alternative Flow:**
- Invalid course details → error message

**Includes:** View Courses  
**Extends:** None

---

### Use Case: View Courses
**Actor(s):** Student  
**Goal:** To view available courses.  
**Preconditions:** User must be logged in.  
**Postconditions:** Courses displayed.  

**Main Flow:**
1. Student selects "View Courses"
2. System retrieves and shows available courses

**Alternative Flow:**
- No courses available → display empty message

**Includes:** None  
**Extends:** None

---

### Use Case: View Course Materials
**Actor(s):** Student  
**Goal:** To view or download study materials for enrolled courses.  
**Preconditions:** Student must be logged in and enrolled in a course.  
**Postconditions:** Material displayed or downloaded.  

**Main Flow:**
1. The student selects a course
2. Opens "Course Materials"
3. System displays files and resources

**Alternative Flow:**
- No materials uploaded → show message

**Includes:** None  
**Extends:** None

---

### Use Case: Manage Test
**Actor(s):** User_Admin  
**Goal:** To create or modify online exams.  
**Preconditions:** Admin must be logged in.  
**Postconditions:** Test created or updated.  

**Main Flow:**
1. Admin selects "Manage Test"
2. Adds test questions and schedule
3. System stores test data

**Alternative Flow:**
- Invalid inputs → show error

**Includes:** None  
**Extends:** None

---

### Use Case: Manage Stationary
**Actor(s):** User_Admin  
**Goal:** To manage available stationary items in the platform store.  
**Preconditions:** Admin must be logged in.  
**Postconditions:** Updated stationary list.  

**Main Flow:**
1. Admin navigates to "Manage Stationary"
2. Adds or edits item details
3. System updates the inventory

**Alternative Flow:**
- Invalid item details → show error

**Includes:** Visit Stationary  
**Extends:** None

---

### Use Case: Visit Stationary
**Actor(s):** Student  
**Goal:** To browse available stationary items.  
**Preconditions:** Student must be logged in.  
**Postconditions:** Stationary list viewed.  

**Main Flow:**
1. Student opens "Stationary" section
2. System displays available items
3. Student may select to purchase

**Alternative Flow:**
- No items available → show message

**Includes:** None  
**Extends:** Purchased Items

---

### Use Case: Purchased Items
**Actor(s):** Student  
**Goal:** To view purchased stationary or materials.  
**Preconditions:** Student has purchased items.  
**Postconditions:** Purchased items displayed.  

**Main Flow:**
1. Student selects "Purchased Items"
2. System retrieves past purchase list

**Alternative Flow:**
- No purchase history → show empty message

**Includes:** None  
**Extends:** Visit Stationary

---

### Use Case: Notice
**Actor(s):** User_Admin  
**Goal:** To post or manage important announcements.  
**Preconditions:** Admin must be logged in.  
**Postconditions:** Notice posted successfully.  

**Main Flow:**
1. Admin opens "Notice" section
2. Creates or edits announcement
3. System displays notice to all users

**Alternative Flow:**
- Missing fields → show warning

**Includes:** None  
**Extends:** None

---

### Use Case: View Student Details
**Actor(s):** User_Admin  
**Goal:** To view student information for administrative purposes.  
**Preconditions:** Admin must be logged in.  
**Postconditions:** Student details displayed.  

**Main Flow:**
1. Admin selects "View Student Details"
2. System shows list of registered students

**Alternative Flow:**
- No student data found → show message

**Includes:** None  
**Extends:** None

---

### Use Case: Group Chat
**Actor(s):** Student  
**Goal:** To communicate with other students and teachers in group discussion.  
**Preconditions:** Student must be logged in.  
**Postconditions:** Messages shared successfully.  

**Main Flow:**
1. Student opens "Group Chat"
2. Sends and receives messages
3. System updates chat in real time

**Alternative Flow:**
- Connection lost → retry later

**Includes:** None  
**Extends:** None

---

### Use Case: Give Exam
**Actor(s):** Student  
**Goal:** To attempt online exams.  
**Preconditions:** Student enrolled in the course.  
**Postconditions:** Exam submitted and result recorded.  

**Main Flow:**
1. Student selects "Give Exam"
2. System loads questions
3. Student answers and submits
4. System stores result

**Alternative Flow:**
- Timeout → auto-submit exam

**Includes:** None  
**Extends:** Anonymous Wall (optional feedback)

---

### Use Case: Anonymous Wall
**Actor(s):** Student  
**Goal:** To post anonymous feedback or thoughts related to exams or courses.  
**Preconditions:** Student must be logged in.  
**Postconditions:** Feedback posted successfully.  

**Main Flow:**
1. Student opens "Anonymous Wall"
2. Enters feedback anonymously
3. System posts message without identity

**Alternative Flow:**
- Empty message → show error

**Includes:** None  
**Extends:** None

---

### Use Case: Logout
**Actor(s):** All Users (Admin, Student, Visitor)  
**Goal:** To safely exit from the system.  
**Preconditions:** User is logged in.  
**Postconditions:** Session terminated.  

**Main Flow:**
1. User clicks "Logout"
2. System ends the session and redirects to home

**Alternative Flow:**
- Session already expired → redirect to login page

**Includes:** None  
**Extends:** None

---

## System Architecture Overview

### User Types & Permissions
- **Visitor**: Can register and login
- **Student**: Can access courses, materials, exams, chat, and stationary
- **User_Admin**: Can manage courses, tests, stationary, notices, and view student details

### Functional Modules
1. **Authentication Module**: Register, Login, Logout
2. **Profile Management**: Edit Profile
3. **Course Management**: Manage Courses, View Courses, Course Materials
4. **Assessment System**: Manage Test, Give Exam
5. **Communication**: Group Chat, Anonymous Wall
6. **E-commerce**: Manage Stationary, Visit Stationary, Purchased Items
7. **Administration**: Notice, View Student Details

---
