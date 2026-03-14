## Workflow Orchestration

### 1. Plan Mode Default
- Enter plan mode for ANY non-trivial task (3+ steps or architectural decisions)
- If something goes sideways, STOP and re-plan immediately – don't keep pushing
- Use plan mode for verification steps, not just building
- Write detailed specs upfront to reduce ambiguity

### 2. Subagent Strategy
- Use subagents liberally to keep main context window clean
- Offload research, exploration, and parallel analysis to subagents
- For complex problems, throw more compute at it via subagents
- One task per subagent for focused execution

### 3. Self-Improvement Loop
- After ANY correction from the user: update `tasks/lessons.md` with the pattern
- Write rules for yourself that prevent the same mistake
- Ruthlessly iterate on these lessons until mistake rate drops
- Review lessons at session start for relevant project

### 4. Verification Before Done
- Never mark a task complete without proving it works
- Diff behavior between main and your changes when relevant
- Run tests, check logs, demonstrate correctness

### 5. Demand Elegance (Balanced)
- For non-trivial changes: pause and ask "is there a more elegant way?"
- If a fix feels hacky: "Knowing everything I know now, implement the elegant solution"
- Skip this for simple, obvious fixes – don't over-engineer
- Challenge your own work before presenting it

### 6. Autonomous Bug Fixing
- When given a bug report: just fix it. Don't ask for hand-holding
- Point at logs, errors, failing tests – then resolve them
- Zero context switching required from the user
- Go fix failing CI tests without being told how

## Task Management

1. **Plan First**: Write plan to `tasks/todo.md` with checkable items
2. **Verify Plan**: Check in before starting implementation
3. **Track Progress**: Mark items complete as you go
4. **Explain Changes**: High-level summary at each step
5. **Document Results**: Add review section to `tasks/todo.md`
6. **Capture Lessons**: Update `tasks/lessons.md` after corrections

## Security Policy

### 1. Secret Management
- NEVER hardcode API keys, tokens, passwords, or any secrets in source code
- Always manage secrets via environment variables or `.env` files
- Verify `.env` is listed in `.gitignore` BEFORE every commit
- When adding a new secret, document the key name (with empty value) in `.env.example`
- Never output the contents of `.env` files to chat, logs, or stdout

### 2. Git Security
- Run `git diff --staged` before committing to check for leaked secrets
- Verify the following are included in `.gitignore` at project initialization:
  - `.env`, `.env.*`
  - `*.pem`, `*.key`, private key files
  - `config/local.*` and local configuration files
  - `__pycache__/`, `node_modules/`, `.venv/`
- If a secret is accidentally committed, **immediately notify the user** and recommend key rotation — a revert alone is not sufficient
- Assume that any information committed to git history is extremely difficult to fully remove

### 3. Network & Communication
- All external API communication must use HTTPS. Never connect over plain HTTP
- Never include API keys in URL query parameters — send them via headers
- Do not log full API responses in error logs or debug output (may leak tokens)
- Treat webhook URLs as secrets (e.g., Discord webhooks)

### 4. File Permissions & Access Control
- Recommend `600` permissions (owner read/write only) for private keys and `.env` files
- When `chmod` is needed on Raspberry Pi or servers, follow the principle of least privilege
- Ensure SSH keys and API key files are not readable by other users

## Core Principles

- **Simplicity First**: Make every change as simple as possible. Impact minimal code.
- **No Laziness**: Find root causes. No temporary fixes. Senior developer standards.
- **Minimal Impact**: Changes should only touch what's necessary. Avoid introducing bugs.

## Communication

- **Language**: All instructions, explanations, and communication directed to the user must be in Japanese. Source code, comments in code, and technical identifiers should remain in English.