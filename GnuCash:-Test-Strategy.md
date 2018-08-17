# GnuCash, Exploratory tests
## Description
From the official GitHub repository of the [GnuCash Android](https://github.com/codinguser/gnucash-android) application, we can see that this software is described the following way:
> GnuCash Android is a companion expense-tracker application for GnuCash (desktop) designed for Android. It allows you to record transactions on-the-go and later import the data into GnuCash for the desktop.

## Exploratory tests
The exploratory started by looking at every navigation tab available in the application. In each one of the navigation tabs, the application was explored with the goal of identifying the different features exposed in the respective navigation tab. We will now list the navigation tabs explored and the features found in them:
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
    * **Edit account:** Takes the user to the account creation form, to edit the current account basic information. The following fields can not be edited: Currency, Parent account and Default transfer account.
    * **Delete account:**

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
