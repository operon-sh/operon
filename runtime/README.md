# Operon Runtime

This directory will contain the core runtime for Operon.

The runtime is responsible for:

- Accepting task invocation requests
- Validating the request schema
- Routing tasks to the configured model or backend
- Applying opcode-specific root prompts and config
- Executing the call (LLM or other backend)
- Normalizing and returning the response
- Logging tokens, cost, latency, and errors
- Applying pre- and post-execution policies

At a high level, the runtime will expose:

- A single HTTP API for invoking tasks
- Internal modules for:
  - task/opcode handling
  - routing and configuration
  - policy evaluation
  - metering and tracing

Implementation details (stack, modules, and layout) will be added as v0.1 is built out.
For now, this file exists as a placeholder to define the intent of this directory.
