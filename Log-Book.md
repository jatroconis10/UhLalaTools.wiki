# Week 1
During this week we focused in defining the applications that we will analyze and test during the semester. In the class we identified that we all had picked Habitica and GnuCash as the mobile applications to analyze, so we had to define only the web application. We considered the following applications as options:
* [Tell Form 2.0](https://github.com/tellform/tellform)
* [Ghost](https://github.com/TryGhost/Ghost)

We decided to go with Ghost, given that it was written in JavaScript, a language in which all members of the group have experience.

Having the applications to analyze, we assigned a member to each one to perform the expected exploratory tests. [Carlos Agudelo explored GnuCash](https://github.com/jatroconis10/UhLalaTools/wiki/GnuCash:-Test-Strategy), [Javier Troconis explored Ghost](https://github.com/jatroconis10/UhLalaTools/wiki/Ghost:-Test-Strategy-S1) and [Jose Silva explored Habitica](https://github.com/jatroconis10/UhLalaTools/wiki/Habitica:-Test-strategy). We defined some guidelines to the testing strategy to apply to these applications and executed the respective tests.

We had way too may doubts to define a concrete architecture to our project application. We knew that we had to develop a tool to automate tests, but we didn’t know anything about the functional requirements. We didn’t really know about the expected non-functional requirements, but we decided to start the design of our architecture by guessing which quality attributes we will prioritize in our tool.

We also decided that the language in which we will code our tool will be JavaScript, since is a language in which, as we expressed before, we all have some experience. We also decided to have a multi-layered architecture, to separate the concerns of processing the business logic and rendering the GUI.
# Week 2
We struggled for the majority of the week with the End-to-End Testing Workshop. We also used a little bit of time to polish the exploratory tests of the three applications picked.
