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


