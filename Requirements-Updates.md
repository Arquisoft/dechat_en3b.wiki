## Requirements update - Construction & Maintenance I [20/02/2019]

In today's theory class we started the topic of _Software Taxonomies_ by being introduced to software construction & maintenance. Let's talk about the things that concern our project the most.

#### Continuous integration
I guess you have already seen the badges under the name of the repository:
![imagen](https://user-images.githubusercontent.com/27410545/53112412-6a0d9e80-353f-11e9-899e-92c466bcc0ee.png)
The first of them is from a tool for testing the integration of the application. Every time a piece of code is changed, [Travis](https://travis-ci.org/Arquisoft/dechat_en3b) (or any other similar tool) will check that every component of the architecture is still doing their part of work. In case that it doesn't, the badge will change to a not very friendly color and we will have to fix whatever is causing that.
Just in case you are thinking about skipping this step, Labra has advised us that this is **compulsory in order to not fail the project**.

#### Code quality
The fourth badge of the repository refers to code quality and is marked by [Codacy](https://app.codacy.com/project/jelabra/dechat_en3b/dashboard). Good and clean code that follows the conventions will have a good score, while code with repeated lines and hard to work with will have a bad one. Our goal is that this badge has always an A or a B score. Because in case it is not like that, we are in trouble.

#### Testing
In the best case scenario our code should be test-driven, but Labra understands that it is a pretty hard task, so doing it that way is not compulsory. But yes, testing is. We have to be careful: between 60%-90% of our code should be tested, but we don't want to not be able to change things because of having problems with the tests. Deep tests should be developed only for things we are sure that are not going to change, but we have to check that everything works! This is going to be a balance task.

#### Other recomendations
* Branching is powerful and a neccessity, but be careful to not distance too much from the master branch. It can be a headache to merge if there is too much code, or even lose your work. Branches should be merged to the master periodically.
* User stories are part of acceptance testings. This is a good way of finding flaws not related to coding just by imagining the *average user* trying to use the app (and yes, average users don't have a computer science degree).
* Our documentation might need more work, but Labra has *encouraged* all groups to start developing code. Personally, I think that starting with the user interface is the safest bet.

## Requirements update - Construction & Maintenance II, Modularity I [27/02/2019]
In today's theory class we almost finished the first part of _Software Taxonomies_, _Construction & Maintenance_. But before we check what we should take into account for our project from this topic, there is something that came to my mind that I find important to write down.

#### Login for the app
Up to this point we have a prototype of what our users _actually_ use for talking to each other, but there is something even more basic that we can implement, a login. The interesting part is that it has to be suitable for two different user profiles:
* Technical users, which know what a POD is and have one.
* Non-technical users, which don't know how the app works in the inside but want to chat with their friends too.
There is further explanation in [this attachment](https://github.com/Arquisoft/dechat_en3b/issues/10)

#### C&M - Construction tools
* Pretty obvious, but, when coding we have to follow coding conventions. For those of us who are not familiar with them, there is a good resume of them for JavaScript [here](https://www.w3schools.com/js/js_conventions.asp). 
* In the documentation we have to define the conventions we choose from the possible there are (e.g. the structure of the modules). This is called "[architecturally evident code](http://www.codingthearchitecture.com/2014/06/01/an_architecturally_evident_coding_style.html)", if our code does not follow it **we are in trouble**. This refers too to being able to find certain parts of our code by references in the documentation (trazability). It is a possible request from Labra in the next checkpoint.
* For the configuration of the app and other storage we should use Turtle (e.g. in the Decentralized Chess, the chess movements are stored this way; also the SOLID accounts).
* All public methods **MUST BE COMMENTED WITH JAVADOC**. Then, an API guide of the app has to be generated with any of the possible tools for that job.
* For next checkpoint is expected to have tests implemented.
* In version control, there should not be any password or private token, as the repository is public and any person could take it and use it for God knows what. Instead, use references to those strings.
* Pretty obvious too, but **no magical numbers in the code**, use global variables instead.
* There should be a first stable release of the project **some days before** the second checkpoint.
* _.gitignore_ includes data that is removed from version control. This file should include _"node_modules"_ in it, as it is useless from the code point of view.

#### C&M - Dependency management
* Avoid installing locally libraries in the app, instead reference them on repositories for getting the most recent updates.
* While developing, less dependencies mean a better code. In particular, avoid circular dependencies.

## Requirements update - Modularity II, Runtime I [6/03/2019 & 13/03/2019]
In last week's theory class there was plenty of content but there were not many new "specifications" of our project. There is theory, technologies, concepts and other things that the members of the group should get familiar with in order to develop the project properly, but not many things explained and required by Labra that we cannot check in the slides. That's why I decided to include them in the next post (this one) rather than writing a sad 3-line issue. So, what do we have new here?

#### Modularity - Modular Decomposition
* There are plenty of rules and recommendations to follow while coding: SOLID (not SOcial LInked Data ones) principles, cohesion, coupling... All of these should clear in order to write better code. 
* As an aclaration of a point from #8, our public methods **must** have documentation for making a sort of an API of the application. Nevertheless, please consider documenting the less clear private methods. Otherwise, as we are 5 different people, working with each other's code will probably be Hell on Earth.

#### Modularity - Modularity Styles
* Labra commented three different styles (Layers, Aspect Oriented and Domain Based), but he made special emphasis in Hexagonal Style (aka "Clean Architecture"), a Aspect Oriented one. 
* Labra referenced [this article](https://medium.com/@thegiraffeclub/angular-clean-architecture-approach-fcfe32e983a5) regarding Clean Architecture in Angular. Is specially interesting to take it into account because is usefull in terms of testability. 
* Regarding testing, as we talked last week, a swarm of fake/mock PODs will be a neccessity. We considered this in last week's meeting, but I would like to make it even more interesting: why not making our very own POD server? It will be just for testing purposes and only opened locally from time to time, but I think it is something to take into account. I will ask Labra in our next meeting about it and explain further if able, but for the time being we can take a look at [this Solid post](https://solid.inrupt.com/docs/installing-running-nss).
* A data model and a domain model has to be made for our application. There is a schema in slide 71 of [this presentation](https://arquisoft.github.io/slides/course1819/EN.ASW.TE06_Modularity.pdf), but I think we need to see some examples of investigate more for having it more clear, to be honest.
* Working with Angular is almost a blessing, but we are depending too much on this framework. Labra expects our core to be separate from their modules so we can, for example, run our app from the command line.
* And to end this part, two interesting concepts to include in our glossary: Ubiquitous Language & Screaming Architecture.

#### Runtime - Data Flow, Job Organization, Interactive Systems
* This section was pretty dense. There is a lot of information, but I'm not sure which will be relevant for the project and which not. It will be useful to have it in mind, though.

#### Final notes - Same data, different apps
* This is something that we have to handle properly, as it is the foundations of the whole project. Currently we are not putting enough attention in it (we are barely making the application work...), but we should be aware of that.
* Turtle manages RDF through _.schema_ properties. These, unlike working with plane _.json_, allow to get us the behaviour we want. There may be different options but in case of needing assistance Labra has informed us that he's an expert on this tool, so I think it's the best option.
* Tim Berners-Lee has already make [a version of a decentralized chat](https://github.com/solid/chat-pane). As a new field lacking references and standards, following the POD folder structure that he made is probably the way to go.