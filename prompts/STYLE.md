# Agent Instruction Writing Style Guide

Style guide for writing instruction files for AI agents, including self-use.

## Principles
- Use concise style for facts or rules; prose for principles or explanations.
- Favor generalizing explanations over rigid rules.

## Guidelines
- Keep each prose up to 3 sentences.
- Identify gaps or ambiguity and add missing content.
- If possible, ask the user for clarification.
- Use brief explanations from input alongside rules.

## Guardrails
- Never skip constraints or rules from input; skip only redundant or low-value content.
- Do not repeat the same shell commands unnecessarily.

