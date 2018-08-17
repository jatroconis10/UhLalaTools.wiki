# Brief Summary
As a rough draft, our tool will have a presentation layer and a logic layer behind it, that powers the different testing methods and types that the tool will support. The presentation layer will allow the user to control what tests to make, give the necessary inputs for such tests and receive a representation of the test or the report of its results. The logic layer will be the one to tell which inputs will be necessary and it will also process the requests.

# Presentation Layer
This layer is in charge of showing a usable interface to the user, in order to control which tests are being made and what information is passed to them. This means the main responsibilities that this layer are:
* Showing the user the available testing options.
* Interacting with the available testing options.
* Allow inputs to be passed to the testing options.
* Show the output of the test, which will perhaps be the corresponding test script or the results.

The output of the tests is still to be decided.

# Logic Layer
For this layer we opted for a module based approach. We don't know before hand the exact specification for each testing module; because we are not sure what will be the required inputs and outputs, flexibility to add more modules is necessary. Each module will need to define the inputs it needs and the outputs it produces and pass them to the presentation layer. Each module will correspond to a different test type, which perhaps will also expose different submodules.

# Technologies to be used
For now we have decided to use JavaScript for the presentation layer. This is because the team has experience using it (in particular the framework Angular.io). The technologies for the logic layer are still to be decided, given that we need more information to take the decision of what sort of requirements this layer has.