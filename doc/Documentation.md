# Library Website - Technical Documentation

## 1. Purpose
This project is a simple library management website allowing users to:
- Register an account
- Log in / log out
- Search for books by title or category
- Reserve books
- View reserved books
- Un-reserve books

## 2. Technologies Used
- **Backend**: PHP 7.x+ with MySQLi extension
- **Database**: MySQL (database name: `Bookdb`)
- **Frontend**: HTML5, CSS3
- **Session Management**: PHP Sessions
- **Styling**: Custom CSS (main.css)

## 3. System Architecture

### 3.1 Application Architecture Pattern
The application follows a **simple PHP-based MVC-like pattern** without a formal framework:
- **View**: HTML embedded within PHP files
- **Controller**: PHP logic within each page file
- **Model**: Direct MySQLi database queries (no ORM)

### 3.2 Data Flow Architecture

```
┌─────────────┐
│  index.html │ (Landing Page)
└──────┬──────┘
       │
       ├─────────────┐
       │             │
       v             v
┌─────────────┐  ┌──────────────────┐
│ login.php   │  │ registration.php │
└──────┬──────┘  └────────┬─────────┘
       │                  │
       │ [Session Start]  │ [Insert User]
       │                  │
       v                  v
┌────────────────────────────┐
│   login_homepage.php       │
│  (Post-Login Dashboard)    │
└──────────┬─────────────────┘
           │
           ├──────────────┬──────────────┐
           │              │              │
           v              v              v
    ┌─────────────┐ ┌──────────┐  ┌──────────┐
    │reservation  │ │viewreg   │  │logout    │
    │.php         │ │.php      │  │.php      │
    └─────────────┘ └──────────┘  └──────────┘
    [Search/Reserve] [View/Delete] [Destroy Session]
```

### 3.3 Session Management Architecture

**Session Flow**:
1. `login.php:3` - Starts session with `session_start()`
2. `login.php:53` - On successful authentication, sets `$_SESSION['username']`
3. `login.php:55` - Redirects to `login_homepage.php`
4. All protected pages (`reservation.php:36`, `viewreg.php:4`, `login_homepage.php:4`) retrieve session via `$_SESSION['username']`
5. `logout.php:4` - Destroys session with `session_destroy()` and unsets username

**Session Variables**:
- `$_SESSION['username']` - Stores the logged-in username (primary session identifier)

### 3.4 Database Architecture

**Database Name**: `Bookdb`

**Connection Details** (db.php:3):
- Host: `localhost`
- Username: `root`
- Password: (empty)
- Database: `Bookdb`

**Database Tables** (inferred from queries):

#### Table: `users`
| Column | Type | Description |
|--------|------|-------------|
| username | VARCHAR | Primary identifier, must be unique |
| password | VARCHAR | Plain text password (6 characters max) |
| firstname | VARCHAR | User's first name |
| surname | VARCHAR | User's last name |
| addressline | VARCHAR | Address line 1 |
| addressline2 | VARCHAR | Address line 2 |
| city | VARCHAR | City |
| telephone | VARCHAR(10) | Telephone number (10 digits) |
| mobile | VARCHAR(10) | Mobile number (10 digits) |
| passwordcomfer | VARCHAR | Password confirmation (duplicate storage) |

**Source**: registration.php:78

#### Table: `books`
| Column | Type | Description |
|--------|------|-------------|
| ISBN | VARCHAR | Unique book identifier |
| booktitle | VARCHAR | Title of the book |
| author | VARCHAR | Author name |
| reserved | CHAR(1) | Reservation status ('Y' or 'N') |
| categoryID | INT | Foreign key to book categories |

**Sources**: reservation.php:42, reservation.php:78

**Book Categories** (reservation.php:16-24):
1. Health
2. Business
3. Biography
4. Technology
5. Travel
6. Self-Help
7. Cookery
8. Fiction

#### Table: `reservations`
| Column | Type | Description |
|--------|------|-------------|
| username | VARCHAR | User who made the reservation |
| ISBN | VARCHAR | Reserved book's ISBN |
| reservedDate | VARCHAR | Date of reservation (format: d/m/Y) |

**Source**: reservation.php:69, viewreg.php:43

### 3.5 Authentication Flow

```
User enters credentials
        ↓
login.php receives POST
        ↓
mysqli_real_escape_string() sanitization (login.php:42-43)
        ↓
Query: SELECT * FROM users WHERE username='$userN' AND password='$password'
        ↓
    [Success?]
    ↙      ↘
  YES       NO
   ↓         ↓
Set session  Display error
   ↓         (login.php:51)
Redirect to
login_homepage.php
(login.php:55)
```

**Security Note**: The application uses plain text password storage and SQL queries with escaped strings (not prepared statements).

### 3.6 Book Reservation Flow

**Reserve Operation** (reservation.php:65-73):
```
1. User searches for book (by title or category)
2. System displays available books in table
3. User clicks "Reserve" button
4. POST request sent with ISBN
5. Update books SET reserved='Y' WHERE ISBN='$isbn'
6. INSERT into reservations (username, ISBN, reservedDate)
7. Display success alert
```

**Unreserve Operation** (viewreg.php:69-76):
```
1. User views reserved books
2. User clicks "Unreserve" button
3. POST request sent with ISBN
4. DELETE FROM reservations WHERE ISBN='$ISBN'
5. UPDATE books SET reserved='N' WHERE ISBN='$ISBN'
```

## 4. File Structure and Components

### 4.1 Entry Points

**index.html** - Landing/Welcome page
- Purpose: Initial entry point for unauthenticated users
- Links: Login and Registration
- No server-side logic

**login_homepage.php** - Authenticated User Dashboard
- Purpose: Main navigation hub after successful login
- Session Check: Retrieves `$_SESSION['username']`
- Links: Login, Registration, Reservation, Logout
- Displays personalized welcome message

### 4.2 Authentication Components

**registration.php** - User Registration Handler
- **Form Fields** (lines 20-39):
  - username (required, text)
  - password (required, 6 characters exactly, pattern validation)
  - passwordcomfer (required, must match password)
  - firstname (required)
  - surname (required)
  - addressline (required)
  - addressline2 (required)
  - city (required)
  - telephone (required, 10 digits, pattern: [0-9]{10})
  - mobile (required, 10 digits, pattern: [0-9]{10})

- **Backend Logic** (lines 50-90):
  1. Sanitizes all inputs with `mysqli_real_escape_string()`
  2. Checks username uniqueness against all existing users
  3. Validates password confirmation match
  4. Inserts new user record
  5. Displays success/error messages via JavaScript alerts

**login.php** - Authentication Handler
- **Form Fields** (lines 20-23):
  - username (required)
  - password (required)

- **Backend Logic** (lines 41-58):
  1. Sanitizes credentials with `mysqli_real_escape_string()`
  2. Queries users table for matching credentials
  3. On success: Sets session and redirects to login_homepage.php
  4. On failure: Displays "Invalid username or password"

**logout.php** - Session Termination
- **Process** (lines 3-5):
  1. Includes db.php
  2. Starts session (to access it)
  3. Destroys session
  4. Unsets `$_SESSION['username']`
  5. Displays logout confirmation with button to return to index.html

### 4.3 Core Application Components

**reservation.php** - Book Search and Reservation Interface
- **Search Methods**:
  1. **Text Search** (lines 29-32, 40-62):
     - Input: Free text search term
     - Query: `SELECT booktitle, author, reserved, ISBN FROM books WHERE booktitle LIKE '%$find%' LIMIT 5`
     - Returns: Up to 5 matching books

  2. **Category Search** (lines 15-27, 76-97):
     - Input: Category dropdown (1-8)
     - Query: `SELECT booktitle, author, reserved, ISBN, categoryID FROM books WHERE categoryID='$catid' LIMIT 5`
     - Returns: Up to 5 books in category

- **Reservation Logic** (lines 65-73):
  - Button appears only for available books (reserved='N')
  - Updates book status to 'Y'
  - Creates reservation record with current date
  - Date format: d/m/Y (e.g., "16/04/2026")

- **Session Dependency** (line 37):
  - Requires `$_SESSION['username']` for reservation attribution

**viewreg.php** - View and Manage Reserved Books
- **Display Logic** (lines 43-67):
  - Query: `SELECT * FROM reservations WHERE username='$accountholder'`
  - Shows: ISBN, Username, Reservation Date, Unreserve button
  - Displays all reservations for current user

- **Unreservation Logic** (lines 69-76):
  - Removes reservation record from database
  - Updates book availability status back to 'N'
  - Uses ISBN as identifier for both operations

### 4.4 Utility Components

**db.php** - Database Connection Module
- Establishes MySQLi connection on include
- Enables error reporting for debugging (lines 5-6)
- Dies on connection failure with error message
- Connection stored in `$db` variable (available globally)

**main.css** - Global Stylesheet
- Provides styling for all pages
- Includes responsive design elements
- Form styling and button designs

**usernotloged.html** - Static Notice Page
- Purpose: Informs users they need to log in
- May be used for access control (not currently linked in code flow)

**test_reserve_form.html** - Development/Testing File
- Likely used for testing reservation functionality
- Not part of production flow

## 5. Setup Instructions

### 5.1 Prerequisites
- Local web server with PHP support (e.g., XAMPP, WAMP, MAMP, LAMP)
- PHP 7.0 or higher with MySQLi extension enabled
- MySQL 5.x or higher

### 5.2 Installation Steps

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd Library-Website
   ```

2. **Set up the database**:
   - Create database named `Bookdb`
   - Create the three tables: `users`, `books`, `reservations`
   - Populate `books` table with sample data

   Example SQL (schema inferred from code):
   ```sql
   CREATE DATABASE Bookdb;
   USE Bookdb;

   CREATE TABLE users (
       username VARCHAR(50) PRIMARY KEY,
       password VARCHAR(50),
       firstname VARCHAR(50),
       surname VARCHAR(50),
       addressline VARCHAR(100),
       addressline2 VARCHAR(100),
       city VARCHAR(50),
       telephone VARCHAR(10),
       mobile VARCHAR(10),
       passwordcomfer VARCHAR(50)
   );

   CREATE TABLE books (
       ISBN VARCHAR(20) PRIMARY KEY,
       booktitle VARCHAR(200),
       author VARCHAR(100),
       reserved CHAR(1) DEFAULT 'N',
       categoryID INT
   );

   CREATE TABLE reservations (
       username VARCHAR(50),
       ISBN VARCHAR(20),
       reservedDate VARCHAR(10),
       PRIMARY KEY (username, ISBN)
   );
   ```

3. **Configure database connection**:
   - Edit `db.php` (line 3)
   - Update credentials if different from defaults:
     ```php
     $db = mysqli_connect('localhost', 'your_username', 'your_password', 'Bookdb')
     ```

4. **Deploy to web server**:
   - Copy project to web server root directory
     - XAMPP: `C:\xampp\htdocs\Library-Website`
     - WAMP: `C:\wamp\www\Library-Website`
     - MAMP: `/Applications/MAMP/htdocs/Library-Website`
     - Linux: `/var/www/html/Library-Website`

5. **Access the application**:
   - Navigate to: `http://localhost/Library-Website/index.html`

### 5.3 Hardcoded Path Issues
**Warning**: Some files contain hardcoded localhost paths that may need adjustment:
- `reservation.php:108` - Links to `http://localhost/webdev/lib/login_homepage.php`
- `viewreg.php:81` - Links to `http://localhost/webdev/lib/login_homepage.php`
- `index.html:13` - Links to `http://localhost/webdev/lib/login.php`

Update these paths to match your actual deployment path.

## 6. Security Considerations

### 6.1 Current Security Issues
The application has several security vulnerabilities:

1. **Plain Text Passwords**: Passwords stored without hashing (registration.php:78)
2. **SQL Injection Risk**: Uses `mysqli_real_escape_string()` but not prepared statements
3. **No HTTPS Enforcement**: No SSL/TLS configuration
4. **Session Fixation**: No session regeneration after login
5. **No CSRF Protection**: Forms lack CSRF tokens
6. **Password Constraints**: 6-character exact length is weak (registration.php:23)
7. **Duplicate Data**: Password stored twice in users table (password and passwordcomfer columns)

### 6.2 Input Sanitization
All user inputs are sanitized using `mysqli_real_escape_string()`:
- registration.php:51-60
- login.php:42-43

### 6.3 Output Encoding
User-generated content displayed using `htmlentities()` to prevent XSS:
- reservation.php:47-51
- viewreg.php:52-58

## 7. Data Flow Diagrams

### 7.1 User Registration Flow
```
User fills registration form
        ↓
POST to registration.php
        ↓
Sanitize inputs (mysqli_real_escape_string)
        ↓
Check username uniqueness
        ↓
    [Exists?]
    ↙      ↘
  YES       NO
   ↓         ↓
Display      Validate passwords match
"username        ↓
in use"      [Match?]
           ↙      ↘
         YES       NO
          ↓         ↓
    INSERT user    Alert
    record         "password not
          ↓         matching"
    Success alert
```

### 7.2 Book Search and Reserve Flow
```
User on reservation.php
        ↓
    [Search Type?]
    ↙           ↘
Text Search  Category Search
    ↓              ↓
LIKE query    Exact categoryID
    ↓              ↓
    └──────┬───────┘
           ↓
Display results table (max 5)
           ↓
User clicks Reserve button
           ↓
POST ISBN to reservation.php
           ↓
UPDATE books SET reserved='Y'
           ↓
INSERT INTO reservations
           ↓
Display success alert
```

## 8. API/Form Endpoints

### 8.1 POST Endpoints

**registration.php**
- **Endpoint**: `POST registration.php`
- **Parameters**:
  - submitregister (button trigger)
  - username, password, passwordcomfer
  - firstname, surname
  - addressline, addressline2, city
  - telephone, mobile
- **Response**: JavaScript alert + inline message

**login.php**
- **Endpoint**: `POST login.php`
- **Parameters**:
  - submitlog (button trigger)
  - username, password
- **Response**: Redirect to login_homepage.php or error message

**reservation.php**
- **Endpoint 1**: `POST reservation.php` (search)
  - Parameters: submit (button), search (text)
  - Response: HTML table of results

- **Endpoint 2**: `POST reservation.php` (category)
  - Parameters: catsearch (button), searchtype (1-8)
  - Response: HTML table of results

- **Endpoint 3**: `POST reservation.php` (reserve)
  - Parameters: reservebook (value=ISBN)
  - Response: JavaScript alert

**viewreg.php**
- **Endpoint**: `POST viewreg.php`
- **Parameters**:
  - unreservebook (value=ISBN)
- **Response**: Database update (no redirect)

## 9. Page Navigation Map

```
index.html
├─→ login.php
│   └─→ login_homepage.php (on success)
│       ├─→ reservation.php
│       │   └─→ viewreg.php
│       ├─→ viewreg.php
│       │   └─→ login_homepage.php (back button)
│       └─→ logout.php
│           └─→ index.html (continue button)
└─→ registration.php
    └─→ login.php (link at bottom)
```

## 10. Development Notes

### 10.1 Code Quality Observations
- Mixed HTML/PHP architecture (no template engine)
- No input validation library (manual validation)
- Direct database queries (no query builder or ORM)
- Inline CSS in some files (viewreg.php:12-34)
- Some inconsistent naming conventions (camelCase vs lowercase)

### 10.2 Missing Features
- Password reset functionality
- Email verification
- User profile management
- Admin panel for book management
- Book availability dates/due dates
- Search result pagination (currently limited to 5 results)
- Multiple reservation limits per user
- Book categories management interface

### 10.3 Browser Compatibility
- Uses standard HTML5 and CSS3
- JavaScript used minimally (only for alerts)
- Should work in all modern browsers

## 11. Troubleshooting

### Common Issues

1. **Database Connection Error**:
   - Check MySQL service is running
   - Verify credentials in db.php:3
   - Ensure Bookdb database exists

2. **"Headers already sent" error**:
   - Check for output before session_start() calls
   - Ensure no whitespace before `<?php` tags

3. **Login redirect not working**:
   - Verify session is started (session_start())
   - Check browser cookie settings
   - Ensure no output before header() call in login.php:55

4. **Books not displaying**:
   - Verify books table has data
   - Check reserved column contains 'Y' or 'N' values
   - Ensure categoryID matches search values (1-8)

5. **Hardcoded path errors**:
   - Update paths in reservation.php:108, viewreg.php:81, index.html:13
   - Match your actual server directory structure

---

**Document Version**: 2.0
**Last Updated**: 2026-04-16
**Author**: Technical documentation generated based on codebase analysis
**Original Site By**: Abdelrahman Abdalla
