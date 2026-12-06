# Project: School Management System

## Goal
The goal is to design the system in such a way that i can practice almost every important OOP concept in C++, and later i can refactor it using Design Patterns.

## 1. Project overview

Build a system that manages the daily operations of a school.

The system should support different types of users, academic management, student records, teacher management, attendance, examinations, results, fees, library management, and notifications.

There should be different permissions and responsibilities for different users.

## 2. User management

The system should support the following user types:

- Admin
- Principal
- Teacher
- Student
- Guardian
- Accountant
- Librarian

### Requirements

1. Every user must have a unique ID.
2. Every user must have a name, email, phone number, and address.
3. Users must be able to log in and log out.
4. Different users should have different permissions.
5. Admin can create, update, deactivate, and delete user accounts.
6. Users should be able to change their passwords.
7. The system should maintain account status (Active, Inactive, Suspended).

## 3. Student management

### Requirements

1. Register new students.
2. Generate a unique student ID.
3. Update student information.
4. Delete or deactivate student records.
5. Assign students to classes.
6. Assign students to sections.
7. Assign students to academic sessions.
8. Maintain student academic history.
9. Maintain student guardian information.
10. Transfer students between classes.
11. Promote students to the next academic year.
12. View individual student profiles.
13. Search students by ID, name, class, or section.

### Additional business rules

- A student cannot be assigned to two classes in the same academic session.
- A student cannot be promoted if they have not completed the required academic year.
- A student may have multiple guardians.
- A guardian may have multiple students.

## 4. Teacher management

### Requirements

1. Register teachers.
2. Maintain teacher profiles.
3. Assign teachers to subjects.
4. Assign teachers to classes.
5. Assign class teachers.
6. Maintain teacher qualifications.
7. Maintain teacher salary information.
8. Track teacher attendance.
9. Track teacher leave applications.
10. View teacher schedules.
11. Allow teachers to view their assigned students.

### Additional business rules

- A teacher can teach multiple subjects.
- A subject can have multiple teachers.
- A teacher cannot be assigned to overlapping class schedules.

## 5. Academic management

This module manages the academic structure of the school.

### Requirements

1. Create academic sessions (2026, 2027, etc.).
2. Create classes (Class 1–12).
3. Create sections (A, B, C).
4. Create subjects.
5. Assign subjects to classes.
6. Assign teachers to subjects.
7. Define class schedules.
8. Manage school holidays.
9. Manage academic calendars.

### Additional business rules

- Every section belongs to a particular class.
- Every class can have multiple sections.
- Every class can have multiple subjects.
- Each academic session has a start date and end date.

## 6. Attendance management

### Requirements

1. Mark student attendance.
2. Mark teacher attendance.
3. Update attendance records.
4. View daily attendance.
5. View monthly attendance.
6. Calculate attendance percentages.
7. Generate attendance reports.
8. Mark attendance as Present, Absent, Late, or Excused.

### Additional business rules

- A student cannot have multiple attendance records for the same class and date.
- Attendance can only be marked by authorized users.
- Attendance modifications should maintain a record of who changed them.

## 7. Examination and result management

This is one of the most interesting modules for practicing OOP.

### Requirements

1. Create examinations.
2. Define examination types:
   - Class Test
   - Midterm
   - Final
   - Practical
   - Assignment
3. Assign subjects to examinations.
4. Define maximum marks.
5. Define passing marks.
6. Enter student marks.
7. Calculate total marks.
8. Calculate percentage.
9. Calculate grades.
10. Generate student report cards.
11. Generate class result reports.
12. Generate subject-wise performance reports.
13. Maintain examination history.

### Additional business rules

- Marks cannot exceed the maximum marks.
- A student cannot receive marks for an examination they are not enrolled in.
- Grades should be calculated according to configurable grading rules.
- A student may be absent from an examination.
- Result publication should be controlled by authorized users.

## 8. Fee management

### Requirements

1. Define different fee types:
   - Admission Fee
   - Monthly Tuition Fee
   - Examination Fee
   - Library Fee
   - Transport Fee
2. Generate student invoices.
3. Record payments.
4. Track outstanding balances.
5. Generate payment receipts.
6. Calculate late payment fines.
7. Provide fee payment history.
8. Generate monthly financial reports.
9. Apply discounts and scholarships.

### Additional business rules

- A student may pay fees in multiple installments.
- A student may receive a scholarship.
- A student may have multiple unpaid invoices.
- Refunds should be recorded.
- A payment cannot exceed the outstanding amount unless the system explicitly supports advance payments.

## 9. Library management

### Requirements

1. Add books.
2. Update book information.
3. Remove books.
4. Maintain multiple copies of a book.
5. Register library members.
6. Issue books.
7. Return books.
8. Track overdue books.
9. Calculate late return fines.
10. Search books by title, author, or category.
11. Maintain borrowing history.

### Additional business rules

- A book cannot be issued if no copy is available.
- A member cannot borrow more than the allowed limit.
- A book must be returned before another member can borrow that copy.
- Different member types may have different borrowing limits.

## 10. Notification management

### Requirements

1. Notify students about examination schedules.
2. Notify guardians about student attendance.
3. Notify students about unpaid fees.
4. Notify teachers about class schedules.
5. Notify users about school announcements.
6. Maintain notification history.
7. Support different notification channels (Email, SMS, In-app).

For now, notifications can simply be printed to the console.

## 11. Reporting system

The system should generate:

- Student lists.
- Teacher lists.
- Class-wise student reports.
- Attendance reports.
- Examination results.
- Student performance reports.
- Fee collection reports.
- Outstanding fee reports.
- Library borrowing reports.
- Teacher attendance reports.

# 12. OOP concepts i must implement

This is the most important part of the project.

Don't just implement the requirements. Make sure i deliberately apply the following OOP concepts.

| OOP concept | Where to apply it |
| --- | --- |
| Classes and Objects | Student, Teacher, Subject, Exam |
| Encapsulation | Protect student marks, fees, and personal data |
| Abstraction | User, Payment, Notification, Person |
| Inheritance | Admin, Teacher, Student, Accountant |
| Polymorphism | Different user permissions and notification methods |
| Function Overloading | Different ways to search students |
| Operator Overloading | Money, Marks, Date comparison |
| Constructor | Initialize all domain objects |
| Constructor Overloading | Create objects with different initial information |
| Destructor | Manage resource cleanup |
| Virtual Functions | User-specific behavior |
| Pure Virtual Functions | Abstract interfaces |
| Virtual Destructor | Proper polymorphic object destruction |
| Multiple Inheritance | Example: Person + Employee |
| Composition | School contains academic departments |
| Aggregation | Class has students; students can exist independently |
| Association | Teacher teaches Subject |
| Static Members | Generate unique IDs |
| Friend Functions | Carefully controlled access to specific data |
| Templates | Generic repositories and utility functions |
| Exception Handling | Invalid payments, marks, and enrollment |
| Smart Pointers | Manage dynamic object lifetimes |
| STL Containers | vector, map, set, unordered\_map |
| Enum Classes | AttendanceStatus, UserRole, PaymentStatus |
| Const Correctness | Read-only student profiles and reports |
| Move Semantics | Transfer ownership of resource-heavy objects |
| File Handling | Persist system data |
| Namespaces | Organize modules |

Important: Don't force every concept into the project. For example, multiple inheritance and friend functions should only be used where they make architectural sense.

# 13. Suggested system architecture

Organize ir project into independent modules.

School Management System

Application / Main Menu

User Management

Student Management

Teacher Management

Academic Management

Attendance Management

Examination Management

Fee Management

Library Management

Notification Management

Reporting Management

Core / Shared Components

Validation · Storage · Authentication · Utilities

Data Storage

Initially: Files · Later: Database

# 14. Project development phases

I strongly recommend implementing the project in phases. Don't try to build everything at once.

1. Phase 1 — Foundation
   - User management
   - Student management
   - Teacher management
   - Basic authentication
   OOP fundamentals
2. Phase 2 — Academic Management
   - Classes and sections
   - Subjects
   - Teacher assignments
   - Student enrollment
   Relationships and composition
3. Phase 3 — Attendance and Examinations
   - Attendance tracking
   - Exam management
   - Marks and grades
   - Report cards
   Polymorphism and abstraction
4. Phase 4 — Finance and Library
   - Fee management
   - Payments
   - Scholarships
   - Library management
   Complex business logic
5. Phase 5 — Advanced Features
   - Notifications
   - Reporting
   - File persistence
   - Exception handling
   - Smart pointers
   Advanced C++
6. Phase 6 — Refactoring
   - Review class responsibilities
   - Remove duplicated logic
   - Reduce tight coupling
   - Improve extensibility
   - Prepare for design patterns
   Design readiness

# 15. Rules for irself while developing

I want i to follow these rules because they will make the project much more valuable as a learning experience.

1. No God Classes: Don't create one massive `SchoolManagementSystem` class that handles everything.
2. Single Responsibility: Every class should have a clear responsibility.
3. Encapsulation: Don't make every class member public.
4. Avoid unnecessary inheritance: Use composition when it makes more sense.
5. Program to abstractions: Learn to depend on interfaces rather than concrete implementations.
6. Avoid duplicated logic: Common business rules should have a single implementation.
7. Use meaningful relationships: Understand when to use association, aggregation, and composition.
8. Validate business rules: Don't allow invalid states in ir objects.
9. Don't use global variables to share application data.
10. Write tests: Test important business rules independently.

# 16. ir next step: Design Patterns

Once i complete this project without using design patterns intentionally, revisit ir architecture.

i'll have natural opportunities to learn:

| Design pattern | Potential application |
| --- | --- |
| Factory | Creating different user types |
| Abstract Factory | Creating families of notification services |
| Strategy | Grade calculation and fee calculation |
| Observer | Attendance and examination notifications |
| State | Payment and examination lifecycle |
| Singleton | Carefully controlled shared configuration |
| Repository | Data access abstraction |
| Adapter | Integrating external SMS/email services |
| Decorator | Adding additional fee charges |
| Command | User actions and administrative operations |
| Template Method | Different report generation workflows |
| Builder | Creating complex student enrollment records |

These are opportunities to explore, not mandatory implementations.

## My final recommendation

Build this project in three major iterations:

- Iteration 1: Make it work using fundamental OOP.
- Iteration 2: Refactor it using SOLID principles and improve its architecture.
- Iteration 3: Identify design problems and solve them using appropriate design patterns.

One more thing: Start with a console application and file-based persistence. Don't introduce databases, GUI frameworks, or networking yet.

ir ultimate goal should be to reach a point where adding a new feature doesn't require rewriting half of ir existing code.

That's when i'll know i're beginning to understand object-oriented design, not just C++ syntax.
