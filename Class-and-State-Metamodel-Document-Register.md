I am in the progress of migrating the miUML metamodel that I built back in 2006-2011. I am converting the diagrams from Omnigraffle to Flatland and copying text in Pages to the Github wiki. In the process I will be re-thinking a lot of this work and modifying as I go.

UPDATE: September 18, 2025

The metamodel is in active use, particularly in the [make-xuml-repo](https://github.com/modelint/xuml-populate) and [xuml-populate](https://github.com/modelint/make-xuml-repo) github repositories.

In make-xuml-repo, I have copied in a subset of the metamodel to populate it into a relational repository database. It is in this github repo where I make updates to the metamodel as I gain insights from development putting the focus on the details.  When I get something working, I copy it back here into this github repo and update the wiki documentation.

The xuml-populate github repo loads the metamodel database and populates it with models copied (and modified) from the [elevator case study](https://github.com/modelint/elevator) github repo. As I get things working, I plan to copy those working elevator models back into the elevator github repo.

So if you want to see the latest working application of the metamodel, please check versions of the models in those population repos.

Here are all the Class and State and Domain subsystems:

## Technical Documents

| #   | Title | Author | Creation | Modification | Version | Native | Other |
| :-: | :---- | :----- | :------- | :----------- | :------ | :--    | :--   |
| 1   | [Class and Attribute Subsystem Class Model](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Class-and-Attribute-Subsystem) | Leon Starr | 2010-9-9 | 2022-5-18 | 4.7.2 | [Flatland](https://github.com/modelint/shlaer-mellor-metamodel/tree/main/class-metamodel/class-and-attribute-subsystem) | 20-49
| 2   | [Domain Subsystem Class Model](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Domain-Subsystem) | Leon Starr | 2006-8-20 | 2023-2-3 | 2.8.0 | [Flatland](https://github.com/modelint/shlaer-mellor-metamodel/tree/main/class-metamodel/domain-subsystem) | 1-19
| 3   | [Relationship Subsystem Class Model](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Relationship-Subsystem) | Leon Starr | 2006-8-20 | 2022-5-21 | 4.8.0 | [Flatland](https://github.com/modelint/shlaer-mellor-metamodel/tree/main/class-metamodel/relationship-subsystem) | 100-149
| 4   | [State Model Subsystem Class Model](https://github.com/modelint/shlaer-mellor-metamodel/wiki/State-Subsystem) | Leon Starr | 2006-8-20 | 2023-2-4 | 3.6.0 | [Flatland](https://github.com/modelint/shlaer-mellor-metamodel/tree/main/state-metamodel/state-subsystem) | 500-524
| 5   | [Event Subsystem Class Model](https://github.com/modelint/shlaer-mellor-metamodel/tree/main/state-metamodel/event-subsystem) | Leon Starr | 2006-8-20 | 2023-2-4 | 3.9.1 | [Flatland](https://github.com/modelint/shlaer-mellor-metamodel/tree/event-specification-conversion/state-metamodel/event-subsystem) | 550-599
| 6   | [Formalization Subsystem Class Model](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Formalization-Subsystem) | Leon Starr | 2010-9-9 | 2022-3-13 | 2.6.4 | [Flatland](https://github.com/modelint/shlaer-mellor-metamodel/tree/main/class-metamodel/formalization-subsystem) | 150-199

## Technical Notes

Informal notes, anything from a photo of a napkin or whiteboard sketch to a neatly formatted pdf is included here. These notes describe key concepts, challenges, issues and anything else contributing to the construction of the more formal Technical Documents.

| #   | Title | Author | Creation | Modification | Version | Native |
| :-: | :---- | :----- | :------- | :----------- | :------ | :----- |
| 1   | [Asynchronous and Synchronous Creation States](https://github.com/modelint/shlaer-mellor-metamodel/wiki/tn-1-Asynchronous-and-Synchronous-Creation-States) | Leon Starr | 2022-3-25 | 2022-4-9 | 0.4.0 | Wiki |
| 2   | [Implicit Attribute Bridge Study](https://github.com/modelint/shlaer-mellor-metamodel/wiki/tn-2-Implicit-attribute-bridge-study) | Leon Starr | 2026-1-27 | 2026-1-27 | 0.1.0 | Omingraffle |