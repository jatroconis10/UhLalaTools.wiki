# App Descriptions

## Ghost

Ghost is an open source publishing platform that allows publishers to manage their own web sites in a simple way. it is designed to be simple to use and can be hosted in private servers or also as [cloud service](https://ghost.org/). 

The platform allows users to manage pages and posts (including content, styles through themes, and more) through an admin client which allows to immediately publish this changes on the publicly available site.

### Architecture Overview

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