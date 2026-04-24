<div align="center">
  <img src="https://raw.githubusercontent.com/JoeCardoso13/JoeCardoso13/main/assets/under-construction.svg" alt="Under Construction" />
</div>

---

# WSL2 Health Monitor

A periodic agent that audits your WSL2 environment for resource bloat — on your terms.

## The Problem

WSL2 ships with a memory cap (typically 4GB), and it fills up faster than you'd think. A stray Firefox install, a forgotten Docker image, a Node modules graveyard from six months ago — individually harmless, collectively a sluggish system. And you never notice until it's already a problem.

## The Idea

A configurable agent that runs on a schedule, inspects your WSL2 environment, and flags anything that matches your personal definition of "bloat."

The definition is yours. You declare the rules:

```yaml
rules:
  - name: GUI browsers
    check: installed_packages
    match: [firefox, chromium, google-chrome]
    severity: warn

  - name: Oversized node_modules
    check: directory_size
    path: "~/*/node_modules"
    threshold: 500MB
    severity: flag

  - name: Dormant Docker images
    check: docker_images
    unused_for: 30d
    severity: info
```

The agent runs periodically, evaluates each rule, and surfaces a report — terminal output, a notification, or a log file, depending on your setup.

## Key Properties

- **User-defined rules** — bloat is subjective; the agent doesn't assume
- **Periodic execution** — runs on a schedule, not just when you remember to check
- **Lightweight** — the monitor itself should never be the thing eating your RAM
