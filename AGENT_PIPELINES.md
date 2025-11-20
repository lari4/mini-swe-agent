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

## 6. Interactive Human Mode Pipeline

**Purpose:** Allows users to directly type and execute bash commands, with the model's conversation context maintained. Useful for manual intervention or exploration.

**Location:** `src/minisweagent/agents/interactive.py` - `InteractiveAgent.query()` override

**Pipeline Diagram:**

```
┌──────────────────────────────────────────────────────────────────┐
│                     CONFIGURATION                                │
│  config:                                                         │
│    mode: "human"                                                 │
│  or switched during execution with /u command                    │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      QUERY PHASE OVERRIDE                        │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  if mode == "human":                                       │ │
│  │      # SKIP MODEL QUERY                                    │ │
│  │      # Get command directly from user                      │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                    PROMPT USER FOR COMMAND                       │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Prompt: "Enter command (or /c for confirm, /y for yolo):"│ │
│  │                                                            │ │
│  │  User types command:                                       │ │
│  │  > ls -la src/                                             │ │
│  │                                                            │ │
│  │  or special command:                                       │ │
│  │  > /c  # Switch to confirm mode                            │ │
│  │  > /y  # Switch to yolo mode                               │ │
│  │  > /h  # Show help                                         │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
            ┌─────────────────┼─────────────────┐
            ▼                 ▼                 ▼
  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
  │ Regular     │   │ Mode switch │   │ /h (help)   │
  │ command     │   │ (/c or /y)  │   │             │
  └─────────────┘   └─────────────┘   └─────────────┘
            │                 │                 │
            ▼                 ▼                 ▼
  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
  │ Create      │   │ Update mode │   │ Show help   │
  │ message with│   │ Fall through│   │ Re-prompt   │
  │ command     │   │ to model    │   │             │
  └─────────────┘   │ query       │   └─────────────┘
            │       └─────────────┘           │
            ▼                 │               │
┌──────────────────┐          │               │
│ Build response:  │          │               │
│ {                │          │               │
│   "content":     │          │               │
│   "```bash       │          │               │
│   user_command   │          │               │
│   ```"           │          │               │
│ }                │          │               │
└──────────────────┘          │               │
            │                 │               │
            ▼                 ▼               │
┌──────────────────────────────┐             │
│ Add ASSISTANT message        │             │
│ (as if model returned it)    │             │
└──────────────────────────────┘             │
            │                                 │
            ▼                                 │
┌──────────────────────────────┐             │
│ Return to execute pipeline   │             │
│ Command will be parsed       │             │
│ and executed normally        │             │
└──────────────────────────────┘             │
            │                                 │
            └─────────────────────────────────┘
```

**Data Flow:**

### User Enters Regular Command:
```python
# User input
user_command = "ls -la src/"

# Create fake model response
response = {
    "content": f"```bash\n{user_command}\n```"
}

# Add as ASSISTANT message
messages.append({
    "role": "assistant",
    "content": response["content"]
})

# Return response (skips model query)
# Pipeline continues to parse_action() and execute()
```

### User Switches Mode (/c or /y):
```python
# User input
user_input = "/c"

# Update config
if user_input == "/c":
    config.mode = "confirm"
elif user_input == "/y":
    config.mode = "yolo"

# Fall through to super().query()
# Next iteration will use new mode
response = super().query(messages)
```

**Special Commands:**
- **/c**: Switch to confirm mode (model generates, user approves)
- **/y**: Switch to yolo mode (model generates, auto-execute)
- **/h**: Show help text
- **Any other text**: Treated as bash command

**Behavioral Notes:**
1. User has full control in human mode
2. Conversation context is preserved (model can see user's commands)
3. Can switch back to AI modes anytime
4. Useful for debugging, exploration, or taking over from AI
5. Commands go through same execution and observation pipeline

---

## 7. Limit Exceeded Handling Pipeline

**Purpose:** Manages step limit and cost limit enforcement, with interactive limit adjustment for development mode.

**Location:** `src/minisweagent/agents/default.py` (limit check), `interactive.py` (limit adjustment)

**Pipeline Diagram:**

```
┌──────────────────────────────────────────────────────────────────┐
│                      QUERY() CALLED                              │
│  Limits checked before every model query                         │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                       CHECK LIMITS                               │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  # Step limit check                                        │ │
│  │  if step_limit > 0 AND n_calls >= step_limit:             │ │
│  │      raise LimitsExceeded(                                 │ │
│  │          f"Step limit of {step_limit} exceeded"            │ │
│  │      )                                                      │ │
│  │                                                            │ │
│  │  # Cost limit check                                        │ │
│  │  if cost_limit > 0 AND cost >= cost_limit:                │ │
│  │      raise LimitsExceeded(                                 │ │
│  │          f"Cost limit of ${cost_limit} exceeded"           │ │
│  │      )                                                      │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                  ┌───────────┴────────────┐
                  ▼                        ▼
    ┌──────────────────────┐   ┌──────────────────────┐
    │ Limits OK            │   │ Limit exceeded       │
    │ Continue to query    │   │                      │
    └──────────────────────┘   └──────────────────────┘
                                          │
                                          ▼
                              ┌────────────────────┐
                              │ Raise              │
                              │ LimitsExceeded     │
                              └────────────────────┘
                                          │
                  ┌───────────────────────┴────────────────────┐
                  ▼                                            ▼
    ┌──────────────────────────┐              ┌────────────────────────┐
    │ DefaultAgent             │              │ InteractiveAgent       │
    │ (Non-interactive)        │              │ (Interactive)          │
    └──────────────────────────┘              └────────────────────────┘
                  │                                            │
                  ▼                                            ▼
    ┌──────────────────────────┐              ┌────────────────────────┐
    │ Exception propagates     │              │ Exception caught       │
    │ to main loop             │              │ in query() override    │
    └──────────────────────────┘              └────────────────────────┘
                  │                                            │
                  ▼                                            ▼
    ┌──────────────────────────┐              ┌────────────────────────┐
    │ Caught as Terminating    │              │ PROMPT USER FOR        │
    │ Exception → END          │              │ NEW LIMITS             │
    └──────────────────────────┘              └────────────────────────┘
                                                               │
                                                               ▼
                              ┌────────────────────────────────────────┐
                              │ Display current limits:                │
                              │ "Current step limit: 100"              │
                              │ "Current cost: $2.50 / $3.00"          │
                              │                                        │
                              │ Prompt: "New step limit (0=unlimited):"│
                              │ User enters: 200                       │
                              │                                        │
                              │ Prompt: "New cost limit (0=unlimited):"│
                              │ User enters: 5.0                       │
                              └────────────────────────────────────────┘
                                                               │
                                                               ▼
                              ┌────────────────────────────────────────┐
                              │ Update config:                         │
                              │ config.step_limit = 200                │
                              │ config.cost_limit = 5.0                │
                              └────────────────────────────────────────┘
                                                               │
                                                               ▼
                              ┌────────────────────────────────────────┐
                              │ Retry: super().query(messages)         │
                              │ Now with updated limits                │
                              └────────────────────────────────────────┘
                                                               │
                                                               ▼
                              ┌────────────────────────────────────────┐
                              │ Execution continues...                 │
                              └────────────────────────────────────────┘
```

**Data Flow:**

### Limit Values:
```python
# Configuration
{
    "step_limit": 0,      # 0 = unlimited
    "cost_limit": 3.0     # USD
}

# Runtime tracking
{
    "n_calls": 95,        # Current call count
    "cost": 2.85          # Current cost in USD
}
```

### Non-Interactive Termination:
```python
# Exception raised
raise LimitsExceeded("Step limit of 100 exceeded")

# Caught in main loop
except TerminatingException as e:
    # Execution ends
    return ("LimitsExceeded", "Step limit of 100 exceeded")
```

### Interactive Limit Adjustment:
```python
# Exception caught in InteractiveAgent.query()
except LimitsExceeded:
    # Show current state
    print(f"Current: {n_calls} calls, ${cost:.2f} spent")
    print(f"Limits: {step_limit} steps, ${cost_limit:.2f}")

    # Get new limits from user
    new_step_limit = int(input("New step limit: "))
    new_cost_limit = float(input("New cost limit: "))

    # Update config
    config.step_limit = new_step_limit
    config.cost_limit = new_cost_limit

    # Retry query
    return super().query(messages)
```

**Behavioral Notes:**
1. Limits checked before every model query (not after)
2. Step limit = number of model queries, not bash commands
3. Cost calculated using litellm.cost_calculator
4. Interactive mode allows dynamic limit adjustment
5. Non-interactive mode terminates immediately
6. Setting limit to 0 means unlimited

---

## 8. Completion and Submission Pipeline

**Purpose:** Detects when the agent has finished its task and captures the final output for submission.

**Location:** `src/minisweagent/agents/default.py` - `has_finished()` method

**Pipeline Diagram:**

```
┌──────────────────────────────────────────────────────────────────┐
│                  COMMAND EXECUTION COMPLETE                      │
│  output = {"output": "...", "returncode": 0}                     │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                     CHECK FOR COMPLETION                         │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  has_finished(output):                                     │ │
│  │                                                            │ │
│  │  1. Extract first line of output:                         │ │
│  │     lines = output["output"].lstrip().splitlines(True)    │ │
│  │     first_line = lines[0].strip() if lines else ""        │ │
│  │                                                            │ │
│  │  2. Check for completion signals:                         │ │
│  │     if first_line in [                                    │ │
│  │         "COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT",          │ │
│  │         "MINI_SWE_AGENT_FINAL_OUTPUT"                     │ │
│  │     ]:                                                     │ │
│  │         → COMPLETION DETECTED                             │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                  ┌───────────┴────────────┐
                  ▼                        ▼
    ┌──────────────────────┐   ┌──────────────────────┐
    │ No completion signal │   │ Completion signal    │
    │ Continue execution   │   │ found                │
    └──────────────────────┘   └──────────────────────┘
                                          │
                                          ▼
┌──────────────────────────────────────────────────────────────────┐
│                    EXTRACT SUBMISSION                            │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  remaining_output = "".join(lines[1:])                     │ │
│  │                                                            │ │
│  │  Example:                                                  │ │
│  │  Input output:                                             │ │
│  │    "COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT\n"              │ │
│  │    "Fixed the bug in login.py line 42\n"                   │ │
│  │    "Added validation for empty username"                   │ │
│  │                                                            │ │
│  │  Submission:                                               │ │
│  │    "Fixed the bug in login.py line 42\n"                   │ │
│  │    "Added validation for empty username"                   │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                     RAISE SUBMITTED EXCEPTION                    │
│  raise Submitted(submission_text)                                │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│         CAUGHT IN MAIN LOOP (TerminatingException)               │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  except TerminatingException as e:                         │ │
│  │      add_message("user", str(e))                           │ │
│  │      return (type(e).__name__, str(e))                     │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
            ┌─────────────────────────────────────┐
            │ For InteractiveAgent with           │
            │ confirm_exit=True                   │
            └─────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                  CONFIRM EXIT (INTERACTIVE ONLY)                 │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Override has_finished():                                  │ │
│  │                                                            │ │
│  │  try:                                                      │ │
│  │      super().has_finished(output)                          │ │
│  │  except Submitted as e:                                    │ │
│  │      if confirm_exit:                                      │ │
│  │          # Prompt user                                     │ │
│  │          prompt = "Agent wants to finish. "                │ │
│  │                   "Give new task or [Enter] to finish:"    │ │
│  │          user_input = input(prompt)                        │ │
│  │                                                            │ │
│  │          if user_input.strip():                            │ │
│  │              # User provides new task                      │ │
│  │              raise NonTerminatingException(                │ │
│  │                  f"New task: {user_input}"                 │ │
│  │              )                                             │ │
│  │          else:                                             │ │
│  │              # User confirms exit                          │ │
│  │              raise  # Re-raise Submitted                   │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                  ┌───────────┴────────────┐
                  ▼                        ▼
    ┌──────────────────────┐   ┌──────────────────────┐
    │ User confirms exit   │   │ User gives new task  │
    └──────────────────────┘   └──────────────────────┘
                  │                        │
                  ▼                        ▼
    ┌──────────────────────┐   ┌──────────────────────┐
    │ Execution ENDS       │   │ Continue with new    │
    │ Return submission    │   │ task (loop continues)│
    └──────────────────────┘   └──────────────────────┘
```

**Completion Command Examples:**

### For SWE-bench:
```bash
echo COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT && git add -A && git diff --cached
```

### For general tasks:
```bash
echo COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT
```

**Data Flow:**

### Submission Data:
```python
# Command output
{
    "output": "COMPLETE_TASK_AND_SUBMIT_FINAL_OUTPUT\nFixed bug in auth\nTests pass",
    "returncode": 0
}

# Extracted submission
submission = "Fixed bug in auth\nTests pass"

# Exception raised
raise Submitted(submission)

# Final return value
return ("Submitted", "Fixed bug in auth\nTests pass")
```

**Behavioral Notes:**
1. Agent must explicitly signal completion
2. Signal must be first line of command output
3. Remaining output lines become the submission
4. Interactive mode can optionally confirm before exiting
5. After submission, no further work can be done
6. SWE-bench configs include git commands to show changes

---

## 9. Model Query Pipeline with Retry Logic

**Purpose:** Handles API calls to language models with automatic retry on transient failures.

**Location:** `src/minisweagent/models/litellm_model.py` - `LitellmModel` class

**Pipeline Diagram:**

```
┌──────────────────────────────────────────────────────────────────┐
│                     MODEL.QUERY(MESSAGES)                        │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                    CACHE CONTROL (OPTIONAL)                      │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  if set_cache_control configured:                          │ │
│  │      messages = set_cache_control(messages, mode)          │ │
│  │                                                            │ │
│  │  Adds cache control headers for Anthropic prompt caching  │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                   CALL _QUERY() WITH RETRY                       │
│  Decorated with @retry from tenacity library                     │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      RETRY CONFIGURATION                         │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  stop = stop_after_attempt(10)  # Max 10 attempts          │ │
│  │  wait = wait_exponential(min=4, max=60)  # 4s to 60s       │ │
│  │  before_sleep = log warning with attempt number            │ │
│  │                                                            │ │
│  │  retry_if_not = DON'T retry on these exceptions:          │ │
│  │    - UnsupportedParamsError                                │ │
│  │    - NotFoundError                                         │ │
│  │    - PermissionDeniedError                                 │ │
│  │    - ContextWindowExceededError                            │ │
│  │    - APIError                                              │ │
│  │    - AuthenticationError                                   │ │
│  │    - KeyboardInterrupt                                     │ │
│  │                                                            │ │
│  │  RETRY on all other exceptions (rate limits, network, etc)│ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      API CALL ATTEMPT                            │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  completion = litellm.completion(                          │ │
│  │      model=model_name,                                     │ │
│  │      messages=messages,                                    │ │
│  │      **model_kwargs                                        │ │
│  │  )                                                          │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                  ┌───────────┴────────────┐
                  ▼                        ▼
    ┌──────────────────────┐   ┌──────────────────────┐
    │ Success              │   │ Failure              │
    └──────────────────────┘   └──────────────────────┘
                  │                        │
                  ▼                        ▼
    ┌──────────────────────┐   ┌──────────────────────┐
    │ Continue to cost     │   │ Check exception type │
    │ calculation          │   └──────────────────────┘
    └──────────────────────┘              │
                                ┌─────────┴─────────┐
                                ▼                   ▼
                  ┌──────────────────┐   ┌──────────────────┐
                  │ Non-retryable    │   │ Retryable        │
                  │ (auth, context,  │   │ (rate limit,     │
                  │  not found, etc) │   │  network, etc)   │
                  └──────────────────┘   └──────────────────┘
                                │                   │
                                ▼                   ▼
                  ┌──────────────────┐   ┌──────────────────┐
                  │ Raise exception  │   │ Wait and retry   │
                  │ (don't retry)    │   │ (exponential     │
                  └──────────────────┘   │  backoff)        │
                                         └──────────────────┘
                                                   │
                                    ┌──────────────┴──────────┐
                                    ▼                         ▼
                        ┌─────────────────┐      ┌─────────────────┐
                        │ Attempt 1: 4s   │      │ Max attempts    │
                        │ Attempt 2: 8s   │      │ reached (10)    │
                        │ Attempt 3: 16s  │      └─────────────────┘
                        │ ...             │                 │
                        │ Attempt N: 60s  │                 ▼
                        └─────────────────┘      ┌─────────────────┐
                                    │            │ Raise last      │
                                    │            │ exception       │
                                    └────────────┴─────────────────┘
                                                   │
                                                   ▼
                                         ┌──────────────────┐
                                         │ Propagates to    │
                                         │ agent code       │
                                         └──────────────────┘
```

**After Successful API Call:**

```
┌──────────────────────────────────────────────────────────────────┐
│                    CALCULATE COST                                │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  cost = litellm.cost_calculator.completion_cost(           │ │
│  │      completion=completion,                                │ │
│  │      model=model_name,                                     │ │
│  │      call_type="completion"                                │ │
│  │  )                                                          │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                    UPDATE STATISTICS                             │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  self.n_calls += 1                                         │ │
│  │  self.cost += cost                                         │ │
│  │  GLOBAL_MODEL_STATS.add(cost)  # Thread-safe global       │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                    EXTRACT RESPONSE                              │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  content = completion.choices[0].message.content           │ │
│  │                                                            │ │
│  │  return {                                                  │ │
│  │      "content": content,                                   │ │
│  │      "extra": {"response": completion}                     │ │
│  │  }                                                          │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
```

**Data Flow:**

### Request:
```python
{
    "model": "anthropic/claude-sonnet-4-5-20250929",
    "messages": [
        {"role": "system", "content": "You are..."},
        {"role": "user", "content": "Task: ..."},
        ...
    ],
    "temperature": 0.0,
    "max_tokens": 4096
}
```

### Response:
```python
{
    "content": "THOUGHT: ...\n\n```bash\nls -la\n```",
    "extra": {
        "response": {
            # Full litellm completion object
            "id": "msg_...",
            "model": "claude-sonnet-4-5-20250929",
            "usage": {"input_tokens": 1234, "output_tokens": 56},
            ...
        }
    }
}
```

### Cost Tracking:
```python
# Per-model instance
{
    "n_calls": 15,
    "cost": 2.47  # USD
}

# Global stats (all models)
GLOBAL_MODEL_STATS = {
    "total_cost": 5.32,
    "total_calls": 42
}
```

**Retry Examples:**

### Transient Error (Retried):
```
Attempt 1: RateLimitError → Wait 4s → Retry
Attempt 2: RateLimitError → Wait 8s → Retry
Attempt 3: Success → Return
```

### Permanent Error (Not Retried):
```
Attempt 1: AuthenticationError → Raise immediately
```

**Behavioral Notes:**
1. Automatic retry for transient failures only
2. Exponential backoff prevents overwhelming API
3. Cost tracked per model instance and globally
4. Global limits can be set via environment variables
5. Supports Anthropic prompt caching for cost reduction

---

## 10. Configuration Loading Pipeline

**Purpose:** Loads and merges configuration from YAML files and CLI arguments.

**Location:** `src/minisweagent/run/mini.py` - `main()` function

**Pipeline Diagram:**

```
┌──────────────────────────────────────────────────────────────────┐
│                    CLI COMMAND INVOKED                           │
│  mini -t "Fix bug in auth" -m claude-sonnet-4 -y                 │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                     PARSE CLI ARGUMENTS                          │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  argparse.ArgumentParser():                                │ │
│  │    -t/--task: Task description                             │ │
│  │    -m/--model: Model name override                         │ │
│  │    -y/--yolo: Enable yolo mode                             │ │
│  │    -c/--config: Config file path                           │ │
│  │    -l/--cost-limit: Cost limit override                    │ │
│  │    -v/--visual: Toggle visual mode                         │ │
│  │    -o/--output: Output trajectory file                     │ │
│  │    --exit-immediately: Don't confirm exit                  │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                  DETERMINE CONFIG FILE PATH                      │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  if args.config:                                           │ │
│  │      config_path = args.config                             │ │
│  │  else:                                                     │ │
│  │      # Default config based on environment                 │ │
│  │      if MSWEA_CONFIG_DEFAULT:                              │ │
│  │          config_path = MSWEA_CONFIG_DEFAULT                │ │
│  │      else:                                                 │ │
│  │          config_path = "mini.yaml"                         │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      LOAD YAML CONFIG                            │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  with open(config_path) as f:                              │ │
│  │      config = yaml.safe_load(f)                            │ │
│  │                                                            │ │
│  │  Structure:                                                │ │
│  │  {                                                         │ │
│  │      "agent": {...},      # Agent configuration            │ │
│  │      "model": {...},      # Model configuration            │ │
│  │      "environment": {...} # Environment configuration      │ │
│  │  }                                                         │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                    APPLY CLI OVERRIDES                           │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  # Override mode if --yolo specified                       │ │
│  │  if args.yolo:                                             │ │
│  │      config["agent"]["mode"] = "yolo"                      │ │
│  │                                                            │ │
│  │  # Override cost limit if specified                        │ │
│  │  if args.cost_limit:                                       │ │
│  │      config["agent"]["cost_limit"] = args.cost_limit       │ │
│  │                                                            │ │
│  │  # Override confirm_exit if specified                      │ │
│  │  if args.exit_immediately:                                 │ │
│  │      config["agent"]["confirm_exit"] = False               │ │
│  │                                                            │ │
│  │  # Override model if specified                             │ │
│  │  if args.model:                                            │ │
│  │      config["model"]["model_name"] = args.model            │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                  SELECT AGENT CLASS                              │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  # Check visual mode preference                            │ │
│  │  visual_requested = args.visual                            │ │
│  │  visual_default = MSWEA_VISUAL_MODE_DEFAULT                │ │
│  │                                                            │ │
│  │  # XOR logic: True if one but not both                     │ │
│  │  if visual_requested XOR visual_default:                   │ │
│  │      agent_class = TextualAgent  # TUI mode                │ │
│  │  else:                                                     │ │
│  │      agent_class = InteractiveAgent  # CLI mode            │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                   INITIALIZE COMPONENTS                          │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  # Create model                                            │ │
│  │  model = get_model(                                        │ │
│  │      args.model or config["model"]["model_name"],          │ │
│  │      **config["model"]                                     │ │
│  │  )                                                          │ │
│  │                                                            │ │
│  │  # Create environment                                      │ │
│  │  env = LocalEnvironment(**config["environment"])           │ │
│  │                                                            │ │
│  │  # Create agent                                            │ │
│  │  agent = agent_class(                                      │ │
│  │      model=model,                                          │ │
│  │      env=env,                                              │ │
│  │      **config["agent"]                                     │ │
│  │  )                                                          │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      GET TASK INPUT                              │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  if args.task:                                             │ │
│  │      task = args.task                                      │ │
│  │  else:                                                     │ │
│  │      # Prompt user with multiline editor                   │ │
│  │      task = prompt_toolkit.prompt(                         │ │
│  │          "What do you want to do? ",                       │ │
│  │          multiline=True,                                   │ │
│  │          history=FileHistory("mini_task_history.txt")      │ │
│  │      )                                                      │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                      RUN AGENT                                   │
│  exit_status, result = agent.run(task)                           │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                   SAVE TRAJECTORY                                │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  save_traj(                                                │ │
│  │      agent=agent,                                          │ │
│  │      path=args.output or "trajectory.json",                │ │
│  │      exit_status=exit_status,                              │ │
│  │      result=result,                                        │ │
│  │      extra_info={...}                                      │ │
│  │  )                                                          │ │
│  └────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
```

**Configuration Hierarchy (Priority Order):**

1. **CLI Arguments** (Highest priority)
2. **Environment Variables**
3. **YAML Config File**
4. **Default Values** (Lowest priority)

**Data Flow:**

### Merged Configuration:
```yaml
# From mini.yaml
agent:
  system_template: "..."
  mode: "confirm"
  cost_limit: 3.0

# CLI: mini --yolo -l 5.0
# Result:
agent:
  system_template: "..."
  mode: "yolo"        # Overridden by --yolo
  cost_limit: 5.0     # Overridden by -l 5.0
```

### Agent Selection Logic:
```python
# Examples:
visual_arg=False, default=False → CLI (InteractiveAgent)
visual_arg=True,  default=False → TUI (TextualAgent)
visual_arg=False, default=True  → TUI (TextualAgent)
visual_arg=True,  default=True  → CLI (InteractiveAgent)
```

**Behavioral Notes:**
1. Config file path can be absolute or relative to package
2. Environment variables can override config values
3. CLI arguments have highest priority
4. Visual mode uses XOR logic for toggling
5. Task can be provided via CLI or interactive prompt
6. All runs save trajectory to JSON file

---

## Summary

This document has covered all major pipelines in the mini-swe-agent application:

1. **Main Execution**: Overall flow from start to finish
2. **Query-Execute-Observe**: Core interaction loop
3. **Format Error Recovery**: Handling malformed responses
4. **Timeout Recovery**: Handling command timeouts
5. **Confirmation Mode**: Interactive command approval
6. **Human Mode**: Direct user command input
7. **Limit Handling**: Step/cost limit enforcement
8. **Completion**: Task submission detection
9. **Model Query**: API calls with retry logic
10. **Configuration**: Loading and merging settings

Each pipeline includes:
- ASCII diagram showing flow
- Data structures passed between components
- Behavioral notes and edge cases
- Examples of typical usage

These pipelines work together to create a robust, interactive agent capable of solving programming tasks with human oversight and error recovery.

---

**Document Version:** 1.0
**Last Updated:** 2025-11-15
**Application:** mini-swe-agent

---
