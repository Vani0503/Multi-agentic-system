# Multi-agentic-system
Multi-Agent System:

Orchestrator Agent — coordinates everything, decides which specialist to call
Diagnosis Agent — runs tools, finds what/when/who
Action Agent — suggests experiments or fixes based on diagnosis
Reviewer Agent — reviews primary agent's conclusion instead of self-scoring confidence

Guardrails upgrade:

Replace explicit failure cases with scope-based guardrails
Automated test suite that runs against guardrails before deployment
