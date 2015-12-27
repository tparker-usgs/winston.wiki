# WWS Redesign

## Motivation
* WWS leaked CommandHandlers causing the number of available handlers to decline until none were available to service requests. This resulted in WWS accepting connections, but being unable to fulfill requests.
* Clients on poor network connections held database resources longer than needed, preventing those resources from filling queries for other clients.
* Bugfixes and new features have been added over the course of many years, exposing architectural tradeoffs that no longer suit current usage.

## Externally visible changes
* -i and --no-intput flags are no longer supported. WWS will now only listed for commands when a console is present.

## Internal changes

