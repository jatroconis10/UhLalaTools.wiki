# GnuCash, Exploratory tests
## Description
From the official GitHub repository of the [GnuCash Android](https://github.com/codinguser/gnucash-android) application, we can see that this software is described the following way:
> GnuCash Android is a companion expense-tracker application for GnuCash (desktop) designed for Android. It allows you to record transactions on-the-go and later import the data into GnuCash for the desktop.
Some of the, perhaps relevant, technical aspects of the application are the following:
* It requires the following Android permissions:
    * android.permission.VIBRATE: To let the device vibrate with notifications.
    * android.permission.WAKE_LOCK.
    * android.permission.RECEIVE_BOOT_COMPLETED: To schedule repeating transactions when device is rebooted.
    * android.permission.INTERNET: To export and backup to 3rd party hosting services.
    * android.permission.ACCESS_NETWORK_STATE: To check for connectivity.
* It has 13 different Android activities.
* It has 2 different Android services.
* It has one Android provider.
* Its minimum SDK version is 19, which corresponds to Android Kit-Kat.
* Its target SDK version is 27, which corresponds to Android Oreo.
* It has localization options for 35 different languages or regions, but not every string has its translation.
* It uses SQLite as its main data storage option.

By meddling in the source code, apparently the codebase is divided by different modules by concern. The separation by concerns is as follows:
* Database modules.
* Modules to export information to different formats.
* Modules to import information in different formats.
* Data models.
* Receivers.
* Services.
* User Interface controllers.
* Utilities.

Currently, the application apparently has tests to each one of its modules, but the coverage of these was not checked yet.

Given the goal and functionality of this application, the context of its execution will likely be the following:
* Used by people or organization that have to manage different currency accounts.
* Used in both a connectivity limited and not limited environment.

## Test execution context
The tests for this application will be performed by the UhLalaSeñorFrances Team using the resources currently available to them. These resources include 3 different Ubuntu virtual machines, some AWS services with a limited amount of credits and less than a semester worth of time.

We decided to use a maximum of $10 USD of credits to use de AWS services. We also have available each week 12 man-hours to do the testing, but we must discount the time required to each weekly workshop and to develop the testing automation tool, giving us approximately 4 man-hours each week.

### Types and levels of testing
We will use different types of testing with this app, beginning with E2E testing.

## Exploratory tests
The exploratory tests started by looking at every navigation tab available in the application. In each one of the navigation tabs, the application was explored with the goal of identifying the different features exposed in the respective navigation tab. We will now list the navigation tabs explored and the features found in them:
### Recent tab, All and Favorites navigation tabs:
The features found on these three navigation tab were:
1. **Explore the list of accounts:** This feature shows a list of the accounts found in the application, each with its most relevant information. In the Recent navigation tab, the user can find the accounts in which a transaction was recently performed. In the next navigation tab, the All tab, the user can find all the accounts in the application. Finally, in the Favorites tab, the user can find all the accounts marked as favorites.
    > **Note**: A bug was found in the Favorites tab, in which accounts marked as Favorites in the All tab were not being displayed in this tab.

    The following information is displayed in each of the accounts showing in the list:
    * Name.
    * Number of sub-accounts associated.
    * Current account balance.
    
    Also, the following features can be accessed with each of the accounts listed:
    * **Access account detailed information:** By clicking the account card, the user can access the account detailed information. This information includes the account transactions (if the account is not a reference account), and the corresponding sub-accounts to the account.
    * **Add transaction:** Lets the user register a new transaction in the account. This is only allowed if the account is not a reference account. A transaction is created by specifying the following information:
        * Description (Optional, text input).
        * Amount (Required, numeric input).
        * Date (Required, current date by default).
        * Note (Optional, text area input).
        * Programming (Optional, lets the user configure the automatic creation of the transaction given a time interval, which can be hourly, daily, weekly, monthly and yearly).

    * **Toggle favorite:** Allows the user to mark or unmark, appropriately, an account as favorite.
    * **Edit account:** Takes the user to the account creation form, to edit the current account basic information. The following fields cannot be edited: Currency, Parent account and Default transfer account.
    * **Delete account:** Deletes de current account.

2. **Add a new account:** With this feature a new account can be created by providing the following account information:
   * Name (Required, text input).
   * Currency (Required, dropdown input).
   * Identification color (Optional, dropdown input).
   * Type (Required, dropdown input).
   * Description (Optional, text area input).
   * Is a reference account? (Optional, checkbox input).
   * Parent account (Disabled by default, dropdown input, apparently the creation feature must be accessed from another account to change this option).
   * Default transfer account (Disabled by default).
3. **Search for an account:** This feature allows a user to search for an account by its name, allowing to search with a substring of the actual name of the account. This feature works the same in each of the three different navigation tabs.
