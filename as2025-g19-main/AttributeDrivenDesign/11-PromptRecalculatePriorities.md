# Priorities Prompt

```markdown
Act as @SoftwareArchitectPersona.md. Your task is to generate a project priority file @CaseStudyDescription.md.

Consider the most recent requirements @ExpertUsersStories[-pX-rY].md, @ExpertSystemContext[-pX-rY].md, @ExpertQualityAttributesScenarios.md[-pX-rY], @ExpertConstraints[-pX-rY] and prioritization @ExpertPriorities[-pX-rY].md, where X and Y are, respectively, the most recent plan and the most recent round the requirement was changed. In it case [-pX-rY] is omitted means that they were not change since the first definition.

Reprioritize the requirements considering the current state of the architecture @ExpertArchitecture-pN-rM.md, and give the rationale for each one of the prioritizations.

Priority Scale: Use a simple scale of P1 (Required), P2 (Recommended), and P3 (Desirable).

Generate a Markdown table @LLMPriorities-pN-rM.md according to the template @TemplatePriorities.md

```
