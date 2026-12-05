# Security Policy

## Reporting a Vulnerability

Please report suspected security vulnerabilities privately via **GitHub Private Vulnerability Reporting** on `ZeleMate/plinth` rather than opening a public issue or pull request.

## Public Repository Hygiene

`ZeleMate/plinth` is a public repository from day one:

- Never commit API keys, OAuth tokens, credentials, private URLs, personal filesystem paths, or private operational data to any branch, commit, or issue.
- Once the implementation stack is locked, `ZeleMate/repo-template` will be applied (`Agentic app: yes`) to enforce automated secret scanning, SHA-pinned CI security checks, an OWASP LLM/Agentic Top 10 threat model, `docs/agent-policy.md`, and Inspect AI evals.
