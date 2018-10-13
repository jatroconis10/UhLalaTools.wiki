# App Descriptions

## Ghost

Ghost is an open source publishing platform that allows publishers to manage their own web sites in a simple way. it is designed to be simple to use and can be hosted in private servers or also as [cloud service](https://ghost.org/). 

The platform allows users to manage pages and posts (including content, styles through themes, and more) through an admin client which allows to immediately publish this changes on the publicly available site.

### Architecture

Ghost has a multi-tiered architecture. Everything is powered through a server which holds the application data and exposes a restful web API that uses JSON. The blog, posts and sites use server side rendering to serve the pages according to the installed theme. The admin client works as a separate ember.js application which connects to the API through HTTP. The following diagram shows a simple diagram of the architecture (Based on the one given by Ghost):

```
+-----------------------------------------------------------+
|                                                           |
|   +---------------------------------------------------+   |
|   |                                                   |   |
|   |                   JSON DATA API                   |   |
|   |                                                   |   |
|   +---------------------------------------------------+   |
|                   ^                    ^                  |
+-------------------|-------------+      |                  |
                    |             |      |                  |
               HTTP |             |      | require()        |
                    |             |      |                  |
+-------------------|------+      |      |                  |
|                   |      |      |      |                  |
|         Client    |      |      |      |                  |
|                   v      |      |      v                  |
|   +-----------------+    |      |    +----------------+   |
|   |                 |    |      |    |                |   |
|   |   Admin Panel   |    |      |    |      Blog      |   |
|   |   (Ember.js)    |    |      |    |     (theme)    |   |
|   |                 |    |      |    |                |   |
|   +-----------------+    |      |    +----------------+   |
|                          |      |                         |
+--------------------------+      +-------------------------+
```

The big box corresponds to ghost core, while the smaller one to the admin client. They work as separate apps, which run on the same server on development mode. The ghost api is composed on other submoules to provide the necessary functionality but everything is wrapped in the main server. The external users connect to the same server to access the blog and its posts.

## GnuCash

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

### Architecture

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

## Habitica

Habitica is an open source habit building program, which encourages people to live their life as an rpg game. By winning or losing experience with every daily activity (habit) they perfom, the users can customized their avatar as they level up with each successfull activiy.

### Architecture
The app has an ApiService which gets, updates and posts all the information related to the user's account and the user's avatar. To do this the project uses Flowable Rx, that implements the Reactive-streams pattern for each service. Furthermore the app has a verifier to check if the user has purchased the app or if he is a free user.

The app main class is developed on kotlin, and it's target SDK version is 28, which corresponds to Android Pie.

# Tool Architecture

The details of the tool can be found in the [Project Architecture](https://github.com/jatroconis10/UhLalaTools/wiki/Project-Architecture)

## Implemented Functionalities during Sprint

* Dockerization of browsers
* Integration with S3 to host source code and reports for web (Pending for mobile)
* Data generation based on user schemas
* Mutation testing web/mobile
* Added an additional level of abstraction to separate express routing from device management (Mobile)

# Test Strategy

## GnuCash Android 

Person wise we couldn't dedicate enough time to make exploratory tests and we had problems with the available computing power to fully test it with all generated mutants. This sprint we didn't use any additional infrastructure, which after the sprint we realize that it would have been useful to have  additional machines to run the tests. For future sprints we might need to depend on cloud infrastructure to effectively run tests. The fact that the workshop used this app helped us run tests while we were working on the other activities. This sprint the tests were focused on the mutation aspect.

## Results
We ran 20 mutants which is what we had time to run on our local machines but all of them were killed by the existing test suite. In the workshop we also ran the monkey on the mutated sources and we didn't manage to kill it, but because the monkey if failure oriented maybe the changes weren't enough to trigger a crash and the app had other safeguards in place. This would explain why some null intents weren't detected, the other explanation lies in the fact that the monkey didn't reach that point in the application (Maybe a ripper would have been enough to kill it)

# Docker experiment
## Approach
Given that this was the first time any member of the team tried to use Docker, the first week we tried to inform ourselves about the purpose and case uses of Docker and containers as a technology. After identifying that the purpose of Dockers and containers was to isolate the execution context of an application, we decided to use them to run the test suites that were defined in our application.

As a proof of concept, we tried to isolate the context execution of our E2E tests. To do this, we defined that when a user asked for the execution of his E2E tests, we would have to launch a new Docker that was responsible for this execution. The Docker needed the required libraries for a webdriver.io test execution, so we used the Node image for Docker and installed the required dependencies with npm. When the Docker was launched, it needed to know which application it would have to test, so in the launch we passed the application id to the Docker. After launched, the Docker would go to an Amazon S3 Bucket to download the tests to execute, and after copying the test it would have to execute the tests with webdriver.io and the corresponding configuration.

The Docker would also be tasked with saving the report of the execution to the S3 Bucket, and it would have to report as well the execution to our API server so the corresponding entities would be updated with the execution.

The following diagram represents the sequence of events and calls to a test execution requested by the user in our Docker architecture.

![Sequence](https://i.imgur.com/LAy90Q5.png)