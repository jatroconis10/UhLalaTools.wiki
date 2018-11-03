# Summary
As a rough draft, our tool will have a presentation layer and a logic layer behind it, that powers the different testing methods and types that the tool will support. The presentation layer will allow the user to control what tests to make, give the necessary inputs for such tests and receive a representation of the test or the report of its results. The logic layer will be the one to tell which inputs will be necessary and it will also process the requests (run tests or generate scripts).

# Quality Attributes
Right now, the team will focus on few quality attributes, which will guide part of the design of the architecture. Those quality attributes are:
* Modifiability: Given that the project will have to support different testing methods and type, and the fact that the time given to develop the tool is incredibly short, we will try to give priority to this quality attribute.
* Interoperability: The developed software must be constructed in a way that facilitates its operation with a variety of tools in different technologies, given that it must work with both web and mobile applications.
* Performance: Of all the different quality attributes related to the systems runtime capabilities, including scalability, flexibility, availability and such, performance is perhaps the most important one. We know that tests generation and execution can be a long and computing demanding process, so the system's performance will be of great importance.

# Components View

![arquitectura-pruebas-automaticas](https://user-images.githubusercontent.com/20799451/45580617-e1d0f200-b858-11e8-85ef-fd3a964f7761.png)

# Presentation Layer
This layer is in charge of showing a usable interface to the user, in order to control which tests are being made and what information is passed to them. This means the main responsibilities of this layer are:
* Showing the user the available testing options.
* Interacting with the available testing options.
* Allow inputs to be passed to the testing options.
* Show the output of the test, which will perhaps be the corresponding test script or the results.

This layer is developed with Angular. Currently, the presentation layer has the following components:
* ApplicationComponent: This component renders the detail of an application, including all its different kinds of tests.
* ApplicationsComponent: This component displays all applications registered on our tool, and gives the user the option to go to the detail of one application.
* EndToEndTestComponent: This component shows the detail of an End to End test associated to one application.
* EndToEndTestFormComponent: This component is the End to End test form. It was created as a different component to allow more complex form creation and validation without significally increasing the complexity of an existing component.

It is worth nothing as well that the following providers (services) are available to all components in the front-end:
* ApplicationService: This service acts as a bridge between the front-end and the back-end in all the API methods concerning the applications registered in our tool.
* EndToEndTestService: This service acts as a bridge between the front-end and the back-end in all the API methods concerning the end to end tests registered in our tool.
* ErrorHandlingService: This service provides error handling capabilities to the other services and components in the application.
* MessageService: This service provides to the other services and components in the front-end the capability of rendering pretty messages using sweetalert2.
# Logic Layer
For this layer we opted for a module-based approach. We don't know beforehand the exact specification for each testing module; because we are not sure what will be the required inputs and outputs, flexibility to add more modules is necessary. Each module will need to define the inputs it needs and the outputs it produces and pass them to the presentation layer. Each module will correspond to a different test type, which perhaps will also expose different submodules. For now the existing modules are the following:

* Application management: Performs the general management of the applications you want to test in your framework. You can create tests for each app. Random data generation also belongs to the general services provided by this module. Schema definition for data to use in tests and the ability to save the data in persisting files are the main points of this feature. 
* E2E testing: It allows to create and run E2E scripts in a simplified manner given a configuration. The report generated during the execution of the tests can also be retrieved. All E2E tests are owned by this module. 
* Random: This module allows you to run random tests and get the seeds of the tests that were unsuccessful. The random tests are run based on a configuration given by the user, this way the user can run multiple tests repeatedly and obtain the generated seed so he can reproduce the steps and find the errors in the app.
* BDD: This modules is responsible for defining bdd tests based on gherkins scenarios which builds upon a base of predefined steps with the option to translate these to condensed steps that are more meaningful for the business.

# Device Manager
This component serves as an abstarction layer over the emulator, sdkmanager and avdmanager tools provided by the android SDK. We managed to implement a more simple interface in order to launch different emulatorsbased on AVDs that the user could create from specific android APIs levels and device definitions. The main parts of the manager are the following:
* SDK: This component is responsible of managing the installation and listing of the available android images. We are using the x86 version of them that include the google APIs (it was the common one that had more support).
* AVD: This creates the avd to use with the emulator. You can get a list of available devices and also the existing avd definitions you can use.
* Emulator: Runs and stops the emulators based on a specific AVD. For now only one can be launched at a time but we test sequentially so for now it doesn't affect us.
* APKs : The apks need to be uploaded so tests can be run. This module handles the installed apks.
* Test:
    * Random: Runs monkey testing for a specific apk and package. You can also specify seed.
    * BDD: Using calabash and uploading the test folder we can run the specified calabash tests on the running emulator.
    * Mutant. Generates mutant based on a specific set of source files (It can use sent sources or get them from a specified git repo url (public for now)).

Both the mutant and bdd modules currently generate local reports which are exposed as a json object. Works still needs to be done on these to be more usefull for the devs. Monkey reports are pending but with the work done for BDD and Mutant it should be simple to add this one; the reporting generating is separated and each module can send a report in the format it consider more apt. 

# Technologies to be used
For now, we have decided to use JavaScript for the presentation layer. This is because the team has experience using it (in particular, the framework Angular.io). The technologies for the logic layer are still to be decided, given that we need more information to take the decision of what sort of requirements this layer has. For the logic layer, nodeJS was decided to be used. In order to keep the codebase unified in javascript and because the tools used for E2E and random tests were based on it too it made sense to take this decision. The logic layers persists in a MongoDB instance (for now local) which gives us flexibility to evolve the schemas as we keep adding components through the iterations.

In order to support the device manager, we leverage the native command line tools offered by the android SDK. This allows to use existing device definitions and manage for the whole machine the android system versions. Since calabash only supports tests when only one device is connected we limited the amount of emulator running concurrently to one.

To leverage existing APIs, we decided to use mockaroo to generate the random data. This tool integrates nicely with javascript and NodeJs (the main language we have used).

# Backend API Design
## Web Applications
|Method|Path|Filters|Description|
|------|----|-------|-----------|
|GET|/applications|type|Gets all the applications registered|
## E2E

|Method|Path|Filters|Description|
|------|----|-------|-----------|
|GET|/e2e-tests||Gets all the E2E tests|
|GET|/e2e-tests/:id|Get the E2E tests|