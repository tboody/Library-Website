# Library Website System Architecture

## Table of Contents

1. [Overview](#overview)
2. [Repo Use Cases](#repo-use-cases)
3. [High-Level Architecture](#high-level-architecture)
4. [Core Components](#core-components)
5. [Data Flow](#data-flow)
6. [Code Implementation](#code-implementation)
7. [Integration Points](#integration-points)
8. [Configuration](#configuration)
9. [Monitoring and Operations](#monitoring-and-operations)

## Overview

The Library Website is a traditional server-side rendered web application that enables library users to register accounts, authenticate, and manage book reservations through a browser interface. The system follows a classic LAMP-stack architecture pattern with PHP handling business logic, MySQL for data persistence, and static HTML/CSS for presentation.

The application sits within a single-repository codebase structured as a monolithic PHP application where each PHP file serves as both a view template and request handler. The system is designed for deployment on a local web server environment (XAMPP, WAMP, or LAMP stack).

**Key Characteristics:**

- **Session-based authentication**: Uses PHP sessions to maintain user state across requests
- **Direct database coupling**: Each PHP file directly queries the MySQL database via mysqli extension
- **Inline request handling**: Business logic executes within the same file that renders the HTML response
- **Server-side rendering**: All HTML is generated server-side with embedded PHP logic
- **Stateful reservations**: Book availability is tracked in the database and updated transactionally

## Repo Use Cases

### 1. User Registration Flow

**Trigger:** New user accesses `registration.php` and submits the registration form
**Main components:** `registration.php`, `db.php`, `users` table
**Outcome:** New user record persisted to database; user redirected to login

The system validates that the username is unique, confirms password matching, sanitises all input fields, and inserts a complete user profile including address and contact details into the users table.

**Important constraints:** Username must be unique; password limited to exactly 6 characters; telephone and mobile numbers must be exactly 10 digits.

### 2. User Authentication and Session Management

**Trigger:** Registered user submits credentials via `login.php`
**Main components:** `login.php`, `db.php`, `$_SESSION`, `users` table
**Outcome:** Session established with username stored; user redirected to `login_homepage.php`

The system queries the database for matching username and password, creates a PHP session on successful match, and provides access to protected resources throughout the session lifecycle.

**Failure case:** Invalid credentials result in an inline error message without session creation.

### 3. Book Search and Reservation

**Trigger:** Authenticated user searches for books by title or category via `reservation.php`
**Main components:** `reservation.php`, `db.php`, `books` table, `reservations` table
**Outcome:** Search results displayed in HTML table; available books can be reserved with single click

The system performs SQL queries filtered by title (LIKE search) or categoryID, displays availability status for each book, and on reservation updates the book's reserved flag and creates a reservation record linking username to ISBN.

**Important constraints:** Session username must be set; only books with `reserved = 'N'` can be reserved; reservations limited to 5 results per search.

### 4. View and Cancel Reservations

**Trigger:** Authenticated user navigates to `viewreg.php`
**Main components:** `viewreg.php`, `db.php`, `reservations` table, `books` table
**Outcome:** All user's current reservations displayed; user can unreserve any book

The system queries all reservations for the session username, displays ISBN, username, and reservation date, and on unreserve action deletes the reservation record and updates the book's availability status back to 'N'.

### 5. User Logout

**Trigger:** Authenticated user clicks logout link to `logout.php`
**Main components:** `logout.php`, `$_SESSION`
**Outcome:** Session destroyed; username unset; user redirected to welcome page

The system calls `session_destroy()`, unsets the username session variable, and displays a confirmation message with a link back to the landing page.

## High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Browser[Web Browser]
    end

    subgraph "Presentation Layer"
        Index[index.html<br/>Landing Page]
        Login[login.php<br/>Authentication]
        Register[registration.php<br/>User Registration]
        LoginHome[login_homepage.php<br/>User Dashboard]
        Reserve[reservation.php<br/>Book Search & Reserve]
        ViewRes[viewreg.php<br/>View Reservations]
        Logout[logout.php<br/>Session Termination]
    end

    subgraph "Application Layer"
        Session[PHP Sessions<br/>$_SESSION]
        DBConn[db.php<br/>Database Connection]
    end

    subgraph "Data Layer"
        MySQL[(MySQL Database<br/>Bookdb)]
        UsersTable[users table]
        BooksTable[books table]
        ReservationsTable[reservations table]
    end

    Browser -->|HTTP GET/POST| Index
    Browser -->|HTTP GET/POST| Login
    Browser -->|HTTP GET/POST| Register
    Browser -->|HTTP GET/POST| LoginHome
    Browser -->|HTTP GET/POST| Reserve
    Browser -->|HTTP GET/POST| ViewRes
    Browser -->|HTTP GET/POST| Logout

    Login --> Session
    LoginHome --> Session
    Reserve --> Session
    ViewRes --> Session
    Logout --> Session

    Login --> DBConn
    Register --> DBConn
    Reserve --> DBConn
    ViewRes --> DBConn

    DBConn --> MySQL
    MySQL --> UsersTable
    MySQL --> BooksTable
    MySQL --> ReservationsTable

    style Session fill:#e1f5ff
    style DBConn fill:#ffe1e1
    style MySQL fill:#fff4e1
```

**Architectural Decisions:**

1. **Monolithic PHP architecture**: Each PHP file serves dual purpose as both controller and view, evidenced by inline HTML mixed with PHP logic throughout `login.php`, `registration.php`, and `reservation.php`.

2. **Direct database access pattern**: No data access abstraction layer exists; each PHP file includes `db.php` and executes raw SQL queries directly, visible in lines 42-48 of `login.php` and lines 42-43 of `reservation.php`.

3. **Session-based state management**: Authentication state persists via `$_SESSION['username']` set in `login.php:53` and checked in `reservation.php:37` and `viewreg.php:4`.

4. **Synchronous request-response model**: All operations execute within a single HTTP request lifecycle with immediate database commits and page rendering.

## Core Components

### 1. Database Connection Module (`db.php`)

**Purpose:** Establishes and maintains MySQL database connection for the application
**Responsibility:** Creates a single global `$db` mysqli connection object

**File:** `db.php`

This module configures error reporting, connects to the `Bookdb` database on localhost using root credentials, and dies with error message on connection failure. The connection object is included by all PHP files requiring database access.

### 2. Landing Page (`index.html`)

**Purpose:** Public-facing entry point for unauthenticated visitors
**Responsibility:** Presents welcome message and navigation to login and registration

**File:** `index.html`

Static HTML page with no business logic. Links to `login.php` and `registration.php`. Includes decorative book animation element and references `main.css` for styling.

### 3. Registration Handler (`registration.php`)

**Purpose:** User account creation endpoint
**Responsibility:** Validates input, checks username uniqueness, persists user records

**Files:** `registration.php`

Renders a multi-field registration form (username, password, password confirmation, firstname, surname, addressline1, addressline2, city, telephone, mobile) and processes POST submissions. Validates password matching, queries existing usernames to prevent duplicates, sanitises all input via `mysqli_real_escape_string()`, and executes INSERT INTO users table.

### 4. Authentication Handler (`login.php`)

**Purpose:** User authentication and session initialisation
**Responsibility:** Verifies credentials, establishes sessions, redirects to user dashboard

**Files:** `login.php`, `db.php`

Renders login form and processes authentication POST requests. Queries users table for matching username and password, initialises session with `session_start()`, stores username in `$_SESSION['username']`, and redirects to `login_homepage.php` on success.

### 5. User Dashboard (`login_homepage.php`)

**Purpose:** Authenticated user home page
**Responsibility:** Displays login confirmation and navigation links

**Files:** `login_homepage.php`

Checks for active session and displays personalised welcome message. Provides navigation links to login, registration, reservation, and logout pages. Does not enforce authentication; relies on session existence check.

### 6. Book Reservation Interface (`reservation.php`)

**Purpose:** Book search and reservation management
**Responsibility:** Executes searches, displays results, processes reservations

**Files:** `reservation.php`, `db.php`

Implements three distinct operations via POST handlers:
- Text search: LIKE query against booktitle column (lines 40-62)
- Category search: Exact match against categoryID (lines 76-97)
- Reserve action: Updates books.reserved flag and creates reservations record (lines 65-73)

Retrieves session username to associate reservations. Displays results in HTML tables with conditional Reserve/Reserved buttons based on availability flag.

### 7. Reservation Viewer (`viewreg.php`)

**Purpose:** Display and manage user's active reservations
**Responsibility:** Lists reserved books, processes unreserve actions

**Files:** `viewreg.php`, `db.php`

Queries reservations table filtered by session username (line 43). Displays ISBN, username, and reservation date in tabular format. Processes unreserve POST requests by deleting from reservations table and updating books.reserved to 'N' (lines 69-76).

### 8. Logout Handler (`logout.php`)

**Purpose:** Session termination endpoint
**Responsibility:** Destroys session, clears username, confirms logout

**Files:** `logout.php`

Calls `session_start()`, `session_destroy()`, and `unset($_SESSION['username'])` to completely terminate session state. Renders confirmation page with navigation back to landing page.

### 9. Stylesheet (`main.css`)

**Purpose:** Visual presentation layer
**Responsibility:** Defines layout, typography, colours, and responsive behaviour

**Files:** `main.css`

Contains global styles for body padding (200px horizontal), header styling (dark background), link button styles, form layouts, footer positioning, and book animation keyframes. Includes specific styles for registration forms and logged-in message presentation.

## Data Flow

### Authentication Data Flow

The authentication flow demonstrates how user credentials move from browser input through validation to session establishment:

```mermaid
sequenceDiagram
    participant Browser
    participant login.php
    participant Session
    participant db.php
    participant MySQL
    participant login_homepage.php

    Browser->>login.php: GET /login.php
    login.php->>Browser: Render login form HTML

    Browser->>login.php: POST username & password
    login.php->>Session: session_start()
    login.php->>db.php: Include database connection
    db.php->>MySQL: mysqli_connect('Bookdb')
    MySQL-->>db.php: $db connection object

    login.php->>login.php: mysqli_real_escape_string($userN, $password)
    login.php->>MySQL: SELECT * FROM users WHERE username='$userN' AND password='$password'
    MySQL-->>login.php: Result set

    alt Credentials valid
        login.php->>login.php: mysqli_num_rows($result) > 0
        login.php->>Session: $_SESSION['username'] = $userN
        login.php->>Browser: header("location: login_homepage.php")
        Browser->>login_homepage.php: GET /login_homepage.php
        login_homepage.php->>Session: Read $_SESSION['username']
        login_homepage.php->>Browser: Render dashboard with username
    else Credentials invalid
        login.php->>Browser: Echo "Invalid username or password"
    end
```

**Key Transformations:**

1. **Input sanitisation** (line 42-43 of `login.php`): Raw POST values passed through `mysqli_real_escape_string()` to prevent SQL injection
2. **Session state creation** (line 53): Username stored in superglobal `$_SESSION` array for persistence across requests
3. **Authentication decision** (lines 50-57): Row count comparison determines credential validity

### Book Reservation Data Flow

The reservation flow shows how search queries, availability checks, and reservation commits interact with the database:

**Search Phase:**

1. User submits search term or category selection via POST to `reservation.php`
2. Session username retrieved from `$_SESSION['username']` (line 37)
3. SQL query constructed with LIKE pattern for title search or equality for category (lines 42, 78)
4. Result set limited to 5 rows via LIMIT clause
5. Each row's reserved flag ('Y' or 'N') determines button state in rendered HTML

**Reservation Phase:**

1. User clicks Reserve button, submitting POST with `reservebook` key and ISBN value
2. ISBN extracted from `$_POST['reservebook']` (line 66)
3. Two SQL statements execute sequentially:
   - UPDATE books SET reserved='Y' WHERE ISBN='$isbn' (line 67)
   - INSERT INTO reservations (username, ISBN, reservedDate) VALUES (...) (line 69)
4. Current date captured via `date("d/m/Y")` (line 68)
5. Success alert displayed via JavaScript (line 72)

**Important state transitions:**

- Book availability: 'N' (available) → 'Y' (reserved)
- Reservations table: No record → New record with username, ISBN, date
- No rollback mechanism evident; potential inconsistency if INSERT fails after UPDATE

### Unreservation Data Flow

The unreserve operation reverses the reservation state through coordinated database updates:

1. User views reservations in `viewreg.php`
2. Query retrieves all reservations for session username (line 43)
3. Each row renders Unreserve button with ISBN value
4. On POST submission:
   - DELETE FROM reservations WHERE ISBN='$ISBN' (line 71)
   - UPDATE books SET reserved='N' WHERE ISBN='$ISBN' (line 72)
5. No explicit page refresh; user must reload to see updated list

## Code Implementation

### Database Connection Establishment

The database connection is the foundational integration point, included by all data-accessing PHP files.

**File: `db.php`**
```php
<?php
    echo "<pre>\n";
    $db = mysqli_connect('localhost', 'root', '', 'Bookdb')
    or die(mysqli_connect_error());
    ini_set("display_errors", 1);
    error_reporting(-1);
?>
```

**Explanation:** This code establishes a global mysqli connection object `$db` connecting to the `Bookdb` database on localhost with root user and no password. The `or die()` construct terminates execution if connection fails. Error reporting is maximised for development visibility. Every PHP file requiring database access includes this file via `include("db.php")`.

---

### User Registration Flow

Registration represents the most complex validation flow in the system, with multiple validation gates and database operations.

**File: `registration.php`**
```php
if (isset($_POST['submitregister'])) {
    $username = mysqli_real_escape_string($db, $_POST['username']);
    $password = mysqli_real_escape_string($db, $_POST['password']);
    $fname = mysqli_real_escape_string($db, $_POST['firstname']);
    $lname = mysqli_real_escape_string($db, $_POST['surname']);
    $address1 = mysqli_real_escape_string($db, $_POST['addressline']);
    $address2 = mysqli_real_escape_string($db, $_POST['addressline2']);
    $city = mysqli_real_escape_string($db, $_POST['city']);
    $telephone = mysqli_real_escape_string($db, $_POST['telephone']);
    $mobile = mysqli_real_escape_string($db, $_POST['mobile']);
    $passwordcomf = mysqli_real_escape_string($db, $_POST['passwordcomfer']);
```

**Explanation:** Lines 50-60 capture and sanitise all form inputs. The `mysqli_real_escape_string()` function prevents SQL injection by escaping special characters. All ten registration fields are processed identically.

**File: `registration.php`**
```php
    $allusers = "select username from users";
    $checkuser = mysqli_query($db, $allusers);
    $row = 0;
    $count = 0;

    while($everyuser = mysqli_fetch_array($checkuser)) {
        if ($username == htmlentities($everyuser[$row])) {
            $count++;
        }
    }

    if ($count != 0) {
        echo "username in use";
```

**Explanation:** Lines 61-73 implement username uniqueness validation by querying all existing usernames, iterating through results, and comparing against the submitted username. If any match is found (`$count != 0`), registration is rejected with an error message. This approach loads all usernames into memory rather than using a database-level unique constraint.

**File: `registration.php`**
```php
    } else if($password != $passwordcomf) { ?>
        <script type="text/javascript"> alert("password not matching"); </script>
    <?php
    } else {
        $sql = "INSERT INTO users VALUES ('$username', '$password','$fname', '$lname', '$address1', '$address2', '$city', '$telephone', '$mobile' ,'$passwordcomf')";
        mysqli_query($db, $sql);

        if (!mysqli_close($db)) {
            echo "registration unsuccessful";
        } else {
        ?>
            <script type="text/javascript"> alert("registration successful"); </script>
        <?php
        }
    }
```

**Explanation:** Lines 74-88 complete the validation and insertion logic. Password confirmation match is verified client-side first (HTML5 validation) and server-side here. On successful validation, a direct VALUES insertion executes with all ten fields. Success determination relies on database connection closure status, which is an unusual pattern—typically success would be confirmed via `mysqli_affected_rows()` or similar. Success displays a JavaScript alert.

---

### Authentication and Session Initialisation

The login flow demonstrates session-based state management and credential verification.

**File: `login.php`**
```php
<?php
    include("db.php");
    session_start();
?>
```

**Explanation:** Lines 1-4 establish prerequisites for authentication. The database connection is included first, then `session_start()` initialises or resumes a session. Session must start before any HTML output to set cookies properly.

**File: `login.php`**
```php
if (isset($_POST['submitlog'])) {
    $userN = mysqli_real_escape_string($db, $_POST['username']);
    $password = mysqli_real_escape_string($db, $_POST['password']);

    $query = "SELECT * FROM users WHERE username = '$userN' AND password = '$password'";
    $result = mysqli_query($db, $query);

    if (!$result || mysqli_num_rows($result) == 0) {
        echo "Invalid username or password";
    } else {
        $_SESSION['username'] = $_POST['username'];
        echo "Welcome " . $userN;
        header("location: login_homepage.php");
        exit;
    }
}
```

**Explanation:** Lines 41-58 implement authentication logic. After sanitising inputs, a SELECT query retrieves user records matching both username and password. The password is stored and compared in plain text (significant security concern). If no rows match (`mysqli_num_rows($result) == 0`), authentication fails. On success, the username is stored in the session array (line 53), a welcome message echoes, and a header redirect sends the user to the dashboard. The `exit` call ensures no further code executes after the redirect.

---

### Book Search and Display

The reservation interface implements two search modalities with shared rendering logic.

**File: `reservation.php`**
```php
<?php
session_start();
$accountholder = $_SESSION['username'];

// Search Query
if (isset($_POST['submit'])) {
    $find = $_POST['search'];
    $query = "SELECT booktitle, author, reserved, ISBN FROM books WHERE booktitle LIKE '%" . $find . "%' LIMIT 5";
    $result = mysqli_query($db, $query);

    echo '<table border="1" bgcolor="white">';
    while ($row = mysqli_fetch_row($result)) {
        $isbn = htmlentities($row[3]);
        $availability = htmlentities($row[2]);

        echo "<tr><th>ISBN</th><th>Book Name</th><th>Author</th><th>Availability</th><th>option</th></tr>";
        echo "<tr><td>$isbn</td><td>" . htmlentities($row[0]) . "</td><td>" . htmlentities($row[1]) . "</td><td></td><td>" . htmlentities($row[2]) . "</td><td>$availability</td>";

        if ($availability != 'N') {
            echo '<td><button type="text">Reserved</button></td>';
        } else {
            echo '<td><form method="post" action="reservation.php"><button type="submit" name="reservebook" value="' . $isbn . '">Reserve</button></form></td>';
        }
        echo "</tr>";
    }
    echo '</table>';
}
```

**Explanation:** Lines 36-62 implement text-based book search. The session username is retrieved first to associate with future reservations. The search uses a SQL LIKE clause with wildcard pattern matching (`%$find%`) to find partial title matches, limited to 5 results. Results render as an HTML table with each row displaying ISBN, title, author, and availability. The conditional on line 54 checks if `reserved != 'N'`—if reserved is 'Y', a disabled "Reserved" button displays; otherwise, an active "Reserve" button with the ISBN as its value is rendered in a POST form.

**File: `reservation.php`**
```php
// Category Search
if (isset($_POST['catsearch'])) {
    $catid = $_POST['searchtype'];
    $searchcat = "SELECT booktitle, author, reserved, ISBN, categoryID FROM books WHERE categoryID = '$catid' LIMIT 5";
    $result = mysqli_query($db, $searchcat);

    echo '<table border="1" bgcolor="white">';
    while ($row = mysqli_fetch_row($result)) {
        $isbn = htmlentities($row[3]);
        $availability = htmlentities($row[2]);

        echo "<tr><th>Cat ID</th><th>Book Name</th><th>Author</th><th>Availability</th><th>Action</th></tr>";
        echo "<tr><td>$isbn</td><td>" . htmlentities($row[0]) . "</td><td>" . htmlentities($row[1]) . "</td><td>$availability</td>";

        if ($availability == 'N') {
            echo '<td><form method="post" action="reservation.php"><button type="submit" name="reservebook" value="' . $isbn . '">Reserve</button></form></td>';
        } else {
            echo '<td><button type="text">Reserved</button></td>';
        }
        echo "</tr>";
    }
    echo '</table>';
}
```

**Explanation:** Lines 76-97 implement category-based search with near-identical logic to text search. The key difference is an exact match against `categoryID` rather than a LIKE pattern. The availability logic is inverted here (line 89 checks `== 'N'` rather than `!= 'N'`), though both achieve the same outcome. Category options are hardcoded in the HTML form as a dropdown with eight predefined categories.

---

### Book Reservation Processing

Reservation commits demonstrate coordinated multi-table updates.

**File: `reservation.php`**
```php
// Reserve Book
if (isset($_POST['reservebook'])) {
    $isbn = $_POST['reservebook'];
    $reserve = "UPDATE books SET reserved = 'Y' WHERE ISBN = '$isbn'";
    $date = date("d/m/Y");
    $insert = "INSERT INTO reservations (username, ISBN,reservedDate) VALUES ('$accountholder', '$isbn', '$date')";
    mysqli_query($db, $reserve);
    mysqli_query($db, $insert);
    echo '<script type="text/javascript">alert("Reservation successful");</script>';
}
```

**Explanation:** Lines 65-73 process reservation actions. The ISBN comes from the button value in the search results form. Two SQL statements execute sequentially: first updating the book's reserved flag to 'Y', then inserting a reservation record linking the session username, ISBN, and current date. The date format is DD/MM/YYYY via PHP's `date()` function. No transaction control or error handling exists—if the INSERT fails after the UPDATE succeeds, the book remains marked reserved without a corresponding reservation record. Success feedback is a JavaScript alert.

---

### Viewing and Managing Reservations

The reservation viewer demonstrates filtered queries and coordinated deletions.

**File: `viewreg.php`**
```php
<?php
include("db.php");
session_start();
$accountholder = $_SESSION['username'];
?>
```

**Explanation:** Lines 1-5 establish session context and retrieve the logged-in username, which becomes the filter for displaying only this user's reservations.

**File: `viewreg.php`**
```php
$display = "SELECT * FROM reservations WHERE username = '$accountholder'";
$result = mysqli_query($db, $display);

echo '<table border="1" bgcolor="white">'."\n";
echo "<th>ISBN</th>";
echo "<th>User Name</th>";
echo "<th>Date</th>";
echo "<th>Option</th>";
while ($row = mysqli_fetch_row($result)) {
    $ISBN = htmlentities($row[1]);
    echo "<tr><td>";
    echo htmlentities($row[1]);
    echo "</td><td>";
    echo htmlentities($row[0]);
    echo "</td><td>";
    echo htmlentities($row[2]);
    echo "</td><td>";
?>
    <form method="post" action="viewreg.php">
        <button type="submit" name="unreservebook" value="<?php echo $ISBN ?>">Unreserve</button>
    </form>
    </td></tr>
<?php
}
echo "</table>";
```

**Explanation:** Lines 43-67 query and render all reservations for the current user. The query filters by username to ensure users only see their own reservations. Each row renders with ISBN, username, date, and an "Unreserve" button that POSTs the ISBN back to the same page.

**File: `viewreg.php`**
```php
if (isset($_POST['unreservebook'])) {
    $ISBN = $_POST['unreservebook'];
    $delete = "DELETE FROM reservations WHERE ISBN = '$ISBN'";
    $unreserve = "UPDATE books SET reserved = 'N' WHERE ISBN = '$ISBN'";
    mysqli_query($db, $delete);
    mysqli_query($db, $unreserve);
    // header("Location: viewreg.php");
}
```

**Explanation:** Lines 69-76 handle unreservation by deleting the reservation record and resetting the book's availability flag to 'N'. The DELETE executes first, followed by the UPDATE. The commented-out redirect (line 75) suggests the page should refresh to show updated results, but this line is disabled, meaning users must manually refresh to see changes. Similar to reservation, no transaction control exists to ensure atomicity.

---

### Session Termination

Logout demonstrates complete session cleanup.

**File: `logout.php`**
```php
<?php
include("db.php");
session_start();
session_destroy();
unset($_SESSION['username']);
?>
```

**Explanation:** Lines 1-6 perform session termination. `session_start()` must be called first to resume the session before it can be destroyed. `session_destroy()` removes all session data from the server, and `unset($_SESSION['username'])` explicitly clears the username variable. The database is included but not used in this file. After these operations, no session state persists, and protected pages will no longer recognise the user as authenticated.

## Integration Points

### MySQL Database (Bookdb)

**Integration Type:** Direct mysqli connection
**Usage:** All data persistence and retrieval operations
**Configuration:** Hardcoded in `db.php` (localhost, root user, no password)

The system integrates with a MySQL database named `Bookdb` via the mysqli PHP extension. Evidence of this integration appears in:

- **Connection establishment:** `db.php:3` connects via `mysqli_connect('localhost', 'root', '', 'Bookdb')`
- **Query execution:** All PHP files use `mysqli_query($db, $sql)` pattern
- **Result processing:** `mysqli_fetch_row()`, `mysqli_fetch_array()`, and `mysqli_num_rows()` throughout

**Database Schema (inferred from queries):**

**users table:** Columns include username (primary key inferred), password, firstname, surname, addressline, addressline2, city, telephone, mobile, passwordcomfer (based on INSERT in `registration.php:78`)

**books table:** Columns include ISBN (primary key inferred), booktitle, author, reserved (Y/N flag), categoryID (based on SELECT in `reservation.php:42,78`)

**reservations table:** Columns include username, ISBN, reservedDate (based on INSERT in `reservation.php:69` and SELECT in `viewreg.php:43`)

No foreign key constraints are evident from the code; referential integrity is implied by application logic only.

### PHP Session Management

**Integration Type:** Built-in PHP session handling via `$_SESSION` superglobal
**Usage:** User authentication state persistence across HTTP requests
**Configuration:** Default PHP session configuration (no custom ini settings evident)

Sessions are initialised via `session_start()` in:
- `login.php:3`
- `reservation.php:36`
- `viewreg.php:3`
- `login_homepage.php:3`
- `logout.php:3`

The username is stored in `$_SESSION['username']` and retrieved to:
- Display personalised messages (`login_homepage.php:4,18`)
- Associate reservations with users (`reservation.php:37`, `viewreg.php:4`)
- Control access to protected operations

No session timeout, regeneration, or security hardening is evident in the codebase.

### Browser JavaScript

**Integration Type:** Inline JavaScript via `<script>` tags for user feedback
**Usage:** Alert dialogs for operation confirmations

JavaScript alerts appear in:
- `registration.php:75` - Password mismatch warning
- `registration.php:85` - Registration success confirmation
- `reservation.php:72` - Reservation success confirmation

No external JavaScript libraries or frameworks are referenced. No AJAX or asynchronous communication is implemented; all interactions follow traditional form POST patterns.

## Configuration

### Database Connection Configuration

**Location:** `db.php:3`
**Settings:**
- Host: `localhost`
- Username: `root`
- Password: (empty string)
- Database: `Bookdb`

These values are hardcoded in the connection string with no environment variable support or configuration file abstraction. Changing deployment environments would require code modification.

### Error Reporting Configuration

**Location:** `db.php:5-6`
**Settings:**
```php
ini_set("display_errors", 1);
error_reporting(-1);
```

Error display is enabled and reporting is set to maximum level (`-1` equals `E_ALL`). This configuration is appropriate for development but represents a security risk in production as it could expose sensitive path and database information in error messages.

### Session Configuration

No explicit session configuration is present in the codebase. The system relies on default PHP session settings including:
- Cookie-based session ID transmission
- Server-side session storage (default file-based)
- Default session timeout (typically 1440 seconds / 24 minutes)

Session configuration could be controlled via `php.ini` but no evidence of custom settings exists in the repository.

### HTML Form Validation

Client-side validation constraints are defined via HTML5 attributes:

**Password length** (`registration.php:23`):
```html
pattern=".{6,6}" title="password cannot be longer than 6 characters"
```

**Telephone and mobile format** (`registration.php:37,39`):
```html
pattern="[0-9]{10}" title="number cannot be longer than 10 characters"
```

These constraints enforce validation before form submission but are also re-validated server-side via the database insertion process.

### CSS Styling Configuration

**Location:** `main.css`
**Key configuration values:**
- Body horizontal padding: `200px` (lines 2-3)
- Header background: `#333` (line 14)
- Footer positioning: `fixed` at bottom (lines 54-56)
- Link button colour: `#444` (line 39)

No CSS preprocessor or build system is evident. Styles are applied directly via linked stylesheet.

## Monitoring and Operations

### Error Visibility

**Configuration:** `db.php:5-6` enables full error display
**Impact:** All PHP errors, warnings, and notices are displayed inline in HTML output

This configuration provides immediate feedback during development but should be disabled in production. Database connection errors are explicitly handled via `or die(mysqli_connect_error())` pattern in `db.php:4`, which terminates execution and displays the mysqli error message.

### Database Connection Failure Handling

**Location:** `db.php:3-4`
**Behaviour:**
```php
$db = mysqli_connect('localhost', 'root', '', 'Bookdb')
or die(mysqli_connect_error());
```

Connection failures terminate the application immediately with mysqli's error message displayed to the user. No graceful degradation, retry logic, or custom error pages exist.

### Authentication Failure Feedback

**Location:** `login.php:50-51`
**Behaviour:**
```php
if (!$result || mysqli_num_rows($result) == 0) {
    echo "Invalid username or password";
}
```

Failed authentication displays a generic error message without distinguishing between invalid username and invalid password, which is appropriate security practice to prevent username enumeration.

### Registration Failure Modes

The registration process has three documented failure modes:

1. **Username collision** (`registration.php:72-73`): Displays "username in use"
2. **Password mismatch** (`registration.php:75`): JavaScript alert "password not matching"
3. **Database insertion failure** (`registration.php:81-82`): Displays "registration unsuccessful" based on connection close status

No validation exists for:
- Password strength beyond length
- Email format or uniqueness
- SQL injection beyond `mysqli_real_escape_string()`
- Input length constraints (potential buffer overflow in database)

### Operational Concerns

**Plaintext password storage:** Passwords are stored and compared in plaintext without hashing, evident in `login.php:47` and `registration.php:78`. This represents a critical security vulnerability.

**SQL injection risk:** While `mysqli_real_escape_string()` provides some protection, the system does not use prepared statements. Direct string concatenation in queries (`reservation.php:42,67,78`, `viewreg.php:43,71,72`) creates potential injection vectors.

**No transaction management:** Multi-step operations like reservation (`reservation.php:70-71`) and unreservation (`viewreg.php:73-74`) execute as separate queries without BEGIN/COMMIT wrappers, creating potential for inconsistent state if one query fails.

**Session security:** No session ID regeneration on login, no HTTPS enforcement evident, no httpOnly or secure flags on session cookies documented.

**No logging mechanism:** The codebase contains no logging functionality for auditing user actions, debugging production issues, or security monitoring.

**No access control:** While sessions gate some operations, no explicit authorization checks verify user permissions. Any authenticated user can attempt to access any reservation by manipulating POST values.

Not evident from the provided repository:
- Production deployment configuration
- Database backup or recovery procedures
- Performance monitoring or query optimization
- Rate limiting or abuse prevention
- Health check endpoints
- Graceful shutdown procedures
- Dependency version management
