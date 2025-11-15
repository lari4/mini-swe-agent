# Agent Pipelines Documentation

This document describes all agent execution pipelines, workflows, and data flows in the mini-swe-agent application. Each pipeline includes an ASCII diagram, description, and details about data passed between components.

## Table of Contents

1. [Main Agent Execution Pipeline](#1-main-agent-execution-pipeline)
2. [Query-Execute-Observe Loop](#2-query-execute-observe-loop)
3. [Format Error Recovery Pipeline](#3-format-error-recovery-pipeline)
4. [Timeout Error Recovery Pipeline](#4-timeout-error-recovery-pipeline)
5. [Interactive Confirmation Mode Pipeline](#5-interactive-confirmation-mode-pipeline)
6. [Interactive Human Mode Pipeline](#6-interactive-human-mode-pipeline)
7. [Limit Exceeded Handling Pipeline](#7-limit-exceeded-handling-pipeline)
8. [Completion and Submission Pipeline](#8-completion-and-submission-pipeline)
9. [Model Query Pipeline with Retry Logic](#9-model-query-pipeline-with-retry-logic)
10. [Configuration Loading Pipeline](#10-configuration-loading-pipeline)

---

## 1. Main Agent Execution Pipeline

**Purpose:** The primary workflow from task initialization to completion. This is the core pipeline that orchestrates all agent behavior.

**Location:** `src/minisweagent/agents/default.py` - `DefaultAgent.run()` method

**Pipeline Diagram:**

```
┌─────────────────────────────────────────────────────────────────┐
│                    AGENT INITIALIZATION                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  agent.run(task, **kwargs)                                      │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  1. Initialize extra_template_vars = {task, **kwargs}    │  │
│  │  2. Clear messages list (messages = [])                  │  │
│  │  3. Render system_template → system_message              │  │
│  │  4. Add message(role="system", content=system_message)   │  │
│  │  5. Render instance_template → instance_message          │  │
│  │  6. Add message(role="user", content=instance_message)   │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      MAIN EXECUTION LOOP                        │
│                      (while True)                               │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │   Try: step()   │
                    └─────────────────┘
                              │
                  ┌───────────┴────────────┐
                  ▼                        ▼
    ┌─────────────────────┐    ┌──────────────────────┐
    │ NonTerminating      │    │ Terminating          │
    │ Exception Caught    │    │ Exception Caught     │
    └─────────────────────┘    └──────────────────────┘
                  │                        │
                  ▼                        ▼
    ┌─────────────────────┐    ┌──────────────────────┐
    │ Add USER message    │    │ Add USER message     │
    │ with exception text │    │ with exception text  │
    └─────────────────────┘    └──────────────────────┘
                  │                        │
                  ▼                        ▼
    ┌─────────────────────┐    ┌──────────────────────┐
    │ CONTINUE LOOP       │    │ RETURN (exit_status, │
    │ (Recoverable)       │    │         message)     │
    └─────────────────────┘    └──────────────────────┘
                  │                        │
                  │                        ▼
                  │              ┌──────────────────────┐
                  └──────────────│    END EXECUTION     │
                                 └──────────────────────┘
```

**Data Flow:**

### Input Data:
- `task` (str): The user's task description
- `**kwargs` (dict): Additional template variables

### Output Data:
- Returns: `tuple[str, str]` = (exit_status, final_message)
  - exit_status: Name of the terminating exception class
  - final_message: Content of the terminating exception

### Internal Message Structure:
```python
{
    "role": "system" | "user" | "assistant",
    "content": str,
    "extra": dict  # Optional, from model responses
}
```

### Exception Types:

**NonTerminating (Recoverable):**
- `FormatError`: Response doesn't contain exactly 1 bash command
- `ExecutionTimeoutError`: Command execution exceeded timeout

**Terminating (End Execution):**
- `Submitted`: Agent found completion signal in command output
- `LimitsExceeded`: Step limit or cost limit reached

**Behavioral Notes:**
1. The loop continues indefinitely until a `TerminatingException` is raised
2. `NonTerminatingException` errors are added as USER messages, allowing the LM to learn from them
3. System and instance messages are rendered using Jinja2 templates
4. Template variables include: task, system info, environment vars, model stats

---
