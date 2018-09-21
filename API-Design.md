

Link to Open API (Swagger) definitions


# Implementation technologies

1. Node.js

# Microservices architecture

## Presentation Layer

There should be one API per channel which formats the  data specifically for that channel. For the Slack client, we expose one presentation layer API.

## Process Layer

These are the orchestration APIs

## System Layer

Each downstream system should have a system API which knows how to integrate with that system.


![](https://github.com/DeloitteDigitalUK/meetingroombot/blob/master/design/images/Meety%20AWS%20Node%20microservices.png?raw=true)

