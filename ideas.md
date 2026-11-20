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

## Design (ignore)
Architecture
UI/UX
Documentation
Test/Quality/Verification
## Specification (ignore)
## Implementation (ignore)
## Test/Verification (ignore)

# Templates
* create templates for all mentioned md files

# Tools
* mkdocs to show all md files in the project
* git

# Notes (ignore)
* constraints are non negotiable. The AI asks for what do you want --> arch decisions