# Summary
Skillex is an agentic software development framework. It defines an iterative and incremental process and artifacts for software development projects.

# Convered Topics
* Context
* Architecture
* UI/UX
* Requirements
* Implementation
* Test/Quality/Verification
* Documentation

# Artifacts
## config.yaml
* Project configuration and preferences
## PROJECT.md
* Project description
* Context description
* Documentation concept
## ARCHITECTURE.md
* Architecture definition
## UI.md
* UI/UX definitions
## FEATURES.md
* Feature definition (coarse grained requirements)
## QA.md
* Quality assured artifacts
* Test conecpt
* Verification concep
* Feature Requirements (fine grained requirements)

# Process
## Project init
### Workflow
* init git
* init mkdocs
* create files and folders
### Output
* config.yaml
* PROJECT.md
* ARCHITECTURE.md
* UI.md
* FEATURES.md
* QA.md
* mkdocs installation for the project

## Project idea
This skill (step) should help the user to explain and challenge his idea and what vision he has and which goals have to be reached. 
### Workflow
Idea

Ask the user for the name of the project what he wants to build and what problem he wants to solve. Ask why he thinks building a own or new solution is a good idea. Challenge the input and check if there are other possible solutions to solve the problem. The goal of this step is to have a solid idea and solid reasons why the effort is invested.

Vision

After the idea is refined ask the user for his vision. Explain what a good vision looks like and help him to define one for the project. The goal of the step is to define a real vision and not a generic statement. Challenge the vision.

Goals

Ask the user for the goals of the project. Explain what categories of goals are available and explain how many goals should be defined. Guide him thorugh the different categories. The goal of the step is to have three to ten solid goals that have influence on the further steps and are helpful to driver decisions later in the project.

### Output
* Idea chapter in PROJECT.md
* Vision statement in PROJECT.md
* Goals statement in PROJECT.md

## Project context definition
### Input
* config.yaml
* PROJECT.md
* ARCHITECTURE.md
* UI.md
* FEATURES.md
* QA.md
### Workflow
Constraints

Stakeholder

Interfaces

### Output
* Constraints chapter in PROJECT.md
* Stakeholder statement in PROJECT.md
* Interfaces statement in PROJECT.md
## Design (ignore)
* Features
* Architecture
* UI/UX
* Documentation
* Test/Quality/Verification
## Specification (ignore)
## Implementation (ignore)
## Test/Verification (ignore)

# Overarching behaviour
* check in each step if there are some good/best practices or standards that can be used and ask the user if he wants to follow these standard (save it in the config.yaml)
* challange input if it is not well defined or contain gaps
* Guide the user in each step if he is not experienced
* check lower level input against upper level input (e. g. features against goals)
* the user should confirm the output after each step and can edit it if he is not satisfied with the result

# Temnplates
* create templates for all mentioned md files

# Tools
* mkdocs to show all md files in the project
* git

# OLD ignore it

# Description
The skill set "skillex" should lead a user trough a set of phases to develop a software system. The phases have different steps and each phase has result documents which are input for other phases. It is also possible to go back and redo a prior phase.

The files PROJECT.md, FEATURES.md, ARCHITECTURE.md, UI.md, TEST.md are the foundation for the later phases and are the guardrales for later phase like specification, implementation, test and deployment.

# Phases
## Project context
Output: PROJECT.md (create template)
### Ideation
Ask the user what he wants to build and also why he wants to build it. Challenge the idea and also the reasons if necessary.

Output: brief description of the idea and the reasons in PROJECT.md
### Stakeholder definition (define the list of stakeholders and their roles)
The user should define the stakeholders he already knows. Guide the user through other stakeholder groups and ask if they are also important for this project. Use tools to lookup stakeholders that are typically important in the current industry.

Decide with the user if he also wants to define the influence of the stakeholder and his contact details

Output: List of stakeholders in PROJECT.md
### Vision and Goals definition (define the vision of the system and also the most imortant goals)
The user should define the vision of the system and ask if you should help him. Explain what a vision is if he wants some help and what a good vision looks like.

After defining the vision you should also ask the user for the main goals. He can also ask for help. Then you should explain for example what categories of goals exists and what a good goal definition looks like. You can also guide him through the different categories.

Output: Vision and Goals in PROJECT.MD
### Constraint definition (define technical, organisation, legal, budget, time constarints)
Ask the user for constraints he already knows. Suggest further categories or detailed constraints if he misses some. Challenge constraints that might be negotiable.

Output: Constraints in PROJECT.MD
### Up-/Downstream Systems/Interfaces definition (define other systems this system will interact with)
The user should provide a list of systems that will interact with the new system. It can be an up- or downstream system with any kind of interface (file, webservice, ...). You can suggest some typical systems in the corresponding industry.

Output: Interfaces to Up-/Downstream systems in PROJECT.MD
### Quality Requirements
The user should provide a list of all quality requirements he already knows. Challenge them if they are fixed or can be negotiated.

Output: Quality Requirements list in PROJECT.MD
## Design
Output: FEATURES.md, ARCHITECTURE.md, UI.md, TEST.md
### Feature design
Ask the user for the required features of the system. A feature can bundle different use cases. The user should provide the headline/title of a function and a short description. It doesn't have to be the complete set of features. This phase can be called repeatedly to add new use cases, edit or delete them. Challenge the features if they are necessary to achieve the goal or if they can be handled outside of the system more easyly.

It is important that the features have the same granularity. An example would be user management, reporting, contract creation, recipe management.

Output: Features with id, headline and summary in FEATURES.md
### Architecture design
Ask the user for architectural decisions (e. g. layered architecture) and constraints (e. g. everything encrypted) he already knows. If he wants some help you can check the information in the other documents to check if architectural constraints/decisions should be added. Challenge them if they meet the information of the other documents and if they are fixed or negotiable.

After the decisions and constraint discussion ask the user for prefered technical solutions (e. g. framework, programming language). If he doesn't provide anything or some frameworks or technical solutions are missing do a research and suggest them.

Output: Architectural Decisions and Constraints and Technical Solutions in ARCHITECTURE.md
### UI/UX design
The user should provide a list of UI/UX decisions and guidelines that have to be taken into account for the development steps. Ask for general bahaviour of the UI. CHeck the input against the architectural decisiouns.

Output: UI/UX decisions and guidelines in UI.md
### Test design
Ask the user which test concept he has in his mind. Which tests should be automatically written and executed and which are done by a real people.

Output: Test structure and constraints in TEST.md
## Specification
The specification phase consists of defining use cases, the data model as classes and the state of a system or system component. Ask the user what he wants to specify. Ask for the use case(s) and derife the data model and state machine from it. Ask also to which feature this use case belongs. Each use case, data class and state machine has its own file and is linked in the other files. So no dead ends.

Use-Case:

Title
Summary
Reference to feature in FEATURE.md
Precondition
Steps
Postconditions

Data (as classes):
Title
Table of attributes:
* name
* constraints (length, min, max, ...)
* datatype (reference if its not a basic type; maybe also link to statemachine)
* cardinality

Statemachine:

create diagramm (mermaid)

name
table of states:
* name
* from (from which states is this state reachable)
* to (which states can be reached from this state)


## Implementation
Show a list of use cases that can be implemented (new) or adapted (existing). The user should select one or more of the use cases and then the ai should create a plan to implemenet it. After creating the plan the user can execute the plan and the ai will execute the plan (implement it). Check if it can be build with the build system and all tests passes.

Output: Code that can executed 
## Test
# Formats
# Version control
# Representaion

# Notes (please ignore it claude)
* define for claude how the overall process works
* add more guidance, substeps and what is included in a step and what is not included
* after editing the summary the new summary should be displayed to reasses it
* Slice the design steps
* define some standard for the phases like test (test phases, quality goals, quality standards), architecture (arc42 ...)
* define templates and standards like Use-Case (cockburn *hihi* or adr's)
* enforece RE good practices (source, tracablity, IDs, versions, ..., glossary)
* link to upper element (Test Case --> Use-Case --> Feature --> Goal)
* deployment is missing for example
