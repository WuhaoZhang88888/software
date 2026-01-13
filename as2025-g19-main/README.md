# Project Statement: Architecting a Distributed Storage System (Google Drive)

## 0\. Student, Tool & Consent Identification

**Instructions:** Before starting, please fill in the table below.

1.  **Team:** Fill in your names and numbers.
2.  **Consent:** Read the **"Declaration of Consent"** at the bottom of this document. Type **"YES"** if you agree to participate in the research, or **"NO"** if you do not. Your choice has **no impact** on your grade.

| Field                      | Details                                                                                |
|:---------------------------|:---------------------------------------------------------------------------------------|
| **Student 1 Name**         | `Inês Oliveira`                                                                  |
| **Student 1 Number**       | `116634`                                                                |
| **Student 2 Name**         | `Wuhao Zhang`                                                                  |
| **Student 2 Number**       | `117234`                                                                |
| **LLM**                    | Gemini 3.0                                                                             |
| **Consent for Data Usage** | `YES`                                                                           |

-----

## 1\. Project Overview

**Objective:**
In this project, you will design the software architecture for a large-scale file storage and synchronization service similar to **Google Drive**. You will apply the **Attribute-Driven Design (ADD)** methodology to systematically transform requirements into a documented architecture.

**The Team Structure:**
You will work in **pairs**. However, your team has a third member: a **Large Language Model (LLM)** acting as your "Assistant Architect." You will be provided with a specific set of **Prompts** and **Templates**.

**The Workflow (LLM vs. Expert):**
Your role (as the Lead Architects) is to orchestrate the design process. For every step, there is a two-stage process:

1.  **Drafting (`LLM-` files):** You feed the prompt and context to the LLM. The output is saved as an `LLM-` file.
2.  **Refining (`Expert-` files):** You review the LLM's output for errors, hallucinations, or suboptimal decisions. You edit and refine the content to create the definitive version, saved as an `Expert-` file. **The `Expert-` files are the mandatory inputs for subsequent steps.**

-----

## 2\. Case Study Context

You are designing a system based on **Chapter 15: Design Google Drive** of the provided *System Design Interview* materials (`CaseStudyDescription.md`).

-----

## 3\. Methodology & Workflow

You will follow the ADD 3.0 lifecycle. You must execute the prompts in the order listed below.

### Phase 0: Setup

**General Instructions:**

  * **The Prompt:** Copy the text from the provided `XX-Prompt...` file.
  * **The Context:** When a prompt asks for `@Expert...` files, you must provide the content of *your refined* `Expert-` files from the previous step, **not** the raw `LLM-` files.
  * **The Template:** Paste the content of the specified `@Template...` file so the LLM knows exactly how to format the output.
  * **The Persona:** Initialize the chat with `01-SoftwareArchitectPersona.md`.

### Phase 1: Architectural Drivers (Inputs)

*Goal: Establish the "Backlog" of requirements. Save specific files into the `Requirements/` subdirectories.*

1.  **User Stories:**
      * **Prompt:** `02-PromptUsersStories.md` + Context: `TemplateUserStories.md`.
      * **Save:** `Requirements/UserStories/LLMUserStories.md`.
      * **Action:** Review and refine.
      * **Save:** `Requirements/UserStories/ExpertUserStories.md`.

2.  **System Context:**
      * **Prompt:** `03-PromptSystemContext.md` + Context: `ExpertUserStories.md` + `TemplateSystemContext.md`.
      * **Save:** `Requirements/SystemContext/LLMSystemContext.md`.
      * **Action:** Validate the actors and diagram.
      * **Save:** `Requirements/SystemContext/ExpertSystemContext.md`.

3.  **Quality Attributes (QAs):**
      * **Prompt:** `04-PromptQualityAttributes.md` + Context:  `ExpertUserStories.md` + `ExpertSystemContext.md` + `TemplateQualityAttributes.md`.
      * **Save:** `Requirements/QualityAttributes/LLMQualityAttributes.md`.
      * **Action:** Review and refine.
      * **Save:** `Requirements/QualityAttributes/ExpertQualityAttributes.md`.

4.  **QA Scenarios:**
      * **Prompt:** `05-PromptScenarios.md` + Context: `TemplateQuality[QualityName]Scenarios.md` +  `ExpertQualityAttributes.md` + `ExpertUserStories.md` + `ExpertSystemContext.md`.
      * **Note:** You must run this for each relevant quality attribute (e.g., Availability, Performance, Security).
      * **Save:** `Requirements/Scenarios/LLMQuality[QualityName]Scenarios.md`.
      * **Action:** Ensure scenarios are concrete.
      * **Save:** `Requirements/Scenarios/ExpertQuality[QualityName]Scenarios.md`.

5.  **Integrate Scenarios**
      * Integrate all the expert scenarios of the previous step in `Requirements/Scenarios/ExpertQualityAttributesScenarios.md`.

6.  **Constraints:**
      * **Prompt:** `06-PromptConstraints.md` + Context: `TemplateConstraints.md`.
      * **Save:** `Requirements/Constraints/LLMConstraints.md`.
      * **Action:** Review and refine.
      * **Save:** `Requirements/Constraints/ExpertConstraints.md`.

### Phase 2: Planning & Setup

*Goal: Define the roadmap and initial structure.*

1.  **Prioritization:**
      * **Prompt:** `07-PromptPriorities.md` + Context: All `Expert-` files + `TemplatePriorities.md`.
      * **Save:** `Requirements/LLMPriorities.md`.
      * **Action:** Adjust priorities based on business goals.
      * **Save:** `Requirements/ExpertPriorities.md`.

2.  **Design Plan (Roadmap):**
      * **Prompt:** `08-PromptDesignPlan.md` + Context: All `Expert-` requirements + `TemplateDesignPlan.md`.
      * **Save:** `Architecture/LLMDesignPlan-p1.md`.
      * **Action:** Review and refine the roadmap (Round goals).
      * **Save:** `Architecture/ExpertDesignPlan-p1.md`.

3.  **Architecture Skeleton:**
      * **Prompt:** `09-PromptArchitecture.md` + Context: All `Expert-` files + `TemplateArchitecture.md`.
      * **Save:** `Architecture/Design/LLMArchitecture-p1-r0.md`.
      * **Action:** Ensure the structure is correct.
      * **Save:** `Architecture/Design/ExpertArchitecture-p1-r0.md`.

### Phase 3: Execution (The Design Rounds)

*Goal: Run the ADD Loop for the number M of Rounds defined in the Design Plan N.*

**For Round N (1 to N):**

1.  **Prompt:** `10-PromptRound.md`.
2.  **Context:** Provide `Expert-` requirements, `ExpertDesignPlan-pN.md`, and the current `ExpertArchitecture-pN-r(M-1).md`.
3.  **Templates:** Provide `TemplateRound.md` and `TemplateArchitecture.md`.
4.  **Output Handling:**
      * **Log:** Save the LLM reasoning (ADD Steps 1-7) as `Architecture/Rounds/LLMRound-pN-rM.md`.
      * **Design:** Save the updated doc as `Architecture/Design/LLMArchitecture-pN-rM.md`.
5.  **Refinement (Crucial Step):**
      * Review the design decisions. Correct any technical flaws (e.g., incorrect sync logic, missing encryption).
      * Save the refined log as `Architecture/Rounds/ExpertRound-pN-rM.md`.
      * Save the refined design as `Architecture/Design/ExpertArchitecture-pN-rM.md`.
      * Save new user stories to `Requirements/UserStories/ExpertUserStories-pN-rM.md` including in it the previous most recent set of user stories.
      * Save new attribute scenarios to `Requirements/Scenarios/ExpertQualityAttributesScenarios-pN-rM.md` including in it the previous most recent set of attribute scenarios.

**At the End of a Round:**
If new requirements were identified at the end of the Round M of Design Plan N
1. **Prioritization:**
   * **Prompt:** `11-PromptRecalculatePriorities.md` + Context: All most recent `Expert-` requirements and priorities + `ExpertArchitecture-pN-rM.md` + `TemplatePriorities.md`.
   * **Save:** `Requirements/LLMPriorities-pN-rM.md`.
   * **Action:** Adjust priorities based on business goals.
   * **Save:** `Requirements/ExpertPriorities-pN-rM.md`.
2. **Replan:**
   * **Prompt:** `12-PromptDesignReplan.md` + Context: All most recent `Expert-` requirements and priorities + `ExpertDesignPlan-pN.md` + `ExpertArchitecture-pN-rM.md`.
   * **Save:** `Architecture/LLMDesignPlan-p(N+1).md`.
   * **Action:** Review and refine the roadmap (Round goals).
   * **Save:** `Architecture/ExpertDesignPlan-p(N+1).md`.

If it is necessary to backtrack at the end of the Round M of Design Plan N to a Round P
1. **Backtrack:**
   * **Prompt:** `12-PromptDesignReplan.md` + Context: All most recent `Expert-` requirements and priorities + `ExpertDesignPlan-pN.md` + `ExpertArchitecture-pN-rP.md`.
   * **Save:** `Architecture/LLMDesignPlan-p(N+1).md`.
   * **Action:** Review and refine the roadmap (Round goals).
   * **Save:** `Architecture/ExpertDesignPlan-p(N+1).md`.

-----

## 4\. Deliverables & Repository Structure

You must submit a GitHub repository containing **both** the raw LLM outputs and your refined Expert versions, organized strictly as follows. **Ensure the root `README.md` of your repository contains the "Student, Tool & Consent Identification" table.**

```text
README.md (Must include Student Identification Table)
AttributeDrivenDesign/
GoogleDrive/
|── CaseStudyDescription.md (Provided file)
├── Architecture/
│   ├── ExpertDesignPlan[...].md
│   ├── LLMDesignPlan[...].md
│   ├── Design/
│   │   ├── ExpertArchitecture[...].md
│   │   └── LLMArchitecture[...]].md
│   └── Rounds/
│       ├── ExpertRound[...].md
│       └── LLMRound[...].md
└── Requirements/
    ├── ExpertPriorities[...].md
    ├── LLMPriorities[...].md
    ├── Constraints/
    │   ├── ExpertConstraints[...].md
    │   └── LLMConstraints[...].md
    ├── QualityAttributes/
    │   ├── ExpertQualityAttributes.md
    │   └── LLMQualityAttributes.md
    ├── Scenarios/
    │   ├── ExpertQualityAttributesScenarios[...].md
    │   ├── ExpertQualityAvailabilityScenarios.md
    │   ├── LLMQualityAvailabilityScenarios.md
    │   └── ... (Other attributes)
    ├── SystemContext/
    │   ├── ExpertSystemContext.md
    │   └── LLMSystemContext.md
    └── UserStories/
        ├── ExpertUserStories[...].md
        └── LLMUserStories[...].md
````

-----

## Appendix: Declaration of Consent for Data Use in Research

**Project Title:** Architecting a Distributed Storage System (Google Drive) with LLM Assistance
**Research Purpose:** To analyze the effectiveness of Large Language Models (LLMs) in supporting software architecture and the Attribute-Driven Design (ADD) process.

By typing **"YES"** in the **Student & Tool Identification** table at the beginning of this document, you grant permission for the data generated during this course project to be collected and used for academic research purposes.

**Conditions:**

1.  **Data Scope:** Data collected includes prompt history, architecture documents, decision logs, and refined artifacts generated during this project.
2.  **Anonymity:** All data will be strictly anonymized. Names, student numbers, and any other personal identifiers will be removed or hashed before the data is analyzed.
3.  **Voluntary Participation:** Participation in this data collection is voluntary. Choosing "NO" will **not** affect your grade, evaluation, or standing in the course in any way.
4.  **Usage:** The aggregated or anonymized results may be published in research papers, conference proceedings, or educational journals.

<!-- end list -->
