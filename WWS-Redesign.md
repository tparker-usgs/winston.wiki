# WWS Redesign

## Motivation
* WWS leaked CommandHandlers causing the number of available handlers to decline until none were available to service requests. This resulted in WWS accepting connections, but being unable to fulfill requests.
* Clients on poor network connections held database resources longer than needed, preventing those resources from filling queries for other clients.
* Bugfixes and new features have been added over the course of many years, exposing architectural tradeoffs that no longer suit current usage.
* Limited HTTP support requires that all data be retrieved from the database before results can be returned to the client. 
* Reduce suface area of WWS code. There are now widely used, and well tested, libraries which provide similar services to portions of the winston codebase. Using those libraries may make winston easier to test and provide options to improve performance.

## Externally visible changes
* -i and --no-intput flags are no longer supported. WWS will now only listed for commands when a console is present.

## Internal changes
* Home-grown network code has been replaced by Netty.
* Full HTTP support provided by Netty allows data to be returned to clients in chuncks, supporting queries that are too large to be fulfilled in a single bite.
* Commands no longer retain a database connection while sending data to a client. Database connections are pulled from a pool when database interaction is needed and returned as soon as the required queries have completed.

