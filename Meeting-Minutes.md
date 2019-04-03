## Meeting 1
Topic: Beginning issues  
Date: 31/1/2019  
Participants: Nicolás Mencía, Juan Sánchez-Ocaña, David González, Jonás Martínez and Daniel Villanueva.  
Objectives: Decide the language(s) for the project, role assignments and computer setup.

* Instead of using git through console, we decided to use GitKraken.
* Using JavaScript has been highly recommended, and having a course this two "light" weeks for refreshing it too.
* Rotating roles for the minutes, documentation and software development have been considered.

Due to next week:

* Start learning / reviewing how to use JavaScript (e.g. through a CodeAcademy course)
* Setup Git and software development IDEs in each one's computer.
* Juan will write the minute for the next meeting.

## Meeting 2
Topic: Documentation  
Date: 7/2/2019  
Participants: Nicolás Mencía, Juan Sánchez-Ocaña, David González, Jonás Martínez and Daniel Villanueva.  
Objectives: Assign documentation files 1-4. Discuss Arc_42 syntax.

* All programmers should do the SOLID tutorial (https://solid.inrupt.com/docs/app-on-your-lunch-break)
* The project will be developed in JavaScript. Each programmer will be in charge of the documentation of their own code.
* The general documentation will be divided. Discuss who's in charge of organizing the docs.
* Write documentation using AsciiDoc.
* Current best option or the data storage is JSON. Review.

Due to next week:

* Introduction and goals (intro and requirements): @uo251480
* Introduction and goals (quality and stakeholders): @UO258418
* Architecture constraints: @UO252376
* System scope and context: @nicomencia
* Solution Strategy: @danivilla9

This documents should be updated with the new concrete knowledge gained during the course.
@uo251480 will be in charge of the next meeting minute.

## Meeting 3
Topic: Structure of our app.  
Date: 14/2/2019  
Participants: Nicolás Mencía, Juan Sánchez-Ocaña, David González, Jonás Martínez and Daniel Villanueva.  
Objectives: Discuss about how to implement the solution.

* Every member should get familiar with RDF's syntax.
* Create a [prototype of a possible starter architecture.](https://github.com/Arquisoft/dechat_en3b/issues/4)
* Look for structures to store the data on the PODs.

Due to next week:

* @UO252376 is going to make the first prototype of the application interface.
* Discuss some behavior of our chat (what will happen when the PODs are turned of, when one of them is removed...)
* Continue with the documentation. (At least) The four documentation's topics should be fully covered up to this point.
* Make a skeleton of our app to discuss it next week.

@nicomencia will be in charge of the next meeting minute.

## Meeting 4
Topic: Structure of our app.  
Date: 21/2/2019  
Participants: Nicolás Mencía, Juan Sánchez-Ocaña, David González, Jonás Martínez and Daniel Villanueva.  
Objectives: 

* Fix and create the index.html with all the documentation.
* Add user HTML interface prototype 

Due to next week:

* Change/simplify some parts of the documentation and clean it
* Install maven and learn how to generate the documentation in HTML
* Generate a script in order to do an automatic documentation generation
* Part 5 'Design decisions' make the documentation

@UO258418  will be in charge of the next meeting minute.

## Meeting 5
Topic: Change project from maven to npm (node.js)  
Date: 28/2/19  
Participants: Daniel Villanueva, Juan Sánchez-Ocaña and Jonás Martínez  
Objectives:
* Change the project structure to work with node.js
* Try the solid-auth-client module

Due to next week:
* Design the login window
* Create some tests
* Study RTC technology to get confortable with it

@danivilla9 will be in charge of the next meeting minute 

## Meeting 6
Topic: Work in the login and setup for sending messages  
Date: 7/3/19  
Participants: Nicolás Mencía, Juan Sánchez-Ocaña, David González, Jonás Martínez and Daniel Villanueva.  
Objectives:
* Figure out what to do with the original package.json from the project and the one from Angular [x]
* Synchronize project with coverall: Upload main project to Github
* Adapt chat interface to angular (html and css)
* Configure travis.yml for additional testing features
* Get PODs for testing
* Develop methods to modify the interface items
* Continue the documentation: build it and fix it if necessary

Due to next week:

@UO252376 will be in charge of the next meeting minute

## Meeting 7
Topic: Second Checkpoint  
Date: 14/3/19  
Participants: Nicolás Mencía, Juan Sánchez-Ocaña, Jonás Martínez and Daniel Villanueva.  
Objectives:
* Fix the setup of the project (currently the build does not work)
* Consider developing the project without Angular
* Finish the main functionality required

Due to next week:
* Justify why we are using Angular in the documentation: Risks (learning a new technology, learning testing frameworks) and Advantages
* Start Behaviour Driven Development (BDD) and User Stories, which together form Acceptance Tests
* Deploy the final application in /docs/...html.
* Move documentation to /docs/docs (including index)
* Update the dependencies of the project with npm update
* Delete npm tests, as the testing in Angular is done with Karma
* The prototype for the next point MUST work, and their functionality has to be improved

## Meeting 8
Topic: Acceptance Tests
Date: 21/3/19  
Participants: Nicolás Mencía, Juan Sánchez-Ocaña, Jonás Martínez, David González and Daniel Villanueva.  
Objectives:
* Learn about what are acceptance tests and how to use them
* Get used to the tools for working with it: Cucumber, Selenium, Gherkin...
* Consider Trello for task organization

Due to next week:
* Make the base of the acceptance test in a different branch
* Work in user stories and browser automation

## Meeting 9
Topic: GitHub pages & Deployment
Date: 28/3/19  
Participants: Nicolás Mencía, Juan Sánchez-Ocaña, Jonás Martínez, David González and Daniel Villanueva.  
Objectives:
* Get introduced to the topic of the session
* Setup of the project for next week's checkpoint

Due to next week:
* Have a working prototype with acceptance tests

## Meeting 10
Topic: 2nd checkpoint preparations
Date: 2/4/19
Participants: Nicolás Mencía, Juan Sánchez-Ocaña, Jonás Martínez and Daniel Villanueva.  
Objectives:
* Finish RDF model for writing and reading from PODs
* Finish services and methods for the chat
