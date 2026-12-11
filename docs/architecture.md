# Rigging: design, flow and architecture

Status: draft, v0.1. This document describes the design we intend to build. Nothing in it is
implemented yet.

## 1. What Rigging is

Rigging is an agent application you run from the command line. You give it a task and a
workspace (a folder). It runs a language model in a loop, lets the model use tools on that
workspace and stops when the task is done or a limit is reached. Every step is recorded so a
run can be inspected and replayed.

It works with any model provider through adapters. Claude is the first adapter; others plug in
behind the same interface.

### Goals

- **One command runs an agent:** `rigging run "find why checkout fails" --workspace ./shop`.
- **Any provider:** switching models is a config change, not a code change.
- **Safe by default:** budgets on every run; risky tools need approval; shell commands run in
  a sandbox.
- **Every run is inspectable:** a complete, replayable trace of model calls, tool calls and
  results.
- **Extensible tools:** built-in tools, Python tools and any MCP server's tools all look the
  same to the agent.

### Non-goals (for now)

- A library API that other projects import. The internals are modules, but we don't promise
  that they're stable.
- Multi-agent orchestration. One agent per run; subagents may come later.
- A web UI. The CLI and the trace files come first.
- Training or fine-tuning models.

## 2. Architecture at a glance

```mermaid
flowchart TB
    user([User])

    subgraph app["Interface"]
        cli["CLI<br/>run · resume · replay · tools"]
        approve["Approval prompt"]
    end

    subgraph core["Core"]
        session["Session<br/>task · workspace · config"]
        loop["Agent loop<br/>(engine)"]
        ctx["Context manager<br/>build · trim · summarize"]
        policy["Policy<br/>budgets · permissions"]
    end

    subgraph models["Providers"]
        iface["Provider interface<br/>(neutral message format)"]
        claude["Claude adapter"]
        other["Other adapters<br/>OpenAI · local · ..."]
    end

    subgraph tools["Tools"]
        registry["Tool registry<br/>schemas · validation"]
        builtin["Built-in tools<br/>files · search · shell"]
        mcp["MCP client<br/>external tool servers"]
        sandbox["Sandbox<br/>container for shell"]
    end

    subgraph obs["Observability"]
        bus["Event bus"]
        trace["Trace writer<br/>JSONL per run"]
        store["Session store<br/>for resume"]
    end

    user --> cli --> session --> loop
    loop <--> ctx
    loop <--> policy
    loop --> iface --> claude & other
    loop --> registry --> builtin & mcp
    builtin --> sandbox
    policy -. "needs approval" .-> approve -.-> user
    loop -- events --> bus --> trace & store & cli
```

The **agent loop** is the centre. It never talks to a vendor SDK, a tool implementation or the
terminal directly. It goes through four interfaces: the provider, the tool registry, the policy
and the event bus. That separation is what makes providers swappable and runs replayable.

## 3. The run flow

### 3.1 One run, step by step

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant CLI
    participant L as Agent loop
    participant C as Context manager
    participant P as Provider
    participant Po as Policy
    participant T as Tool registry
    participant E as Event bus

    U->>CLI: rigging run "task" --workspace ./shop
    CLI->>L: start(session)
    loop until done or limit reached
        L->>C: build request (system prompt, history, tool specs)
        C-->>L: messages that fit the context window
        L->>P: complete(messages, tools)
        P-->>L: assistant turn (text and/or tool calls)
        L->>E: model_called event
        alt turn has tool calls
            loop each tool call
                L->>Po: check(call)
                alt allowed
                    L->>T: validate and execute(call)
                    T-->>L: result or error
                else needs approval
                    Po->>U: approve this call?
                    U-->>Po: yes / no
                else denied
                    Po-->>L: denial as tool error
                end
                L->>E: tool_called event
            end
            L->>L: append results to history
        else no tool calls
            L->>L: final answer, stop
        end
        L->>Po: charge budgets (steps, tokens, time, cost)
    end
    L->>E: run_finished event (reason, answer, usage)
    CLI-->>U: final answer + trace path
```

### 3.2 Why a run stops

Every run ends with exactly one stop reason, recorded in the trace:

| Stop reason | Trigger |
|---|---|
| `completed` | The model returned a turn with no tool calls. |
| `max_steps` | The step budget ran out. |
| `max_tokens` / `max_cost` | The token or cost budget ran out. |
| `timeout` | The wall-clock budget ran out. |
| `user_cancelled` | The user pressed Ctrl-C or refused to continue. |
| `provider_error` | The provider failed after all retries. |

When a budget runs out mid-task, the loop gives the model one last turn with no tools, so it
can summarise what it found. A run that hits a limit still ends with a useful answer.

### 3.3 How errors flow

- **Tool errors** (bad input, file not found, non-zero exit) go back to the model as tool
  results marked as errors. The model can then correct itself. They don't stop the run.
- **Policy denials** also go back as tool errors, with the reason, so the model can try
  another approach.
- **Provider errors** (rate limits, 5xx, timeouts) are retried with backoff in the adapter.
  Only when retries are exhausted does the run stop with `provider_error`.
- **Bugs in Rigging itself** stop the run, but the trace is flushed first so the run can be
  inspected.

## 4. Components

### 4.1 CLI

Entry point and the only part that touches the terminal.

| Command | Does |
|---|---|
| `rigging run "<task>"` | Starts a new session and streams progress. |
| `rigging resume <session>` | Continues a stopped session from its last saved state. |
| `rigging replay <trace>` | Re-renders a past run from its trace, without calling a model. |
| `rigging tools` | Lists the available tools and where each comes from. |

The CLI subscribes to the event bus to show progress, and handles approval prompts.

### 4.2 Session

A session is one task in one workspace, with its config. It holds the conversation history,
the budgets used so far and the run's ID. Sessions are saved after every step, which is what
makes `resume` work.

### 4.3 Agent loop

The engine. It is deliberately small: build a request, call the provider, run any tool calls,
append the results, charge the budgets, repeat. It has no knowledge of any vendor, tool or
UI, and it emits an event at every step.

Independent tool calls from a single turn run concurrently. Their results are added to
history in the order the model asked for them.

### 4.4 Provider layer

Everything vendor-specific lives here. This is the main piece that makes Rigging
provider-agnostic.

```mermaid
flowchart LR
    loop["Agent loop"] -- "neutral Messages + ToolSpecs" --> iface["Provider interface"]
    iface --> a1["Claude adapter"] --> s1["Anthropic API"]
    iface --> a2["OpenAI adapter"] --> s2["OpenAI API"]
    iface --> a3["Local adapter"] --> s3["Ollama / vLLM"]
```

The interface:

```python
class Provider(Protocol):
    capabilities: Capabilities

    async def complete(
        self,
        messages: list[Message],
        tools: list[ToolSpec],
        settings: ModelSettings,
    ) -> AssistantTurn: ...

    def count_tokens(self, messages: list[Message]) -> int: ...
```

Each adapter translates the neutral format into its vendor's format and back, and handles
retries and rate limits for its vendor.

Providers differ in what they can do, so each adapter declares its **capabilities**: for
example parallel tool calls, prompt caching, extended thinking, image input and context window
size. The rest of Rigging checks capabilities instead of checking which vendor it's talking
to. For example, the context manager adds cache breakpoints only when `prompt_caching` is
true.

### 4.5 Tool system

All tools, wherever they come from, register the same way: a name, a description, a JSON
Schema for input and a risk level.

```python
@dataclass
class ToolSpec:
    name: str
    description: str
    input_schema: dict          # JSON Schema
    risk: Literal["read", "write", "execute", "network"]
```

| Source | Examples |
|---|---|
| Built-in | `read_file`, `list_dir`, `search`, `edit_file`, `run_shell` |
| Python | Any function decorated with `@tool`, with its schema taken from type hints |
| MCP | Every tool exposed by a configured MCP server |

The registry validates each call against its schema before running it. Invalid input never
reaches a tool. The model gets a clear error instead.

Tool output is capped in size. Large outputs are cut down, and the result says so, so a single
huge file can't flood the context.

### 4.6 Policy and guardrails

The policy decides whether each tool call is **allowed**, **needs approval** or **denied**.
It decides from the tool's risk level, the config rules and the call's arguments.

```yaml
# rigging.yaml
budgets:
  max_steps: 50
  max_tokens: 500_000
  max_cost_usd: 2.00
  timeout: 15m

permissions:
  read: allow
  write: ask
  execute: ask
  network: deny
  rules:
    - tool: run_shell
      match: "^(git status|git diff|ls|cat|grep) "
      decision: allow
```

File tools can't reach outside the workspace. Shell commands run in the **sandbox**, a
container with the workspace mounted, no network by default and CPU, memory and time limits.

### 4.7 Context manager

Decides what the model sees on each turn, so long runs don't overflow the context window.

1. Always keep the system prompt, the task and the most recent turns.
2. When history passes a threshold (for example 70% of the window), first shrink old tool
   results to short stubs. Then, if it's still too large, summarise older turns into one
   message.
3. Add prompt-cache breakpoints on the stable prefix where the provider supports it.

Everything removed stays in the trace. Trimming only changes what the model sees.

### 4.8 Events, traces and storage

The loop emits typed events; other components subscribe. This keeps the loop free of logging,
printing and saving code.

| Event | Carries |
|---|---|
| `run_started` | Session ID, task, config, provider, model |
| `model_called` | Request summary, response, token usage, latency, cost |
| `tool_called` | Tool, arguments, policy decision, result, duration |
| `context_trimmed` | What was shrunk or summarised, tokens before and after |
| `run_finished` | Stop reason, final answer, total usage |

The **trace writer** appends every event to `runs/<run-id>.jsonl`. The **session store**
saves the session after each step. `replay` reads a trace back, and `resume` reads a saved
session.

## 5. Core data model

The neutral types that every component shares. Adapters convert vendor formats to and from
these.

```mermaid
classDiagram
    class Message {
        +Role role
        +list~Block~ content
    }
    class Block {
        <<union>>
    }
    class TextBlock {
        +str text
    }
    class ToolCallBlock {
        +str id
        +str name
        +dict arguments
    }
    class ToolResultBlock {
        +str call_id
        +str output
        +bool is_error
    }
    class ThinkingBlock {
        +str text
    }
    class ImageBlock {
        +str media_type
        +bytes data
    }

    Message "1" --> "*" Block : content
    Block <|-- TextBlock
    Block <|-- ToolCallBlock
    Block <|-- ToolResultBlock
    Block <|-- ThinkingBlock
    Block <|-- ImageBlock

    class AssistantTurn {
        +Message message
        +str stop_reason
        +Usage usage
    }
    class Usage {
        +int input_tokens
        +int output_tokens
        +int cached_tokens
        +float cost_usd
    }
    AssistantTurn --> Message
    AssistantTurn --> Usage
```

## 6. Code layout

```
rigging/
├── pyproject.toml
├── rigging.example.yaml
├── src/rigging/
│   ├── cli.py              # commands, progress view, approval prompts
│   ├── config.py           # load and validate rigging.yaml
│   ├── session.py          # Session, save and load
│   ├── loop.py             # the agent loop
│   ├── types.py            # Message, Block, ToolSpec, Usage, events
│   ├── events.py           # event bus
│   ├── context.py          # context manager
│   ├── policy.py           # budgets, permissions
│   ├── providers/
│   │   ├── base.py         # Provider protocol, Capabilities
│   │   ├── claude.py
│   │   └── openai.py
│   ├── tools/
│   │   ├── registry.py     # register, validate, execute
│   │   ├── builtin.py      # files, search, edit, shell
│   │   ├── mcp.py          # MCP client
│   │   └── sandbox.py      # container runner
│   └── trace.py            # JSONL writer, replay
└── tests/
    ├── fakes/              # scripted fake provider for tests
    └── evals/              # fixed tasks with known answers
```

A **fake provider** that replays scripted responses is part of the design from day one. It
lets us test the loop, policy and context code without calling a real model.

## 7. Build plan

Each milestone ends with something that runs.

| # | Milestone | Done when |
|---|---|---|
| 1 | Core loop, neutral types, Claude adapter, file tools, step budget | `rigging run` answers questions about a repo |
| 2 | Event bus, JSONL traces, `replay` | Any run can be replayed from its trace |
| 3 | Schema validation, tool errors fed back, output caps | The agent recovers from bad tool calls |
| 4 | Policy, approval prompts, sandboxed shell | Risky calls are asked about; shell runs in a container |
| 5 | Context manager, prompt caching | A 100-step run stays within the context window |
| 6 | Second provider adapter | The same task runs on two providers with only config changes |
| 7 | MCP client | Tools from an MCP server work like built-ins |
| 8 | Sessions and `resume`, eval suite | Runs survive restarts; evals run in CI |

## 8. Open decisions

- **The first job.** Rigging is general, but a first target sharpens every choice. A strong
  candidate is incident investigation over logs and code, which reuses the RCA agent's MCP
  tools and has answers we can check.
- **Sandbox runtime.** Docker is the default assumption. Lighter options exist but are less
  portable.
- **Adapter strategy.** Write each adapter on the vendor's own SDK, or use one multi-provider
  client library underneath. Own adapters give full control of features like caching, at the
  cost of more code.
- **Cost tracking.** Prices change, so they belong in config rather than code.
- **Async or sync.** The design assumes `asyncio`, so that parallel tool calls and streaming
  are straightforward.
