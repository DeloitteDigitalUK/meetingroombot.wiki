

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





TODO: Add Class diagrams?
Show component diagram integration between each API and system and channel