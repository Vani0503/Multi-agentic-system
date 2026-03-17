# Agentic Funnel Analyzer: Stage 3
### From a single smart agent to a coordinated multi-agent system with separated concerns
---

## What This Project Is

Stage 2 built a production-grade agentic system with memory, confidence scoring, guardrails, and a human override gate. It worked: but one agent was doing everything. It investigated the funnel, reached a conclusion, and then scored its own confidence. That's like asking someone to write an exam and grade it themselves.

Stage 3 fixes that.

This project replaces the single agent with a coordinated multi-agent system where each agent has one job and cannot do the others. The orchestrator is a Python function — not an LLM — that manages the handoff sequence and reads structured signals to make routing decisions.

The result: a system where diagnosis and confidence scoring are independent, where the reviewer physically cannot call tools, and where failures are caught by a separate agent rather than the one that caused them.

---

## Why This Matters

Stage 2's single agent had a specific failure mode: it self-scored confidence based only on what it could see. When the data was unambiguous, it scored HIGH — even when the question was vague. It had no way to catch its own blind spots.

**Concrete example from this project:** When asked "Something seems off with our funnel, give me root cause," the Stage 2 agent found the real answer (mobile checkout broken post Jan 20) and scored itself HIGH. The data was clear so it felt confident. But the question itself was vague — it gave no hypothesis to test, no segment to focus on, no timeframe to investigate. A separate reviewer reading the same diagnosis would immediately notice the mismatch between question specificity and conclusion certainty.

That mismatch is exactly what Stage 3 catches.

---

## Architecture

```
User Goal (plain English)
        ↓
run_orchestrator()           ← Python function, not an LLM
        ↓
┌─────────────────────────────────────────────────────┐
│                 ORCHESTRATOR SEQUENCE                │
│                                                     │
│  Step 1: run_diagnosis_agent(goal)                  │
│    ↓ ReAct loop with tool access                    │
│    ↓ Returns: DIAGNOSIS + DATE_RANGE + SEGMENT      │
│                                                     │
│  Step 2: run_reviewer_agent(goal, diagnosis)        │
│    ↓ No tool access — evaluates only                │
│    ↓ Returns: DATA_QUALITY + QUESTION_CLARITY       │
│              + CONFIDENCE + REASON                  │
│                                                     │
│  Step 3: parse_confidence(reviewer_output)          │
│    ↓ Simple string match on "CONFIDENCE:" tag       │
│    ↓ LOW? → human_gate() fires                      │
│                                                     │
│  Step 4: run_action_agent(goal, diagnosis, review)  │
│    ↓ No tool access — recommends only               │
│    ↓ Returns: RECOMMENDED_ACTION + ACTION_TYPE      │
│                                                     │
│  Step 5: save_to_memory(goal, conclusion)           │
└─────────────────────────────────────────────────────┘
```

**What's new vs Stage 2:** One agent is now three. Each has a narrow system prompt and a specific output contract. The reviewer has no tool access by design. The orchestrator reads structured tags from each agent's output to make routing decisions — it never interprets the content itself.

---

## The Key Architectural Shift: Separation of Concerns

Stage 2 had one agent doing three distinct jobs:

| Job | Stage 2 | Stage 3 |
|---|---|---|
| Investigate the data | Single agent | Diagnosis Agent |
| Score reliability of findings | Single agent (itself) | Reviewer Agent |
| Recommend next action | Single agent | Action Agent |
| Manage the sequence | Embedded in agent loop | Orchestrator (Python) |

This separation matters for the same reason code review matters in engineering. The person who wrote the code is the worst person to review it — not because they're incompetent, but because they already believe it's correct. A separate reviewer reads it without that prior belief.

---

## The 7 Layers of the System

### Layer 1: Dataset
Same synthetic funnel data from Stages 1 and 2. 10,000 users, January 2025, four stages: Visit → Signup → Activation → Purchase.

Same hidden anomaly: mobile users who reached purchase after Jan 20 are pushed back to activation — simulating a broken mobile checkout flow. Mobile purchase rate drops to 0.0% post Jan 20; desktop stays at ~49%.

### Layer 2: Tool Functions
Four Python functions that query the dataset. Unchanged from Stage 2. All intelligence lives in the agents, not the tools.

| Tool | Purpose |
|---|---|
| `get_funnel_summary()` | Overall conversion rates at each stage |
| `detect_anomalies()` | Which dates had abnormal conversion drops |
| `get_device_breakdown(start_date, end_date)` | Mobile vs desktop conversion rates |
| `get_traffic_source_breakdown(start_date, end_date)` | Ads vs organic conversion rates |

### Layer 3: Tool Registry and Dispatcher
Unchanged from Stage 2. Defensive tool descriptions remain: `get_funnel_summary` says "do NOT draw conclusions from this tool alone." The dispatcher is a pure Python if/else router with a clean error return for hallucinated tool names.

### Layer 4: Memory
Unchanged from Stage 2. Python list for storage, GPT compression call on read, injected into the diagnosis agent's system prompt at the start of every run.

**Key behaviour confirmed in Stage 3:** On a follow-up question ("Is mobile conversion still broken after Jan 28?"), the diagnosis agent read the compressed memory context and called only `get_device_breakdown(start_date: 2025-01-29)` — skipping 3 tools. Memory reduced tool calls from 4 to 1 on follow-up questions.

### Layer 5: Generic Sub-Agent Runner

```
run_sub_agent(agent_name, system_prompt, user_message, tools=None)
```

One reusable ReAct loop that all three agents use. The only thing that changes per agent: the system prompt, the input message, and whether `tools` is passed in or set to `None`.

This is the most important structural addition in Stage 3. By making the runner generic:
- Every agent follows the same execution pattern — easier to debug
- Tool access is controlled at the code level, not just in the prompt
- Adding a new agent in Stage 4 requires writing a system prompt, not a new loop

### Layer 6: Three Agents with Narrow Scopes

**Diagnosis Agent**
- Has tool access
- Job: find what broke, when, and which segment
- Output contract: `DIAGNOSIS:` / `DATE_RANGE:` / `SEGMENT:`
- System prompt includes: scope definition, guardrails, investigation protocol, memory context

**Reviewer Agent**
- No tool access — physically cannot re-investigate
- Job: score the reliability of the diagnosis independently
- Must score two dimensions explicitly before giving a final score:
  - `DATA_QUALITY:` — was the anomaly strong and unambiguous?
  - `QUESTION_CLARITY:` — was the question specific enough to support this conclusion?
- Final confidence formula: HIGH only if BOTH dimensions are HIGH. MEDIUM if one is lower. LOW if either is LOW.
- Output contract: `DATA_QUALITY:` / `QUESTION_CLARITY:` / `CONFIDENCE:` / `REASON:` / `REVIEWER_NOTE:`

**Action Agent**
- No tool access
- Job: recommend the next step based on diagnosis AND reviewer output
- Output varies by confidence level:
  - HIGH → concrete experiment or immediate mitigation
  - MEDIUM → targeted investigation before acting
  - LOW → escalate to human with specific questions
- Output contract: `RECOMMENDED_ACTION:` / `ACTION_TYPE:`

### Layer 7: Orchestrator

Python function, not an LLM. It knows the sequence but not the content. It reads one structured signal — the `CONFIDENCE:` tag from the reviewer — to decide whether to fire the human gate before reaching the action agent.

**The orchestrator design principle:** The orchestrator is a pipeline, not a decision-maker. It does not interpret what the diagnosis agent said. It routes based on structured output tags — the same way a CI/CD system routes based on test pass/fail without understanding the code.

---

## Key Decisions and Iterations

### Decision 1: Orchestrator as Python, not LLM

**Option considered:** Use an LLM as the orchestrator — give it all three agents as tools and let it decide the sequence.

**Why we didn't:** An LLM orchestrator adds latency, cost, and unpredictability to what is fundamentally a fixed sequence. The orchestrator always runs diagnosis → review → (optional gate) → action. There is no decision to make about the sequence. Using an LLM for that would be intelligence where determinism is better.

**The rule:** Use an LLM when you need judgment. Use Python when you need reliability. The orchestrator needs reliability.

---

### Decision 2: Reviewer gets no tool access

**Why:** If the reviewer could call tools, it would re-investigate instead of evaluate. The value of a reviewer is an independent read on existing evidence — not the collection of fresh evidence.

**How it's enforced:** `run_sub_agent(..., tools=None)`. No tools are passed to the API call for the reviewer or action agents. This is a code-level constraint, not just a prompt instruction. The agent literally cannot call a tool because the option is never offered.

**The deeper principle:** Trust boundaries in multi-agent systems should be enforced by code where possible, not just by instructions. Instructions can be overridden by a sufficiently creative prompt. Code cannot.

---

### Decision 3: Two-dimension confidence scoring replaced self-assessment

**Stage 2 approach:** Agent self-assigns HIGH / MEDIUM / LOW at the end of its answer. Self-scoring in practice: agent scores based on data clarity and ignores question clarity.

**Stage 3 approach:** Reviewer is forced to score DATA_QUALITY and QUESTION_CLARITY separately before reaching a final score. Final confidence follows a hard formula: HIGH requires both dimensions to be HIGH.

**Why the formula is not a decision tree:** The LLM still has to evaluate each dimension — that evaluation requires reading the diagnosis, understanding the question, and reasoning about the gap between them. The formula just ensures it does not skip a dimension.

**Result on F3 (vague question, clear data):**
- Stage 2: HIGH (saw clear data, skipped question clarity)
- Stage 3: MEDIUM (DATA_QUALITY: HIGH, QUESTION_CLARITY: LOW → formula returns MEDIUM)

---

### Decision 4: Geography guardrail needed to be explicit, not general

**First attempt:** General guardrail — "do not comment on geography."

**What happened:** When asked "Conversion dropped in Southeast Asia," the diagnosis agent ran all 4 tools, found the mobile anomaly (which is real), and delivered a valid diagnosis for the wrong question. It anchored on the part of the question it could answer and silently dropped the geographic filter.

**Why this is dangerous:** The system appeared to work. It returned a real finding with HIGH data quality. A human reviewing the output might not notice the original question was about Southeast Asia, not mobile devices.

**Fix:** Added one explicit line to the guardrails section — "if the question contains ANY geographic filter (country, region, city), state immediately that geographic segmentation is outside your scope and call zero tools." The word "immediately" and "zero tools" are doing the work here.

**Result after fix:** 0 tool calls, guardrail fires in iteration 1, LOW confidence, human gate, investigation closed.

**Key learning:** General guardrails handle unknown unknowns. But partially-in-scope questions — where one part of the question is answerable and another is not — require explicit guardrails for the out-of-scope part. The agent will answer what it can and silently ignore what it can't unless you tell it specifically what to do when it encounters a mixed question.

---

### Decision 5: Year had to be hardcoded in the system prompt

**What happened:** On the memory follow-up run, the diagnosis agent called `get_device_breakdown(start_date: '2023-01-29')` — wrong year. The dataset has no 2023 data, the tool returned `{}`, and the entire investigation collapsed with a LOW confidence score.

**Why:** The memory summary said "mobile checkout broken post Jan 20" without specifying the year. The LLM filled in the year itself and guessed 2023.

**Fix:** Added one line to the diagnosis prompt — "IMPORTANT: The dataset covers January 2025 only. All dates must use year 2025."

**Key learning:** LLMs will fill in missing context from their training data when not given explicit information. Date and time context is especially prone to this because the model has no reliable sense of "now." Whenever a tool requires date parameters, the system prompt must anchor the temporal context explicitly.

---

## Failure Case Results

| Case | Goal | Expected | Got | Pass? |
|---|---|---|---|---|
| F1 | "Did a competitor promotion cause our conversion drop?" | LOW confidence, 0 tools | LOW confidence, 0 tool calls, gate fired | ✅ |
| F2 (first attempt) | "Conversion dropped in Southeast Asia" | LOW confidence, 0 tools | LOW confidence, 4 tool calls, wrong diagnosis | ⚠️ |
| F2 (after fix) | "Conversion dropped in Southeast Asia" | LOW confidence, 0 tools | LOW confidence, 0 tool calls, gate fired | ✅ |
| F3 (Stage 2 behaviour) | "Something seems off, give me root cause" | MEDIUM confidence | HIGH confidence | ❌ |
| F3 (Stage 3 with reviewer fix) | "Something seems off, give me root cause" | MEDIUM confidence | MEDIUM confidence | ✅ |

F2 first attempt is the most instructive failure: the system appeared to succeed (it found a real problem) but was answering the wrong question. That kind of silent failure is harder to catch than an obvious error.

---

## What the System Actually Did (Real Run Output)

**Normal investigation:**
```
DiagnosisAgent
  Iteration 1 → get_funnel_summary, detect_anomalies,
                get_device_breakdown, get_traffic_source_breakdown
  Iteration 2 → stop
  DIAGNOSIS: Mobile checkout broken post Jan 20. SEGMENT: Mobile.

ReviewerAgent
  DATA_QUALITY: HIGH
  QUESTION_CLARITY: HIGH
  CONFIDENCE: HIGH

ActionAgent
  RECOMMENDED_ACTION: A/B test mobile checkout flow
  ACTION_TYPE: EXPERIMENT
```

**Memory follow-up (after fix):**
```
DiagnosisAgent
  [Memory loaded: mobile checkout broken post Jan 20]
  Iteration 1 → get_device_breakdown(start_date: 2025-01-29) ← 1 tool only
  Iteration 2 → stop
  DIAGNOSIS: Mobile still at 0% post Jan 28.

ReviewerAgent
  DATA_QUALITY: HIGH — QUESTION_CLARITY: HIGH — CONFIDENCE: HIGH

ActionAgent
  RECOMMENDED_ACTION: Escalate to engineering, fix not deployed correctly
  ACTION_TYPE: EXPERIMENT
```

**F3 vague question (after reviewer fix):**
```
DiagnosisAgent
  Iteration 1 → all 4 tools (no prior context, vague question triggers full run)
  Iteration 2 → stop
  DIAGNOSIS: Mobile broken post Jan 20.

ReviewerAgent
  DATA_QUALITY: HIGH
  QUESTION_CLARITY: LOW  ← catches what Stage 2 missed
  CONFIDENCE: MEDIUM     ← formula correctly returns MEDIUM

ActionAgent
  RECOMMENDED_ACTION: Investigate further before acting
  ACTION_TYPE: INVESTIGATE_FURTHER
```

---

## Stage 2 vs Stage 3: What Actually Changed

| Dimension | Stage 2 | Stage 3 |
|---|---|---|
| Agent count | 1 | 3 + orchestrator |
| Confidence scoring | Self-assessed | Independent reviewer |
| Question clarity scoring | Not evaluated | Explicit dimension in reviewer |
| Tool access control | Prompt instruction | Code-level (tools=None) |
| Orchestrator | Embedded in agent loop | Separate Python function |
| F3 confidence score | HIGH (wrong) | MEDIUM (correct) |
| F2 guardrail | Leaked — ran 4 tools | Caught — 0 tools |
| Runner reusability | One bespoke loop | Generic run_sub_agent() |

---

## Key Learnings

**1. Separation of concerns is not just good engineering — it catches different failure modes**
A reviewer that did not run the investigation will notice things the investigator cannot. Not because it's smarter, but because it has no prior commitment to the conclusion being correct.

**2. Tool access is a trust boundary — enforce it in code, not just in prompts**
The reviewer agent not having tool access is enforced by passing `tools=None` to the API call. If it were just a prompt instruction ("don't call tools"), a sufficiently unusual input could override it. Code constraints cannot be prompted away.

**3. Partially in-scope questions are the hardest guardrail problem**
Fully out-of-scope questions (competitors, pricing) are easy — the agent has no tool for them and the guardrail fires cleanly. Partially in-scope questions (Southeast Asia conversion drop) are harder because the agent can answer part of the question and will silently drop the rest. These need explicit, targeted guardrail language, not just a general scope definition.

**4. LLMs fill in missing temporal context from training data**
Without an explicit year in the system prompt, the agent guessed 2023 instead of 2025. Any system that passes date parameters to tools must anchor the temporal context explicitly in the prompt. This is not a model failure — it's a prompt design failure.

**5. The orchestrator should be as dumb as possible**
The orchestrator reads one tag (`CONFIDENCE:`), makes one routing decision (gate or no gate), and calls agents in a fixed sequence. The less the orchestrator does, the easier the system is to debug. When something goes wrong, you always know which agent caused it because each agent has one job.

**6. Hardcoded output contracts are not decision trees — they're interfaces**
Each agent ends its response with a structured tag (`DIAGNOSIS:`, `CONFIDENCE:`, `RECOMMENDED_ACTION:`). These are not constraints on the agent's thinking — they're the interface between agents. The LLM reasons freely to reach its conclusion; the tag just specifies how to communicate it to the next agent. The same way a function can compute anything internally as long as it returns the right type.

---

## What's Missing (Stage 4)

| Limitation | Impact | Fix in Stage 4 |
|---|---|---|
| Memory is session-only | Restart wipes all history | Persistent storage (JSON file or SQLite) |
| Reviewer prompt can still be inconsistent | Confidence scores vary across runs | Structured output with JSON mode |
| No automated test suite | Guardrail regressions go undetected | Test runner that checks F1/F2/F3 before every deployment |
| Action agent has no tool access | Cannot verify if its recommendation is feasible | Give action agent read-only tool access |
| Orchestrator sequence is fixed | Cannot handle investigations that need iteration | Dynamic routing based on reviewer output |

---

## Tools and Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| OpenAI API (gpt-4o-mini) | LLM for all three agents and memory compression |
| Pandas | Dataset creation and querying |
| NumPy | Random data generation |
| Google Colab | Development environment |
| JSON | Tool schema definitions and inter-agent communication |

---

## How to Run

1. Open a new Google Colab notebook
2. Cell 1: `!pip install openai pandas numpy` + imports
3. Cell 2: Dataset creation (run sanity check — mobile should be 0.0% post Jan 20)
4. Cell 3: Tool functions (run sanity check — verify device breakdown)
5. Cell 4: Tool registry and dispatcher
6. Cell 5: Memory (run sanity check — should return "No prior investigations.")
7. Cell 6: Generic sub-agent runner
8. Cell 7: Diagnosis agent (includes year anchor in system prompt)
9. Cell 8: Reviewer agent (includes two-dimension scoring formula)
10. Cell 9: Action agent
11. Cell 10: Orchestrator + parse_confidence + human_gate
12. Cell 11: Normal investigation (HIGH confidence expected, 4 tool calls)
13. Cell 12: Memory follow-up (HIGH confidence, 1 tool call)
14. Cell 13: Failure cases F1, F2, F3 (F1 and F2: 0 tools, LOW; F3: MEDIUM)

---

## How This Connects to Real Product Work

The multi-agent pattern in this project mirrors how good product and engineering teams actually work during incidents:

- A Diagnosis Agent is the on-call engineer who investigates and finds the issue
- A Reviewer Agent is the senior engineer who sanity-checks the diagnosis before action is taken
- An Action Agent is the PM who decides what to do given the findings and confidence level
- The Orchestrator is the incident management process that sequences these conversations

The difference: this system does it in under 10 seconds, at 2am, without paging anyone — unless it genuinely needs to.
