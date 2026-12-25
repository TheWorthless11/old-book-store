# ShiniNoMori: Old Book Store

A website for buying and selling old books, built with PHP and MySQL.

## Features

- Browse books and use advanced search
- Sign up and sign in
- Separate dashboards for users, sellers and the admin
- Seller list with search, and a page to start selling
- Database support for ratings, wishlists, orders, messages and notifications
- Admin page for FAQs

## Built with

- PHP (MySQLi)
- MySQL, with stored procedures, functions and triggers
- HTML, CSS and JavaScript

## Setup

1. Install a local PHP and MySQL server, such as XAMPP.
2. Copy this folder into the web root, for example `htdocs`.
3. Run these files from the `sql` folder in order. The first one creates the `oldbookstore` database.
   1. `00_schema_tables.sql`
   2. `01_insert_data.sql`
   3. `02_stored_procedures.sql`
   4. `03_stored_functions.sql`
   5. `04_triggers.sql`
4. Check the database settings in `inc/db.php`.
5. Set the admin email in `inc/config.php`.
6. Open `index.php` through your local server.

See [sql/README.md](sql/README.md) for more about the database files.
