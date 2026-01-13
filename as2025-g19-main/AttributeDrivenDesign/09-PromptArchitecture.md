# Architecture Prompt

```markdown
Act as @SoftwareArchitectPersona.md. Your task is to generate a project priority file @CaseStudyDescription.md.

Create a skeleton of the @LLMArchitecture-p1-r0.md according to the template @TemplateArchitecture.md. The structure of the document is as follows and inside there are instructions of what you should include for this initial version:

1.- Introduction
Create a description of the document

2.- Context diagram
Include the context diagram from the @ExpertSystemContext.md document. Include a paragraph at the beginning that describes what this diagram shows.

3.- Architectural drivers
Include a summary of the drivers described in @ExpertUsersStories.md, @ExpertQualityAttributesScenarios.md, @ExpertConstraints.md, and @ExpertPriorities.md. You should separate user stories, quality attribute scenarios and constraints in separate tables.

4.- Views of the module viewtype
This section will include details views of the module viewtype. Include diagrams that use the different architectural styles for the module viewtype, as described in the book Documenting Software Architectures: Views and Beyond, 2nd Edition. Please, leave empty for the moment being.

5.- Views of the component-and-connector viewtype
This section will include details views of the component-and-connector viewtype. Include diagrams that use the different architectural styles for the component-and-connector viewtype, as described in the book Documenting Software Architectures: Views and Beyond, 2nd Edition. In the diagrams, do not forget to include the application-specific types as the diagram key. Please, leave empty for the moment being.

6.- Views of the allocation viewtype
This section will include details views of the allocation viewtype. Include diagrams that use the different architectural styles for the allocation viewtype, as described in the book Documenting Software Architectures: Views and Beyond, 2nd Edition. Please, leave empty for the moment being.

7.- Sequence diagrams
For each use case or quality attribute scenario we will create a sequence diagram. Create a subsection for each of the use case and quality attribute scenario drivers that are mentioned in the @ExpertDesignPlan-p1.md. Include empty sequence diagrams for the moment being.

8.- Interfaces
This section will include details about contracts, leave empty for the moment being.

9.- Design decisions
This section describes the relevant design decisions that resulted in this design.

The section should only include an empty table with the columns driver, decision, rationale and alternative and trade-off.
```
