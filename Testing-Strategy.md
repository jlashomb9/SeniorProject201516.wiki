
Mocha testing framework is widely used at Scientia and provides a solid testing suite for 

everything we should encounter.

## Automated tests:

Client receives video at a HIGH bitrate, and when network latency lags the video is reduced in 

quality and continues playing.

Client receives video at a LOW bitrate, and when network latency increases the video is 

increased in quality and continues playing.

## Types of testing:

Automated testing will help guarantee that the system is only shipped with passing tests and 

that the individual units as well as integrated parts work together correctly.

Long­haul on the system to ensure that the server and client can stream and store videos for a 

long period of time.

Hooking will be an essential tool in verifying that tests pass. If we can intercept the messages to 

verify that they are being sent, then we can know that the server is working without having a 

complete, up­and­running web application.

Stress­test the system to ensure that if large and reasonable amounts of clients connect to the 

servers and will still stream at a reasonable rate. This will be out of scope for our initial design, 

but we will still be able to test how many clients are able to attach to one server. If the scope of 

our project is expanded to consist of server scalability, then we will need to stress test how 

many servers can serve to a client as well as how many servers can run without the system 

losing any performance.