# Brief Summary
As a rough draft our tool will have a representational layer and a logic layer behind it that powers the different testing methods. The presentational layer will allow the user to control what tests to make and receive necessary inputs for such tests. The logic layer will be the one to tell what inputs will be necessary and process the requests.

# Presentational Layer
This layer is in charge of showing a usable interface to the user in order to control which tests are being made and what information is passed to them. This means the main responsibilities that this layer addresses are:
* Showing the user the available testing options
* Interacting with the available testing options 
* Allow input to be passed to the testing options

The output of the tests is still to be decided.

# Logic Layer
For this layer we opted for a module based approach. We don't know before hand the exact specification for each testing module; because we are not sure what will be the required inputs and outputs, flexibility to add more modules is necessary. Each module will need to define the inputs it needs and the outputs it produces and pass them to the presentational layer. Each module will correspond to a different test type.

# Technologies to be used
For now we have decided to use javascript for the presentational layer because the team has experience using it (in particular angular). The technologies for the logic layer are still undecided, we need more information to take the decision of what sort of requirements this layer has. 