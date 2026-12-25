<div align="center">

# Rajat Srivastava

### **Building the Agentic Infrastructure Stack**
*Identity, Memory, Execution Tracing & Hardware Runtimes for Autonomous AI Agents*

[![GitHub](https://img.shields.io/badge/GitHub-rajat397-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rajat397)
[![Twitter Follow](https://img.shields.io/badge/Twitter-Follow-1DA1F2?style=for-the-badge&logo=x&logoColor=white)](https://x.com)
[![Status](https://img.shields.io/badge/Focus-AI_Infrastructure-0A84FF?style=for-the-badge)](https://github.com/rajat397)

<br/>

> *"If your agent's memory cannot leave the harness, it was never yours."*

</div>

---

### 🏛️ The Agentic Stack Architecture

I design and build the foundational layers that make autonomous software agents **trustworthy, portable, and auditable**.

<table>
  <thead>
    <tr>
      <th width="20%">Layer</th>
      <th width="35%">Capabilities & Philosophy</th>
      <th width="45%">Open Source Repositories</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Layer 4<br/>Execution & Tracing</b></td>
      <td>Deterministic capture of agent browser & terminal workflows. Reproducible forensic replay.</td>
      <td>
        • <b><a href="https://github.com/rajat397/agenttape">agenttape</a></b> — Record browser + terminal workflows into MP4<br/>
        • <b><a href="https://github.com/rajat397/agentid-live-demo">agentid-live-demo</a></b> — Multi-modal execution verification
      </td>
    </tr>
    <tr>
      <td><b>Layer 3<br/>Memory & Wisdom</b></td>
      <td>Bitemporal belief logs with provenance, trust gating, and proof of erasure. Harness-neutral authority.</td>
      <td>
        • <b><a href="https://github.com/rajat397/agentic-wisdom">agentic-wisdom</a></b> — Authority plane for agent beliefs<br/>
        • <b><a href="https://github.com/rajat397/kodand">kodand</a></b> — Language-agnostic persistent context layer
      </td>
    </tr>
    <tr>
      <td><b>Layer 2<br/>Identity & Guardrails</b></td>
      <td>Cryptographic agent identity, policy constraints, and runtime approval gating.</td>
      <td>
        • <b><a href="https://github.com/rajat397/agentid-core">agentid-core</a></b> — Stop unapproved actions, prove approved ones<br/>
        • <b><a href="https://github.com/rajat397/agent-defs">agent-defs</a></b> — Standardized agent capability definitions
      </td>
    </tr>
    <tr>
      <td><b>Layer 1<br/>Runtimes & Interfaces</b></td>
      <td>OS-level computer use, AXI ergonomic CLI standards, and local execution environments.</td>
      <td>
        • <b><a href="https://github.com/rajat397/landfall">landfall</a></b> — Linux computer-use agent (Wayland/X11 + MCP)<br/>
        • <b>AXI Suite</b> — Token-efficient CLI standards for agent ergonomics
      </td>
    </tr>
  </tbody>
</table>

---

### 🚀 Core Engineering Flagships

<details open>
<summary><b>🧠 agentic-wisdom — The Authority Plane for Agent Beliefs</b></summary>
<br/>

An open protocol and reference engine for what autonomous agents are allowed to believe and remember across vendor harness boundaries.
- **Bitemporal Event Log:** Tracks both when an event occurred and when it was recorded.
- **Five Core Primitives:** `checkpoint`, `recall`, `handoff`, `commit`, `forget`.
- **Harness-Agnostic:** Seamless portability between Claude Code, OpenCode, Codex, and custom runtimes.
- 👉 [Explore agentic-wisdom →](https://github.com/rajat397/agentic-wisdom)
</details>

<details open>
<summary><b>🛡️ agentid-core — Agent Identity & Action Gating</b></summary>
<br/>

Cryptographic guardrails and runtime traceability for autonomous agents executing in real production environments.
- **Non-Repudiation:** Cryptographically prove every action an agent took.
- **Human-in-the-Loop Gating:** Intercept high-blast-radius API calls before execution.
- 👉 [Explore agentid-core →](https://github.com/rajat397/agentid-core)
</details>

<details open>
<summary><b>🎥 agenttape — Browser & Terminal Execution Recorder</b></summary>
<br/>

Forensic recording and audit logs for agentic actions across browser sessions and shell environments compiled directly into clean video artifacts.
- 👉 [Explore agenttape →](https://github.com/rajat397/agenttape)
</details>

---

### 🛠️ Core Engineering Philosophy

- **Local-First & Resilient:** SQLite, append-only logs, zero unnecessary external network dependencies on critical paths.
- **Token-Efficient Ergonomics:** Built on AXI (Agent eXperience Interface) and TOON serialization standards to minimize context fatigue.
- **Harness Neutrality:** Tools and state belong to the principal and the agent, not vendor sandboxes.

---

### 🤝 Connect & Collaborate

- 💼 **Roles:** Seeking Staff / Principal AI Infrastructure and Agent Systems roles at frontier labs and high-growth AI startups.
- 💡 **Founders & Researchers:** Open to collaborating on agent governance, memory protocols, and computer-use runtimes.
- 📬 **Reach out:** Connect directly via GitHub issues/discussions or ping me on [X/Twitter](https://x.com).

<div align="center">
<sub>Crafted for the frontier of autonomous agent engineering.</sub>
</div>
