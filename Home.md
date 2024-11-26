# Telegram Manager Wiki

## Table of Contents
- [Overview](#overview)
- [Screenshots of Each Tab](#screenshots-of-each-tab)
- [How to Use It](#how-to-use-it)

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


## How to Use It

### 1. Add a New Account
To add a new account:
- Go to the **Add New Account Tab**.
- Visit [my.telegram.org](https://my.telegram.org) to get your **API_ID** and **API_HASH**.
- Input the **API_ID**, **API_HASH**, and your phone number in the **Add New Account Tab**.
- Follow the steps prompted to complete the account addition process.

### 2. Scrape Groups
To scrape groups:
- Click on **Refresh Accounts** if you don't see your account listed.
- Select the desired account.
- Click on **Get Groups** and select the group from which you want to scrape users.
- Use **Save on Table** to either create a new table to store the scraped users or select an existing table from the dropdown.
- Click on **Extract Users** and wait for the process to complete.

### 3. Add Users
To add users:
- Select the desired account.
- Select the table containing the scraped users from the dropdown.
- Click on **Get Groups** and select the channel to which you want to add users.
- Select the **Target Group**.
- Adjust the **Pause Duration** to control how long you want to wait after adding each batch of users. Adding users is done in batches of 5 due to Telegram's limits, so set a high value to avoid account bans.
- Note that if a user cannot be added to the channel, the bot will automatically send a message to that user. This message will come from the current admin in the loop, not necessarily the selected admin at the top.
- Click **Add Users** to start the operation.


