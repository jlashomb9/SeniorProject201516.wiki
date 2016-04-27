# Problem Statement for MPEG DASH Video Streaming

## High Level Problem Summary

Bandwidth can be a problem when streaming a live feed of video,  by using MPEG DASH we 

will be able to throttle the bandwidth to the needs of the user without losing any packets from 

the stream.  

## Summary Of the Primary Success Criteria

● User stories will be planned and approved by the client.

● A working prototype will be demonstrated to the client at the end of each sprint.

● Use cases will be based off the requirements.

## Scope

The MPEG DASH Video Streaming application will be used by Scientia LLC taking in a live 

video stream and depending on the bandwidth stream accordingly. We will be using MPEG 

DASH to help us separate the packet and ensure there is no dropped packets.  The application 

is supposed to be used to replace their existing video streaming software.  With that being said 

this will be a standalone application, and will not be put integrated into the Scientia current 

system.

## Features that are not in the scope of the project

● Transcribing metadata

● Integrating into Scientia’s system

● Deleting the oldest video to make room for more videos

Detailed Problem Statement

1.0 Function

Key Business Features

Feature No. Feature Name

1 Ability to watch video from web page

2 Ability to pause a running video while not losing any packets from the video 

3 Ability to resume a paused video.

4 Ability to skip to the live part of the video if not already viewing live video.

5 Ability to skip to the beginning of the video feed.

6 Ability to fast forward the video while keeping a live feed coming in.

7 Ability to rewind the video while keeping a live feed coming in.

8 Ability to adjust the volume in of the video.

9 Ability to record a clip of the video feed/archive

10 Ability to take a snapshot of the current frame you are viewing.

11 Ability for frame forward and reverse.

12 Ability to go into full screen to view the video.

13 Ability to use to split up the video stream into packets based on the bandwidth 

14 Ability to use multicast and gpac to stream a video from a video streaming 

20 Ability to show the user what part of the stream is held on the current system 

21 System should start recording video when connected to hardware

23 ­ The system shall provide management and configuration functions

* Management capabilities shall include:

­ * * Addition and removal of recorded video feeds

­ * * Configuration of output data feeds such as Cursor on Target (CoT)

­ * * Management of video archives: import of videos from local drive or removable media and deletion of existing video.

 * * Any settings shall persist through power cycling.

24 System should be able to know these features of the video:

1. Timestamp

2. Sensor Geo­location

3. Frame Center Geo­location

4. Mission Id

5. Platform Tail Number

6. Platform Designation

7. Image Source Sensor

22 Ability to export video data to an external device.

## Key enabling features

### Feature No.       ### Feature Name

15            Compatible with a Red Hat

16             Web browser with HTML5

## Key interfaces

### Feature No.    ### Feature Name

17                 Use the MPEG DASH library

18                Use multicast and gpac libraries to stream videos.

# 2.0 Form

## Key Attributes

### Performance and Capacity

● The application should adjust the video quality based on the bandwidth of 

the client.

● The system should stable and be able to hold up to 30 days of video. 

(Constraint imposed by the client).

### Reliability and Availability 

● The application should not lag. Even when bandwidth is low, it should still 

stream video.

● The stream should not lose packets from the live stream.

Usability

● Web based application using Meteor.js to host the client side of the video 

stream (Constraint imposed by the client).

● The application should have basic video feature buttons: play, pause, 

rewind, fast forward, skip to the end, skip to the beginning (Constraint 

imposed by the client).

### Modifiability, maintainability and customizability

● The system should be able to adapt to new feature that the client decides 

he wishes to have in the application. 

● We will be using object­oriented design so we can reuse code to allow for 

customization and modification.

### Security

● Since our application will be standalone from the current system at 

Scientia LLC we will not need to worry about security.

### Testability

● Development will be separate from the testing and deployment. This will 

allow for regression of the application.  

● Test case will be created based off the user scenarios, use cases and the 

sprint task details.  

### Hardware and Software Constraints

● The client side must be a web based application that will use the 

Meteor.js framework and using a relational database like MongoDB. 

● The server side of the system is required to be a red hat linux server.

### Key Interfaces

● Integration with MPEG DASH is required.

● Integration with multicast and gpac will be required.

### Required Standards

● Will support object­oriented coding style, regression testing, verification, 

and validation.

# 3.0 Economy

## Business Context

The client wants to know if it is even possible for a web application with MPEG DASH to 

stream a video feed broadcasted is even possible.  The current system is a Java based 

application but they would like web based application.   Since the technology is still very new it 

is possible that the application before they decide to replace their current system.  

## Customer Organization Constraints

The military either the military will be the end user of the this product.  The developers at 

Scientia will have need to used the software for maintenance and adding features to the system. 

## Development Organization Constraints

Since the application will be a standalone from the currently implemented system we will 

not have any constraint on what we can and cannot access.  We will be regression and load 

testing with our own videos putting no constraints on our video stream.

## Key Risks and Uncertainty

● Components do not work together, such as DASH not working with a meteor.js webapp 

or another two components having compatibility flaws. This is a large risk and to mitigate 

it we will look into previous projects accomplishing the same tasks as well as provide a 

lot of upfront research to look into possible pitfalls. We will also design the system to 

easily be able to swap out components if we do encounter such a bug, thereby 

mitigating the actual impact and it should require only a couple of weeks to switch over 

to a working solution.

● Video is lagging or can only produce poor quality resolution. This is a risk but does not 

completely stall production. To mitigate this we will ensure to run the software on a 

system similar to the one Scientia will use in production. We will also run automated 

tests as well as profile performance any time new production code is pushed to know 

when/if the quality ever dropped below par and be able to quickly identify the problem 

area.

## Scalability

● This is a low risk as the initial design will only encompass one server and 

many clients. However the system will be designed in a scalable way such that if the 

scope of the project were to change, than we can add more servers and it will still be 

able to function properly. That being said, the inability to scale must be mitigated by 

good design and looking ahead. We will do this by reviewing design, and looking at class 

diagrams for any large component that will be added to the system. If the scope of the 

project does change and the project is not scalable in its current design, we will need to 

spend a sprint refactoring the code in a more manageable way.

# 4.0 Time

## Historical Context

The system is a replacement for the current system they have implemented for 

streaming videos.

## Current Context

The market window will be quite long since it will be implemented into a military 

surveillance system.  The only competitive software is the current system that already 

implemented.

## Future Context

The application will possibly be one part of the military surveillance system that is used 

in the field. Once the application is finished Scientia will need to integrate it into their current 

system.

## Development Time

The time taken to develop the product will depend on the following:

● Number of requirement the client adds

● Number of man hours required

# 5.0 Key Stakeholders

### Name                        ### Project Relationship 

Lucas Johnson                      Client

Michael Hewner                  Project Advisor

Sid Stamm                       Project Advisor

Jordan LaShomb                  Project Team

Andrew Yuk                      Project Team

Brandon Tom                     Project Team

Orry Jarvis                     Project Team