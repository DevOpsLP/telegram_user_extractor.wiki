# Telegram Manager Tabs Overview

## Index
- [Add Users Tab](#add-users-tab-add_users_tabpy)
- [Add Account Tab](#add-account-tab-add_account_tabpy)
- [Scrape Groups Tab](#scrape-groups-tab-scrape_groups_tabpy)

## Add Users Tab (`add_users_tab.py`)

The `AddUsersTab` class lets you add users to a Telegram group or channel. It involves selecting a Telegram account, a source table with user data, and a target group.

### Code Overview

- **Initialization**: The class is initialized with a `DatabaseManager` and a `gui_queue` for managing interactions. It fetches credentials from the database to populate the GUI dropdowns.

- **create_widgets()**: This function sets up the GUI elements, including dropdowns for account selection, source tables, and target groups.

- **Account Selection**: Users select an account from a dropdown to add users. The "Refresh Accounts" button updates the available accounts.

- **Source Tables and Target Group**: Users select a source table of users and a target Telegram group. "Get Groups" populates available groups for the selected account.

- **Additional Inputs**: Users specify a pause duration (in minutes) between operations to avoid bans, and a custom message for users who cannot be added.

- **Add Users Button**: Starts adding users in a separate thread to keep the GUI responsive. Validates inputs and prevents multiple clicks.

### User Addition Process

- **start_add_users()**: This function is called when the "Add Users" button is clicked. It validates the selected account, source table, and target group before starting the process.

- **run_add_users()**: Runs the user addition process asynchronously, handling any errors like invalid input, user privacy restrictions, or Telegram limits.

- **add_users()**: Uses the Telegram API to add users in batches, cycling through available credentials to manage rate limits. It handles exceptions, such as flood errors or user restrictions, and ensures all users are processed.

The status label provides updates, including errors and progress, throughout the process.

## Add Account Tab (`add_account_tab.py`)

The `AddAccountTab` class allows you to add new Telegram accounts to the application.

### Code Overview

- **Initialization**: The class is initialized with `DatabaseManager` and `gui_queue` to handle database interactions and GUI updates. Input fields are provided for API ID, API Hash, and Phone Number.

- **setup_add_account_tab()**: Creates the user interface elements, including entry fields for API credentials and a button to add an account.

- **add_new_account()**: Validates the inputs, disables the button to prevent multiple clicks, and starts the account setup in a new thread.

- **create_and_store_session()**: Handles the Telegram API sign-in process, including verification code entry and optional 2FA. Upon successful sign-in, the session is saved, and account details are stored in the database.

- **generate_random_username()**: Generates a random username if none is set by the user, adhering to Telegram's username requirements.

Status messages inform the user of progress and any errors during account creation.

## Scrape Groups Tab (`scrape_groups_tab.py`)

The `ScrapeGroupsTab` class enables users to scrape user data from Telegram groups or channels.

### Code Overview

- **Initialization**: The class is initialized with `DatabaseManager` and `gui_queue`. It fetches credentials and sets up StringVars for selected account and group.

- **setup_scrape_tab()**: Creates the GUI elements, including dropdowns for account selection, target group, and table to save scraped users.

- **Account and Group Selection**: Users select an account and target group to scrape. The "Get Groups" button fetches available groups for the selected account.

- **start_extraction_scrape()**: Initiates the scraping process by validating the inputs and disabling the extraction button to prevent multiple clicks.

- **extract_users_scrape()**: Connects to Telegram and fetches users from the specified group. The scraped users are saved to the specified table in the database.

The status label provides updates during the scraping process, including progress and any errors.

