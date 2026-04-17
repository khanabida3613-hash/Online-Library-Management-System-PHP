# Online Library Management System - UML Diagrams & Documentation

## Project Overview
An Online Library Management System built with PHP and MySQL that enables administrators to manage books, authors, categories, and student registrations, while allowing students to browse, search, and issue books.

---

## 1. Class Diagram

### Core Classes & Responsibilities

#### **Admin Class**
- **Attributes**: id, fullName, adminEmail, userName, password, updationDate
- **Methods**: 
  - `login()` - Admin authentication
  - `logout()` - Session termination
  - `changePassword()` - Update credentials
  - `addBook()` / `editBook()` / `deleteBook()` - Book management
  - `issueBook()` - Issue books to students
  - `viewIssuedBooks()` - View all issued books

#### **Student Class**
- **Attributes**: id, studentId, fullName, emailId, mobileNumber, password, status, regDate, updationDate
- **Methods**:
  - `login()` - Student authentication
  - `logout()` - Session termination
  - `viewBooks()` - Browse library books
  - `checkAvailability()` - Check book stock
  - `viewIssuedBooks()` - View issued books
  - `viewProfile()` - View profile details
  - `changePassword()` - Update password

#### **Book Class**
- **Attributes**: id, bookName, isbnNumber, bookPrice, bookImage, isIssued, bookQty, regDate, updationDate
- **Methods**:
  - `addBook()` - Add new book to library
  - `editBook()` - Modify book details
  - `deleteBook()` - Remove book
  - `getBookDetails()` - Retrieve book information
  - `updateQuantity()` - Update available copies

#### **Author Class**
- **Attributes**: id, authorName, creationDate, updationDate
- **Methods**:
  - `addAuthor()` - Add new author
  - `editAuthor()` - Modify author info
  - `deleteAuthor()` - Remove author
  - `getAuthorBooks()` - Get all books by author

#### **Category Class**
- **Attributes**: id, categoryName, status, creationDate, updationDate
- **Methods**:
  - `addCategory()` - Create category
  - `editCategory()` - Update category
  - `deleteCategory()` - Remove category
  - `getCategoryBooks()` - Get books in category

#### **IssuedBookDetails Class**
- **Attributes**: id, bookId, studentId, issueDate, returnDate, returnStatus, fine, remark
- **Methods**:
  - `issueBook()` - Record book issuance
  - `returnBook()` - Record book return
  - `calculateFine()` - Calculate late fees
  - `updateStatus()` - Update issue status

### Class Relationships
- **Admin manages Book** (1:Many)
- **Admin manages Author** (1:Many)
- **Admin manages Category** (1:Many)
- **Admin issues IssuedBookDetails** (1:Many)
- **Student receives IssuedBookDetails** (1:Many)
- **Book has Author** (Many:1)
- **Book belongs to Category** (Many:1)
- **IssuedBookDetails references Book** (Many:1)

---

## 2. Use Case Diagram

### Admin Use Cases
1. **Login** - Authenticate with credentials
2. **Manage Books** - Add, edit, delete books
3. **Manage Authors** - Add, edit, delete authors
4. **Manage Categories** - Add, edit, delete categories
5. **Register Students** - Add new students to system
6. **Issue Books** - Assign books to students
7. **Manage Issued Books** - View and update issued books
8. **View Student History** - Check student borrowing history
9. **Change Password** - Update admin credentials
10. **Logout** - End session

### Student Use Cases
1. **Login** - Authenticate with credentials
2. **Browse Books** - View all available books
3. **Search Books** - Filter by category, author, title
4. **Check Availability** - View book stock quantity
5. **View Issued Books** - See my borrowed books
6. **View Profile** - Check profile information
7. **Change Password** - Update credentials
8. **Logout** - End session

---

## 3. Entity Relationship Diagram (ERD)

### Database Tables

#### **admin**
- PK: id (int)
- full_name (varchar)
- admin_email (varchar)
- user_name (varchar) - UK
- password (varchar)
- updation_date (timestamp)

#### **tblstudents**
- PK: id (int)
- student_id (varchar) - UK
- full_name (varchar)
- email_id (varchar) - UK
- mobile_number (char)
- password (varchar)
- status (int)
- reg_date (timestamp)
- updation_date (timestamp)

#### **tblbooks**
- PK: id (int)
- book_name (varchar)
- cat_id (int) - FK
- author_id (int) - FK
- isbn_number (varchar) - UK
- book_price (decimal)
- book_image (varchar)
- is_issued (int)
- book_qty (int)
- reg_date (timestamp)
- updation_date (timestamp)

#### **tblauthors**
- PK: id (int)
- author_name (varchar)
- creation_date (timestamp)
- updation_date (timestamp)

#### **tblcategory**
- PK: id (int)
- category_name (varchar)
- status (int)
- creation_date (timestamp)
- updation_date (timestamp)

#### **tblissuedbookdetails**
- PK: id (int)
- book_id (int) - FK
- student_id (varchar) - FK
- issue_date (timestamp)
- return_date (timestamp)
- return_status (int)
- fine (int)
- remark (mediumtext)

### Relationships
- ADMIN (1:Many) ISSUED_BOOK_DETAILS
- STUDENT (1:Many) ISSUED_BOOK_DETAILS
- BOOK (1:Many) ISSUED_BOOK_DETAILS
- AUTHOR (1:Many) BOOK
- CATEGORY (1:Many) BOOK

---

## 4. Sequence Diagram - Book Issuance Process

### Flow Steps:
1. Admin navigates to Issue Book page
2. Admin enters Student ID
3. AJAX calls `get_student.php` to fetch student details
4. Student information is displayed
5. Admin enters Book ID
6. AJAX calls `get_book.php` to fetch book details and quantity
7. Book information and available quantity is displayed
8. Admin enters remarks and clicks "Issue"
9. System validates book quantity availability
10. **If available**: Creates issue record in database and shows success message
11. **If unavailable**: Shows error message

---

## 5. Activity Diagram - Admin Workflow

### Main Activities:
1. **Login** → Admin credentials verification
2. **Dashboard** → View summary of system
3. **Menu Selection**:
   - **Manage Books**: Add/Edit/Delete books with validation
   - **Manage Authors**: Add/Edit/Delete authors
   - **Manage Categories**: Add/Edit/Delete categories
   - **Register Students**: Add new students
   - **Issue Books**: Issue books with quantity check
   - **View History**: Display student borrowing history
4. **Validation**: Check input validity
5. **Database Operations**: Save/Update records
6. **Success/Error Handling**: Display appropriate messages
7. **Continue/Logout**: Return to dashboard or exit

---

## 6. Activity Diagram - Student Workflow

### Main Activities:
1. **Login** → Student authentication
2. **Dashboard** → View student summary
3. **Menu Selection**:
   - **Browse Books**: View all books in library
   - **Search Books**: Filter by category, author, or title
   - **Check Availability**: View book stock quantity
   - **View Issued Books**: See currently borrowed books
   - **View Profile**: Display profile information
   - **Change Password**: Update credentials
4. **Book Details Viewing**: See detailed book information
5. **Book Issuance**: Request to issue book
6. **Availability Check**: System validates stock
7. **Success/Error Handling**: Display appropriate messages
8. **Continue/Logout**: Return to dashboard or exit

---

## Database Schema Summary

### Tables: 6
- admin (Administrators)
- tblstudents (Student Records)
- tblbooks (Book Catalog)
- tblauthors (Author Information)
- tblcategory (Book Categories)
- tblissuedbookdetails (Issue History)

### Primary Keys: 6 (One per table)
### Foreign Keys: 3
- tblbooks.cat_id → tblcategory.id
- tblbooks.author_id → tblauthors.id
- tblissuedbookdetails.book_id → tblbooks.id
- tblissuedbookdetails.student_id → tblstudents.student_id

### Unique Keys: 5
- admin.user_name
- tblstudents.student_id
- tblstudents.email_id
- tblbooks.isbn_number

---

## File Structure

```
library/
├── admin/
│   ├── includes/
│   │   ├── config.php (Database connection)
│   │   ├── header.php
│   │   └── footer.php
│   ├── add-book.php
│   ├── add-author.php
│   ├── add-category.php
│   ├── issue-book.php
│   ├── manage-books.php
│   ├── manage-authors.php
│   ├── manage-categories.php
│   ├── manage-issued-books.php
│   ├── get_student.php (AJAX)
│   └── get_book.php (AJAX)
├── includes/
│   ├── config.php (Database connection)
│   ├── header.php
│   └── footer.php
├── index.php (Student Login)
├── dashboard.php (Student Dashboard)
├── listed-books.php (Browse Books)
├── check_availability.php
├── issued-books.php (View Issued Books)
├── library.sql (Database Dump)
└── assets/ (CSS, JS, Images)
```

---

## Key Features

### Admin Features
✓ User Authentication
✓ Book Management (CRUD Operations)
✓ Author Management
✓ Category Management
✓ Student Registration
✓ Book Issuance
✓ Issued Books Management
✓ Student History Tracking
✓ Password Change

### Student Features
✓ User Authentication
✓ Book Browsing
✓ Book Search (Category, Author, Title)
✓ Availability Check
✓ View Issued Books
✓ Profile Management
✓ Password Change
✓ Book Request/Issuance

---

## Technology Stack

- **Backend**: PHP 8.2.12
- **Database**: MySQL/MariaDB 10.4.32
- **Frontend**: HTML5, CSS3, Bootstrap
- **Scripting**: JavaScript, jQuery
- **Libraries**: 
  - Bootstrap (UI Framework)
  - jQuery (DOM Manipulation)
  - DataTables (Data Grid)
  - Font Awesome (Icons)

---

## Security Considerations

1. Password hashing (MD5 - consider upgrading to bcrypt)
2. Session-based authentication
3. Input validation on forms
4. SQL prepared statements with PDO
5. User role separation (Admin vs Student)

---

*UML Documentation Generated: April 18, 2026*
*For the Online Library Management System*
