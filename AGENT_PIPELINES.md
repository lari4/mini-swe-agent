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

## 3. Format Error Recovery Pipeline

**Purpose:** Handles cases where the model's response doesn't contain exactly one bash command block, allowing the agent to self-correct.

**Location:** `src/minisweagent/agents/default.py` - `parse_action()` method

**Pipeline Diagram:**

```
┌──────────────────────────────────────────────────────────────────┐
│              MODEL RETURNS MALFORMED RESPONSE                    │
│  Examples:                                                       │
│  - Zero bash blocks                                              │
│  - Multiple bash blocks                                          │
│  - Wrong language identifier (```python instead of ```bash)      │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      PARSE ACTION PHASE                          │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  regex = r"```bash\s*\n(.*?)\n```"                         │ │
│  │  actions = re.findall(regex, response["content"], DOTALL) │ │
│  │                                                            │ │
│  │  if len(actions) != 1:                                     │ │
│  │      → TRIGGER FORMAT ERROR                                │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                   RAISE FORMAT ERROR                             │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  1. Render format_error_template with variables:          │ │
│  │     - actions: list of found actions                       │ │
│  │     - actions|length: number of actions found              │ │
│  │                                                            │ │
│  │  2. Raise FormatError(rendered_message)                    │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                EXCEPTION CAUGHT IN MAIN LOOP                     │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  except NonTerminatingException as e:                      │ │
│  │      add_message("user", str(e))                           │ │
│  │      continue  # Next iteration                            │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│              ERROR MESSAGE ADDED TO CONVERSATION                 │
│  Example message:                                                │
│                                                                  │
│  "Please always provide EXACTLY ONE action in triple            │
│   backticks, found 0 actions.                                   │
│                                                                  │
│   If you want to end the task, please issue the following       │
│   command: `echo COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT`         │
│   without any other command.                                    │
│                                                                  │
│   Else, please format your response exactly as follows:         │
│                                                                  │
│   <response_example>                                            │
│   Here are some thoughts about why you want to perform          │
│   the action.                                                   │
│                                                                  │
│   ```bash                                                       │
│   <action>                                                      │
│   ```                                                           │
│   </response_example>"                                          │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                   MODEL RECEIVES ERROR FEEDBACK                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Messages now include:                                     │ │
│  │  1. [previous messages]                                    │ │
│  │  2. ASSISTANT: malformed response                          │ │
│  │  3. USER: format error explanation                         │ │
│  │                                                            │ │
│  │  Next query() call will include this context              │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                MODEL GENERATES CORRECTED RESPONSE                │
│  Expected to now provide exactly 1 bash block                   │
└──────────────────────────────────────────────────────────────────┘
```

**Data Passed in Error Message:**

**Error Template Variables:**
```python
{
    "actions": [...],        # List of extracted bash blocks
    "actions|length": int    # Count: 0, 2, 3, etc.
}
```

**Message Added to Conversation:**
```python
{
    "role": "user",
    "content": rendered_format_error_template
}
```

**Common Causes:**
1. Model forgets to include bash command
2. Model includes multiple commands in separate blocks
3. Model uses wrong language identifier (```python, ```sh, etc.)
4. Model doesn't include closing backticks

**Behavioral Notes:**
1. Error is recoverable - agent continues after correction
2. Model learns from the error message in next iteration
3. Can happen multiple times in a session if model is inconsistent
4. The error message includes examples of correct format

---

## 4. Timeout Error Recovery Pipeline

**Purpose:** Handles command execution timeouts, allowing the agent to try alternative approaches.

**Location:** `src/minisweagent/agents/default.py` - `execute_action()` method

**Pipeline Diagram:**

```
┌──────────────────────────────────────────────────────────────────┐
│              COMMAND EXECUTION STARTS                            │
│  env.execute(command)                                            │
│  - Timeout configured in environment (default: 60s for SWE-bench)│
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  Command Running │
                    └──────────────────┘
                              │
                  ┌───────────┴────────────┐
                  ▼                        ▼
    ┌──────────────────────┐   ┌──────────────────────┐
    │  Completes within    │   │  Exceeds timeout     │
    │  timeout             │   │  duration            │
    └──────────────────────┘   └──────────────────────┘
                  │                        │
                  ▼                        ▼
    ┌──────────────────────┐   ┌──────────────────────┐
    │  Return normally     │   │  subprocess.         │
    │  Continue pipeline   │   │  TimeoutExpired      │
    └──────────────────────┘   │  exception raised    │
                               └──────────────────────┘
                                          │
                                          ▼
┌──────────────────────────────────────────────────────────────────┐
│                  TIMEOUT EXCEPTION CAUGHT                        │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  except subprocess.TimeoutExpired as e:                    │ │
│  │      1. Extract partial output if available:               │ │
│  │         output = e.output.decode() if e.output else ""     │ │
│  │                                                            │ │
│  │      2. Render timeout_template with variables:            │ │
│  │         - action['action']: the command that timed out     │ │
│  │         - output: partial output before timeout            │ │
│  │                                                            │ │
│  │      3. Raise ExecutionTimeoutError(rendered_message)      │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                EXCEPTION CAUGHT IN MAIN LOOP                     │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  except NonTerminatingException as e:                      │ │
│  │      add_message("user", str(e))                           │ │
│  │      continue  # Next iteration                            │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│          TIMEOUT MESSAGE ADDED TO CONVERSATION                   │
│  Example message:                                                │
│                                                                  │
│  "The last command <command>python train_model.py</command>     │
│   timed out and has been killed.                                │
│                                                                  │
│   The output of the command was:                                │
│   <output>                                                      │
│   Loading dataset...                                            │
│   Training epoch 1/100...                                       │
│   </output>                                                     │
│                                                                  │
│   Please try another command and make sure to avoid those       │
│   requiring interactive input."                                 │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                MODEL RECEIVES TIMEOUT FEEDBACK                   │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Messages now include:                                     │ │
│  │  1. [previous messages]                                    │ │
│  │  2. ASSISTANT: command that timed out                      │ │
│  │  3. USER: timeout notification with partial output         │ │
│  │                                                            │ │
│  │  Next query() will use this to inform alternative approach│ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│           MODEL GENERATES ALTERNATIVE APPROACH                   │
│  Examples:                                                       │
│  - Add timeout flag to command                                  │
│  - Run command in background                                    │
│  - Break into smaller steps                                     │
│  - Use faster alternative command                               │
└──────────────────────────────────────────────────────────────────┘
```

**Data Passed in Timeout Message:**

**Timeout Template Variables:**
```python
{
    "action": {
        "action": "python train_model.py"  # The command
    },
    "output": "Partial output..."  # What was captured before timeout
}
```

**Message Added to Conversation:**
```python
{
    "role": "user",
    "content": rendered_timeout_template
}
```

**Common Timeout Scenarios:**
1. Long-running training jobs
2. Interactive commands waiting for input
3. Commands with infinite loops
4. Network operations with no timeout
5. Large file operations

**Behavioral Notes:**
1. Timeout is configurable per environment (default 60s for SWE-bench)
2. Partial output is preserved and shown to model
3. Error is recoverable - execution continues
4. Model should learn to avoid slow/interactive commands
5. Can set different timeouts for different environments

---

## 5. Interactive Confirmation Mode Pipeline

**Purpose:** Allows users to review and approve/reject each command before execution. Used for safe interactive development.

**Location:** `src/minisweagent/agents/interactive.py` - `InteractiveAgent` class

**Pipeline Diagram:**

```
┌──────────────────────────────────────────────────────────────────┐
│                     CONFIGURATION                                │
│  config:                                                         │
│    mode: "confirm"                                               │
│    whitelist_actions:  # Optional regex patterns                │
│      - "^ls"          # Auto-approve ls commands                │
│      - "^cat"         # Auto-approve cat commands                │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                NORMAL QUERY-PARSE FLOW                           │
│  1. Model queried                                                │
│  2. Response parsed                                              │
│  3. Action extracted                                             │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│              EXECUTE ACTION - CONFIRMATION CHECK                 │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  should_ask_confirmation(action):                          │ │
│  │                                                            │ │
│  │    if mode != "confirm":                                   │ │
│  │        return False  # YOLO or HUMAN mode                  │ │
│  │                                                            │ │
│  │    for pattern in whitelist_actions:                       │ │
│  │        if re.match(pattern, action["action"]):             │ │
│  │            return False  # Whitelisted, auto-approve       │ │
│  │                                                            │ │
│  │    return True  # Needs confirmation                       │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                  ┌───────────┴────────────┐
                  ▼                        ▼
    ┌──────────────────────┐   ┌──────────────────────┐
    │  Whitelisted or      │   │  Needs confirmation  │
    │  YOLO mode           │   │                      │
    └──────────────────────┘   └──────────────────────┘
                  │                        │
                  ▼                        ▼
    ┌──────────────────────┐   ┌──────────────────────┐
    │  Execute immediately │   │  ask_confirmation()  │
    └──────────────────────┘   └──────────────────────┘
                                          │
                                          ▼
┌──────────────────────────────────────────────────────────────────┐
│                    ASK CONFIRMATION                              │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  1. Display command to user:                               │ │
│  │     "Execute the following command?"                       │ │
│  │     ```bash                                                │ │
│  │     rm -rf important_files/                                │ │
│  │     ```                                                    │ │
│  │                                                            │ │
│  │  2. Prompt: "[Enter] to confirm or type comment"          │ │
│  │                                                            │ │
│  │  3. Wait for user input                                    │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
            ┌─────────────────┼─────────────────┐
            ▼                 ▼                 ▼
  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
  │ Empty input │   │ Input: "/u" │   │ Other text  │
  │ or "/y"     │   │             │   │ (comment)   │
  └─────────────┘   └─────────────┘   └─────────────┘
            │                 │                 │
            ▼                 ▼                 ▼
  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
  │ CONFIRMED   │   │ SWITCH TO   │   │ REJECTED    │
  │ Continue    │   │ HUMAN MODE  │   │             │
  └─────────────┘   └─────────────┘   └─────────────┘
            │                 │                 │
            ▼                 ▼                 ▼
  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
  │ Execute     │   │ Raise       │   │ Raise       │
  │ command     │   │ NonTerm     │   │ NonTerm     │
  │             │   │ Exception   │   │ Exception   │
  └─────────────┘   └─────────────┘   └─────────────┘
                              │                 │
                              ▼                 ▼
                    ┌──────────────────────────────┐
                    │ Exception caught in main loop│
                    │ Message added to conversation│
                    │ Model sees rejection reason  │
                    └──────────────────────────────┘
                              │
                              ▼
                    ┌──────────────────────────┐
                    │ Model tries alternative  │
                    │ or switches to user mode │
                    └──────────────────────────┘
```

**Data Flow:**

### User Confirms (Empty or "/y"):
```
Action → Execute → Observation → Continue normally
```

### User Switches to Human Mode ("/u"):
```python
# Exception raised
raise NonTerminatingException("Switching to human mode")

# Message added
{
    "role": "user",
    "content": "Switching to human mode"
}

# Config updated
config.mode = "human"

# Next iteration: user types commands directly
```

### User Rejects with Comment:
```python
# Exception raised
raise NonTerminatingException("User rejected: Please use a safer command")

# Message added
{
    "role": "user",
    "content": "User rejected: Please use a safer command"
}

# Next iteration: model sees rejection and tries alternative
```

**Special Commands:**
- **[Enter]** or **/y**: Confirm and execute
- **/u**: Switch to human mode
- **/c**: Switch to confirm mode
- **Any text**: Reject with reason

**Behavioral Notes:**
1. Confirmation only in "confirm" mode
2. Whitelist patterns can auto-approve safe commands
3. User feedback is incorporated into conversation
4. Mode can be switched dynamically during execution
5. Prevents accidental destructive operations

---
