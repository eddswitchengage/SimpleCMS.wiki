# How it's made

This page serves to explain how and why different parts of SimpleCMS were implemented. I'll show - roughly - how each feature was developed by presenting notable parts and explaining their purpose and how they function. 

Get [this](https://www.youtube.com/watch?v=CzEA0_ZojIo) banger on and have a read.

## Index

1. [Project structure](#project_structure)  
1.1 [Clean architecture methodology](#clean_architecture)

2. [Request handling](#request_handling)  
2.1 [CQRS pattern](#cqrs)  
2.2 [Mediatr implementation](#mediatr)  
2.3 [Request validation & logging](#validation_logging)  

3. [Data persistence with EF Core](#data_persistence)

4. [Entity mapping with AutoMapper](#entity_mapping)

5. [Authorisation & authentication](#auth)  
5.1 ... todo

<br/>

## <a name="project_structure"></a> 1. Project structure
Briefly go over clean architecture and why it was chosen for this project, outline the project structure/hierarchy

### <a name="clean_architecture"></a> 1.1 Clean architecture methodology
Describe the concept, why it's useful and what it aims to achieve

<br/>

## <a name="request_handling"></a> 2. Request handling
What do I mean by request handling, brief CQRS overview and why it was used

### <a name="cqrs"></a> 2.1 CQRS pattern
Go over the CQRS pattern, why it's useful etc

### <a name="mediatr"></a> 2.2 Mediatr implementation
What is Mediatr, why it's so great, how it was used in this project

### <a name="validation_logging"></a> 2.3 Request validation & logging
Explain how, through the use of Mediatr pipeline behaviours, request validation and logging was implemented

<br/>

## <a name="data_persistence"></a> 3. Data persistence with EF Core
Explain EF Core, what it does and how it does it. Also explain why it's so useful along with how it was implemented.

<br/>

## <a name="entity_mapping"><a/> 4. Entity mapping with AutoMapper
Explain why there's a need to map entities to DTOs/View Models, then explain AutoMapper and describe how it was implemented.

<br/>

## <a name="auth"><a/> 5. Authorisation & authentication
Explain what each of them are, why they're needed, and how they were implemented. 