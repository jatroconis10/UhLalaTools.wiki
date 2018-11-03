# Week 1
During this week we focused in defining the applications that we will analyze and test during the semester. In the class we identified that we all had picked Habitica and GnuCash as the mobile applications to analyze, so we had to define only the web application. We considered the following applications as options:
* [Tell Form 2.0](https://github.com/tellform/tellform)
* [Ghost](https://github.com/TryGhost/Ghost)

We decided to go with Ghost, given that it was written in JavaScript, a language in which all members of the group have experience.

Having the applications to analyze, we assigned a member to each one to perform the expected exploratory tests. [Carlos Agudelo explored GnuCash](https://github.com/jatroconis10/UhLalaTools/wiki/GnuCash:-Test-Strategy), [Javier Troconis explored Ghost](https://github.com/jatroconis10/UhLalaTools/wiki/Ghost:-Test-Strategy-S1) and [Jose Silva explored Habitica](https://github.com/jatroconis10/UhLalaTools/wiki/Habitica:-Test-strategy). We defined some guidelines to the testing strategy to apply to these applications and executed the respective tests.

We had way too may doubts to define a concrete architecture to our project application. We knew that we had to develop a tool to automate tests, but we didn’t know anything about the functional requirements. We didn’t really know about the expected non-functional requirements, but we decided to start the design of our architecture by guessing which quality attributes we will prioritize in our tool.

We also decided that the language in which we will code our tool will be JavaScript, since is a language in which, as we expressed before, we all have some experience. We also decided to have a multi-layered architecture, to separate the concerns of processing the business logic and rendering the GUI.
# Week 2
We struggled for the majority of the week with the End-to-End Testing Workshop. We also used a little bit of time to polish the exploratory tests of the three applications picked. But finally, we decided to work on the project, despite having yet a lot of doubts about the desired functionality of the tool.

Given that we only had studied about End-to-End tests, we tried to think of a way to automate these kinds of tests. After analyzing the different tools used in the workshop (Cypress, Protractor, Webdriver.io and Nightwatch) we identified that all these tools functioned in a similar way: Identify HTML elements by some mean in a given web page, interact with them in a sequential way and make assertions about the state of the web page after or during the interaction.

Then, we agreed that the first functionality of our tool would be to automate the creation of End-to-End test after receiving some information from the user. Given that we had to pick some E2E tool as the backbone of our tool we analyzed the different possibilities:
* Cypress: It was our favorite tool, unfortunately given that it is its own standalone application, we believe that trying to integrate with it would be a challenge not worth the effort.
* Protractor: This was probably our second favorite tool. The problem was that it only works with Angular applications, and the web application that we chose is not one.
* Webdriver.io: Not our favorite, but nevertheless we decided to go with this one.
* Nightwatch: The syntaxis was so different and annoying to use that we discarded this option.

We imagined a web application in which a user can go in, register an application and generate different kinds of tests for it, beginning with E2E tests. Then we worked in the different parts of our web app. Carlos Agudelo developed the front end using Angular.io, José Silva developed REST services to handle the request of tests generation, while Javier Troconis worked on how to translate the user input to the syntaxis used by Webdriver.io.

There were doubts about what would be the output of our tool. We thought that we could execute the tests in a remote server and return the report to the user, but we identified a few problems with this approach:
* It doesn't let the user run tests against a web application running on its own machine.
* It would consume the few machine resources that we have available.
* It would probably be hard as F.

Consequently, we decided that for now the output of our tool would be a Webdriver.io script that the user can execute to get its own results.

In order to get the services up, quickly we opted for using mongoose and mongoDB to hold the test information exposed in the API. This way we could easily access it for future use. The first module to be added was the e2e which essentially has methods to transform the test saved into an executable webdriver script.

# Week 3
This week we defined more relevant elements of the architecture. Particulary, we defined that to model the different kinds of tests that would be created to an application in our tool we would follow the principle of composition over inheritance. This means that we would define a Test model, that initially has just an id, a reference to the application under test to which it belongs, a name and a description, and when we would like to create a more specialized kind of test, like E2E test we would use composition (a reference to a Test instead of inheriting from Test). This forced us to make a redesign of our API, since we had only considered a single Test model with a type attribute, which wouldn't have been feasible.

Unfortunately we believe that we are spending way too much time in making the web application attractive from an aesthethic view point, or at least making it more usable. We should sacrifice this time in order to make more functionalities.

The execution of the tests during the workshop took us more time than expected, the workshop was old and didn't work using the most recent versions of the tool. We had to make modifications on our own to fix the issues; this reduced the time available for other project related tasks. It was because of this didn't add as many functionalities  to the back end.

For the back-end the biggest challenge was integrating the test runners so they could run on command. While webdriver has a standalone service it meant reworking completely the script generation. so we opted for an command line tool. This meant we had to run commands of the terminal inside node and thanks to the child process library (wrapped around shelljs npm module) we achieved this. After understanding the base directory from which the commands ran we managed to run specific scripts using a specific configurations (for each test project). Using an html reporter it wasn't hard to show the user the info from running the test

# Week 4

This week the random testing workshop was more straightforward than the previous ones. While some version issues were experienced, they were more easily solved. The biggest concern during this week was how we could effectively configure random testing parameters for our tool. This and how to run on emulators efficiently (during the workshop we realized emulators sometimes failed with issues not related to the app) have been the biggest questions we've had during the micro sprint.

Considering the challenges related to the performance of the mobile emulators, we have decided to delay the implementation of this aspect in the project. We have thought of trying to use some sort of device farm; this would allow us to have actual devices which would avoid performance issues that we found related to the emulators.

During this week we also tried to implement some parts of our tool that we didn't have enough time to do during the first sprint. Specifically, we integrated the back end service that generates scripts for the End to End tests of an application, and the front end. We left in the app a way in which the user can download the test script from each e2e test.

We also had some advances in the execution and reporting of e2e tests from the front-end, but we did not have enough time to finish this task.

# Week 5
The cucumber webdriver part of the workshop wasn't hard, but the calabash part had many issues. In particular related to the ruby gems versions and the fact that it wasn't compatible with some versions of android (found when trying to run on the emulator on android 8); this made us valuable time trying to figure out the errors because the logs weren't particularly usefull. Hopefully this makes our job easier when we implement the bdd part for mobile.

We have a temporal solution for the "device farm", using devices connected and giving those options back to the user can help build a test matrix based on the test devices of the user. Until we can throw emulators and run the tests without performance issues. For BDD it was possible to use the emulator instead so this gives us hopes to find a better solution in the case of random testing.

We also were able to fully integrate the back end functionalities implemented for End to End testing during the first sprint with the Front end of our application. We gave to the user the option to access an application, see the list of its End to End tests and send them to execute. The execution was an asynchronous operation which waited to the execution to finish its job. Once the tests were executed, the response was given to the front end which then gives the user the option to access and watch the reports of the tests.

# Week 6

The VRT workshop was quite interesting; in particular, resemblejs is quite a powerful tool. The first parts and the development of the automation tool went smoothly; the tool showed us one way of comparing different states of the initially developed site. One of the things we notices is that cypress wasn't one of the best alternatives, it's quite heavy and maybe a more lightweight solution might be preferred in the future. Even though these steps went smoothly, the heroku deployment was very painful. We had to use a deprecated stack because the normal one lacks the necessary libraries to execute cypress; besides, using a composite build stack to install the missing dependencies for launching electron. This was a huge problem, someone else from the team used AWS without a problem.

The other big change that we did was the addition of the device manager to the tool. During it's development we found out that the documentation of the command line tools for the android SDK are a bit lacking. There is no specific documentation regarding the full options of many commands in particular the avdmanager; how and where are device definitions stored wasn't clear from the documentation and it required manually checking many folders to find this. The xml that is used for device definitions has a format that we didn't manage to find documentation for; we experimented with screen sizes and diagonals and managed to create different devices. Luckily we managed to include the default devices included in the sdk.

Unfortunately we didn't manage to get the front-end to a state in which it can connect and call all the new services exposed in the new services regarding random testing and BDD in web and mobile applications. For now, to use these services one can use Postman as an option and the server must be run locally to get access to the otputs.

# Week 7

This week we used the workshop to familiarize ourselves with the random data generation for tests. Thanks to mockaroo npm module the data generation wasn't problematic, the biggest concern was how to wrap mockaroo into our project. During the investigation for the workshop we realized how flexible the data generation was and we managed to take advantage of that to generate requests to create specific data schemas that allow the users to create data pools for the entities they need.

# Week 8

During this week we explored how to integrate Dockers with our project. We considered using Dockers to try to isolate the environment in which the tests in our application were executed. This way we could ensure to the user that the environment for the tests was always the same, and that way we would reduce the probability of having flaky tests.

Our first approach to Dockers was the following:
1. Create a Docker image with the correct node environment to run the tests.
2. Install the required libraries.
3. Copy the scripts of the tests to run inside the Docker in the container.
4. Execute the tests that were inside the container.

We then realized that this approach was not a very appropriate one, at least if we try to do it using the Dockerfile configuration. This was because copying the exact test suite required for one application was not easily possible with just one Dockerfile. We also realized that an option was to make that the docker execution asked to a service for the tests that it needed to execute, executed them and then saved the results using a service as well.

Given this new decision, we identified that each and every docker should know which suite of tests it would have to execute. This required passing arguments to the docker, and we decided to do it using the console environment variables at the moment of launching the docker.

Also, analyzing the entities in the backend of our project, we identified that a new entity, between our Application entity and our Test entity would be beneficial, since before when we executed tests it was all the tests associated with an application. We thought that it would be better to group different tests, so we introduced a new entity called TestSuite, that groups a set of Tests belonging to one Application. 

Although we didn't finish the automatic creation of the dockers, the creation and execution of the tests, we had great advances in those tasks. First we configured AWS S3 to share files between the backend and each docker. This is because we will need to go to a folder in S3 containing the tests to execute, download them in the bucket and execute them. We are missing only the synchronization of this task to execute the tests.

This week we also explored the option to change the architecture of our project radically to improve even further the modifiability of our code and our project in general, because it has been difficult to add new changes as the app gets new test types. During this exploration we tried to change our code from JavaScript to TypeScript.

MDroidPlus was a powerful tool for the generation of mutants, but it doesn't provide utilities for the test running. This created a lot of problems and, because of the lack of useful documentation by google, stopped us from creating a testing pipeline directly. Our initial approach was to use gradle to execute the tasks to create the APKs (normal and test) and then install them into the device and use the am instrumentator to run the tests. While we made some advances in this approach we still can't get a full test report on the created mutants and sometimes and it depends on the app if it works.

# Week 9

This sprint we managed to finish the integration of MDroidPLus with test running capabilities. We managed to use the existing avds to define a test matrix that generated the reports. One of the remaining challenges is the time it takes to execute the tests, while we offer the opportunity to check if the reports have been generated, if the process is still running it wouldn't be transparent to the user. While we managed to integrate with MDroidPlus we found out that we were generating the mutants incorrectly, we had to only mutate the sources folder not the project; this issue took us some time to figure out and we had to ideate a way to integrate in a programmatic the generated sources with a copy of the app to have a testing version to validate the mutants.

The other other part of this sprint involved integration with S3 in order to reduce the strain that we are placing in the machine at least in space. With this integration we might end up migrating to use cloud infraestructure to have more processing power which might handle better the text execution, which, as we already mentioned, is quite expensive in resources memory wise. An improvement to be made would to use connected physical devices to avoid the use of emulators, this would give us an increased flexibility and allow the user to reduce memory consumption.

# Week 11
Given that during this week we could not find any published workshop, we just worked in our tool making some tweaks here and there. More specifically we did some work exploring the migration of the tool to TypeScript, with a more modular and refined structure. To do this, we took note of the feedback and the brainstorm performed during class the previous saturday.

# Week 12
This week we first worked following the Chaos Monkey workshop. We had some problems here and there, as we didn't get the same results as expected from the workshop's guide. Now, when it comes to the tool we tried to think about a way to incorporate Chaos Engineering in our tool. We concluded that we should create the possibility of configuring the Chaos Monkey for an application registered in our tool.

Following our objective of incorporating chaos engineering, we introduced a new entity in our database called ChaosMonkeyConfiguration. The new entity had a relation to an existing application, since the ChaosMonkeyConfiguration belongs to an application. This entity had the configurations required to run the chaos monkeys. More specifically this entity had:
* The AWS credentials for the chaos monkey.
* The AWS region that the monkey would operate in.
* The Auto Scaling Group that the monkey would operate in.

With the new entity, we created a REST endpoint dedicated to the services associated with the new entity. The developed services were:

|Method|Endpoint|Description|
|------|--------|-----------|
|GET|/chaosMonkey/|Gets all the chaos monkey configurations registered in our application|
|GET|/chaosMonkey/:id|Gets the chaos monkey registered under the id given in the endpoint|
|PATCH|/chaosMonkey/:id/run|Runs the chaos monkey, given the configuration registered under the id given in the endpoint|
|POST|/chaosMonkey/|Creates a new chaos monkey configuration.|
|DELETE|/chaosMonkey/:id|Deletes the chaos monkey registered under the id given in the endpoint|

The service to run a chaos monkey deployed a Docker that contained the SimianArmy project of Netflix, using the configuration registered in the corresponding entity.

Additional work was done to improve the device manager before deploying it into an AWS instance. The parts of the device manager that needed the sources can now use nodegit to obtain the sources so these doesn't need to be sent as a zip but simply by sharing the repository URL; this way we can save space and add an additional level of decoupling and take advantage of the app developer resources. Because this instances will work remotely and in machines without display we opted for turning off the windows of the emulator; this also reduced the CPU strain on the local machine; this means that we observed a reduced amount of resources spent which should help costs and performance of the tests.

Also we tried to extract additional information from the test runs to create a more useful report for the user. On the case of the mutation we tried to cross reference the generated logs from the mutant creation with the results; we had some technical problems here based on the reading the file (related with formatting) but progress was made to improve the quality of that report. We started migrating to promises to take advantage of async/await syntax, this allows us to manage the generated console results and process it for better reports.

# Week 13

The device manager received an update to fully align it with the use of await/async. Reporting tools were added to the BDD tests and changes were made to adapt itself with the new code scheme to ease mantainability of the code. We abstracted the report making into its own module to separate the logic, because we found out the same methods could be taken advantage by the different test types; this implies that we can handle a unified structure for the reports generated per app and organized per test "type". 

The biggest improvement was one made to handle multiple emulators. This took a lot research time and created some technical difficulties; in particular related to the strategy for port assignment. The other challenge was testing this feature because of the high memory requirements that emulator have (though this forced us to limit the amount of concurrent devices that can be launched at a single moment in time).

During this week we also finished the first implementation of our Chaos Monkeys service. When we finished, the user could configure a chaos monkey for an application giving to it its AWS credentials, the AWS Region, and an email for notifications. After a chaos monkey configuration is created, the user can create an execution for the chaos monkey by consuming a service. When the service is consumed, our application uses a docker container that receives the configuration specified by the user and launches the SimianArmy project of Netflix, and this makes all the work of terminating instances when it's needed.