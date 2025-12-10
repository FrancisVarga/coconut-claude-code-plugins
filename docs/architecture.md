# Coconut Plugins Architecture

Visual diagrams of the plugin collection architecture and workflows.

## Collection Overview

```mermaid
flowchart TB
    subgraph Collection["Coconut Claude Code Plugins"]
        direction TB

        subgraph CW["coconut-commit-work v0.2.0"]
            CW_CMD["/commit-work"]
            CW_A1["commit-analyzer"]
            CW_A2["commit-executor"]
        end

        subgraph CR["coconut-rules v3.0.0"]
            CR_CMD1["/add-rule"]
            CR_CMD2["/list-rules"]
            CR_CMD3["/organize"]
            CR_CMD4["/retrospective"]
            CR_A1["session-analyzer"]
            CR_A2["rule-reviewer"]
            CR_A3["rules-organizer"]
            CR_A4["knowledge-updater"]
            CR_S1["retrospective-process"]
            CR_S2["concise-rule-writing"]
            CR_S3["rules-management"]
        end

        subgraph CWF["coconut-workflow v0.1.0"]
            CWF_CMD["/create"]
            CWF_A1["workflow-validator"]
            CWF_S1["workflow-creation"]
        end
    end

    User((User)) --> CW_CMD
    User --> CR_CMD1
    User --> CR_CMD2
    User --> CR_CMD3
    User --> CR_CMD4
    User --> CWF_CMD
```

## coconut-commit-work Flow

```mermaid
flowchart TD
    subgraph Input["Input Phase"]
        A["/commit-work"] --> B{Parse Arguments}
        B --> |--dry-run| DRY[Dry Run Mode]
        B --> |--no-push| NOPUSH[No Push Mode]
        B --> |default| NORMAL[Normal Mode]
    end

    subgraph Template["Template Setup"]
        DRY --> C{Check .github/COMMIT_TEMPLATE}
        NOPUSH --> C
        NORMAL --> C
        C --> |Missing| D[Create Template]
        C --> |Exists| E[Use Existing]
        D --> F[Get git config]
        E --> F
    end

    subgraph Gather["Gather Changes"]
        F --> G[git status --porcelain]
        G --> H[git diff HEAD --stat]
        H --> I[git ls-files --others]
        I --> J{Changes Found?}
        J --> |No| EXIT1[Exit: No changes]
    end

    subgraph Analysis["Parallel Analysis Phase"]
        J --> |Yes| K{Large Changeset?}
        K --> |>10 files| L1["commit-analyzer 1"]
        K --> |>10 files| L2["commit-analyzer 2"]
        K --> |>10 files| L3["commit-analyzer 3"]
        K --> |<=10 files| L4["commit-analyzer"]

        L1 --> M[Merge Results]
        L2 --> M
        L3 --> M
        L4 --> M
    end

    subgraph Grouping["Semantic Grouping"]
        M --> N[Group by Feature]
        N --> O[Group by Layer]
        O --> P[Pair with Tests]
        P --> Q[Isolate Config]
        Q --> R[Separate Docs]
        R --> S[Ordered Commit Groups]
    end

    subgraph DryRunOutput["Dry Run Output"]
        S --> T{Dry Run?}
        T --> |Yes| U[Show Proposed Groups]
        U --> V[Show Messages]
        V --> EXIT2[Exit: Preview Only]
    end

    subgraph Execution["Sequential Execution Phase"]
        T --> |No| W["commit-executor 1"]
        W --> X{Success?}
        X --> |Yes| Y["commit-executor 2"]
        X --> |No| ERR1[Report Error]
        Y --> Z["commit-executor N"]
        Z --> AA[All Commits Done]
    end

    subgraph Push["Push Phase"]
        AA --> BB{--no-push?}
        BB --> |Yes| CC[Skip Push]
        BB --> |No| DD[git push origin branch]
        DD --> EE{Push Success?}
        EE --> |No| FF[git push -u origin branch]
        EE --> |Yes| GG[Report Success]
        FF --> GG
        CC --> GG
    end

    subgraph Summary["Summary"]
        GG --> HH[Number of Commits]
        HH --> II[List Subjects]
        II --> JJ[Push Status]
    end
```

## commit-analyzer Agent Flow

```mermaid
flowchart TD
    subgraph Input["Input"]
        A[Changed Files] --> B[Read File Contents]
    end

    subgraph Inventory["Inventory Changes"]
        B --> C[List Modified Files]
        C --> D[List Added Files]
        D --> E[List Deleted Files]
        E --> F[Note Change Nature]
    end

    subgraph Relationships["Identify Relationships"]
        F --> G{Same Feature?}
        G --> |Yes| H[Group Together]
        G --> |No| I{Test + Implementation?}
        I --> |Yes| J[Pair Together]
        I --> |No| K{Same Layer?}
        K --> |Yes| L[Consider Grouping]
        K --> |No| M[Separate Commits]
    end

    subgraph Classification["Type Classification"]
        H --> N{Change Type?}
        J --> N
        L --> N
        M --> N

        N --> |New functionality| O["✨ feat"]
        N --> |Bug fix| P["🐛 fix"]
        N --> |Documentation| Q["📝 docs"]
        N --> |Formatting| R["💄 style"]
        N --> |Restructure| S["♻️ refactor"]
        N --> |Tests| T["✅ test"]
        N --> |Maintenance| U["🔧 chore"]
        N --> |Performance| V["⚡ perf"]
        N --> |CI/CD| W["👷 ci"]
        N --> |Build| X["📦 build"]
    end

    subgraph Output["Generate Output"]
        O --> Y[Create Commit Group]
        P --> Y
        Q --> Y
        R --> Y
        S --> Y
        T --> Y
        U --> Y
        V --> Y
        W --> Y
        X --> Y

        Y --> Z[Add Files List]
        Z --> AA[Generate Subject Line]
        AA --> BB[Write User Story]
        BB --> CC[List What Changed]
        CC --> DD[Define Acceptance Criteria]
        DD --> EE[Add Technical Notes]
    end
```

## commit-executor Agent Flow

```mermaid
flowchart TD
    subgraph Input["Input"]
        A[Files to Stage] --> B[Commit Message]
        B --> C[Group Identifier]
    end

    subgraph Stage["Stage Files"]
        C --> D["git add file1 file2 ..."]
        D --> E{Stage Success?}
        E --> |No| F[Report Failed Files]
        F --> ERR[Return Error]
    end

    subgraph Verify["Verify Staging"]
        E --> |Yes| G["git diff --cached --stat"]
        G --> H{Expected Files?}
        H --> |No| I[Warning: Unexpected Files]
    end

    subgraph Commit["Execute Commit"]
        H --> |Yes| J["git commit -m 'message'"]
        I --> J
        J --> K{Commit Success?}
        K --> |No| L[Report Error]
        L --> ERR2[Return Error]
    end

    subgraph VerifyCommit["Verify Commit"]
        K --> |Yes| M["git log -1 --oneline"]
        M --> N[Extract Hash]
        N --> O[Confirm Subject]
    end

    subgraph Result["Return Result"]
        O --> P["✅ SUCCESS"]
        P --> Q[Commit Hash]
        Q --> R[Files Committed Count]
        ERR --> S["❌ FAILED"]
        ERR2 --> S
    end
```

## coconut-rules Flow

```mermaid
flowchart TD
    subgraph AddRule["/add-rule Flow"]
        AR1["/add-rule [description]"] --> AR2{Rule Type?}
        AR2 --> |Security/Universal| AR3[Add to CLAUDE.md]
        AR2 --> |Domain-specific| AR4[Add to .claude/rules/]
        AR3 --> AR5[Inline Critical Section]
        AR4 --> AR6[Context File]
    end

    subgraph ListRules["/list-rules Flow"]
        LR1["/list-rules"] --> LR2[Read CLAUDE.md]
        LR2 --> LR3[Scan .claude/rules/]
        LR3 --> LR4[Show Structure]
        LR4 --> LR5[Report Issues]
    end

    subgraph Organize["/organize Flow"]
        OR1["/organize"] --> OR2[Analyze Current Structure]
        OR2 --> OR3["rules-organizer Agent"]
        OR3 --> OR4[Identify Categories]
        OR4 --> OR5[Move to Context Files]
        OR5 --> OR6[Update CLAUDE.md Table]
    end

    subgraph Retrospective["/retrospective Flow"]
        RT1["/retrospective"] --> RT2{Parse Depth}
        RT2 --> |quick| RT3[Quick Analysis]
        RT2 --> |deep| RT4[Deep Analysis]
        RT2 --> |ultrathink| RT5[Full Analysis]

        RT3 --> RT6[Parallel Agent Execution]
        RT4 --> RT6
        RT5 --> RT6

        RT6 --> RT7["session-analyzer"]
        RT6 --> RT8["rule-reviewer"]
        RT6 --> RT9["knowledge-updater"]

        RT7 --> RT10[Merge Results]
        RT8 --> RT10
        RT9 --> RT10

        RT10 --> RT11{--dry-run?}
        RT11 --> |Yes| RT12[Show Proposed Changes]
        RT11 --> |No| RT13[Apply Changes]
        RT13 --> RT14[Update Rules]
        RT13 --> RT15[Update Knowledge Graph]
        RT13 --> RT16[Save to .claude/retrospectives/]
    end
```

## Context-Based Loading

```mermaid
flowchart LR
    subgraph Before["Before: All Rules Load"]
        B1["@rules/frontend.md"] --> LOAD1[Always Loaded]
        B2["@rules/backend.md"] --> LOAD1
        B3["@rules/devops.md"] --> LOAD1
        B4["@rules/testing.md"] --> LOAD1
        LOAD1 --> WASTE[Wasted Tokens]
    end

    subgraph After["After: Context-Based"]
        A1[CLAUDE.md] --> CRITICAL[Critical Rules]
        CRITICAL --> |"20 lines"| ALWAYS[Always Loaded]

        A2[".claude/rules/"] --> CONTEXT{Current Context?}
        CONTEXT --> |Python work| PY[python.md]
        CONTEXT --> |React work| TS[typescript.md]
        CONTEXT --> |Docker work| DK[docker.md]
        CONTEXT --> |Other| SKIP[Not Loaded]
    end
```

## coconut-workflow Flow

```mermaid
flowchart TD
    subgraph Start["/create Flow"]
        A["/create [optional desc]"] --> B{Description Provided?}
        B --> |Yes| C[Parse Initial Requirements]
        B --> |No| D[Start Discovery Dialogue]
    end

    subgraph Discovery["Requirements Gathering"]
        C --> E[Ask Clarifying Questions]
        D --> E
        E --> F[Understand Purpose]
        F --> G[Identify Triggers]
        G --> H[Define Steps]
        H --> I[Specify Output]
    end

    subgraph Decision["Scope Decision"]
        I --> J{Complexity Assessment}
        J --> |Simple| K[Create Workflow]
        J --> |Complex| L[Suggest Plugin]

        K --> M[Single Command]
        L --> N[Multiple Components]
    end

    subgraph WorkflowPath["Workflow Creation"]
        M --> O[Generate .claude/commands/name.md]
        O --> P[Add Frontmatter]
        P --> Q[Write Steps]
        Q --> R["workflow-validator Agent"]
        R --> S{Valid?}
        S --> |No| T[Fix Issues]
        T --> R
        S --> |Yes| U[Save Workflow]
    end

    subgraph PluginPath["Plugin Suggestion"]
        N --> V[Explain Why Plugin Needed]
        V --> W[Outline Components]
        W --> X[Offer to Create Plugin]
    end

    subgraph Output["Completion"]
        U --> Y[Explain Usage]
        Y --> Z[Show Example]
        X --> AA[Next Steps]
    end
```

## Workflow vs Plugin Decision Tree

```mermaid
flowchart TD
    A[New Automation Request] --> B{Single Purpose?}
    B --> |No| PLUGIN[Create Plugin]
    B --> |Yes| C{Needs Persistent State?}
    C --> |Yes| PLUGIN
    C --> |No| D{One-shot Execution?}
    D --> |No| PLUGIN
    D --> |Yes| E{Project Specific?}
    E --> |No| PLUGIN
    E --> |Yes| F{Needs Hooks?}
    F --> |Yes| PLUGIN
    F --> |No| G{Needs Multiple Agents?}
    G --> |Yes| PLUGIN
    G --> |No| H{Needs MCP Integration?}
    H --> |Yes| PLUGIN
    H --> |No| WORKFLOW[Create Workflow]

    WORKFLOW --> W1[".claude/commands/name.md"]
    PLUGIN --> P1["plugin-name/.claude-plugin/"]
```

## Plugin Component Hierarchy

```mermaid
flowchart TB
    subgraph Plugin["Plugin Structure"]
        direction TB
        PJ["plugin.json"] --> |defines| META[Metadata]

        subgraph Commands["Commands (User-Invoked)"]
            CMD1["command1.md"]
            CMD2["command2.md"]
        end

        subgraph Agents["Agents (Autonomous)"]
            AGT1["agent1.md"]
            AGT2["agent2.md"]
        end

        subgraph Skills["Skills (On-Demand)"]
            SKL1["skill1/SKILL.md"]
            SKL2["skill2/SKILL.md"]
        end

        subgraph Hooks["Hooks (Event-Triggered)"]
            HK1["PreToolUse"]
            HK2["PostToolUse"]
            HK3["Stop"]
        end
    end

    USER((User)) --> |invokes| Commands
    Commands --> |spawns| Agents
    Commands --> |loads| Skills
    Agents --> |can load| Skills
    EVENTS((Events)) --> |triggers| Hooks
```

## Execution Model Comparison

```mermaid
flowchart LR
    subgraph Sequential["Sequential Execution"]
        S1[Task 1] --> S2[Task 2]
        S2 --> S3[Task 3]
        S3 --> S4[Task 4]
        S4 --> S5[Done]
    end

    subgraph Parallel["Parallel Execution"]
        P1[Task 1] --> P5[Merge]
        P2[Task 2] --> P5
        P3[Task 3] --> P5
        P4[Task 4] --> P5
        P5 --> P6[Done]
    end

    subgraph Hybrid["Hybrid (coconut-commit-work)"]
        H1[Analyze 1] --> H5[Merge Analysis]
        H2[Analyze 2] --> H5
        H3[Analyze 3] --> H5
        H5 --> H6[Execute 1]
        H6 --> H7[Execute 2]
        H7 --> H8[Execute 3]
        H8 --> H9[Done]
    end
```

## Data Flow

```mermaid
flowchart TD
    subgraph Sources["Data Sources"]
        GIT[Git Repository]
        FILES[Project Files]
        CONFIG[.claude/ Config]
    end

    subgraph Processing["Processing"]
        GIT --> |status, diff| CW[coconut-commit-work]
        FILES --> |read content| CW

        CONFIG --> |CLAUDE.md| CR[coconut-rules]
        CONFIG --> |.claude/rules/| CR

        CONFIG --> |.claude/commands/| CWF[coconut-workflow]
    end

    subgraph Outputs["Outputs"]
        CW --> |commits| COMMITS[Git Commits]
        CW --> |push| REMOTE[Remote Repository]

        CR --> |update| CLAUDE_MD[CLAUDE.md]
        CR --> |create| RULES_DIR[.claude/rules/]
        CR --> |log| RETRO[.claude/retrospectives/]

        CWF --> |create| NEW_CMD[.claude/commands/new.md]
    end

    subgraph Integration["External Integration"]
        CR --> |sync| KG[Knowledge Graph]
        KG --> |query| CR
    end
```
