# Rigging

**A harness for agents.**

On a ship, the rigging is the set of lines and fittings that holds up the sails and lets the
crew steer the wind's power. Rigging does the same for language-model agents: it gives a
model tools, context and limits, and turns its output into controlled work.

> **Status:** early development. Nothing here is stable yet, and the design will change.

## What it aims to do

- **Agent loop.** Send the model a task, run the tools it calls, feed back the results and
  stop when the work is done or a budget runs out.
- **Tools.** Define tools once, with typed inputs and outputs, and let the harness validate
  calls before running them.
- **Context.** Decide what the model sees on each turn, and trim or summarize history as it
  grows.
- **Guardrails.** Set step, token and time budgets, require approval for risky actions and
  sandbox side effects.
- **Observability.** Record every model call, tool call and result, so you can replay a run
  and see why the agent did what it did.

## Getting started

There's nothing to install yet. Watch or star the repo to follow progress, and see the
[project board](https://github.com/users/harshPareek-git/projects/4) for planned work.

## Contributing

Issues and ideas are welcome. Open an issue to discuss a change before sending a pull
request.

## License

No license has been chosen yet. Until one is added, all rights are reserved.
