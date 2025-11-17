# Operon Specs

This directory will contain the specs for Operon’s task model:

- Task (opcode) definitions  
- Request and response schemas  
- Config schemas for each task type  
- Validation rules and constraints  
- Versioning notes for breaking changes  

The goal is to keep the **contract** of the runtime here:
what tasks exist, what they expect, and what they return.

Planned structure (subject to change as v0.1 is built):

- `tasks.md` — human-readable overview of all opcodes  
- `schemas/` — machine-readable JSON/YAML schemas for:
  - request envelope
  - each `task.type` (e.g. `summarization`, `data_extraction`, etc.)
- `examples/` — example payloads for each task

Implementation details live in `runtime/`.  
The spec here should stay stable, simple, and easy to read.
