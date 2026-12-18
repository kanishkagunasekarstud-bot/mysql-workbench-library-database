# MySQL Workbench – Library Management System

## Project Overview

This project demonstrates the creation and management of a Library Management System database using MySQL Workbench.

The database stores library member details, book information, and borrowing records. It demonstrates database creation, table creation, primary keys, foreign keys, SQL queries, JOIN operations, and EER diagram design.

## Objectives

- Create a database using MySQL Workbench.
- Create tables with appropriate data types.
- Define primary keys and foreign key relationships.
- Insert sample records into the tables.
- Execute SQL queries to retrieve information.
- Perform JOIN operations between multiple tables.
- Generate an EER diagram.
- Export the database schema as an SQL file.

## Tools and Technologies Used

- MySQL Server 8.0
- MySQL Workbench
- SQL
- GitHub

## Database Information

**Database Name:** `library_db`

The database contains three tables:

### 1. Members Table

Stores information about library members.

| Column | Description |
|---|---|
| member_id | Primary Key |
| member_name | Member name |
| email | Email address |
| phone | Phone number |
| join_date | Membership joining date |

### 2. Books Table

Stores information about books available in the library.

| Column | Description |
|---|---|
| book_id | Primary Key |
| book_title | Book title |
| author | Author name |
| category | Book category |
| available_copies | Number of available copies |

### 3. Borrowings Table

Stores information about books borrowed by members.

| Column | Description |
|---|---|
| borrowing_id | Primary Key |
| member_id | Foreign Key |
| book_id | Foreign Key |
| borrow_date | Borrowing date |
| return_date | Book return date |

## Database Relationships

The database uses primary keys and foreign keys to establish relationships between tables.

- One member can have multiple borrowing records.
- One book can appear in multiple borrowing records.
- `member_id` connects the Members and Borrowings tables.
- `book_id` connects the Books and Borrowings tables.

## Sample Data

The project includes sample records in all three tables:

- 5 library members
- 5 books
- 5 borrowing records

## SQL Queries Performed

### 1. Display All Books

Displays all records from the Books table.

```sql
SELECT * FROM books;
```

### 2. Filter Books by Category

Displays books belonging to the Self Help category.

```sql
SELECT book_title, author, category
FROM books
WHERE category = 'Self Help';
```

### 3. JOIN Query

Combines information from the Members, Books, and Borrowings tables.

```sql
SELECT
    members.member_name,
    books.book_title,
    borrowings.borrow_date,
    borrowings.return_date
FROM borrowings
INNER JOIN members
ON borrowings.member_id = members.member_id
INNER JOIN books
ON borrowings.book_id = books.book_id;
```

## EER Diagram

The EER (Enhanced Entity Relationship) diagram represents the database structure and illustrates the relationships between the Members, Books, and Borrowings tables.

## Screenshots

### 1. MySQL Workbench Database Connection

![Database Connection](screenshots/connection.png)

### 2. SQL JOIN Query and Results

![SQL JOIN Results](screenshots/join.png)

### 3. Library Management System EER Diagram

![EER Diagram](screenshots/EER.png)

## Project Files

| File | Description |
|---|---|
| `library_database.sql` | Exported SQL database script |
| `library_eer_diagram.mwb` | MySQL Workbench model file |
| `screenshots/` | Project screenshots |
| `README.md` | Project documentation |

## MySQL Workbench Features Used

- Database and schema creation
- Table creation
- Primary key and foreign key constraints
- SQL query execution
- Data insertion and retrieval
- WHERE clause filtering
- INNER JOIN operations
- EER diagram generation
- SQL script export

## Learning Outcomes

Through this project, I gained practical experience in:

- Understanding relational database concepts.
- Creating and managing database tables.
- Establishing relationships using primary and foreign keys.
- Writing and executing SQL queries.
- Retrieving and filtering database records.
- Combining multiple tables using JOIN operations.
- Visualizing database relationships using EER diagrams.

## Conclusion

This project provided practical experience in database management using MySQL Workbench. It helped me understand relational database design, SQL operations, table relationships, and database visualization.
