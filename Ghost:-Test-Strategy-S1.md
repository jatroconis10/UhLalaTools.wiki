# App Description
Ghost is an open source publishing platform that allows publishers to manage their own web sites in a simple way. it is designed to be simple to use and can be hosted in private servers or also as [cloud service](https://ghost.org/). 

The platform allows users to manage pages and posts (including content, styles through themes, and more) through an admin client which allows to immediately publish this changes on the publicly available site.

## Architecture Overview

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

# Context for Test Execution

We are a team of 3 we will be testing 3 other apps. With this in mind, we can dedicate roughly 4-5 hours per week to each one. For now, the tests will be run on a local environment so no additional costs will need to be made for infrastructure. In this sprint no budget will be allocated for now. 

# Objectives

Our main concern with the testing process will be in finding defects rather than focus on coverage; we want to find problems on functionalities or unexpected behavior (coverage metrics hard to compute) . In order to do this functional tests will be the focus during this sprint and they will be initially exploratory.

# Functionalities

* Admin Client
    * Verify that actions need the corresponding permissions
    * That the changes in the editor are saved correctly in the posts/pages page
    * That the changes in settings are reflected correctly in the 
* Blog
    * The content displays correctly
    * There is a correct mapping in the posts to the content of the pages
    * Posts are correctly associated with their tags.

# Types of Testing 

For both the Admin Client and the Blog, integration and system testing can be done. We can have a top down or feature based approach because the system is already available. For now we'll start with blackbox testing focusing on the features mentioned before (Headless and E2E are examples of blackbox testing). Using tools of random testing we can now run multiple random tests in order to find out potential errors; we can run multiple of these and increase our chances of finding defects (which weren't found with the previous tests done). In this case we aren't targeting a single functionality, but general resilience.

# Preliminary Testing Done

1. The first tests that were done were related to the editing and publishing permissions given specific user roles. At we found a problem when creating users, where the user couldn't log in successfully (after a fresh install we couldn't reproduce the issue). After the initial problem, each role seemed to have the corresponding restrictions restrictions; contributors couldn't publish posts but only make them, authors could create and publish their own posts, and the editors could create, publish and edit all available posts or pages.

2. Some mock posts were made in order to test the different varieties of content available in the editor. Images, markdown, html were tested with simple inputs (simple title elements and lists). 

Further exploratory tests to be made involve the changes in the settings section and verifying the behavior for different pages with different urls, and checking the behavior of the tags