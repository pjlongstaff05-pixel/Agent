# Agent: PJ's agent manager

## Goal
A personal manager agent for PJ. It will help set up
new agents and manage them across PJ's GitHub projects.

## Works today
- Issue triage in this repo: labels new or reopened
  issues (bug, enhancement, needs-info) and replies.

## Planned
1. Templates for new agents
2. A command that installs an agent in another repo
3. A registry of which agents run where
4. Health checks for failed runs

## Rules
- Keep agents small, with minimum permissions.
- Never commit API keys or tokens.
- Ask PJ before changing another repo.
