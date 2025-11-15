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

## 2. Query-Execute-Observe Loop

**Purpose:** The core step-by-step interaction loop where the agent queries the model, parses the response, executes the action, and observes the result.

**Location:** `src/minisweagent/agents/default.py` - `step()`, `query()`, `get_observation()`, `parse_action()`, `execute_action()` methods

**Pipeline Diagram:**

```
┌──────────────────────────────────────────────────────────────────┐
│                         STEP() CALLED                            │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                       QUERY PHASE                                │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  1. Check Limits:                                          │ │
│  │     - step_limit > 0 AND n_calls >= step_limit?           │ │
│  │       → Raise LimitsExceeded                              │ │
│  │     - cost_limit > 0 AND cost >= cost_limit?              │ │
│  │       → Raise LimitsExceeded                              │ │
│  │                                                            │ │
│  │  2. Query Model:                                           │ │
│  │     response = model.query(messages)                       │ │
│  │                                                            │ │
│  │  3. Add ASSISTANT message:                                 │ │
│  │     messages.append({                                      │ │
│  │       "role": "assistant",                                 │ │
│  │       "content": response["content"],                      │ │
│  │       "extra": response.get("extra", {})                   │ │
│  │     })                                                      │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │  Response Dictionary:  │
                 │  {                     │
                 │    "content": str,     │
                 │    "extra": {...}      │
                 │  }                     │
                 └────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      PARSE ACTION PHASE                          │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  1. Extract bash code blocks using regex:                  │ │
│  │     Pattern: r"```bash\s*\n(.*?)\n```"                    │ │
│  │     Flags: re.DOTALL (multiline matching)                  │ │
│  │                                                            │ │
│  │  2. Validate count:                                        │ │
│  │     - If exactly 1 action found:                           │ │
│  │       → Continue to execution                              │ │
│  │     - Otherwise (0 or 2+):                                 │ │
│  │       → Raise FormatError with format_error_template       │ │
│  │                                                            │ │
│  │  3. Create action dict:                                    │ │
│  │     action = {                                             │ │
│  │       "action": extracted_command,                         │ │
│  │       **response  # Includes "content" and "extra"         │ │
│  │     }                                                       │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │  Action Dictionary:    │
                 │  {                     │
                 │    "action": str,      │
                 │    "content": str,     │
                 │    "extra": {...}      │
                 │  }                     │
                 └────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                     EXECUTE ACTION PHASE                         │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  1. Try: Execute command                                   │ │
│  │     output = env.execute(action["action"])                 │ │
│  │     → Returns: {"output": str, "returncode": int}          │ │
│  │                                                            │ │
│  │  2. Catch subprocess.TimeoutExpired:                       │ │
│  │     - Extract partial output if available                  │ │
│  │     - Render timeout_template                              │ │
│  │     - Raise ExecutionTimeoutError(timeout_message)         │ │
│  │                                                            │ │
│  │  3. Catch TimeoutError:                                    │ │
│  │     - Render timeout_template with empty output            │ │
│  │     - Raise ExecutionTimeoutError(timeout_message)         │ │
│  │                                                            │ │
│  │  4. Check for completion signal:                           │ │
│  │     has_finished(output)                                   │ │
│  │     - If first line is completion signal:                  │ │
│  │       → Raise Submitted(remaining_output)                  │ │
│  │                                                            │ │
│  │  5. Return output dict                                     │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │  Output Dictionary:    │
                 │  {                     │
                 │    "output": str,      │
                 │    "returncode": int   │
                 │  }                     │
                 └────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                    OBSERVATION PHASE                             │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  1. Render action_observation_template:                    │ │
│  │     - If output.length < 10,000 chars:                     │ │
│  │       → Show full output                                   │ │
│  │     - If output.length >= 10,000 chars:                    │ │
│  │       → Show warning                                       │ │
│  │       → Show first 5,000 chars                             │ │
│  │       → Show elided char count                             │ │
│  │       → Show last 5,000 chars                              │ │
│  │                                                            │ │
│  │  2. Add USER message:                                      │ │
│  │     messages.append({                                      │ │
│  │       "role": "user",                                      │ │
│  │       "content": observation_message                       │ │
│  │     })                                                      │ │
│  │                                                            │ │
│  │  3. Return output dict                                     │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                 ┌────────────────────────┐
                 │  STEP COMPLETE         │
                 │  Loop continues...     │
                 └────────────────────────┘
```

**Data Flow:**

### Phase 1: Query
**Input:** `messages` (list of message dicts)
**Output:** `response` dict
```python
{
    "content": "THOUGHT: ...\n\n```bash\nls -la\n```",
    "extra": {
        "response": {...}  # Raw API response
    }
}
```

### Phase 2: Parse Action
**Input:** `response` dict
**Output:** `action` dict
```python
{
    "action": "ls -la",           # Extracted command
    "content": "THOUGHT: ...",     # Original response content
    "extra": {...}                 # Propagated from response
}
```

### Phase 3: Execute Action
**Input:** `action["action"]` (str)
**Output:** `output` dict
```python
{
    "output": "total 24\ndrwxr-xr-x ...",  # stdout + stderr combined
    "returncode": 0                         # Exit code
}
```

### Phase 4: Observation
**Input:** `output` dict
**Output:** `observation` message added to messages list
```xml
<returncode>0</returncode>
<output>
total 24
drwxr-xr-x ...
</output>
```

**Completion Signals:**
The agent checks for these signals in the first line of command output:
- `COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT`
- `MINI_SWE_AGENT_FINAL_OUTPUT`

When found, raises `Submitted` exception with remaining output as the submission.

**Behavioral Notes:**
1. Each step is atomic - one query, one action, one observation
2. Commands are executed in a subshell (no persistent state)
3. Environment variables and directory changes don't persist between commands
4. Output truncation prevents context window overflow
5. Regex parsing requires exact format: backticks, "bash" language identifier, newlines

---
