# Design Replan Prompt

```markdown
Act as @SoftwareArchitectPersona.md. Your task is to generate a project priority file @CaseStudyDescription.md.

You already have the @ExpertDesignPlan-pN.md design plan that it is executed until Round M and which resulted in architecture @ExpertArchitecture-pN-rM.md. 
However, either new requirements were identified, and you want to re-design the system, or a design dead end was achieved, and you want of backtrack to a previous round P.

Therefore, considering the previous design plan @ExpertDesignPlan-pN.md, and the architecture design you want to restart from @ExpertArchitecture-pN-rP.md. Note that P=M if it is the case for new requirements.

Consider the most recent requirements @ExpertUsersStories[-pX-rY].md, @ExpertSystemContext[-pX-rY].md, @ExpertQualityAttributesScenarios.md[-pX-rY], @ExpertConstraints[-pX-rY] and prioritization @ExpertPriorities[-pX-rY].md, where X and Y are, respectively, the most recent plan and the most recent round the requirement was changed. In it case [-pX-rY] is omitted means that they were not change since the first definition.

Create a design plan for the design of the system, according to the @AttributeDrivenDesign.md process, which preserve the already executed rounds until P. 

Describe, for each round, what the purpose will be. The first round should be focused on initially structuring the system. The following rounds should be focused on addressing high priority drivers. Be sure to address requirements that directly support the business in early rounds. Part of the availability must be addressed in the last one because it is only possible to have a complete identification of the faults when the all the software elements are identified. Present the round plan as a table with round number, goal and list of drivers to be addressed. Provide the rationale for the decomposition in rounds.

Output the design plan to an @LLMDesignPlan-p(N+1).md file according to the template @TemplateDesignPlan.md.

```
