# Telegram Manager Logic Overview

## Database Manager (`database_manager.py`)

The `DatabaseManager` class handles all interactions with the SQLite database. Below is a detailed explanation of each function and its purpose.

### Code Breakdown

```python
import sqlite3

class DatabaseManager:
    def __init__(self, db_path='telegram.db'):
        self.connection = sqlite3.connect(db_path, check_same_thread=False)
        self.cursor = self.connection.cursor()
        self.initialize_tables()
```
- **Initialization**: Establishes a connection to an SQLite database (`telegram.db` by default). The `check_same_thread=False` parameter allows the database connection to be used across multiple threads.
- **Cursor**: The `cursor` is used to execute SQL queries.
- **Table Initialization**: Calls `initialize_tables()` to ensure all required tables exist.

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
- **Credentials Table**: Stores Telegram account credentials, such as `api_id`, `api_hash`, and `session_data`. This data is essential for logging into and managing Telegram sessions.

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
- **Groups Table**: Stores group information, including `id`, `name`, and `type` (e.g., channel or group).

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
- **Users Table**: Stores user information such as `username`, `full_name`, and references to groups using `group_id`.
- **Commit Changes**: Ensures that the table creation commands are saved to the database.

```python
    def get_all_credentials(self):
        self.cursor.execute("SELECT id, api_id, api_hash, session_data, user_id, username FROM credentials")
        return self.cursor.fetchall()
```
- **get_all_credentials()**: Retrieves all stored credentials, returning them as a list of tuples.

```python
    def add_credentials(self, api_id, api_hash, session_data, user_id, username):
        self.cursor.execute("""
        INSERT INTO credentials (api_id, api_hash, session_data, user_id, username)
        VALUES (?, ?, ?, ?, ?)
        """, (api_id, api_hash, session_data, user_id, username))
        self.connection.commit()
```
- **add_credentials()**: Adds a new Telegram account to the `credentials` table, storing the provided details.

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
- **add_user()**: Adds user information to a specified table. It creates the table if it doesn’t exist and ensures safe SQL query execution by validating the table name.

## Telegram Client Manager (`telegram_client_manager.py`)

The `TelegramClientManager` class is responsible for managing Telegram client connections, authorizations, and session handling.

### Code Breakdown

```python
from telethon import TelegramClient
from telethon.sessions import StringSession
from telethon.errors import (
    PhoneNumberInvalidError,
    PhoneCodeInvalidError,
    SessionPasswordNeededError,
)
import sys

class TelegramClientManager:
    def __init__(self, api_id, api_hash, session_data=None):
        """
        Initialize the TelegramClientManager with API credentials and optional session data.
        """
        self.api_id = api_id
        self.api_hash = api_hash
        self.session_data = session_data
        self.client = TelegramClient(
            StringSession(session_data) if session_data else StringSession(),
            api_id,
            api_hash
        )
```
- **Initialization**: The `TelegramClientManager` initializes with Telegram API credentials and optional session data. The `TelegramClient` is created using Telethon's `StringSession`, allowing for session persistence.

```python
    async def connect(self):
        """
        Connect to the Telegram client.
        """
        await self.client.connect()

    async def disconnect(self):
        """
        Disconnect from the Telegram client.
        """
        await self.client.disconnect()
```
- **Connect/Disconnect**: Methods to connect or disconnect the client from Telegram.

```python
    async def is_authorized(self):
        """
        Check if the client is authorized.
        """
        return await self.client.is_user_authorized()
```
- **is_authorized()**: Checks if the client is currently authorized to access Telegram services.

```python
    async def create_session(self):
        """
        Create a new session by authenticating the user via phone number and code.
        """
        await self.connect()
        if not await self.is_authorized():
            try:
                phone = input("Enter your phone number (with country code): ").strip()
                await self.client.send_code_request(phone)
                code = input("Enter the code you received: ").strip()
                try:
                    await self.client.sign_in(phone, code)
                except SessionPasswordNeededError:
                    password = input("Enter your 2FA password: ").strip()
                    await self.client.sign_in(password=password)
            except PhoneNumberInvalidError:
                print("Invalid phone number.")
                await self.disconnect()
                sys.exit(1)
            except PhoneCodeInvalidError:
                print("Invalid code.")
                await self.disconnect()
                sys.exit(1)
            except Exception as e:
                print(f"Error during sign-in: {e}")
                await self.disconnect()
                sys.exit(1)

        print("Session created successfully.")
        session_string = self.client.session.save()
        await self.disconnect()
        return session_string
```
- **create_session()**: Authenticates the user by phone number and code. If two-factor authentication (2FA) is required, it prompts for the password. On success, a session string is generated for future use.

```python
    async def create_session_interactive(self, phone_number, prompt_callback):
        """
        Handles interactive session creation within the application.
        """
        try:
            await self.client.send_code_request(phone_number)
            code = await prompt_callback("Enter the code you received:", hide_input=False)
            try:
                await self.client.sign_in(phone_number, code)
            except SessionPasswordNeededError:
                password = await prompt_callback("Enter your 2FA password:", hide_input=True)
                await self.client.sign_in(password=password)
        except PhoneNumberInvalidError:
            raise Exception("Invalid phone number.")
        except PhoneCodeInvalidError:
            raise Exception("Invalid code.")
        except Exception as e:
            raise Exception(f"Error during sign-in: {e}")

        print("Session created successfully.")
        return self.client.session.save()
```
- **create_session_interactive()**: A version of `create_session` intended for interactive use within the application. It utilizes a callback function for prompts, which can be customized to integrate with the GUI.

The `TelegramClientManager` provides the essential methods to establish and manage Telegram client connections, which are crucial for interactions such as sending messages, joining groups, and managing accounts in the application.
