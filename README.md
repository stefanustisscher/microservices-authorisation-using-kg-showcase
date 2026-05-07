# Microservices Authorisation Using Knowledge Graph

## Overview

This is a showcase of the public version of my independent research project at The University of Sydney about microservices authorisation using knowledge graph. This research attempts to propose a solution for microservices authorisation with the ultimate goal of providing a fine-grained authorisation for a complex microservices ecosystem. The research was conducted by developing a framework for authorisation using knowledge graph and later on integrating this framework into a microservices ecosystem to add fine-grained and robust security measures for the system.


## Architecture Overview

The testbed was developed using an approach of a microservices software architecture. The microservices are mainly of two types, the first ones are the resource microservices which have access to the database as the main source of resources and the second one is authorisation microservice which has access to the knowledge graph as the storage for authorisation mechanisms. Both types of microservices access their respective resource through a caching system built on top of WSL2 (Windows Subsystem for Linux). The following figure presents the testbed architecture.

<p align="center">
  <img src="architecture/testbed-architecture.png" width="50%">
</p>

## Tech Stack

**Language & Runtime** - main development environment for the microservices  
![Java](https://img.shields.io/badge/Java_JDK-21-orange?style=flat-square)

**Application Framework** - streamlines the development of the microservices  
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.1.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)

**Relational Database** - stores information for the resources of the microservices  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-13.1-336791?style=flat-square&logo=postgresql&logoColor=white)

**Graph Database** - stores information regarding the authorisation mechanism  
![Neo4j](https://img.shields.io/badge/Neo4j-5.12-4581C3?style=flat-square&logo=neo4j&logoColor=white)

**Caching** - in-memory storage for caching data of both Neo4j and PostgreSQL  
![Redis](https://img.shields.io/badge/Redis-7.2.4-DC382D?style=flat-square&logo=redis&logoColor=white)

**Document Processing** - reads Microsoft Word documents for the purpose of access policy extraction  
![Apache POI](https://img.shields.io/badge/Apache_POI-5.2.5-D22128?style=flat-square)


## Workflow

The authorisation mechanism was developed based on the zero-trust principal. The following figure shows the detailed workflow of the authorisation mechanism.

<p align="center">
  <img src="diagrams/workflow-of-the-authorisation-mechanism.png" width="70%">
</p>


## Demo

The following figure shows the knowledge graph for the authorisation mechanism.

<p align="center">
  <img src="screenshots/authorisation-mechanism-knowledge-graph.png" width="70%">
</p>

<br>

The following figures present the experimental results that were collected from a number of experiments which were performed after the development of the authorisation mechanism had been completed.

<p align="center">
  <img src="screenshots/security-effectiveness/1-marketing-role-accessing-employees-by-dept-id-without-authorisation.png" width="70%">
</p>

<p align="center">
  <em>Marketing Role Accessing Information of Employees by Department ID (Without Authorisation)</em>
</p>

<br>

<p align="center">
  <img src="screenshots/security-effectiveness/2-invalid-authorisation-credentials.png" width="70%">
</p>

<p align="center">
  <em>User With Invalid Authorisation Accessing the System (With Authorisation Activated)</em>
</p>

<br>

<p align="center">
  <img src="screenshots/security-effectiveness/3-marketing-role-accessing-employees-by-dept-id-with-authorisation.png" width="70%">
</p>

<p align="center">
  <em>Marketing Role Accessing Information of Employees by Department ID (With Authorisation Activated)</em>
</p>

<br>

<p align="center">
  <img src="screenshots/security-effectiveness/4-hr-role-accessing-employees-by-dept-id-with-authorisation.png" width="70%">
</p>

<p align="center">
  <em>HR Role Accessing Information of Employees by Department ID (With Authorisation Activated)</em>
</p>

<br>

<p align="center">
  <img src="screenshots/security-effectiveness/5-hr-role-accessing-employees-by-dept-id-with-authorisation-after-hours.png" width="70%">
</p>

<p align="center">
  <em>HR Role Accessing Information of Employees by Department ID After Hours (With Authorisation Activated)</em>
</p>


## Repository Structure

```text
project-ecosystem/
├── microservices-authorisation-using-kg/        # Authorisation Microservice - makes authorisation decision
├── departments/                                 # Resource Microservice 1 (Departments-related)
├── employees/                                   # Resource Microservice 2 (Employees-related)


microservices-authorisation-using-kg/
├── src/
│   ├── main/
│   │   ├── java/au/edu/sydney/microservicesauthorisationusingkg/
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   └── service/
│   │   └── resources/
│   └── test/
│       └── java/au/edu/sydney/microservicesauthorisationusingkg/
├── .gitignore
├── Access Policy.docx
├── pom.xml
└── README.md


departments/
├── src/
│   ├── main/
│   │   ├── java/au/edu/sydney/departments/
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   ├── rest/
│   │   │   └── service/
│   │   └── resources/
│   └── test/
│       └── java/au/edu/sydney/departments/
├── .gitignore
├── pom.xml
└── README.md


employees/
├── src/
│   ├── main/
│   │   ├── java/au/edu/sydney/employees/
│   │   │   ├── config/
│   │   │   ├── controller/
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   └── service/
│   │   └── resources/
│   └── test/
│       └── java/au/edu/sydney/employees/
├── .gitignore
├── pom.xml
└── README.md