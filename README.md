# Library Management System

A small library web app built with PHP and MySQL. Users sign up, log in, add books and view the catalogue.

## Features

- Sign up, log in and log out, with sessions protecting the book pages
- Passwords stored as hashes, never as plain text
- Prepared statements for every query that takes user input
- Add books by ISBN, title, author, edition and publication
- View all books in a table

## Run it locally

You need PHP 8 and MySQL or MariaDB. [XAMPP](https://www.apachefriends.org/) includes both.

1. Clone this repo into your web server's folder (`htdocs` in XAMPP).
2. Import `schema.sql` in phpMyAdmin, or run:

   ```bash
   mysql -u root < schema.sql
   ```

3. Open http://localhost/Library-Management-System/home.html and sign up.

The app connects to a local database called `lms` as `root` with no password. To use another database, set `DB_HOST`, `DB_USER`, `DB_PASSWORD` and `DB_NAME`.

## Files

| File | Purpose |
|---|---|
| `home.html` | Landing page |
| `signup.php`, `login.php`, `logout.php` | Accounts |
| `dashboard.html` | Menu after login |
| `add-books.php`, `view-books.php` | Book pages |
| `dbconf.php` | Database connection |
| `schema.sql` | Database tables |
