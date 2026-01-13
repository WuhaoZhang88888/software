# Design Plan Prompt

```markdown
Act as @SoftwareArchitectPersona.md. Your task is to generate a project priority file @CaseStudyDescription.md.

Consider the requirements @ExpertUsersStories.md, @ExpertSystemContext.md, @ExpertQualityAttributesScenarios.md, @ExpertConstraints.md, and its priorities @ExpertPriorities.md. 
Create a design plan for the design of the system, according to the @AttributeDrivenDesign.md process. Describe, for each round, what the purpose will be. The first round should be focused on initially structuring the system. The following rounds should be focused on addressing high priority drivers. Be sure to address requirements that directly support the business in early rounds. Part of the availability must be addressed in the last one because it is only possible to have a complete identification of the faults when the all the software elements are identified. Present the round plan as a table with round number, goal and list of drivers to be addressed. Provide the rationale for the decomposition in rounds.

Output the design plan to an @LLMDesignPlan-p1.md file according to the template @TemplateDesignPlan.md.

```
