---
title: Platform Features
permalink: /Platform_Features/
---

The features of the platform include:

-   Decomposition of agent functionality into micro-agents ([core concept of µ²](/Developing_micro-agent_applications#The_Micro-agent_concept_in_µ² "wikilink"))
    -   [Dynamic binding](/Developing_micro-agent_applications#Intent-based_dynamic_binding_and_Role_initialization "wikilink") of agents
    -   [Addressing Patterns](/Developing_micro-agent_applications#Addressing_Patterns "wikilink") for inter-agent communication
-   Efficient asynchronous message passing using two alternative message passing frameworks
    -   Jetlang (faster - but creates a separate thread for each agent)
    -   MicroFiber (slower - but operates with a static number of threads independent from number of agents)
-   [Clojure as alternative implementation language](/Clojure_as_role_implementation_language "wikilink") (along with Java)
-   Distributed information systems via network
    -   [3 serialization types](/Developing_micro-agent_applications#Platform_Configuration_Options "wikilink") (Java, compatibility version of Java, XML)
    -   [Network discovery of platforms](/Developing_micro-agent_applications#Network_Discovery "wikilink")
-   [Validation for messages](/Message_Validator "wikilink")
-   [Lazy initialization of platform components](/Developing_micro-agent_applications#Platform_Configuration_Options "wikilink")

[Category:MicroPlatform](/Category:MicroPlatform "wikilink")
