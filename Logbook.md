Here is a logbook to document the project's development task to task

## Log #2. Testing and CI
It's been some time since last log. I've been taking courses about unit testing in C#, TDD and reading Unity's documentation on testing. I think I'm about ready to include unit testing in this project. I won't start up with TDD because I first want to get accustomed with writing tests. I might switch to TDD a bit later in the development.

So I have setup the project with an assembly to test editor code and another one to test player code. I've just created a simple quite empty source file for each just to test running tests from Unity and everything is working. So that's done.

I've went on to setup Jenkins for the project. After some tests, It's now running succesfully, running a check every 5 minutes on the develop branch, builds, archive in a zip and transfers the artifact over to my web server. I went back to the configuration to add a step to run unit tests before the build. The result files are read by a post build task and now Jenkins is all set to export builds to my web server and display test results !

Now that the initial tools are all set up, I'm ready to start the project itself. I'll start off by setting the main camera with a world representation, implementing navigation in the world and adding cities representation.

## Log #1. Project setup
A few days back, I came to the idea of this project and took notes about it in a google keep note. First a few sentences and then followed a quite raw list of the features I was thinking of.

I have now setup a [Trello](https://trello.com/b/sF8vk0gT/jeu-gestion-simulation)(fr) board with organisational cards first to prep the project correctly and anticipate some methodologies, like with testing and documenting. I then went on to create all the user stories I could think of to get to an MVP. It has been an iterative process where I sometimes dispatched a US in two or added more stories to be more iterative. I then went on to organise the board with enough list to have the US in the backlog, a list for cards that are going to be started soon, 3 lists for production (GD, graph and dev) and 2 for finished and tested tasks.

The next step was then to start working on those organisational cards by finding a working project name, creating the repository hosted here on github and plan the documentation. Both documentation in the code base and additionnal documentation on this wiki.

I finished this session of setup by creating the Unity project and setting it as the starting point of the codebase.

The next steps will be to document myself on testing in Unity and what approach I'll take. Then setup a jenkins project for the CI and were to store the builds. Once all that is done, it's going to be time to start coding the game.