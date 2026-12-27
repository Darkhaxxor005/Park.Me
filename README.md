# Park.Me

## Smart Parking Management System

Park.Me is a Java Swing desktop application developed as a university Java OOP, GUI, and Database Management project. Backed by a **3NF relational MySQL/MariaDB database (XAMPP)** via **JDBC**, the system provides a complete solution for managing users, vehicle entry and checkout, parking slots, parking fees, registration numbers, and parking records.

---

## Features

### Authentication & Database Connectivity
- Strict **XAMPP MySQL startup verification**: confirms a live connection to the `park_me` database on launch, or displays a diagnostic error message and exits if MySQL is stopped, the JDBC driver is missing, or the database has not been imported
- Mid-session disconnect alerts if XAMPP MySQL stops while the application is running
- Admin and User login
- Password-protected accounts
- Separate Admin and User menus
- Admin credential change
- Logout functionality
- Enter key support for login

### User Management
Administrators can:
- Create new users
- Edit existing users
- Delete users
- Validate usernames
- Prevent duplicate usernames
- Validate password strength

Password strength requirements:
- Minimum 6 characters
- Uppercase letter
- Lowercase letter
- Number
- Special character

### Vehicle Entry
The system supports:
- Car
- Truck
- Bus
- Bike

Registration numbers are created from:
- Area
- Initial
- Six-digit number

Example:

```text
DHAKA METRO GA 123456
```

The entry system:
1. Validates the registration number.
2. Checks whether the vehicle is already parked.
3. Finds the first available parking slot.
4. Assigns the slot.
5. Records the entry time.
6. Saves the parking record to MySQL.
7. Displays an entry receipt.

### Vehicle Checkout
Users can search for currently parked vehicles using the registration number.

The checkout system:
- Finds the active parking record
- Shows vehicle information
- Calculates parking duration
- Calculates the parking fee
- Shows a checkout preview
- Releases the allocated parking slot
- Records the checkout time
- Stores the final bill in MySQL
- Provides a printable receipt

### Parking Slot Management
Parking slots are managed separately for every vehicle type.

Default capacities:

```text
Car   : 20
Truck : 35
Bus   : 25
Bike  : 10
```

Slot examples:

```text
Car   : C1, C2, C3, ...
Truck : T1, T2, T3, ...
Bus   : BU1, BU2, BU3, ...
Bike  : B1, B2, B3, ...
```

Administrators can:
- View parking slots
- View occupied slots
- View available slots
- Increase capacity
- Reduce capacity
- Relocate vehicles when capacity is reduced

The application prevents reducing a vehicle category below its current number of occupied slots.

### Parking Fee Management
Administrators can edit:
- Basic parking fee
- Hourly parking fee

Fees are maintained separately for Car, Truck, Bus, and Bike in the `vehicle_types` table.

### Registration Management
Registration numbers use:

```text
Area + Initial + Six-digit Number
```

Available areas (71 BRTA districts/metro zones) and initials (32 series codes) are loaded directly from the MySQL tables:

```text
registration_areas
registration_initials
```

These tables can be updated in phpMyAdmin to add or modify available registration options.

### Manage Data Table
Administrators can view all parking records in a `JTable`.

Columns:

| Vehicle Type | Registration | In Time | Out Time | Allocated Slot | Bill |
|---|---|---|---|---|---|

Functions include:
- Exact registration search
- Repeated search for duplicate historical records
- Automatic scrolling to the matched row
- Bold highlighting of the matched row
- Update Selected
- Clear All
- Clear Unparked

---

## Record Update Rules

### Checked-in vehicle

A vehicle is considered checked in when:

```text
Out Time = --
```

For a checked-in vehicle:

| Field | Status |
|---|---|
| Vehicle Type | Editable |
| Registration | Editable |
| In Time | Editable |
| Out Time | Locked |
| Allocated Slot | Editable |
| Bill | Locked |

If the vehicle type, registration, or allocated slot changes, the live parking-slot information in MySQL is updated accordingly.

### Checked-out vehicle

A vehicle is considered checked out when it has an actual Out Time.

For a checked-out vehicle:

| Field | Status |
|---|---|
| Vehicle Type | Editable |
| Registration | Editable |
| In Time | Editable |
| Out Time | Editable |
| Allocated Slot | Locked |
| Bill | Editable |

The allocated slot remains locked because the vehicle is no longer occupying a parking slot.

---

## Date and Time Editing

The update window uses a popup for date and time editing.

Date controls:
- Day
- Month
- Year

Time controls:
- Hour
- Minute
- Second

Each value can be changed using up/down spinner controls.

The selected date is validated before it is accepted.

---

## Search Behavior

Manage Data Table uses an exact registration-number search.

If the same registration appears in multiple records, pressing `Find` repeatedly moves through the matching rows.

Example:

```text
Find #1 -> First matching record
Find #2 -> Second matching record
Find #3 -> Third matching record
Find #4 -> Back to first matching record
```

Each matching row is:
- Selected
- Scrolled into view
- Highlighted in bold

Changing the registration search resets the search cycle.

---

## Clear Operations

### Clear All

`Clear All` removes all parking records after confirmation.

For vehicles that are still parked, their occupied parking slots are released before the records are removed.

### Clear Unparked

`Clear Unparked` removes only records that have already been checked out.

A record is considered unparked when:

```text
Out Time != --
```

Currently parked vehicles remain unchanged.

---

## Validation

The application validates data before saving.

Examples include:
- Required input validation
- Six-digit registration validation
- Duplicate active vehicle validation
- Username validation
- Password strength validation
- Parking capacity validation
- Whole-number bill validation
- Valid date and time
- Out Time cannot be before In Time

Invalid input is reported through Swing warning dialogs.

---

## Project Architecture

The application follows a layered separation of responsibilities:

```text
Model
   |
   v
Manager  <--->  XAMPP MySQL Database (park_me via JDBC)
   |
   v
UI Panel
   |
   v
Main
```

### Model

Model classes represent the application's data:

```text
User.java
ParkingSlot.java
ParkingFee.java
ParkingRecord.java
```

### Manager

Manager classes handle application data, MySQL persistence, and business operations:

```text
DataStorage.java
UserManager.java
ParkingManager.java
CashManager.java
PasswordValidator.java
RegistrationDataManager.java
ParkingRecordManager.java
```

### UI

UI classes create the Swing interface and respond to user actions:

```text
LoginPanel.java
AdminMainMenu.java
CreateUserPanel.java
UserManagementPanel.java
EditUserPanel.java
ParkingSlotPanel.java
CashValuePanel.java
ChangeAdminCredentialsPanel.java
RegistrationPanel.java
UserMainMenu.java
EntryPanel.java
OutPanel.java
ManageDataTablePanel.java
UpdateParkingRecordPanel.java
```

### Main

`Main.java` is the application entry point.

---

## Project Structure

```text
Park.Me/
|
├── src/
│   └── smartparking/
│       |
│       ├── main/
│       │   └── Main.java
│       |
│       ├── model/
│       │   ├── User.java
│       │   ├── ParkingSlot.java
│       │   ├── ParkingFee.java
│       │   └── ParkingRecord.java
│       |
│       ├── manager/
│       │   ├── DataStorage.java
│       │   ├── UserManager.java
│       │   ├── ParkingManager.java
│       │   ├── CashManager.java
│       │   ├── PasswordValidator.java
│       │   ├── RegistrationDataManager.java
│       │   └── ParkingRecordManager.java
│       |
│       └── ui/
│           ├── LoginPanel.java
│           ├── AdminMainMenu.java
│           ├── CreateUserPanel.java
│           ├── UserManagementPanel.java
│           ├── EditUserPanel.java
│           ├── ParkingSlotPanel.java
│           ├── CashValuePanel.java
│           ├── ChangeAdminCredentialsPanel.java
│           ├── RegistrationPanel.java
│           ├── UserMainMenu.java
│           ├── EntryPanel.java
│           ├── OutPanel.java
│           ├── ManageDataTablePanel.java
│           └── UpdateParkingRecordPanel.java
|
├── database/
│   └── park_me_database.sql
|
├── lib/
│   └── mysql-connector-j-*.jar
|
├── README.md
└── .gitignore
```

---

## Technologies Used

- Java (JDK 11+)
- Java Swing (`JFrame`, `JPanel`, `JLabel`, `JTextField`, `JPasswordField`, `JButton`, `JRadioButton`, `ButtonGroup`, `JComboBox`, `JTable`, `JScrollPane`, `JOptionPane`, Layout Managers)
- Object-Oriented Programming (Encapsulation, Inheritance, Method Overriding, Constructors, ArrayList)
- Java Date and Time API (`java.time`)
- MySQL / MariaDB (via XAMPP)
- JDBC (`mysql-connector-j`)
- phpMyAdmin

---

## Database Storage (3NF Schema)

Park.Me stores all application data exclusively in the **`park_me`** MySQL database (local `.txt` file storage has been removed). The schema in `database/park_me_database.sql` is normalized to **Third Normal Form (3NF)** with primary keys, foreign keys, `UNIQUE` constraints, `CHECK` constraints, and indexes.

### Tables

| Table | Purpose |
|---|---|
| `users` | Stores `ADMIN` and `USER` accounts with unique usernames. |
| `vehicle_types` | Master table for categories (`Car`, `Truck`, `Bus`, `Bike`), slot prefixes, capacities, basic fees, and hourly fees. |
| `registration_areas` | Lookup table containing all 71 BRTA district/metro areas. |
| `registration_initials` | Lookup table containing all 32 BRTA vehicle series initials. |
| `vehicles` | Normalized registry of unique vehicles linked to area, initial, 6-digit plate number, and vehicle type. |
| `parking_slots` | Physical slot inventory (90 default slots: `C1–C20`, `T1–T35`, `BU1–BU25`, `B1–B10`) tracking live occupancy and `current_vehicle_id`. |
| `parking_records` | Entry/checkout transaction history storing `in_time`, `out_time`, `slot_id`, `bill`, and `status` (`PARKED` / `CHECKED_OUT`). |

### Database Views

| View | Purpose |
|---|---|
| `v_active_parking` | Lists all currently parked vehicles with slot, category, entry time, and elapsed minutes. |
| `v_slot_utilization` | Shows total, occupied, available slots, and occupancy percentage per vehicle category. |
| `v_revenue_by_vehicle_type` | Summarizes total checkouts, revenue, average bill, and average stay per vehicle category. |

---

## Database Setup & Running in IntelliJ IDEA

### Prerequisites

Install the following before running the project:
1. **Java JDK 11 or higher**
2. **IntelliJ IDEA**
3. **XAMPP** (Apache + MySQL/MariaDB + phpMyAdmin) — [apachefriends.org](https://www.apachefriends.org/)
4. **MySQL Connector/J** (Platform Independent ZIP/JAR) — [dev.mysql.com/downloads/connector/j](https://dev.mysql.com/downloads/connector/j/)

### Step 1: Start XAMPP and Import the Database

1. Open **XAMPP Control Panel** and start **Apache** and **MySQL** (default port `3306`).
2. Open your browser and go to:

```text
http://localhost/phpmyadmin
```

3. Click the **Import** tab at the top.
4. Click **Choose File** and select `database/park_me_database.sql`.
5. Click **Import** (or **Go**) at the bottom.
6. Confirm that the **`park_me`** database appears in the left sidebar with all 7 tables, 3 views, BRTA lookups, 90 parking slots, and sample data.

### Step 2: Check Database Configuration (Optional)

`src/smartparking/manager/DataStorage.java` is preconfigured for default XAMPP settings:

```java
private static final String DB_URL =
        "jdbc:mysql://localhost:3306/park_me"
                + "?useSSL=false"
                + "&allowPublicKeyRetrieval=true"
                + "&serverTimezone=Asia/Dhaka";

private static final String DB_USER = "root";
private static final String DB_PASSWORD = "";
```

If your MySQL server uses a different port or has a password set for `root`, update these constants before running.

### Step 3: Add MySQL Connector/J in IntelliJ IDEA

1. Download **MySQL Connector/J** (**Platform Independent** -> **ZIP Archive**), extract it, and copy `mysql-connector-j-*.jar` into the `lib/` folder inside your `Park.Me` project.
2. Open the `Park.Me` project folder in **IntelliJ IDEA** and ensure a Java JDK is configured.
3. Go to **File -> Project Structure** (`Ctrl + Alt + Shift + S`).
4. Go to **Modules** -> select your project module -> click the **Dependencies** tab.
5. Click **`+` -> JARs or Directories...** and select `lib/mysql-connector-j-*.jar`.
6. Check its box and click **Apply -> OK**.

### Step 4: Run the Project

1. Make sure **MySQL** is running in XAMPP.
2. Open:

```text
src/smartparking/main/Main.java
```

3. Right-click `Main.java` and select:

```text
Run 'Main.main()'
```

4. A confirmation dialog (`Connected to XAMPP MySQL database (park_me) successfully!`) will appear, followed by the Park.Me login window.

---

## First Run & Default Accounts

After importing `database/park_me_database.sql`, the following accounts are available:

| Role | Username | Password |
|---|---|---|
| **Admin** | `admin` | `admin` |
| **User (Operator)** | `operator1` | `Pass@123` |
| **User (Operator)** | `operator2` | `Park@456` |

After logging in as Admin, you can change the administrator credentials from:

```text
Admin Main Menu
    |
    v
Change Admin Credentials
```

---

## Terminal Compilation

From the project root, create an output directory and compile all source files (replace `mysql-connector-j-8.4.0.jar` with your exact JAR filename in `lib/`):

**Windows (CMD / PowerShell):**

```bash
mkdir out
dir /s /B src\*.java > sources.txt
javac -d out @sources.txt
java -cp "out;lib/mysql-connector-j-8.4.0.jar" smartparking.main.Main
```

**Git Bash / macOS / Linux:**

```bash
mkdir -p out
javac -d out $(find src -name "*.java")
java -cp "out:lib/mysql-connector-j-8.4.0.jar" smartparking.main.Main
```

For IntelliJ IDEA, running `Main.java` is the simplest method.

---

## Application Flow

### Admin Flow

```text
Login
  |
  v
Admin Main Menu
  |
  +--> Create New User
  |
  +--> Delete / Edit User
  |
  +--> Manage Data Table
  |
  +--> Manage Parking Slot
  |
  +--> Edit Cash Values
  |
  +--> Change Admin Credentials
  |
  +--> Logout
```

### User Flow

```text
Login
  |
  v
User Main Menu
  |
  +--> Entry
  |
  +--> Out
  |
  +--> Logout
```

---

## Vehicle Entry Flow

```text
Select Vehicle Type
        |
        v
Select Area
        |
        v
Select Initial
        |
        v
Enter Six-digit Number
        |
        v
Validate Registration
        |
        v
Check Active Parking Record
        |
        v
Find Available Parking Slot
        |
        v
Occupy Slot
        |
        v
Create Parking Record
        |
        v
Save to MySQL
```

---

## Vehicle Checkout Flow

```text
Enter Registration
        |
        v
Find Active Record
        |
        v
Calculate Parking Duration
        |
        v
Calculate Parking Fee
        |
        v
Show Checkout Preview
        |
        v
Print / Confirm Checkout
        |
        v
Release Parking Slot
        |
        v
Update Parking Record
        |
        v
Save to MySQL
```

---

## Billing

Every vehicle type has a basic fee and an hourly fee:

| Vehicle Type | Slot Prefix | Default Capacity | Basic Fee | Fee / Hour |
|---|---|---|---|---|
| **Car** | `C` | 20 | 10 | 15 |
| **Truck** | `T` | 35 | 20 | 30 |
| **Bus** | `BU` | 25 | 25 | 20 |
| **Bike** | `B` | 10 | 5 | 10 |

The checkout process calculates parking duration using the recorded entry time and checkout time (remaining minutes `>= 30` round up to the next hour) and applies the configured vehicle-type fees to calculate the final bill.

Administrators can change the fee values through:

```text
Admin Main Menu
    |
    v
Edit Cash Values
```

---

## Troubleshooting

| Error Message | Cause & Fix |
|---|---|
| **No suitable driver found** | `mysql-connector-j-*.jar` is not added to IntelliJ module dependencies (see Step 3). |
| **Communications link failure** | XAMPP MySQL is stopped or running on a different port. Start MySQL in XAMPP Control Panel. |
| **Unknown database 'park_me'** | `database/park_me_database.sql` has not been imported into phpMyAdmin yet (see Step 1). |
| **Access denied for user 'root'** | Your local MySQL uses a non-empty password. Update `DB_PASSWORD` in `DataStorage.java`. |

---

## Project Status

**Completed**

Park.Me currently provides the full functionality of a Smart Parking Management System, including:

- Authentication & XAMPP MySQL connection verification
- User management
- Vehicle entry
- Vehicle checkout
- Parking slot management
- Parking fee management
- Registration management
- Persistent MySQL/MariaDB relational database storage (JDBC)
- JTable-based record management
- Exact record search
- Repeated-match search
- Record update
- Clear All
- Clear Unparked
- Input validation

---

## Academic Project

**Team Name:** Anubis  
**Project Name:** Park.Me  
**Project Type:** Smart Parking Management System  
**Language:** Java  
**GUI Framework:** Java Swing  
**Database:** MySQL / MariaDB (XAMPP via JDBC)  
**Platform:** Desktop Application

Developed as a university Java OOP, GUI, and Database Management project.
