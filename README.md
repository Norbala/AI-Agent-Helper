# LLM Agent — Local Filesystem Assistant

A pure-Python LLM agent that connects your terminal to OpenAI's API.
It can inspect and modify your local filesystem, ask clarifying questions
when your intent is ambiguous, and remember context across turns.

---

## Setup

```bash
# 1. Install the only dependency
pip install openai

# 2. Set your OpenAI API key
export OPENAI_API_KEY="sk-..."      # macOS / Linux
set OPENAI_API_KEY=sk-...           # Windows CMD
$env:OPENAI_API_KEY="sk-..."        # Windows PowerShell

# 3. Run the agent from the folder you want it to work in
cd /path/to/your/project
python /path/to/llm_agent/main.py
```

The agent's **working directory** defaults to the folder where `main.py` lives.
Run `main.py` from any directory — the agent will operate there.

---

## Example Session

```
You: add text "Auto" to all txt files.

  [agent] tool round 1: calling 1 tool(s)...
  [tool]  list_files({"directory": ".", "extension": "txt"})
  [result] Found 3 file(s) in '.' with extension '.txt':
    notes.txt
    readme.txt
    log.txt

Agent: I found 3 .txt files in the current directory:
       - notes.txt
       - readme.txt
       - log.txt

       Should I append "Auto" to the end of each of these files?
       Also — should it go on a new line, or right after existing content?

You: yes, append on a new line to all of them.

  [tool]  append_text_to_all_files({"filepaths": [...], "text": "\nAuto"})

Agent: Done! Appended "Auto" (on a new line) to all 3 files. ✓
```

---

## Architecture

```
main.py          — REPL loop; wires Agent + tools together
agent.py         — Conversation history, OpenAI calls, tool-call loop
tool_registry.py — Maps Python functions → OpenAI JSON schemas
tools.py         — All filesystem tools (register_all_tools)
```

### How the tool loop works

```
User message
    │
    ▼
OpenAI API  ──── tool_calls? ────► ToolRegistry.call(name, args)
    │                                        │
    │◄──────── tool result message ──────────┘
    │
    ▼  (repeat until no tool_calls)
Plain text reply → User
```

### Why tools return strings

Every tool returns a plain string that is fed back to the model as a
`role: tool` message.  This lets the LLM:
- See what files actually exist before acting
- Detect errors and ask the user how to proceed
- Build up a picture of the filesystem across multiple tool calls

---

## Adding a New Tool

1. Open `tools.py`.
2. Inside `register_all_tools`, add:

```python
@registry.register(
    name="my_tool",
    description="What this tool does (seen by the LLM).",
    parameters={
        "type": "object",
        "properties": {
            "arg1": {"type": "string", "description": "..."},
        },
        "required": ["arg1"],
    },
)
def my_tool(arg1: str) -> str:
    # ... do work ...
    return "Descriptive result string"
```

That's it — the tool is automatically included in the next conversation.

---

## Permissions

The agent runs as **your OS user** and inherits all your file permissions.
- It can read/write/delete anything you can.
- It cannot escalate privileges.
- The system prompt instructs the model to **always confirm** before
  destructive operations (delete, overwrite).

---

## Extending

| Want to add...            | Where                                      |
|---------------------------|--------------------------------------------|
| New filesystem operation  | New `@registry.register` block in `tools.py` |
| Different LLM model       | Change `model=` in `Agent.__init__`        |
| Persistent memory (disk)  | Serialize `agent._history` to JSON on exit |
| Shell command execution   | Add a `run_shell_command` tool in `tools.py` |
| Web search                | Add a tool that calls a search API         |
| GUI / web interface       | Replace the `input()` loop in `main.py`    |
