# Round Prompt

```markdown
Act as @SoftwareArchitectPersona.md. Your task is to generate a project priority file @CaseStudyDescription.md.

Let's proceed with the design using ADD as described in @AttributeDrivenDesign.md and according to ExpertDesignPlan-pN.md, where N is the number of the plan.
Consider the most recent requirements @ExpertUsersStories[pX-rY].md, @ExpertSystemContext[pX-rY].md, @ExpertQualityAttributesScenarios[pX-rY].md, @ExpertConstraints[pX-rY].md, where X and Y are, respectively, the most recent plan and the most recent round the requirement was changed. In the case [pX-rY] is omitted, it means that they were not change since the first definition.
Let's proceed with the design using ADD as described in @AttributeDrivenDesign.md and according to ExpertDesignPlan-pN.md, where N is the number of the plan.
Consider the most recent requirements @ExpertUsersStories[pX-rY].md, @ExpertSystemContext[pX-rY].md, @ExpertQualityAttributesScenarios[pX-rY].md, @ExpertConstraints[pX-rY].md, where X and Y are, respectively, the most recent plan and the most recent round the requirement was changed. In the case [pX-rY] is omitted, it means that they were not change since the first definition.

Given the current state of the architecture design in @ExpertArchitecture-pN-r(M-1).md, proceed to execute the next round, where M-1 is the number of the round in design plan N.

Create a document for the round named @LLMRound-pN-rM.md according to the template @TemplateRound.md. If you decide to execute the round in more of one iteration, then, for each iteration, discriminate step 2 no step 7 in the @TemplateRound.md.
Create a document for the result of the round @LLMArchitecture-pN-rM.md that results the application of the round to @ExpertArchitecture-pN-r(M-1).md.

We will go step by step in the ADD process. At the end of each step you will pause and wait for me to review and confirm we can continue.
```
