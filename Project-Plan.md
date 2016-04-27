# Project Plan

## Sprint

● Sprints are paced at one­week intervals, starting and ending on Wednesday.

● Each Friday we will meet with our client to discuss the progress of the sprint that had 

ended on the previous Wednesday and to garner feedback for the direction of the 

current sprint.

● Cards for each sprint will be created on Trello and the respective tasks for each sprint 

will be added to their respective cards.

● Mocha testing framework will allow us to do constant testing and regression testing to 

assure the quality of our code and application.

● Working versions after each sprint will be needed unless otherwise stated. Depending 

on the stories and tasks we complete, some stories could require additional time and 

therefore not need a system­wide deliverable after each sprint.

## Task Planning

● Tasks for the next iteration are selected every Monday night.

● When planning the next sprint, our team looks at our list of required features to 

determine which features are feasible within the next sprint. Once we have a list of 

possible features, we determine which ones are the next logical progressions from our 

current progress. From there we select tasks based on which ones are of the highest 

priority and our estimations for the amount of time the tasks will take to complete.

● In order to mitigate the high amount of risk in our project, the most high­risk features are 

given priority when drafting the tasks for the next iteration.

● On Wednesday our advisor, Dr. Hewner, is consulted regarding our plans for next sprint. 

Following this meeting, our client is contacted to discuss the sprint’s task list.

## Team Communication

● Communication within members on the team will occur primarily through GroupMe.

● Communication between the client and our team members will occur primarily through 

email with skype sessions every Friday.

● Project files are stored in a saved folder in Google Drive.

● Project status will be viewable on Trello.

● Daily standups will occur 7 pm at the East Apartments to discuss progress, blocking, and 

solutions.

## Risks

1. Components do not work together, such as DASH not working with a meteor.js webapp 

or another two components having compatibility flaws. This is a large risk and to mitigate 

it we will look into previous projects accomplishing the same tasks as well as provide a 

lot of upfront research to look into possible pitfalls. We will also design the system to 

easily be able to swap out components if we do encounter such a bug, thereby 

mitigating the actual impact and it should require only a couple of weeks to switch over 

to a working solution.

2. Video is lagging or can only produce poor quality resolution. This is a risk but does not 

completely stall production. To mitigate this we will ensure to run the software on a 

system similar to the one Scientia will use in production. We will also run automated 

tests as well as profile performance any time new production code is pushed to know 

when/if the quality ever dropped below par and be able to quickly identify the problem 

area.

3. Scalability. This is a low risk as the initial design will only encompass one server and 

many clients. However the system will be designed in a scalable way such that if the 

scope of the project were to change, than we can add more servers and it will still be 

able to function properly. That being said, the inability to scale must be mitigated by 

good design and looking ahead. We will do this by reviewing design, and looking at class 

diagrams for any large component that will be added to the system. If the scope of the 

project does change and the project is not scalable in its current design, we will need to 

spend a sprint refactoring the code in a more manageable way.

## Configuration Management Plan

Managing new production code pushes is a giant part of this project. If we are to run servers 

that produce video to thousands of clients, we will need to ensure that to restart the server we 

know all of the necessary steps to get it up and running smoothly. Any software downloaded 

onto the production server will be recorded onto an easy to follow step­by­step plan. We will use 

a google doc located in the current folder to maintain any changes to the production server in 

case of failure.

Github will be used for version control, and code­reviews by at least one peer will be necessary 

to ensure that only quality code is used. Everybody on the team will also be notified when any 

code is pushed to the production server, and any changes that were made. We will save these 

changes in another folder in our Google drive and keep an organized file of records for any and 

all changes. Automated tests will all be run before any code is pushed as well. 

## Overall completeness

Subsequent quarters will use the same project plan as this one. Depending on how often 

our client can meet we may change our sprints to a longer period of time or may modify which 

tools we use.

We will maintain a rundown for the sprint as well as record how many story points we 

accomplish each week to ensure that we are still on par for completing the project in the 

necessary amount of time. Every three sprints we will review our work from the past three 

sprints and reevaluate our planned tasks. As well as any problems we encounter we will need to 

review our current overall progress.