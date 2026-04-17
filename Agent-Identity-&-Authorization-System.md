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

When an agent is flagged mid-run, you're dealing with a live incident — the agent may still be executing, holding locks, or mid-way through a multi-step action. Here's how a well-designed system handles it:The response protocol has two distinct phases: the immediate reaction in the first few seconds, and the post-incident investigation. Here's how each phase works, and the key decisions involved.

<img width="640" height="822" alt="image" src="https://github.com/user-attachments/assets/97200c21-1917-400e-acfc-add7543c28cf" />
