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
