# Summary
Skillex is an agentic software development framework (like GSD). It defines an iterative and incremental process and artifacts for software development projects.

Goals of skillex

* structured but iterative process: some steps are mostly done at the beginning of the project but there are also some iterative steps
* human readable results: the output (spec, test) should be human redable and also usable for AI
* supportive but also challenging: support the user in his work but also challenge his input

# Overarching behaviour
* check in each step if there are some good/best practices or standards that can be used and ask the user if he wants to follow these standard (save it in the config.yaml)
* challange input if it is not well defined or contain gaps
* Guide the user in each step if he is not experienced
* check lower level input against upper level input (e. g. features against goals)
* the user should confirm the output after each step and can edit it if he is not satisfied with the result
* Ask for examples to clarify things
* Anything should have a unique ID and source (e. g. goals, features, constraints, ...)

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

## Project context

### Input
* config.yaml
* PROJECT.md
* ARCHITECTURE.md
* UI.md
* FEATURES.md
* QA.md

### Workflow
Constraints

Ask the user for constraints that have to be taken into account in the project. Explain what categories of constraints are available. Challenge the input if they are real constraints and are not negotiable. The goal is to have a list of constraints that reduce the solution space in the following steps and can endanger the success of the project.

Stakeholder

Ask the user for a list of stakeholders that have influence on the project or are influenced by the project. Explore furhter categories of stakeholders with the user. The goal is have a list of stakeholder that have influence on the project or are influenced by the project. Especially the stakeholders that can endanger the project success are important.

Interfaces

The user should provide a list of know systems the system will interact with or any other interfaces the system will have. Explain further categories of interfaces.

### Output
* Constraints list in PROJECT.md
* Stakeholder list in PROJECT.md
* Interfaces list in PROJECT.md

## Feature
### Input
* config.yaml
* PROJECT.md
* ARCHITECTURE.md
* UI.md
* FEATURES.md
* QA.md

## Workflow

Ask the user for a feature he wants to have in the system. It should be a coarse grained feature with a name and a summary. The user can add more features after one is done. Challenge the features against the goals from PROJECT.md. The goal of this step is to have a coarse grained idea of features in this system for the further steps.

## Output
* Feature list in FEATURES.md

## Design

### Input
* config.yaml
* PROJECT.md
* ARCHITECTURE.md
* UI.md
* FEATURES.md
* QA.md

### Workflow
Architecture

Ask the user for the architecture he already has in his mind. Ask for architectural patterns and components. Use the arc42 template as a guideline but dont duplicate existing information in the archictural description. Challenge the ideas against the already known information from prior phases.

The user can also provide technical components (frameworks, libraries, programming languages, ...) he wants to use. Also challenge this input against prior information.

The goal of this step is to have a solid understanding of the future architecture of the system and also a list of technologies, libraries and frameworks to implement it. Also the other parts of the architectural work like deployment should be covered. 

UI/UX

Ask the user for UI/UX related information he wants to provide. Ask for overarching behaviour, style he wants to use. Challenge the ideas against the already known information from prior phases.

The goal of this step is to have a solid idea of how the UI/UX in general look like and what is the default behaviour for different parts (e. g. notificaton, conform dialogues, ...)

Documentation

Ask the user which kind of documentation is necessary for this system. Suggest some documentation (e. g. user manual, admin manual, ...) if he needs help. Also ask for the format.

The goal of this step is to have a list of documentation that needs to be created by the implementation step and quality checked in the Test/Quality/Verification phase.

Test/Quality/Verification

Ask the user for the test plan he already knows. The user should provide the test levels and who executes them and if they are automated or manually executed and created.

Further ask the user what other parts of the system or companion parts have to be quality checked or verified.

The goal of this step is to have a solid test concept that is used in the further steps and that is applicable in the project. It should also provide a list of things that should also be quality checked to avoid gaps int he qa.

### Output
* Architectural concept and Architectural/Technical decision list in ARCHITECTURE.md
* UI/UX concept and UI/UX decision list in UI.md
* Documentation decision list in PROJECT.md
* Test, Quality Assurance and Verification concept and Items under QA list in QA.md

## Specification
### Input
* config.yaml
* PROJECT.md
* ARCHITECTURE.md
* UI.md
* FEATURES.md
* QA.md

## Workflow

Ask the user what he wants to specify. The user can describe the system in use cases, entities, statemachines and functions (artifacts). The use cases use the entities and changes the state of the entities. Functions are used to encapsulate functionality and can be used to describe logic that is not part of a use case (e. g. batch function, event listener). Verify the created artifacts against the already available information. The data used in a use case or function must be included in an entity. Any state and state change in a use case or function must be included in a statemachine. An entity can reference a statemachine. 

The goal of this step is to refine features into use cases, entities, statemachines and functions. This is the foundation for human verification and also for the coding agent to know what he should implement. The goal is not to specify the whole feature. It is also possible to start with a subset or only one use case.

## Output
* Use-Cases in UC-[X].md
* Functions in F-[x].md
* Entity in E-[x].md
* Statemachine in ST-[x].md

## Implementation
### Input
* config.yaml
* PROJECT.md
* ARCHITECTURE.md
* UI.md
* FEATURES.md
* QA.md
* docs/specs/UC-*.md, F-*.md, E-*.md, ST-*.md

## Workflow

Ask the user which use case(s) and/or function(s) he wants built in this iteration — new ones that are approved but not started, or already-implemented ones whose spec changed since (flagged needs-revision). Load the architecture, UI/UX, constraints and interfaces, and QA test concept already on record so the code fits what was already decided instead of re-deciding it. Draft a short implementation plan per artifact (files, how it maps to the chosen architecture's building blocks) and get the user's go-ahead before writing code. Then implement: write the code, write the automated tests the QA test concept calls for, and verify the project still builds and its tests pass before calling it done. If the spec turns out to be ambiguous or wrong while implementing it, stop and fix the spec with the user rather than guessing.

The goal of this step is to turn an approved subset of the specification into working, tested code, keeping each use case/function's implementation status honest (not started / in progress / implemented) so the next iteration knows what's left. It is not required to implement everything at once — same iterative, partial spirit as Specification.

## Output
* Code and automated tests implementing the selected UC-[x]/F-[x]
* `implementation_status` and an Implementation section (files/tests/notes) on each UC-[x]/F-[x] touched
* Any PROJECT.md Documentation item whose scope was touched, if the user wants it drafted now

## Test/Verification (ignore)

# Templates
* create templates for all mentioned md files

# Tools
* mkdocs to show all md files in the project
* git

# Notes (ignore)
* constraints are non negotiable. The AI asks for what do you want --> arch decisions
* no further question related to additionally checked items (QA)