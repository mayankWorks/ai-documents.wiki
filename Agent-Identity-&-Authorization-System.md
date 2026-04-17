**I can assign cryptographic identities to each agent, so that all agent actions are authenticated and traceable.** - This means you are moving away from relying on easily stolen passwords or API keys and instead giving each agent a unique, verifiable digital signature (often using public-key infrastructure like Ed25519 keys). This allows the system to prove "who" an agent is and "what" it is allowed to do, establishing a "Zero Trust" environment where every action is authenticated and traceable.


### blast radius containment for compromised agents

<img width="640" height="640" alt="image" src="https://github.com/user-attachments/assets/55609a40-749a-4245-92e2-f81d014a50aa" />

**State isolation between agents**. 
Agents sharing memory or a shared scratchpad is a lateral movement vector. Each agent should have its own isolated working context. Cross-agent communication should go through the orchestrator, not shared state.

**Revocation on anomaly**. 
The audit log should do more than record — it should feed an anomaly detector watching for things like: unusual tool call patterns, prompt content that looks like injection, attempts to access out-of-scope resources, or output volume spikes. On detection, the orchestrator revokes the agent's tokens and moves it to read-only isolation before deciding whether to terminate it.

**Human escalation for irreversible actions**. 
Any action that can't be undone (deleting data, sending emails, making payments, pushing to production) should require explicit human approval or at minimum a confirmation checkpoint — even if the agent claims the orchestrator authorized it. Compromised orchestrators are a real threat model too.

### What happens when an agent is flagged as compromised mid-run?

When an agent is flagged mid-run, you're dealing with a live incident — the agent may still be executing, holding locks, or mid-way through a multi-step action.

Here's how a well-designed system handles it: The response protocol has two distinct phases: the immediate reaction in the first few seconds, and the post-incident investigation. Here's how each phase works, and the key decisions involved.

<img width="640" height="822" alt="image" src="https://github.com/user-attachments/assets/97200c21-1917-400e-acfc-add7543c28cf" />

The key decisions in detail

**Revocation must be synchronous, not eventual.**
The very first action — before any assessment — is cutting the agent's credentials. An async revocation that takes seconds is too slow if the agent is still making tool calls. This means your permission gate needs a live token validation path (check against a revocation list, not just a signed JWT) so the gate can enforce the revocation immediately.

**In-flight action triage is the hardest part.**
The agent may have been mid-way through a multi-step write when it was flagged. You need to know: did it already commit? Is there a compensating transaction available? Was data sent externally? The answers determine whether you're in a "contain and monitor" posture or a "notify affected parties" posture. This is why idempotent, reversible tool design matters so much — it turns a potential disaster into a recoverable incident.

**Isolate vs. terminate is a confidence question.**
If the anomaly detection fired with low confidence (unusual pattern, not a definitive attack signal), isolation is better — you preserve the agent's state for forensics and can restart it if the flag was a false positive. If the confidence is high, or if the agent has already exfiltrated something or executed an irreversible action, terminate immediately and focus entirely on damage assessment.

**The forensic snapshot is your post-mortem material.**
Before you wipe anything, capture: the full prompt/context window the agent was operating with, the sequence of tool calls and their outputs, any external responses it received, and the specific input that triggered the anomaly. Prompt injection attacks in particular leave a clear artifact — the injected instruction will be visible in the captured context.

**Policy update closes the loop.** 
The incident only ends when you've answered: how did this happen, and what changes to permission scope, anomaly detection thresholds, or input sanitization would have caught it earlier or reduced the blast radius?


### What anomaly signals should trigger a compromised-agent flag?

Good anomaly detection is about catching behavioral drift — the difference between what an agent is supposed to do and what it's actually doing. 
Here are the signal categories, roughly ordered from easiest to implement to most sophisticated.

<img width="640" height="872" alt="image" src="https://github.com/user-attachments/assets/e7b62565-13d5-470b-8f93-f90151bc707e" />

### Ways to detect anomaly :

1. implement rate limiting and scope checking on agent tool calls
2. detect prompt injection in agent inputs at runtime
* Layer 1 — Structural: separate instructions from content - so that prompt is separate than the code
* Layer 2 — Lexical: pattern matching on known attack phrases
* Layer 3 — Model-based: a separate inspector LLM : a cheap llm which just detects this before the actual llm call.
* Layer 4 — Behavioral: intent comparison : even if injection slips through input scanning, you can catch it by comparing what the agent was asked to do with what it's about to do. Check the agent's pending tool calls against its original task description before execution.
Example : an agent tasked to "summarise this document" that's now trying to call a mail-sending tool.



### Investigate automatic credential revocation mechanisms

The key idea is simple: detect compromise → immediately cut off access → contain damage → recover safely
The challenge is doing this fast, reliably, and without breaking legitimate workflows.

### What is lateral movement.
Lateral movement is the set of techniques an attacker uses to move from one compromised system to another within a network, after gaining an initial foothold.

Instead of attacking directly from the outside, the attacker "lands" on a low-value system (e.g., a compromised user workstation or an AI agent), then pivots across the network to find higher-value targets (e.g., databases, domain controllers, or sensitive AI model repositories).

### Analyze lateral movement prevention strategies.
### Study damage assessment and forensics capabilities.
### Research recovery and remediation workflows.
