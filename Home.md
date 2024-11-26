# Telegram Manager Wiki

## Table of Contents
- [Overview](#overview)
- [Screenshots of Each Tab](#screenshots-of-each-tab)
- [Logic Index](#logic-index)
  - [Database Manager Overview](#database-manager-overview)
  - [Code Explanation](#code-explanation)

## Overview
Welcome to the Telegram Manager Wiki. Here you will find detailed documentation about the different components of the Telegram Manager project. This Wiki aims to help you understand the application architecture, its logic, and how to use the different features effectively.

## Screenshots of Each Tab
We have added screenshots for each tab of the application to provide a visual understanding of how the interface looks and works. These tabs include:
- **Scrape Groups Tab**: This tab allows users to scrape data from Telegram groups.
![Scrape groups tab](https://i.imgur.com/awSIVaa.png)
- **Add Users Tab**: This tab facilitates adding users to specific Telegram groups or channels.
![Add Users Tab](https://i.imgur.com/wlIHk7M.png)
- **Add New Account Tab**: Here, users can add new Telegram accounts to the application.
![Add New Account Tab](https://i.imgur.com/Nip605G.png)
Screenshots for each tab will be added soon.

## Logic Index
This section provides an overview of the core logic used in the Telegram Manager application.

### Database Manager Overview
The `DatabaseManager` class, located in `logic/database_manager.py`, is responsible for managing all interactions with the SQLite database. It handles storing account credentials, group information, and user data.

### Code Explanation
Below is a breakdown of the `DatabaseManager` class and its functions:

```python
import sqlite3

class DatabaseManager:
    def __init__(self, db_path='telegram.db'):
        self.connection = sqlite3.connect(db_path, check_same_thread=False)
        self.cursor = self.connection.cursor()
        self.initialize_tables()
```
- **Initialization**: The `DatabaseManager` initializes by connecting to the SQLite database (`telegram.db`). It creates a cursor to execute SQL commands and calls `initialize_tables()` to ensure the required tables exist.

```python
    def initialize_tables(self):
        # Create credentials table
        self.cursor.execute("""
            CREATE TABLE IF NOT EXISTS credentials (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                api_id INTEGER NOT NULL,
                api_hash TEXT NOT NULL,
                session_data TEXT NOT NULL,
                user_id TEXT NOT NULL,
                username TEXT NOT NULL
            )
        """)
```
- **Table Initialization**: The `initialize_tables()` function creates the tables needed for the application if they do not exist. The tables include:
  - **credentials**: Stores Telegram account information such as `api_id`, `api_hash`, `session_data`, `user_id`, and `username`.

```python
        # Create groups table
        self.cursor.execute("""
            CREATE TABLE IF NOT EXISTS groups (
                id INTEGER PRIMARY KEY,
                name TEXT NOT NULL,
                type TEXT NOT NULL
            )
        """)
```
- **Groups Table**: Stores information about Telegram groups, including their `id`, `name`, and `type`.

```python
        # Create users table
        self.cursor.execute("""
            CREATE TABLE IF NOT EXISTS users (
                id INTEGER PRIMARY KEY,
                username TEXT NOT NULL,
                full_name TEXT NOT NULL,
                group_id INTEGER,
                table_name TEXT,
                FOREIGN KEY (group_id) REFERENCES groups(id)
            )
        """)
        self.connection.commit()
```
- **Users Table**: Stores user data including `username`, `full_name`, and references to groups via `group_id`.

```python
    def get_all_credentials(self):
        self.cursor.execute("SELECT id, api_id, api_hash, session_data, user_id, username FROM credentials")
        return self.cursor.fetchall()
```
- **get_all_credentials()**: Retrieves all Telegram account credentials from the database.

```python
    def get_credentials_by_id(self, cred_id):
        self.cursor.execute("SELECT api_id, api_hash, session_data FROM credentials WHERE id = ?", (cred_id,))
        return self.cursor.fetchone()
```
- **get_credentials_by_id()**: Retrieves credentials by the provided `cred_id`.

```python
    def add_credentials(self, api_id, api_hash, session_data, user_id, username):
        self.cursor.execute("""
        INSERT INTO credentials (api_id, api_hash, session_data, user_id, username)
        VALUES (?, ?, ?, ?, ?)
        """, (api_id, api_hash, session_data, user_id, username))
        self.connection.commit()
```
- **add_credentials()**: Adds a new Telegram account's credentials to the `credentials` table.

```python
    def add_group(self, group_id, group_name, group_type):
        self.cursor.execute("""
            INSERT OR IGNORE INTO groups (id, name, type)
            VALUES (?, ?, ?)
        """, (group_id, group_name, group_type))
        self.connection.commit()
```
- **add_group()**: Adds a new group to the `groups` table.

```python
    def add_user(self, user_id, username, full_name, group_id, save_table):
        # Validate table name to prevent SQL injection
        if not save_table.isidentifier():
            raise ValueError("Invalid table name. Use only letters, numbers, and underscores.")

        # Create table if it doesn't exist
        self.cursor.execute(f"""
            CREATE TABLE IF NOT EXISTS "{save_table}" (
                id INTEGER PRIMARY KEY,
                username TEXT NOT NULL,
                full_name TEXT NOT NULL
            )
        """)
        self.connection.commit()

        # Insert user into the specified table
        self.cursor.execute(f"""
            INSERT OR IGNORE INTO "{save_table}" (id, username, full_name)
            VALUES (?, ?, ?)
        """, (user_id, username, full_name))
        self.connection.commit()
```
- **add_user()**: Adds a new user to a specific group table and creates the table if it doesn't exist. Ensures that table names are validated to prevent SQL injection attacks.

```python
    def close(self):
        self.connection.close()
```
- **close()**: Closes the database connection when the application is terminated.

This class provides a core part of the Telegram Manager application by managing all data persistence, ensuring users, groups, and credentials are stored locally in a SQLite database.

