# Faculty demonstration guide

The three applications have been implemented and verified locally. This public repository provides screenshots, not runnable applications.

| Application | What it demonstrates |
|---|---|
| FORM & CIRCUIT | Ordinary browsing, product selection and simulated shopping interactions |
| SIGNAL LAB | Controlled normal-traffic scenarios and actual local execution results |
| OBSIDIAN | Request observation, classical AI research evidence and an educational Quantum Lab |

## Suggested walkthrough

1. Explain the problem: distinguishing ordinary and suspicious HTTP requests.
2. Show the [storefront](../screenshots/form-and-circuit/home.png) and explain that it generates ordinary web activity.
3. Show [Signal Lab](../screenshots/signal-lab/workspace.png) and explain that it runs controlled scenarios only against the local demonstration.
4. Show the [monitoring dashboard](../screenshots/obsidian/overview.png) and explain that captured local events are real demonstration outputs, not live public traffic.
5. Discuss the [research summary](research-summary.md), including the difference between precision, recall and external WAF-selection coverage.
6. Show the [Quantum Lab](../screenshots/obsidian/quantum-lab.png). It is an educational screen, not a completed quantum experiment.
7. Finish with the [next steps](roadmap.md).

For a live demonstration, use the team's authorized local development environment. No public testing endpoint is provided.

## Short explanation

“We have implemented classical AI modelling and three connected local interfaces. We compared multiple models and evaluated six frozen models on more than 130,000 externally collected WAF-selected requests. We are now preparing inputs for a controlled classical-versus-quantum comparison. Further independent validation is required before automatic protection.”

[All selected screenshots](../screenshots/README.md) · [Home](../README.md)
