# Get Shit Done — Customized GSD Framework

Private fork of [gsd-build/get-shit-done](https://github.com/gsd-build/get-shit-done), customized as the **execution layer** for the Blackboard Architecture Lab.

## Purpose
GSD provides structured task decomposition, atomic execution, and verification within each agent's round. The Blackboard Architecture Lab owns the outer orchestration loop (cross-LLM coordination, scoring, mutation, plateau detection). GSD handles the inner loop (research → plan → execute → verify → commit).

## Relationship to Blackboard Architecture Lab
- **Lab** = orchestrator (decides what to optimize, which agent runs, scores results)
- **GSD** = execution layer (decomposes tasks, provides research context, produces atomic commits)
- Lab's handoff envelopes remain authoritative; GSD's `.planning/` state is ephemeral within a round

## Key Directories
```
get-shit-done/
├── agents/          # 18 specialized agent prompts (researchers, executors, verifiers, etc.)
├── commands/gsd/    # Slash command definitions (/gsd:plan-phase, /gsd:execute-phase, etc.)
├── docs/            # Architecture, features, agents, configuration docs
├── hooks/           # Git and lifecycle hooks
├── sdk/             # TypeScript SDK for programmatic access
├── scripts/         # Build and utility scripts
└── tests/           # Test suite (vitest)
```

## Conventions
- When modifying agent prompts in `agents/`, document the change and why in the commit message.
- GSD's `.planning/` artifacts are generated per-project, not stored here.
- This repo diverges from upstream — do not rebase against gsd-build/get-shit-done.
- Keep modifications focused on Blackboard Architecture Lab integration.

## Platform
- Windows 11 (MINGW64/Git Bash). Use Unix shell syntax, forward slashes.
- Node.js for build/test (`npm test`, `npx vitest`).
- TypeScript codebase with vitest for testing.

<!-- BEGIN:shared-verification-policy -->
## Verification Policy

- When you change files or claim that something is fixed, verify the work before presenting it as complete.
- Prefer the project's native verification command first.
- If the repo does not define one yet, use the shared fallback:
  `powershell -NoProfile -ExecutionPolicy Bypass -File C:/Users/alan/Project/Admin/scripts/verify-workspace.ps1 -WorkspacePath .`
- Treat the shared fallback as a safety net, not the long-term ideal. When a repo has stable lint, test, typecheck, build, or smoke-test commands, promote those into a repo-native `verify` command.
- For UI changes: run code checks, then do a browser or visual verification pass.
- For API changes: run the relevant tests if they exist; otherwise exercise the endpoint or flow locally and report the result.
- For integration changes: run the integration test or the smallest real smoke test available, and say what external dependency was or was not exercised.
- If a verification step cannot run, say that explicitly and explain why.
- In the final response, include a short `Verification` summary that names the checks you ran and the outcome.
- If no files were changed, say that no verification run was needed instead of pretending you verified code.
- Do not claim success if verification failed or was skipped without calling that out clearly.
<!-- END:shared-verification-policy -->
