# # AI Agent Swarm and Graph Orchestration for an Unreal Engine 5 Life-Simulation Game

**Implementation blueprint**\
**Recommended stack:** LangGraph, Claude, Claude Code, Unreal Engine 5,
Unreal MCP, Git worktrees, PostgreSQL, and Unreal Automation Framework.

------------------------------------------------------------------------

## 1. Purpose

This document defines an implementation architecture for an AI-assisted
development system that builds an original, high-fidelity
life-simulation game in Unreal Engine 5.

The game may take inspiration from broad life-simulation
mechanics---character needs, relationships, homes, careers, autonomy,
and neighborhood progression---while using original code, characters,
art, names, and assets.

The orchestration system coordinates software-development agents. It
does not run the simulated game's NPCs. These are separate systems:

-   **Development swarm:** plans, writes, reviews, integrates, builds,
    and tests the game.
-   **Runtime NPC simulation:** controls characters and world behavior
    while the game is running.

Keep these systems separate in code, infrastructure, permissions, and
observability.

## 2. Architectural recommendation

Use a **supervisor-led LangGraph StateGraph** as the central workflow
orchestrator.

Use Claude models for planning, coding assistance, and review. Use
Claude Code sessions for repository-level implementation. Connect an
Unreal Editor instance through an Unreal MCP server for supported editor
operations.

Do not begin with an unrestricted swarm in which every agent can edit
every file or operate the same editor session. Unreal projects contain
shared C++ interfaces, asset references, Blueprint dependencies,
generated files, and editor state. Uncoordinated parallel changes can
create difficult-to-diagnose conflicts.

The supervisor should assign bounded tasks, track dependencies, enforce
ownership, and require validation before integration.

### High-level architecture

``` mermaid
flowchart TD
    U[Game feature request] --> I[Intake and requirements]
    I --> P[Planner]
    P --> G[Dependency graph and task queue]
    G --> S[Supervisor / LangGraph router]

    S --> A1[Architecture agent]
    S --> A2[World and environment agent]
    S --> A3[Character systems agent]
    S --> A4[Gameplay systems agent]
    S --> A5[UI and UX agent]
    S --> A6[QA and test agent]

    A1 --> R[Review and integration]
    A2 --> R
    A3 --> R
    A4 --> R
    A5 --> R
    A6 --> R

    R --> B[Unreal build]
    B --> T[Automated tests]
    T --> D{Pass?}
    D -->|No| F[Failure diagnosis and bounded repair]
    F --> S
    D -->|Yes| H[Human approval]
    H -->|Approved| M[Merge and milestone]
    H -->|Changes requested| S

    R <--> C[Git branches and worktrees]
    B <--> E[Unreal Engine 5]
    E <--> MCP[Unreal MCP server]
```

### Responsibilities by layer

  -----------------------------------------------------------------------
  Layer                               Responsibility
  ----------------------------------- -----------------------------------
  LangGraph                           Workflow state, routing, retries,
                                      checkpoints, human approval

  Supervisor                          Assign tasks, enforce dependencies
                                      and file ownership

  Claude                              Reasoning, planning, code
                                      generation, review

  Claude Code                         Repository-level coding and command
                                      execution

  Git                                 Branches, worktrees, commits,
                                      merges, rollback

  Unreal MCP                          Supported editor operations through
                                      MCP tools

  Unreal Engine                       Game runtime, assets, compilation,
                                      editor and automation

  PostgreSQL                          Durable task, run, approval, and
                                      audit records

  Observability                       Trace agent runs, tool calls, build
                                      failures, and costs
  -----------------------------------------------------------------------

## 3. Recommended agent roles

Start with a small set of clearly scoped agents. Add more only when the
workload justifies the coordination cost.

### 3.1 Project supervisor

**Purpose:** Own the workflow, not every implementation detail.

Responsibilities: - Interpret the feature request. - Confirm acceptance
criteria and constraints. - Create tasks with explicit inputs and
outputs. - Check task dependencies and file ownership. - Route tasks to
the right specialist. - Track status, retries, and blockers. - Request
human approval for risky changes. - Ensure the final result has build
and test evidence.

The supervisor should not silently mark work complete because an agent
says it is complete. It should require evidence such as a commit,
changed-file list, build result, or test result.

### 3.2 Architecture agent

Responsibilities: - Define module boundaries and interfaces. - Maintain
architecture decision records. - Review dependency direction. - Identify
shared interfaces before parallel implementation. - Prevent circular
dependencies and unnecessary coupling.

Expected outputs: - Short design proposal. - Header/API contract. -
Dependency notes. - Risks and migration plan.

### 3.3 World and environment agent

Responsibilities: - Build neighborhood layout and environment systems. -
Work on landscape, roads, building shells, lighting, and procedural
placement. - Use Unreal PCG where it is appropriate. - Keep source
assets and generated assets organized. - Avoid editing shared gameplay
interfaces without an assigned task.

### 3.4 Character systems agent

Responsibilities: - Character data model. - Needs and motives. -
Personality traits. - Character progression. - Animation and interaction
hooks. - Save/load representation for character state.

### 3.5 Gameplay systems agent

Responsibilities: - Interaction framework. - Object affordances. -
Autonomy and decision selection. - Relationships and social
interactions. - Career and economy mechanics. - Time and event systems.

### 3.6 UI and UX agent

Responsibilities: - HUD and menus. - Character creation screens. - Needs
and relationship panels. - Interaction menus. - Accessibility and input
navigation. - UI integration with gameplay interfaces.

### 3.7 QA and test agent

Responsibilities: - Convert acceptance criteria into tests. - Run
available automated tests. - Reproduce defects. - Capture logs and
failure evidence. - Verify that a repair addresses the reported
defect. - Report untested behavior honestly.

QA should be able to inspect code and run tests, but should not
independently rewrite a feature while also acting as its reviewer.
Assign repair work to the owning implementation agent or a separate
repair task.

## 4. LangGraph workflow

Use a typed state object and explicit nodes. Keep workflow state
serializable so runs can be checkpointed and resumed.

### 4.1 Suggested graph nodes

  -----------------------------------------------------------------------
  Node                    Input                   Output
  ----------------------- ----------------------- -----------------------
  `intake`                User feature request    Normalized requirement

  `plan`                  Requirement and project Tasks, dependencies,
                          context                 acceptance criteria

  `validate_plan`         Proposed task graph     Approved plan or
                                                  clarification request

  `route`                 Ready tasks             Agent assignments

  `execute`               Assigned task           Patch, commit, report

  `review`                Patch and task contract Review decision

  `integrate`             Approved changes        Integration branch

  `build`                 Integration branch      Build result and logs

  `test`                  Build artifact          Test result and
                                                  evidence

  `diagnose`              Failure data            Root-cause hypothesis
                                                  and repair task

  `human_approval`        Validated milestone     Approval or requested
                                                  changes

  `complete`              Approved milestone      Final report and
                                                  artifacts
  -----------------------------------------------------------------------

### 4.2 State schema

A starting Python schema might look like this:

``` python
from typing import Literal, TypedDict


class Task(TypedDict):
    task_id: str
    title: str
    description: str
    owner: str
    dependencies: list[str]
    files_allowed: list[str]
    acceptance_criteria: list[str]
    status: Literal[
        "blocked", "ready", "running", "review",
        "approved", "failed", "complete"
    ]
    branch: str | None
    commit_sha: str | None
    evidence: list[str]


class WorkflowState(TypedDict):
    run_id: str
    feature_request: str
    requirements: list[str]
    tasks: list[Task]
    active_task_ids: list[str]
    build_status: str
    test_status: str
    failure_summary: str | None
    approval_status: str
    final_report: str | None
```

In production, validate state at graph boundaries. Store large logs and
artifacts in object storage or the build system, and keep references in
graph state rather than embedding large files in checkpoints.

### 4.3 Routing rules

-   Only tasks whose dependencies are complete may run.
-   Tasks that modify the same files must be serialized unless the
    changes are isolated by a deliberate interface or generated output
    boundary.
-   A task must have a named owner.
-   Every task must list allowed files or directories.
-   Every implementation task must include acceptance criteria.
-   Review failures return to the owning agent with concrete findings.
-   Build failures route to diagnosis before another implementation
    attempt.
-   Retry limits must be finite. Escalate repeated failures to a human.
-   Human approval is required before destructive operations, broad
    refactors, asset deletion, or changes to project-wide build
    configuration.

## 5. Parallel execution and repository isolation

Use Git worktrees or isolated clones for concurrent coding agents.

Example layout:

``` text
life-sim/
  main/
  worktrees/
    character-systems/
    gameplay-systems/
    world-environment/
    ui/
    tests/
```

Recommended rules:

1.  Each agent receives its own branch and worktree.
2.  The supervisor assigns a bounded set of files to each task.
3.  Agents do not edit the same shared interface concurrently.
4.  Shared API changes are proposed by the architecture agent and
    integrated before dependent work begins.
5.  Generated Unreal files and local editor state are not casually
    committed.
6.  The integration process checks the diff, compiles, and runs tests
    before merging.
7.  Large binary assets require an explicit asset workflow and
    appropriate Git LFS configuration.

Do not let several agents independently operate one live Unreal Editor
session. Treat editor state as a shared, serialized resource.
Parallelize code writing, asset research, test authoring, and
independent content preparation; queue editor mutations that target the
same project or editor instance.

## 6. Unreal Engine integration

Use the Unreal MCP server as a controlled tool boundary between agents
and Unreal Editor.

The exact tool names and capabilities depend on the MCP server and
version installed. Discover and inspect the server's available tools at
setup time. Do not assume every server can create or fully edit every
Blueprint, animation graph, material, or asset type.

### Suggested permission tiers

  -----------------------------------------------------------------------
  Tier                    Access                  Examples
  ----------------------- ----------------------- -----------------------
  Read                    Inspect project and     List assets, inspect
                          editor state            actors, read logs

  Safe write              Reversible editor       Create test actors,
                          changes                 adjust a test level

  Build/test              Compile and run         Build target, run
                          approved tests          automation tests

  Restricted write        High-impact changes     Delete assets, alter
                                                  project settings,
                                                  migrate content
  -----------------------------------------------------------------------

Require approval for restricted write operations.

### Integration pattern

1.  The agent creates or modifies source code in its isolated worktree.
2.  The agent submits a change report and commit.
3.  CI or a build worker checks the code.
4.  An approved editor worker performs required Unreal Editor operations
    through MCP.
5.  The build and test worker records results.
6.  The supervisor updates the graph state.

Use the editor's Python scripting or editor utility capabilities only
where supported by the installed Unreal version and plugin
configuration. Keep game logic in maintainable C++ or Blueprints rather
than hiding core mechanics in one-off automation scripts.

## 7. Development swarm versus runtime NPC AI

This distinction is essential.

### Development swarm

Runs during development and coordinates engineering work. It can use
LLMs, LangGraph, Claude Code, MCP tools, Git, and build infrastructure.

### Runtime NPC simulation

Runs inside the shipped game. It should initially use deterministic,
testable game systems:

-   Utility AI for choosing goals and actions.
-   Behavior Trees or State Trees for action execution.
-   Gameplay Tags for capabilities and state.
-   Gameplay Ability System where its complexity is justified.
-   Event-driven updates for relationships, needs, and world events.
-   Navigation and perception systems for movement and awareness.

Do not make every NPC decision depend on a remote LLM call. That would
introduce latency, operating cost, connectivity requirements, and
nondeterministic behavior. LLM-driven dialogue or optional high-level
planning can be evaluated later, behind strict budgets and fallbacks.

## 8. Persistence and observability

### Persistence

Use a LangGraph-compatible checkpointer for workflow checkpoints.
PostgreSQL is a practical durable store for: - Run metadata. - Task
state. - Agent assignment. - Approval records. - Build and test
references. - Audit history.

Do not use graph checkpoints as the only record of source code or build
artifacts. Git and the build artifact store remain the source of truth
for those outputs.

### Observability

Record at minimum: - Run ID and task ID. - Agent and model used. -
Prompt or instruction version. - Tool calls and outcomes. - Changed
files and commit SHA. - Token usage and estimated cost. - Build duration
and result. - Test names, results, and logs. - Retry count and failure
reason. - Human approvals and overrides.

Use tracing to inspect graph execution and model/tool behavior. Keep
secrets out of prompts, logs, and task descriptions.

## 9. Security and reliability controls

-   Store API keys and credentials in a secrets manager or
    environment-specific secret store.
-   Give agents the minimum repository and tool permissions needed.
-   Use separate credentials for read-only inspection and editor
    mutation.
-   Do not expose arbitrary shell execution through an unrestricted MCP
    tool.
-   Validate tool arguments and restrict filesystem paths.
-   Require human approval before deleting assets, force-pushing,
    changing production credentials, or running destructive scripts.
-   Keep a record of tool actions.
-   Set per-task timeouts, token budgets, and retry limits.
-   Treat model output, repository content, and tool responses as
    untrusted input.
-   Pin versions of Unreal, plugins, MCP servers, Python packages, and
    orchestration dependencies.
-   Test upgrades in a separate branch before adopting them.

## 10. Suggested repository structure

``` text
life-sim/
├── Game/
│   └── UnrealProject/
│       ├── Config/
│       ├── Content/
│       ├── Plugins/
│       └── Source/
├── orchestration/
│   ├── app/
│   │   ├── graph.py
│   │   ├── state.py
│   │   ├── nodes/
│   │   ├── routing/
│   │   └── policies/
│   ├── agents/
│   │   ├── supervisor/
│   │   ├── architecture/
│   │   ├── world/
│   │   ├── character/
│   │   ├── gameplay/
│   │   ├── ui/
│   │   └── qa/
│   ├── prompts/
│   ├── tests/
│   └── pyproject.toml
├── mcp/
│   ├── configuration/
│   └── policies/
├── docs/
│   ├── architecture/
│   ├── decisions/
│   └── feature-specs/
├── scripts/
├── .github/
│   └── workflows/
└── README.md
```

Keep orchestration code outside the Unreal game's runtime modules. The
orchestration service is a development tool and should not become a
runtime dependency of the shipped game.

## 11. Implementation phases

### Phase 1 --- Establish the Unreal project

Deliverables: - Unreal Engine version selected and pinned. - C++
third-person project created. - Source control configured. - Build
target compiles on a clean checkout. - A small test level opens and
runs. - Basic automated test can execute.

Exit criteria: a clean checkout can be built and launched by the
documented process.

### Phase 2 --- Establish the MCP connection

Deliverables: - MCP server installed and version pinned. - Claude Code
can discover the server tools. - Read-only editor inspection works. -
One safe editor operation succeeds. - Tool permissions and logs are
documented.

Exit criteria: a controlled test actor can be created in a designated
test level, verified, and removed through an approved process.

### Phase 3 --- Build the LangGraph supervisor

Deliverables: - Typed workflow state. - Intake and planning nodes. -
Dependency-aware task routing. - Checkpoint persistence. - Retry and
timeout policies. - Human approval interrupt.

Exit criteria: a sample feature request can be planned, routed,
checkpointed, resumed, and reported.

### Phase 4 --- Add isolated coding agents

Deliverables: - Agent role instructions. - Git worktree creation and
cleanup. - File ownership policy. - Patch and commit reporting. - Review
and integration workflow.

Exit criteria: two independent tasks can be implemented concurrently
without editing the same files, then integrated and built.

### Phase 5 --- Add build and test feedback

Deliverables: - Automated Unreal build. - Test execution and log
capture. - Failure classification. - Bounded repair loop. - Human
escalation after retry limits.

Exit criteria: an intentionally introduced test failure is detected,
reported, repaired, and verified.

### Phase 6 --- Build the first playable neighborhood

Recommended feature sequence: 1. Player movement and camera. 2. One
small neighborhood block. 3. One enterable home. 4. Character creation
prototype. 5. Character needs and time progression. 6. Basic object
interactions. 7. One NPC with a daily routine. 8. Relationship
interactions. 9. Save and load. 10. A playable vertical slice with a
complete short gameplay loop.

The first milestone should be a small, polished playable area. Do not
start by generating a huge city or implementing every simulation system
at once.

## 12. First vertical-slice acceptance criteria

The first playable vertical slice should demonstrate:

-   The player can control a character in a small neighborhood.
-   The character can enter and leave a home.
-   The character has a small set of needs that change over time.
-   At least one NPC follows a basic schedule.
-   The player can interact with at least three objects.
-   An interaction changes character state in a visible and testable
    way.
-   The game can save and reload the relevant state.
-   The project builds from a clean checkout.
-   The core loop can be tested without a live LLM connection.

The last criterion is important: the game must remain playable if the
development swarm or an optional AI service is offline.

## 13. Initial build backlog

  ------------------------------------------------------------------------
  ID                Task               Owner             Dependency
  ----------------- ------------------ ----------------- -----------------
  ORCH-001          Create Unreal C++  Architecture      None
                    project and clean                    
                    build                                

  ORCH-002          Configure source   Supervisor        ORCH-001
                    control and                          
                    worktrees                            

  ORCH-003          Install and        Integration       ORCH-001
                    validate Unreal                      
                    MCP                                  

  ORCH-004          Define typed       Orchestration     None
                    LangGraph state                      

  ORCH-005          Implement intake   Orchestration     ORCH-004
                    and planner nodes                    

  ORCH-006          Implement          Orchestration     ORCH-005
                    dependency-aware                     
                    routing                              

  ORCH-007          Add checkpoint     Orchestration     ORCH-004
                    persistence                          

  ORCH-008          Add task-scoped    Agent engineering ORCH-002,
                    coding workers                       ORCH-006

  ORCH-009          Add patch review   Agent engineering ORCH-008
                    and integration                      

  ORCH-010          Add Unreal build   QA                ORCH-001
                    and test nodes                       

  GAME-001          Implement player   Gameplay          ORCH-001
                    movement and                         
                    camera                               

  GAME-002          Create a small     World             ORCH-001
                    neighborhood block                   

  GAME-003          Define character   Character         ORCH-001
                    state model                          

  GAME-004          Implement needs    Gameplay          GAME-003
                    and time                             
                    progression                          

  GAME-005          Implement object   Gameplay          GAME-001
                    interaction                          
                    framework                            

  GAME-006          Implement one NPC  Character         GAME-003,
                    routine                              GAME-004

  GAME-007          Implement          Architecture      GAME-003,
                    save/load for                        GAME-004
                    vertical slice                       
  ------------------------------------------------------------------------

## 14. Definition of done for every agent task

A task is complete only when it includes:

1.  A concise summary of what changed.
2.  The exact files changed.
3.  The branch and commit SHA.
4.  The acceptance criteria addressed.
5.  Build and test commands executed.
6.  Actual build and test results.
7.  Known limitations and follow-up work.
8.  Any Unreal Editor actions performed through MCP.
9.  Any required human decision.

An agent's statement that its code is complete is not sufficient
evidence of a successful implementation.

## 15. Practical starting configuration

Start with: - One LangGraph supervisor. - Three implementation workers:
gameplay, character, and world. - One architecture/reviewer role. - One
QA worker. - One serialized Unreal Editor/MCP worker. - One
integration/build worker.

This is enough to validate the architecture. Increase parallelism only
after the worktree, task ownership, and integration process are
reliable.

Use Claude Code for repository work and the Anthropic API for
LangGraph-controlled model calls where appropriate. Avoid assuming that
a Claude Code session and an API-driven LangGraph agent share session
state or tools automatically; explicitly define how context,
credentials, task instructions, and artifacts move between them.

## 16. Official references to verify during implementation

Product APIs and integrations change. Confirm current documentation,
supported versions, and plugin availability before pinning dependencies.

-   LangGraph documentation: https://langchain-ai.github.io/langgraph/
-   LangGraph persistence:
    https://langchain-ai.github.io/langgraph/concepts/persistence/
-   LangGraph human-in-the-loop:
    https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/
-   Claude Code documentation:
    https://docs.anthropic.com/en/docs/claude-code/overview
-   Anthropic API documentation: https://docs.anthropic.com/
-   Unreal Engine documentation:
    https://dev.epicgames.com/documentation/en-us/unreal-engine
-   Unreal Engine Python API:
    https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api
-   Unreal Engine Automation System:
    https://dev.epicgames.com/documentation/en-us/unreal-engine/automation-system-in-unreal-engine
-   Model Context Protocol: https://modelcontextprotocol.io/

------------------------------------------------------------------------

## Final recommendation

Build the development platform as a **LangGraph-supervised, checkpointed
workflow with isolated Claude Code workers and a serialized Unreal MCP
editor gateway**.

The first engineering objective is not a large autonomous swarm. It is a
reliable end-to-end pipeline that can take one bounded feature,
implement it in an isolated branch, integrate it, compile the Unreal
project, run tests, and produce evidence for approval. Once that works
consistently, expand the agent roles and parallel task capacity.
