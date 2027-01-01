# RECAP: Report Engine for Cross-platform Analysis of Projects

*Agentic Project Status Reporting with RECAP: Design Science Approach to Cross-Platform Analysis and Synthesis*. This is a Bachelor thesis in Software Engineering and Management at the University of Gothenburg and Chalmers University of Technology.

RECAP is an LLM-powered system that collects project data scattered across different tools (four in this case) and publishes one status report (inside Confluence in this case). This repository describes the system and the study around it. The source code is private by agreement with the industry partner and the team members. The thesis is the public record of the work we did.

## What RECAP is

RECAP gathers project data from project management and workflow tools, in this case Jira, Confluence, Azure DevOps and Tempo, through API calls. The data goes through a LangGraph-orchestrated workflow of LLM agents, each of which has one role, dealing with risk, resources, progress, information mismatch, change detection, summary and quality assurance. The agents' summaries are combined into an HTML report from a template and published to a project page in Confluence through an Atlassian Forge app.

The system was researched, ideated, designed, built and evaluated with an IT company in Sweden. The company is called ABC in the thesis and in this README, as per the agreement with the company. It runs customer projects and keeps project data in the same tools RECAP reads. The work followed a design science research method with two engineering cycles. The evaluation included stakeholder interviews and a thematic analysis that produced the requirements, feedback on a prototype report, and a comparative user study with four participants.

![RECAP context diagram](images/context-diagram.png)
*Context diagram: RECAP and the external systems and actors it exchanges data with.*

## The problem RECAP aims to solve

Project data is fragmented. Tasks live in Jira, code and commits in Azure DevOps and GitHub, hours in Tempo, and scope and specifications in Confluence. Each tool shows part of a project. No tool shows the whole, and the tools do not combine their data.

Project managers at ABC described the same pattern in interviews. Status updates arrive in conversations and chat messages. Jira tickets are not always updated. When someone is away, the status is hard to reconstruct.

> "I cannot get the project status at all. [...] I just have to ask someone. I am a fact-based person. I would like to just go to the point and see facts. And I have a hard time finding the facts."
>
> Upper management participant

Prior work cited in the thesis shows the scale of the problem: in one study, 51% of completed Jira tasks were still unresolved on the platform. The interviews showed that the status a manager sees depends on their role and on which data the tools actually maintain. Time data was kept in better shape than most other data.

## What RECAP does to solve the problem

The pipeline has five stages:

![RECAP pipeline](images/pipeline.jpg)


1. **Data retrieval.** The server calls the APIs of Jira, Confluence, Tempo and Azure DevOps for one project at a time.

   | Source | Data |
   |---|---|
   | Jira | tickets, estimates, deadlines |
   | Confluence | scope definitions, customer specifications |
   | Tempo | hours spent on tasks, billable hours |
   | Azure DevOps | commits, tasks |

2. **Cleaning and structuring.** Processors turn raw API payloads into flat objects before any agent sees them. Jira issues keep nine fields: key, board type, project, status, summary, description, epic, sprint and comments. Tempo worklogs keep worklog ID, issue ID, total seconds, billable seconds, internal seconds, date, comment and a hashed author token. Missing values get explicit placeholder text so that the agents can see what is missing. Each specialised agent receives the full cleaned data set, so the processors decide what every agent reads.

3. **Multi-agent evaluation.** Each specialised agent assesses one area (see [The agents](#the-agents)). Agents update a shared workflow state and do not overwrite each other's data.

4. **Quality control.** A QA agent checks the combined output against the raw data. A report that fails QA is rejected and the reason is logged.

5. **Publication.** The Report Controller builds an HTML report from a template and uploads it to the project's Confluence page. Each agent's claims include the IDs of the commits, issues or tickets they come from for traceability.

The first page of the report is a high-level summary with a traffic-light status (green, yellow or red). Later pages give each agent's assessment in detail. The system does not take action, as it does not create tasks, close issues or fix bugs. It builds a report for a human person to read.

### What the processors do

**Jira.** Each raw issue becomes nine fields. The board type is normalised (`scrum` to `Scrum`, `kanban` to `Kanban`). Epic is resolved through a fallback chain: parent issue summary, parent key, then epic name. Missing fields are replaced with placeholder text rather than left undefined, and comments are reduced to their body strings. 

**Tempo.** Each worklog becomes eight fields. Internal seconds are calculated as total seconds minus billable seconds. The author account ID is replaced with a salted SHA-256 hash (ten characters, prefixed `user_`) when the anonymiser module is present; a missing ID becomes `user_unknown`.


### Architecture

![RECAP architecture](images/Architecture.png)
*Figure: RECAP architecture (Fig. 1 in the thesis).*

| Component | Role |
|---|---|
| Atlassian Forge app | The UI. Project selection and report generation inside Confluence. |
| Express.js server | Auth middleware, API routes, report controller, orchestration entry point. |
| Data collection | Four collectors (Jira, Tempo, Confluence, Azure DevOps), their processors, and a shared collection node. |
| LangGraph workflow | Stateful graph that runs the agents and the QA gate. |
| LLM provider | Model router on Azure Foundry. |
| Cosmos DB | Project configuration and access tokens. |
| Azure Blob Storage | Generated report HTML files. |
| Confluence Cloud | Final report page for each project. |

## From interviews to requirements

The first engineering cycle started with six semi-structured interviews at ABC: four participants from upper management (including the CEO) and two project managers. The interview guides covered how they learned project status, which metrics they used, what was missing, and what they thought of AI-generated reports. The team coded the transcripts, derived seven themes, and turned them into the requirements and constraints in the Software Requirements Specification (Appendix A of the thesis).

![Early requirement cards](images/requirement-cards.png)
*Early requirement cards drafted from the interview themes. They were input to the SRS; the final numbered requirements are in Appendix A of the thesis.*

The interviews shaped concrete design choices. The list of connected tools changed from Jira, GitHub and Confluence to Jira, Confluence, Azure DevOps and Tempo. The report gained a high-level overview with a traffic light on the first page. Traceable sources became a requirement.

## My contribution

RECAP was a six-person project. This section describes only the parts I did; the rest of the system was built by my teammates.

### Data collection: Jira and Tempo

I built the Jira and Tempo collectors end to end.

- **Jira.** Set up the module (npm project, environment variables for secrets, Axios connection to Jira). Fetched all boards for a domain and all tickets on a board. Split the code into a gateway, which handles all HTTP calls to Jira, and a service, after the logic started in one file. Built the issue processor: each raw issue becomes nine fields (key, board type, project, status, summary, description, epic, sprint, comments). Fixed Epic mapping, which returned empty for tickets parented by an Epic. Added Scrum and Kanban handling.
- **Tempo.** Axios connection with bearer authentication, paginated fetch for all worklogs, a service wrapper, and a processor. The processor calculates internal seconds (total minus billable) and replaces the author account ID with a salted SHA-256 hash. Moved the processor call into the service so worklogs were not processed twice.
- **Verification.** Wrote manual verification scripts, run against a live Jira and Tempo instance and against mock payloads: board discovery and mapping, single-board retrieval and processing, OAuth worklog fetch for a date range, the billable and internal split, account ID masking, and Scrum and Kanban handling with missing fields. The Tempo processor script checks its results against expected values. These are console-driven scripts, not a test framework.

### Tempo OAuth and the Forge app

- Replaced static tokens in the Tempo gateway and service with dynamic OAuth access tokens.
- Added the Connect to Tempo frontend handling in the Forge app, tested the connection, and changed the button text to "Connected" once authorised. Implemented and validated Tempo OAuth end to end.


### Token persistence and hand-off to the pipeline

- Saved the selected Atlassian site during Tempo login, stored the tokens in Cosmos DB, and fetched them back when a report ran.
- Implemented refresh-token regeneration and fixed a database save failure.
- Wired the Tempo credentials and tokens into the LangGraph initial state and the data collection node. I did not write the graph or the agent prompts; I connected the Tempo service to the node the orchestration already had.

### Research and project work

- **Interviews.** Conducted three of the six stakeholder interviews (the CEO, recorded as upper management, one other upper manager, and one project manager) and took notes.
- **Thematic analysis.** Proposed the two-coder reconciliation procedure the team used: two people code one transcript independently, compare codes, and agree on a final set before sub-themes and themes are derived.

- **Requirements.** Wrote early requirements from the interview themes; the nine cards shown above are one example of the requirements I extracted. They were input to the SRS; the final numbered requirements are in Appendix A of the thesis. Took part in the group session that turned the themes into the SRS requirements and constraints.

- **Diagrams.** Made the context diagram and the pipeline diagram in this README. Contributed to the architecture diagram (Fig. 1 in the thesis) as part of the group.
- **Meeting and decision log.** Kept a meeting and decisions log for all team meetings and a running list of questions for the supervisor meetings, so decisions and open questions stayed traceable between meetings.
- **Thesis.** Contributed to writing the thesis throughout and did the final editing.

## Design decisions

**Publish where managers already work.** Practitioner studies cited in the thesis report that software project managers prefer AI features inside their existing tools to standalone tools. RECAP delivers the report into Confluence rather than adding another dashboard. The UI is a Forge app, so it runs inside the Atlassian product the company already uses.

**Enforce traceability in every agent.** Interviewees said they would trust an AI-generated report only if they could see where the claims came from. Each agent prompt requires source IDs. The report lists the IDs of the commits, issues and tickets behind its claims, so a manager can check them.

**Clean and structure before the agents.** Raw API payloads are not passed to the agents. The processors reduce each Jira issue and Tempo worklog to the fields the agents assess. This matters because every specialised agent receives the full data set: every field kept is sent to the model on each agent call. Missing values are made explicit with placeholder text so that gaps in the source data reach the agents as gaps, not as empty values.

**Use LangGraph for a workflow that can loop.** The workflow is not a straight line. If QA rejects a report, the graph can return to an earlier state. LangGraph supports stateful, cyclic graphs. Raw data is held in the graph state for the length of the run because it is not written to a database.

**Host models in Azure.** Interviewees were open to cloud and local hosting and already used enterprise cloud AI. RECAP uses a model router on Azure Foundry inside the company's Azure environment. The router chooses among several models by query complexity, cost and performance. The team rejected local hosting.

**Use role-specific agents instead of rules.** The company's projects do not share one data structure. Rule-based processing breaks when fields are missing or shaped differently. Each agent is a structured prompt that gives the model one job, reasoning guidelines and an output format. The same LLM instance serves all agents. A narrower task also reduces hallucination.

**Keep project data volatile.** Fetched data stays in memory for one run and is deleted when the report is finished. Sensitive customer data is not stored long-term.

**Authenticate once per tool.** Each connected tool has its own OAuth application. When a project manager authorises access in the Forge app, the refresh token is stored. New access tokens are fetched without further interaction, so a report can be generated while the user is offline.

**Place a QA gate at the end.** The QA agent compares the report against the raw data and rejects it if claims lack evidence. The thesis notes one limit: an LLM that checks other LLM output can share their hallucination patterns. The QA agent is therefore configured strictly as a fact-checker.

## The agents

All agents except the Summary and QA agents receive the full data set and focus on different areas.

| Agent | What it assesses |
|---|---|
| Resource Assessment | Staffing needs and balance. Commit frequency against logged hours. Single points of failure. |
| Risk Assessment | Threats to project success from commits, technical debt and repeated bugs. Four categories: schedule, resources, technical, scope. Severity 1 to 5. |
| Progress Assessment | Manual status updates against actual code activity. Flags tasks marked on track with no matching work. Gives a more realistic completion view. |
| Information Mismatch | Cross-platform facts. A task done in Jira but not in DevOps, missing estimates, a story marked done with an unmerged pull request. |
| Change Detection | Difference between the decided plan and current execution. Scope creep, silent pivots, reopened tasks, a volatility index and churn rating. |
| Summary | Meta-analysis of the other agents' output. Produces the high-level overview and actionable advice on the first page. |
| QA (Integrity Validator and QA Auditor) | Checks the report and summary against raw data. Rejects reports without verifiable evidence. Output includes `passed-qa`, `integrity-score` and rejection reasons. |

## Evaluation

The thesis asked three questions:

- **RQ1:** What metrics and information does a project manager need to navigate project status across multiple development tools?
- **RQ2:** How can a project analytics system synthesise fragmented project data into actionable project-status reports?
- **RQ3:** How do project managers perceive the effectiveness and usefulness of the system?

**Method.** Design science research in two engineering cycles. The first cycle used the six interviews and an expert-opinion review with the company's industry supervisor. A prototype report went to the interview participants with three questions about visibility, meeting time and decision support. The second cycle produced the system. The final evaluation was a comparative user study with four participants at ABC. Each participant answered three questions for an ongoing project (*Are we on schedule for delivery? Are there any risks going forward? Are we spending more than planned?*), first with their current tools, then with RECAP. They then rated six claims on a 5-point scale (5 = strongly agree).

| Claim | Mean |
|---|---|
| The system allowed me to assess the project's progress more efficiently than current methods | 4.25 |
| The report contained the information I was looking for | 3.50 |
| I could quickly navigate to the information I was looking for | 4.00 |
| I trust the information in the report | 2.50 |
| The report gives enough information to support decision-making | 3.50 |
| The generated report could replace manual gathering of this information | 4.25 |

**Findings.**

- RECAP was useful when the source data was of good quality. A report cannot be better than the data it reads.
- The clearest use was risk. Participants found the risk highlights valid, including risks they knew about but had not documented.
- Project managers who already knew the project gained little from the report. Participants unfamiliar with the project were faster with the report and found information they had given up finding manually.
- Trust was the lowest score (2.50). Participants said they did not fully trust the Jira data the report was built from, so they distrusted the report too.
- Participants were neutral on completeness and decision support (3.50 each).

**Limitations.** One company, a small sample and four participants in the comparative study. The thesis notes selection bias and familiarity bias, and that the results are not statistically representative. The system also depends on data quality: missing or stale data in the source tools becomes missing or stale analysis.

## What is private and why

- **Source code.** Private by agreement with the industry partner, as well as among the team members. This repository contains no code.
- **Company identity.** The company is called ABC. The industry supervisor is not named, at their request.
- **Project data.** No real project data, credentials, prompts or generated reports from customer projects are included.
- **Thesis.** A link will be added when the thesis is published. The thesis contains the full requirements appendix, interview guides and evaluation details.

## Team and credits
**Authors:** 
- Muhamad Jawad Ahmad
- Ibrahim Alzoubi
- Carl-Johan Erikson
- Viktor Kolak
- Samuel Partain
- Rebecka Åkerblom

**University supervisor:** Viktor Kjellberg

**Industry partner:** ABC (anonymised as per their request)

**Thesis:** *Agentic Project Status Reporting with RECAP: Design Science Approach to Cross-Platform Analysis and Synthesis*. Link to be added on publication.