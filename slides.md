---
# try also 'default' to start simple
theme: seriph
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: Researcher, a profession in full transformation
info: |
  ## Demo: AI-assisted paper review
  Claude Code + academic Skills + ILaaS — the ESR sovereign cloud
# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
colorSchema: light
highlighter: shiki
mdc: true
pdf: true
export: true
download: true
transition: slide-left
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
# duration of the presentation
duration: 35min
layout: cover
---
# A journey into the heart of laboratory life

## AI stops "*simply answering*". It acts, computes, produces hypotheses, experiment plans ...

*From RAGaRenn to ILaaS: experimenting within the ESR federated cloud*

<div class="pt-12">
<span class="px-2 py-1 rounded">
Live demo
</span>
</div>

<!-- Notes : Welcome. The title is deliberately broad: it is the opening observation. The presentation itself is a piece of the demonstration (Slidev + agents, written with a model hosted on ILaaS). -->

---
layout: center
---

# Program
0. **Disclaimer**
1. **A few reminders about agentics** — AI stops simply answering. It acts, computes, produces hypotheses, experiment plans ...
2. **A first demo**
3. **A trajectory for the ESR** — from RAGaRenn to the ILaaS federation
     -  The principle: your harness, your tools, your data at home, the brain in a sovereign cloud
4. **A second demo** — reviewing a research paper *(live)*
5. **What it changes** for the ESR
6. **Is all this really reasonable ?**
7. **What now ?**

<!-- Notes : Announce that we keep the technical part brief and focus on meaning. -->


---
layout: image-right
image: /img/olivierbarais.png
---

# Olivier Barais

**Prof. @Univ. Rennes — IRISA/INRIA**  [🌐](https://olivier.barais.fr)


## My areas of expertise

- 🔒 Secure Software Supply Chain
- 🏗️ Dynamic software architecture
- 🧩 Software language engineering
- 🌐 Distributed systems
- ☁️ Cloud computing
- 📐 Model-driven engineering




---
layout: default
---

<div class="slide-flex">

  <div class="flex-photo-side">
    <img src="/img/notanai.png" class="flex-photo" alt="Olivier Barais in flex mode" />
  </div>

  <div class="flex-text">

# ~~AI~~ Researcher ?


> ⚠️ **I am not an AI researcher.**

My work focuses on software engineering, not AI:

- 🔒 Secure Software Supply Chain
- 🏗️ Dynamic software architecture
- 🧩 Software language engineering
- 🌐 Distributed systems
- ☁️ Cloud computing
- 📐 Model-driven engineering
- 🏴󠁵󠁳󠁩󠁡󠁿 ~~AI…~~


</div>
</div>

<style>
del { color: red; text-decoration-thickness: 3px; }
.image-left-container .slidev-layout { background: #fafafa; }

  .slide-flex {
    display: flex;
    align-items: center;        /* vertical centering */
    justify-content: space-between;
    gap: 2rem;
    height: 100%;
  }
  .flex-photo-side {
    width: 40%;                 /* same proportion as the image-left layout */
    flex-shrink: 0;
  }
  .flex-photo {
    width: 100%;                /* -> we see the full width of the image */
    height: auto;               /* automatic height, NOT full height */
    max-height: 65vh;           /* optional limit to stay compact */
    object-fit: contain;        /* guarantees no cropping */
    border-radius: 12px;
    box-shadow: 0 8px 20px rgba(0,0,0,0.2);
  }
  .flex-text {
    width: 55%;
  }

</style>






---
layout: two-cols-header
---

# 2. From Chatbot to Agent

The fundamental shift: **talking vs acting**.

::left::
### The Chatbot (Passive)
- **Role:** Advisor, writer, synthesizer
- **Input:** Pure text (the prompt)
- **Output:** Pure text (the completion)
- **External world:** Sealed off, no impact
- **Limits:**
  - Doesn't know what happened 5 min ago
  - Can't book a ticket or close a GitHub issue

::right::
<div class="ml-4">

### The Agent (Active)
- **Role:** Operator oriented toward a **goal**
- **Actions:** Has **side effects**
  - Reads a database
  - Writes a file to disk
  - Calls a payment API
- **Feedback:** Observes the result of its action and corrects its course on error

</div>

---
layout: default
---

# 2.1. Overview: The 5 pillars of the agent

An agent is not a monolithic block, but an assembly of 5 interconnected components:

<div class="mt-4 flex justify-center">

```mermaid {scale: 0.75}
graph LR
    subgraph AGENT ["Agentic System"]
        G[🎯 Goal / Objective] --> B[🧠 Brain : LLM]
        M[(💾 Memory)] <--> B
        B <--> T[🛠️ Tools]
    end
    T <--> E[🌍 External World / APIs / OS]
    
    style B fill:#0d9488,stroke:#14b8a6,stroke-width:2px,color:#fff
    style AGENT fill:#f8fafc,stroke:#cbd5e1,stroke-width:1px
    style G fill:#f1f5f9,stroke:#94a3b8,color:#000
    style M fill:#f1f5f9,stroke:#94a3b8,color:#000
    style T fill:#f1f5f9,stroke:#94a3b8,color:#000
    style E fill:#e2e8f0,stroke:#64748b,color:#000
```

</div>

<div class="grid grid-cols-5 gap-2 mt-6 text-center text-xs">
  <div class="p-2 border rounded bg-gray-50 dark:bg-gray-800"><b>1. The Goal</b><br/>The mission & its success criteria</div>
  <div class="p-2 border rounded bg-teal-50 dark:bg-teal-950 font-bold border-teal-500">2. The Brain<br/>Reasoning & planning</div>
  <div class="p-2 border rounded bg-gray-50 dark:bg-gray-800"><b>3. The Tools</b><br/>Ability to act and observe</div>
  <div class="p-2 border rounded bg-gray-50 dark:bg-gray-800"><b>4. The Memory</b><br/>Short-term vs Long-term</div>
  <div class="p-2 border rounded bg-gray-50 dark:bg-gray-800"><b>5. The Loop</b><br/>Perceive ➔ Decide ➔ Act</div>
</div>

---
layout: two-cols-header
---

# 2.2. The Brain: The LLM as cognitive engine

In the agent, the LLM is not used for its "culture", but as an **orchestrator**.

::left::
### Its responsibilities:
- **Intent understanding:** Translate a vague need into a precise action.
- **Task Planning:** Decompose a complex problem into sequential steps.
- **Tool selection:** Choose *which* tool to call with *which* formal parameters.
- **Self-evaluation:** Judge whether the received observation solves the problem or whether to change strategy.

::right::
<div class="ml-4 p-4 rounded-xl border border-teal-500/30 bg-teal-50 dark:bg-teal-950">
  <div class="font-bold text-teal-600 mb-2">The right model for the right role</div>
  <p class="text-xs text-gray-600 dark:text-gray-300 leading-relaxed">
    Not all models make good agent "brains":
  </p>
  <ul class="text-xs mt-2 space-y-2">
    <li><b>Fast models (e.g. Haiku, GPT-4o-mini):</b> very good for simple sub-tasks (extraction, summarizing a tool).</li>
    <li><b>Reasoning models (<i>e.g.</i> o1, R1, Sonnet, (expensive)):</b> essential for the main orchestration, the backtracking and the detection of execution errors.</li>
  </ul>
</div>

---
layout: default
---

# 2.3. The Hands and the Senses: The Tools

Without tools, an LLM has no side effect. Tools transform an intention into deterministic computation.

<div class="grid grid-cols-4 gap-4 mt-6 text-xs">
  <div class="p-3 border rounded bg-gray-50 dark:bg-gray-800">
    <div class="font-bold text-teal-600 text-sm mb-1">🌐 Web Search & Scraping</div>
    Access to real-time information, fresh technical documentation, fact-checking.
    <div class="mt-2 text-gray-400 font-mono text-[10px]">Tavily, Perplexity API, Playwright</div>
  </div>
  <div class="p-3 border rounded bg-gray-50 dark:bg-gray-800">
    <div class="font-bold text-teal-600 text-sm mb-1">💻 Code interpreter</div>
    Sandboxed execution of generated code to make precise calculations, manipulate files or plot graphs.
    <div class="mt-2 text-gray-400 font-mono text-[10px]">Python REPL, E2B, Docker sandbox</div>
  </div>
  <div class="p-3 border rounded bg-gray-50 dark:bg-gray-800">
    <div class="font-bold text-teal-600 text-sm mb-1">🗄️ Data / SQL access</div>
    Querying relational databases or internal business APIs (CRM, ERP, Jira).
    <div class="mt-2 text-gray-400 font-mono text-[10px]">Text-to-SQL, GraphQL, REST connectors</div>
  </div>
  <div class="p-3 border rounded bg-gray-50 dark:bg-gray-800">
    <div class="font-bold text-teal-600 text-sm mb-1">🔌 System connectors</div>
    Direct interaction with the file system, git, or sending e-mails.
    <div class="mt-2 text-gray-400 font-mono text-[10px]">MCP Servers, Bash CLI, GitHub API</div>
  </div>
</div>

<div class="mt-6 p-3 bg-amber-50 dark:bg-amber-950 border border-amber-400 rounded text-xs">
  ⚠️ <b>Design rule (heuristic):</b> In direct prompting (all tool signatures in the context), aim for fewer than <b>10-15 tools per agent</b>: beyond that, the selection error rate climbs. If you need to expose far more tools, don't bloat the context: attach a <b>tool retriever</b> (relevant subset selected by search before the LLM call) — you then handle catalogs of several hundred tools.
</div>

---
layout: two-cols-header
---

# 2.4. Protocol Focus: MCP (Model Context Protocol)

How to avoid the integration hell of the $N$ models with the $M$ tools?

::left::

<div>

### The open standard (Anthropic, 2024)
- **The historical problem:** Every framework (LangChain, LlamaIndex, CrewAI) rewrote its own Jira, GitHub, Postgres... connectors
- **The MCP solution:** The "USB-C port" of AI. A universal protocol based on **JSON-RPC 2.0**.
- **The base primitives of an MCP server:**
  - 🛠️ **Tools:** Functions executable by the model (*actions*)
  - 📄 **Resources:** Read-only data (*context, logs, files*)
  - 💬 **Prompts:** Pre-parameterized instruction templates
  - 🤖 **Sampling:** the server can also request an LLM inference from the client
</div>

> ⚠️ *Note: open-source protocol (Anthropic, 2024), not a standard from a standardization body (IETF/W3C). The ecosystem evolves fast: agent↔agent interoperability via A2A (2025).*



::right::


```mermaid
graph TD
    subgraph CLIENT ["Host / Agent Client"]
        LLM[Agent / IDE / Claude Desktop]
    end

    subgraph PROTOCOL ["MCP Protocol (JSON-RPC)"]
        direction TB
        LLM <-->|Discovery & Calls| S1[MCP GitHub server]
        LLM <-->|Discovery & Calls| S2[MCP Postgres server]
        LLM <-->|Discovery & Calls| S3[MCP Local Files server]
    end

    style CLIENT fill:#f8fafc,stroke:#94a3b8
    style PROTOCOL fill:#f0fdfa,stroke:#0d9488
    style LLM fill:#0d9488,color:#fff
```

<div class="mt-2 p-2 bg-teal-50 dark:bg-teal-950 border border-teal-500/40 rounded text-[11px] text-gray-600 dark:text-gray-300">
  💡 <b>Benefit:</b> You develop an MCP server for your internal tool <i>once</i>, and it instantly becomes usable by any compatible agent or IDE.

</div>
<style>
li {
  font-size: 0.85em;
}
</style>


---
layout: default
---

# 2.5. Skills (Agent Skills): the procedural memory

Skills don't connect an agent to tools: they teach it **how to do its job**. Launched by Anthropic in October 2025, published as an **open standard on Dec 18, 2025** (agentskills.io), today supported by **40+ products** (Claude Code, Copilot, pi.dev, Opencode, Hermes, VS Code, Codex, Cursor, Gemini CLI…).

<div class="grid grid-cols-2 gap-6 mt-4 text-xs">

<div class="p-4 border rounded-xl bg-gray-50 dark:bg-gray-800">

### Principle

- A **Skill = a folder** containing a **`SKILL.md`** file (YAML `name` + `description` frontmatter, then Markdown instructions) + optional scripts, references and assets.
- **Progressive loading:** at startup, the agent only loads the **frontmatter** (≈ 100 tokens per Skill). The full instructions are only read **if the user's request "matches" the description**.
- ➜ You can install dozens of Skills at **near-zero context cost**.

### Where to store them
- `.claude/skills/`, `.github/skills/`, `.agents/skills/`
- Committed to the git repo → **immediate team sharing, versioned**.

</div>

<div class="p-1 border-1 border-sky-500 rounded-xl bg-sky-50 dark:bg-sky-950">

### The difference with MCP (to remember)

<table class="text-xs w-full">
  <thead>
    <tr class="border-b">
      <th class="text-left py-1">Primitive</th>
      <th class="text-left py-1">Role</th>
      <th class="text-left py-1">Context cost</th>
    </tr>
  </thead>
  <tbody>
    <tr class="border-b">
      <td class="py-1 font-bold">Skills</td>
      <td class="py-1">Procedural know-how (how to do)</td>
      <td class="py-1">≈ 0 tokens at rest, loaded on demand</td>
    </tr>
    <tr class="border-b">
      <td class="py-1 font-bold">MCP</td>
      <td class="py-1">External connectivity (tools, data, APIs)</td>
      <td class="py-1">Heavy: ~55k tokens for 5 servers / 58 tools (before <i>tool search</i> −85 %)</td>
    </tr>
    <tr>
      <td class="py-1 font-bold">CLAUDE.md</td>
      <td class="py-1">Permanent context (loaded at every session)</td>
      <td class="py-1">Always loaded → keep it short</td>
    </tr>
  </tbody>
</table>

### They compose
A Skill can <b>pilot an MCP server</b>: define which tools to call, in which order and with which interleaved checks (reference by full name, e.g. `BigQuery:bigquery_schema`).

</div>

</div>


<style>
h3 {
  font-size:1.4em;
}
p{
  margin-top:0em;
  margin-bottom:0em;
  font-size:0.85em;
}
td {
  padding-top:0.5em;
  padding-bottom:0.5em;
}
  </style>


---
layout: default
---

# 2.5. Writing a Skill: anatomy of a `SKILL.md`

The **description** is the routing key: it is on it alone that the agent decides to load the Skill. It must describe *what* the Skill does **and** *when to use it*, in the 3rd person, with the vocabulary the user actually types.

<div class="grid grid-cols-2 gap-6 mt-4 items-start">

<div class="p-3 bg-gray-900 text-gray-100 rounded-lg font-mono text-[11px] leading-relaxed overflow-auto">

<div class="text-sky-400 font-bold">// .claude/skills/document-academique/SKILL.md</div>
--<br/>
name: document-academique<br/>
description: Write and format an academic <br/>
&nbsp;&nbsp;document (capsule, course, dissertation) to<br/>
&nbsp;&nbsp;the university's standards. Use as soon as a<br/>
&nbsp;&nbsp;course .md file, a summary or a defense is<br/>
&nbsp;&nbsp;requested.<br/>
allowed-tools: Bash Read Write<br/>
--<br/>
<br/>
# Writing an academic document<br/>
1. Read the style reference: `references/style-guide.md`.<br/>
2. Retrieve the thematic outline in `references/plan.md`.<br/>
3. Structure: intro ➔ 3 parts ➔ summary ➔ quiz.<br/>
4. Respect the domain vocabulary (no marketing).<br/>
5. End with a call to "factual verification".<br/>

<div class="text-sky-400 font-bold">// references/style-guide.md (loaded on demand)</div>
Capsule ≤ 12 min, slides ≤ 15, code must be executable…

</div>

<div class="text-xs space-y-2">

<div class="p-3 border rounded bg-gray-50 dark:bg-gray-800">
  <b>✍️ Good practices</b>
  <ul class="mt-1 space-y-1">
    <li>Keep a body <b>&lt; 500 lines / ~5 000 tokens</b>; split the rest into linked reference files 1 level deep.</li>
    <li>Restrict with `allowed-tools` (e.g. `Bash Read`): write limit = security limit.</li>
    <li>Share via versioning through `.claude/skills/`; generate the scaffold with the official `skill-creator` Skill.</li>
  </ul>
</div>


</div>

</div>

<style>
h3 {
  font-size:1.4em;
}
p{
  margin-bottom:0em;
  font-size:0.85em;
}
td {
  padding-top:0.5em;
  padding-bottom:0.5em;
}
  </style>

---
layout: default
---

# 2.5. Writing a Skill: anatomy of a `SKILL.md`

The **description** is the routing key: it is on it alone that the agent decides to load the Skill. It must describe *what* the Skill does **and** *when to use it*, in the 3rd person, with the vocabulary the user actually types.

<div class="grid grid-cols-2 gap-6 mt-4 items-start">

<div class="p-3 bg-gray-900 text-gray-100 rounded-lg font-mono text-[11px] leading-relaxed overflow-auto">

<div class="text-sky-400 font-bold">// .claude/skills/document-academique/SKILL.md</div>
--<br/>
name: document-academique<br/>
description: Write and format an academic <br/>
&nbsp;&nbsp;document (capsule, course, dissertation) to<br/>
&nbsp;&nbsp;the university's standards. Use as soon as a<br/>
&nbsp;&nbsp;course .md file, a summary or a defense is<br/>
&nbsp;&nbsp;requested.<br/>
allowed-tools: Bash Read Write<br/>
--<br/>
<br/>
# Writing an academic document<br/>
1. Read the style reference: `references/style-guide.md`.<br/>
2. Retrieve the thematic outline in `references/plan.md`.<br/>
3. Structure: intro ➔ 3 parts ➔ summary ➔ quiz.<br/>
4. Respect the domain vocabulary (no marketing).<br/>
5. End with a call to "factual verification".<br/>

<div class="text-sky-400 font-bold">// references/style-guide.md (loaded on demand)</div>
Capsule ≤ 12 min, slides ≤ 15, code must be executable…

</div>

<div class="text-xs space-y-2">


<div class="p-3 border-2 border-amber-400 rounded bg-amber-50 dark:bg-amber-950">
  <b>⚠️ Security (supply chain)</b>
  <ul class="mt-1 space-y-1">
    <li>A SKILL.md is readable Markdown: **read it before installing**, audit the embedded scripts (undocumented network calls, self-declared metadata).</li>
    <li>Keep guardrails with `PreToolUse` Hooks (block `rm`, `curl | sh`) and a working directory limited to the project.</li>
    <li>Prefer `anthropics/skills` and verified editors (Vercel, Trail of Bits…).</li>
  </ul>
</div>
<div class="mt-3 p-2 bg-sky-50 dark:bg-sky-950 border border-sky-400/40 rounded text-center text-xs">
  💡 a Skill is a text file that is <i>sovereign, portable, versioned</i>, it works with 40+ agents, on-premise as well as in the cloud.  <BR/>
  It is our shared "business procedure".
</div>

</div>

</div>


<style>
h3 {
  font-size:1.4em;
}
p{
  margin-bottom:0em;
  font-size:0.85em;
}
td {
  padding-top:0.5em;
  padding-bottom:0.5em;
}
  </style>


---
layout: default
---

# 2.6. The Harness : the agent's armor

<div class="text-teal-600 font-semibold mb-1">
  "You never release a bare LLM into the wild: you lock it inside a strict software harness."
</div>

The **harness** is the deterministic software framework that drives, constrains and monitors the agent during its lifecycle. It fulfills two vital functions:

<div class="grid grid-cols-2 gap-2 mt-1 text-xs">

<div class="p-2 border-2 border-teal-500 rounded-xl bg-teal-50 dark:bg-teal-950">
  <div class="font-bold text-sm text-teal-600 mb-1">🛡️ 1. The Execution Harness (Runtime)</div>
  <div class="text-gray-500 mb-3 italic">Guarantee security and stability in production</div>

  <ul class="space-y-1">
    <li><b>Budget guardrails:</b> Strict token ($) cap and per-session timeouts.</li>
    <li><b>Critical action interception:</b> Block destructive commands (<code>DROP TABLE</code>, <code>rm</code>) and force human validation (*Human-in-the-loop*).</li>
    <li><b>Environment isolation:</b> Code execution in a sealed sandbox (MicroVM / ephemeral Docker).</li>
    <li><b>Telemetry & Tracing:</b> Step-by-step capture (OpenTelemetry) to replay runs in case of a bug.</li>
  </ul>
</div>

<div class="p-2 border rounded-xl bg-gray-50 dark:bg-gray-800">
  <div class="font-bold text-sm text-indigo-500 mb-2">🧪 2. The Evaluation Harness (Eval)</div>
  <div class="text-gray-500 mb-3 italic">Measure performance scientifically</div>

  <ul class="space-y-1">
    <li><b>Reproducible test bench:</b> Replay the agent on a set of frozen scenarios (e.g. SWE-bench-like benchmarks).</li>
    <li><b>Regression detection:</b> Check that a prompt or model change does not break 15% of passing cases.</li>
    <li><b>Automated asserters:</b> Check the final state of the system rather than the produced text (e.g: <i>"does the repo's unit test pass?"</i>).</li>
  </ul>
</div>

</div>

<div class="mt-6 p-2 bg-gray-100 dark:bg-gray-800 rounded text-center text-xs font-mono">
  👉 <b>Remember this engineer's rule:</b> The intelligence is in the model, but the industrial reliability is in the <u>harness</u>.
</div>

<style>
.text-xs {
  font-size: 0.8em;
}
.text-sm {
  font-size: 0.8em;
}
li {
  font-size: 0.8em;
}
p {
  font-size: 0.8em;
}


</style>


---
layout: default
zoom: 0.98
---


# 2.7. Summary of the Agentic Vocabulary

<div class="p-2 bg-teal-50 dark:bg-teal-950 border border-teal-500 rounded-xl space-y-1">
  <div class="font-bold text-teal-600 text-lg">The complete anatomy of an Agent:</div>
  <ul class="text-sm space-y-2">
    <li>🧠 <b>Brain:</b> The LLM drives <i>control</i> (plan, selection, transition); its "culture" serves its decisions, not the output. Delegate exact computation to the tools — for reliability, not incapacity.</li>
    <li>🛠️ <b>Tools:</b> Rigorous typed functions (API, Sandbox, SQL) that provide <b>action</b>, <b>observation</b> and deterministic accuracy.</li>
    <li>💾 <b>Memory:</b> Short-term (pruned scratchpad) for the current run; Long-term (Vector / Key-Value / Graph) for persistence.</li>
    <li>🎯 <b>Goal:</b> Measurable objective, decomposed into sub-steps, with explicit stop conditions (<code>FINAL_ANSWER</code>, <code>max_iterations</code>).</li>
    <li>🔁 <b>Cycle:</b> Iterative loop <code>Perceive ➔ Reason ➔ Act ➔ Observe</code> — structured, framed, but where each decision remains <b>stochastic</b>.</li>
    <li>🛡️ <b>Harness:</b> The <u>cross-cutting</u> armor that <b>drives, constrains, isolates and evaluates</b> the agent — it is what guarantees industrial reliability (the model is intelligent, the harness is safe).</li>
    <li>🔒 <b>Security:</b> Any tool output is <b>data, never an instruction</b> (anti-injection) — least privilege, human validation on sensitive actions.</li>
  </ul>
</div>

<div class="mt-6 text-center text-sm text-gray-500">
  <div class="font-medium text-teal-600">In one sentence: <i>an agent = a controlled LLM, a memory, tools — and a harness that makes the whole reliable.</i></div>
</div>




----

# 3. 🎬 Live demo & en route to the national strategy

<div class="grid grid-cols-2 gap-4 text-sm mt-4">

<div class="border-t-4 border-green-500 rounded-lg p-4 shadow-sm">
  <div class="font-bold text-green-700 mb-2">✍️ Demo — the thank-you letter</div>
  <ul class="space-y-1.5">
    <li>A harness (<b>Hermes</b>), the brain (<b>ILaaS</b>)</li>
    <li>No skill but an mcp with wordcraft</li>
    <li>The agent <b>drafts a thank-you letter</b> — tailored tone, clean structure, in seconds/minutes</li>
    <li><b>Human in the loop</b> : the signature and the final word remain ours</li>
  </ul>
  <div class="mt-3 text-xs opacity-70">→ The same setup produces very different artifacts: only the <b>competence</b> or <b>tools</b> available to the agent change.</div>
</div>

<div v-click class="border-t-4 border-blue-500 rounded-lg p-4 shadow-sm">
  <div class="font-bold text-blue-700 mb-2">What trajectory for the ESR</div>
  <ul class="space-y-1.5">
    <li>Toward a federated infrastructure <b>open to the whole ESR</b></li>
  </ul>
  <div class="mt-3 text-xs opacity-70">→ From a set of local initiatives (<i>e.g.</i> RAGaRenn) to a <b>national, shared and sovereign foundation</b>.</div>
</div>

</div>


<!-- Notes : This slide bridges the technical (the agent) and the political (the scale). The thank-you letter shows the setup applies to the lab's administrative work, not just to research. We link to the national project: same infrastructure, same skills, pooled. -->

---

# 3. And why not simply subscribe ?

<div class="text-lg text-gray-600 mb-4">
The honest question to ask. And the answer depends less on the <b>model</b> than on <b>who hosts it</b>?
</div>

<div class="grid grid-cols-2 gap-4 text-sm mt-4">

<div class="border-t-4 border-green-500 rounded-lg p-4 shadow-sm">
  <div class="font-bold text-green-700 mb-2">Agreed: yes, it's excellent</div>
  <ul class="space-y-1.5">
    <li>🥇 Top-level models worldwide</li>
    <li>🎨 Polished, ready-to-use tooling</li>
    <li>⚡ Near-immediate startup</li>
  </ul>
  <div class="mt-3 text-xs opacity-70">The path of least resistance is real — which is why it needs a <b>substantive argument</b>, not a reflex.</div>
</div>

<div class="border-t-4 border-amber-500 rounded-lg p-4 shadow-sm">
  <div class="font-bold text-amber-700 mb-2">But, for a public service: three brakes</div>
  <ul class="space-y-1.5">
    <li>🔒 <b>Sovereignty</b> — papers, medical or student data, code, negotiations… transit outside our control, toward a foreign private player.</li>
    <li>💶 <b>Cost</b> — a per-seat license, 1000+ staff, a bill that grows with usage and a subscription dependency.</li>
    <li>🕳️ <b>Data leak</b> — each prompt exposes sensitive fragments we neither control nor retrieve.</li>
  </ul>
</div>

</div>

<div class="mt-6 p-3 bg-gray-100 rounded-lg text-center text-sm">
This is the heart of the ILaaS answer: <b>open-weight models, the same tools</b>, hosted in infrastructure the ESR controls
</div>

<!-- Notes : We anticipate the most frequent counter-argument ("why make life complicated?"). We immediately concede the quality so as not to be caricatural, then set out the three brakes that belong to the public-service mission: sovereignty, shareable cost, confidentiality. Naturally continues into the RAGaRenn → ILaaS trajectory. -->

---

# 4. The trajectory: from RAGaRenn to ILaaS

<div class="grid grid-cols-4 gap-3 text-sm mt-6">

<div class="border rounded-lg p-3 shadow-sm">
<b>2024</b><br/>🚀 <b>RAGaRenn</b> (Univ. Rennes)<br/><span class="text-xs">Open source RAG assistant, hosted at the Brittany ESR regional datacenter (Eskemm Data)</span>
</div>

<div class="border rounded-lg p-3 shadow-sm">
<b>Early 2025</b><br/>🤝 <b>ILaaS Federation</b><br/><span class="text-xs">Pooling of institutions sharing the same findings</span>
</div>

<div class="border rounded-lg p-3 shadow-sm">
<b>Today</b><br/>🌍 <b>~80 institutions</b><br/><span class="text-xs">An operational federated infrastructure, open to the whole ESR, 200+ applications
Consortium expansion from 5 to 24 partners</span>

</div>

<div class="border rounded-lg p-3 shadow-sm">
<b>Tomorrow</b><br/>🛣️ <b>2026 roadmap</b><br/><span class="text-xs">Prospects for national pooling —  CINES (GENCI), AMUE, DINUM</span>
</div>

</div>

<div class="mt-6 p-3 bg-gray-100 rounded-lg text-center">
An alternative AI: <b>sovereign, sober, resilient, trustworthy</b> — vs commercial solutions
</div>

<div class="mt-6 p-3 bg-gray-100 rounded-lg text-center">
A dynamic: <b>initially driven by the University</b> — with support from lab colleagues in their spare time
</div>


<!-- Notes : RAGaRenn = the local starting point. ILaaS = the collective scaling-up. We emphasize: same findings, bottom-up and federative approach, ministry support. -->

---
layout: center
---

# 4. ILaaS, the principle in one sentence

<div class="text-xl font-bold my-4">
Your <span class="text-primary">interface</span> stays at home,<br/>
the <span class="text-primary">intelligence</span> goes into a federated and sovereign cloud.
</div>

<div class="grid grid-cols-3 gap-4 text-sm mt-6">
  <div class="border rounded-lg p-3 shadow-sm">💻 <b>The client software</b><br/>AnythingLLM, Claude Code, Hermes, pi.dev, … installed on your machine, with your habits</div>
  <div class="border rounded-lg p-3 shadow-sm">🔌 <b>The API</b><br/>a simple "link", an open standard (OpenAI / Anthropic format)</div>
  <div class="border rounded-lg p-3 shadow-sm">🧠 <b>The model</b><br/>hosted on the ILaaS federated infrastructure</div>
</div>

<div class="mt-6 text-sm opacity-80">
Like a TV plugged into a streaming service: the content is produced elsewhere, we consume it at home with our remote — without lock-in.
</div>

<!-- Notes : Messaging analogy also possible (Thunderbird + mail server). The key point: we decouple the tool from the brain. That's what makes the profession's transformation absorbable. -->

---
layout: two-cols-header
---

# 4. The architecture


::left::

<diagramme>
<div class="border rounded-lg p-4 mb-3 shadow-sm bg-white">
  <b>YOUR MACHINE</b><br/>
  · Claude Code / Hermes / Pi (harness + agentic loop)<br/>
  · Academic skills (markdown)<br/>
  · Files, code, data <i>stay here</i>
</div>
<div class="text-center text-2xl">⬇ 🔑 API (Bearer)</div>
<div class="border rounded-lg p-4 shadow-sm bg-white">
  <b>ILaaS — ESR sovereign and federated cloud</b><br/>
  · LiteLLM gateway<br/>
  · Models: Qwen, Mistral, Gemma…<br/>
  · <i>devllm.ilaas.fr</i>
</div>
</diagramme>

::right::

<div class="pl-6">

### What stays with us
- Documents, vector database, embeddings
- Code, repository, security hooks
- The reasoning, *visible* step by step

### What goes into the cloud
- Only the **necessary context**
- Document excerpts, code snippets
- The model computation, then the return

<br/>

✓ A bit better-controlled confidentiality — we never expose everything, only the strict necessary. But many other risks ...

</div>

<!-- Notes : What matters to convey: only useful fragments leave the machine. We don't "give our data" to AI. -->

---

# 4. Evolution of open models


![](/img/d7.png)

---
layout: section
---

# 5. 🎬 A second demo

## The review of a research paper, live

<!-- Notes : Transition to the live. We make room: the most telling part is what comes. -->

---

# 5. The demo setup

<div class="grid grid-cols-3 gap-4 text-sm mt-4">

<div class="border-t-4 border-blue-500 rounded-lg p-4 shadow-sm">
  <b>1. The harness</b><br/>
  <b>Claude Code</b> — the local agent that observes, reasons, acts, verifies (loop) and stops at each step for our confirmation.
</div>

<div class="border-t-4 border-green-500 rounded-lg p-4 shadow-sm">
  <b>2. The competence</b><br/>
  <b>"Academic Paper Reviewer"</b> — a skill that turns the agent into a review committee: 7 specialized reviewers.
</div>

<div class="border-t-4 border-purple-500 rounded-lg p-4 shadow-sm">
  <b>3. The brain</b><br/>
  <b>ILaaS</b> — the model runs in an ESR sovereign cloud. We change models without changing tool, nor reflexes.
</div>

</div>

<div class="mt-6 p-3 bg-amber-50 border border-amber-200 rounded-lg text-sm">
⚠️ Essential reminder: <b>human in the loop</b>. The research question, the argument and the interpretation remain ours — AI helps with the grunt work.
</div>

<!-- Notes : Three independent bricks that compose: harness, competence, brain. This is the red thread of the whole presentation. -->

---

# 5. What the "Paper Reviewer" skill does

<div class="grid grid-cols-2 gap-4 text-sm mt-4">
  <div class="border rounded-lg p-4 shadow-sm">
  👨‍🏫 <b>7 review agents</b>, like a real editorial committee:
  <ul>
  <li>3 thematic reviewers</li>
  <li>1 methodological reviewer</li>
  <li>1 citation checker — queries Semantic Scholar to track invented references</li>
  </ul>
  </div>
  <div class="border rounded-lg p-4 shadow-sm">
  🥊 <b>A "Devil's Advocate"</b> that attacks the thesis:
  <ul>
  <li><b>anti-sycophancy</b> protocol — it cannot back down too quickly under pressure</li>
  <li>noted concession threshold, to avoid the complacency bias</li>
  </ul>
  </div>
</div>

<div class="mt-6 p-3 bg-gray-100 rounded-lg text-center text-sm">
⚙️ <b>Frame-lock</b>: an AI criticizing a thesis often stays within the frame it was given — hence a structured external look. <br/>The pipeline <b>stops at each step</b> for our validation.
</div>

<!-- Notes : This is the "scientific" heart of the demo. We insist on the guardrails: anti-sycophancy, citation verification, human-in-the-loop. -->

---

# 5. Demo walkthrough *(live)*

1. We launch **Claude Code** pointed at ILaaS (one API key, no GPU at home)
2. We load the "Academic Paper Reviewer" skill
3. We submit the paper to it — the file stays **local**
4. **Observe**: the agent reads the paper, breaks it down, looks for weaknesses
5. **Reason → act → verify**: it produces a structured review, criterion by criterion
6. We **validate each step** before it continues

<div class="mt-8 text-sm opacity-70 text-center">
⏱️ Autonomous on the grunt work; the scientific judgment remains ours.
</div>

<!-- Notes : Here we do the real demo. The rest of the speech fits in one sentence: watch the grunt work that is taken off us, not the decision. -->

---

# 5. Meta-demo: the loop is closed

<div class="mt-4 p-4 border rounded-lg shadow-sm text-sm">
This presentation itself has been <b>written, proofread and structured</b> with the same setup:
</div>

<div class="grid grid-cols-3 gap-4 text-sm mt-4">
  <div class="border rounded-lg p-3 shadow-sm">🛠️ <b>The tool</b><br/>Slidev — slides written in Markdown, versioned, reviewed like code</div>
  <div class="border rounded-lg p-3 shadow-sm">🤖 <b>The agent</b><br/>Claude Code, which drafted and self-reviewed this support</div>
  <div class="border rounded-lg p-3 shadow-sm">🧠 <b>The brain</b><br/>models from the ILaaS catalog, on sovereign infrastructure</div>
</div>

<div class="mt-4 text-sm opacity-80">
Tomorrow, "making your presentation" or "reviewing a paper" will be done this way: <b>the tool changes, the habit remains, the brain is shared.</b>
</div>

<!-- Notes : Strong demonstrative effect. We show that the setup is not a technician's gadget: it produces here, before your eyes, the support you are looking at. -->


---
layout: center
---

# 6. What it changes for the ESR

<div class="grid grid-cols-2 gap-4 text-sm mt-4">
  <div Uenclass="border-l-4 border-blue-500 pl-3">
  🛡️ <b>Sovereignty & trust</b><br/>open source components, data managed in the ESR, co-built usage framework
  </div>
  <div class="border-l-4 border-green-500 pl-3">
  🌱 <b>Sobriety</b><br/>zero individual GPU; pooling and frugality (choice of efficient models)
  </div>
  <div class="border-l-4 border-purple-500 pl-3">
  🔓 <b>No lock-in</b><br/>the interface and the model evolve independently; we change models without changing habits
  </div>
  <div class="border-l-4 border-amber-500 pl-3">
  💶 <b>Readable costs</b><br/>controlled quotas and consumption, no all-inclusive subscription at a single vendor
  </div>
</div>

<div class="mt-6 p-3 bg-gray-100 rounded-lg text-center text-sm">
The best of both worlds: familiar, polished tools backed by powerful models, <b>without commercial dependency</b>.
</div>


---

## 6. Where are we?


![](/img/d16.png)





---
layout: section
---

# 7. 🚨 But at what cost? The problems of AI & agentics

## A technology going too fast to be sustainable?

<!-- Notes : Turning point of the presentation. After showing what the technology enables, we lucidly set out the bill: pace, energy, resources, and a cascade of risks. This is what justifies a usage framework, neither rejection nor enthusiasm. -->

---
zoom: 0.91
---

# 7. A technology that moves very fast (too fast?)

<div class="text-lg text-gray-600 mb-4">
Every week brings a new model, a new capability. The pace of innovation outruns the <b>frameworks</b> that should govern it.
</div>

<div class="grid grid-cols-3 gap-4 text-sm mt-4">

<div class="border-t-1 border-red-500 rounded-lg p-1 shadow-sm">
  <div class="font-bold text-red-700 mb-2">⚡ A market in permanent acceleration</div>
  <ul class="space-y-0.5">
    <li>New models, tools and agents every week</li>
    <li>Hardware and software needs evolve from one month to the next</li>
    <li>Hard to follow, evaluate and master over time</li>
  </ul>
</div>

<div class="border-t-1 border-red-500 rounded-lg p-1 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🚀 Deploying before evaluating</div>
  <ul class="space-y-0.5">
    <li>Systems ship before being sufficiently tested</li>
    <li>Risk of blind trust in unverified results</li>
    <li>Guardrails are built afterwards</li>
  </ul>
</div>

<div class="border-t-1 border-red-500 rounded-lg p-1 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🏛️ A framework that runs behind</div>
  <ul class="space-y-0.5">
    <li>Legal (GDPR, AI Act) and ethics in permanent catch-up</li>
    <li>Institutions, training, risk culture lagging behind</li>
    <li>Baseline standards set by companies, not by the public authorities</li>
  </ul>
</div>

</div>

<div class="border-t-1 border-amber-500 rounded-lg mt-4 ">
  <div class="font-bold text-amber-700 mb-2">🧠 The human factor: not <b>ONLY</b> a collective capacity</div>
  <ul>
    <li><b>Individual mastery</b> : our capacity to grasp, use and keep control of the tools: <i>not just an institutional guardrail</i></li>
    <li><b>Meaning of work</b>, especially research: understand, verify, correct, learn: <i>not just produce</i></li>
    <li>If the tool does everything for us, <b>what will we have learned</b> ? A use that delegates without understanding impoverishes training and expertise</li>
  </ul>
</div>

<div class="mt-4 p-1 bg-red-50 border border-red-200 rounded-lg text-sm text-center">
⚠️ Efficiency is not sustainability: the performance of the technology outstrips our capacity to take it on <BR></BR>
 <b>collectively</b> (frameworks, energy) but also <b>individually</b> (mastery, meaning of work, learning).
</div>

<!-- Notes : First part of the bill: the pace. Remind that the European AI Act comes into force gradually, and only covers part of the field. -->

<style>
li {
  margin-bottom:0em;
  margin-top:0em;
  padding:0em;

}
p{
  margin-bottom:0em;
}
td {
  padding-top:0.5em;
  padding-bottom:0.5em;
}
.slidev-layout li {
  line-height: 1.5rem;
  font-size: 1rem;
}
  </style>

---
zoom: 0.92
---

# 7. The environmental and material cost of AI

<div class="text-lg text-gray-600 mb-2">
Behind the "cloud" and the "free", there are vast very physical infrastructures, hungry for <b>energy</b>, <b>water</b> and <b>materials</b>.
</div>

<div class="grid grid-cols-2 gap-4 text-sm mt-2">

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">⚡ Skyrocketing energy consumption</div>
  <ul class="space-y-1">
    <li>Training a large model consumes the electricity of hundreds of households over a year</li>
    <li>Usage (each request) adds permanent and growing consumption</li>
    <li>Data centers boost electrical demand worldwide</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">💧 Energy… but also water</div>
  <ul class="space-y-1">
    <li>Huge volumes of water to cool the machines</li>
    <li>Direct competition with local human and agricultural uses</li>
    <li>Growing footprint in regions already under water stress</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">⛏️ Natural resources at stake</div>
  <ul class="space-y-1">
    <li>Minerals and rare earths for chips and equipment</li>
    <li>Rapid hardware turnover → overconsumption</li>
    <li>Carbon footprint and waste from extraction to decommissioning</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🌍 A barely sustainable model</div>
  <ul class="space-y-1">
    <li>"Sovereign AI" goal but increased dependency on infrastructures</li>
    <li>The environmental cost is largely invisibilized (externalized)</li>
    <li>Growth curve incompatible with climate commitments</li>
  </ul>
</div>

</div>

<div class="mt-3 p-1 bg-red-50 border border-red-200 rounded-lg text-sm text-center">
💡 AI tools must also answer the question <b>"at what price?"</b> — energy, water, carbon, materials. <BR></BR>
The cost must be made <b><i>visible</i></b> for the end user.
</div>

<!-- Notes : Second part of the bill, the hardest to convey: the material and environmental cost. Figures to update according to the latest studies (training vs inference, water of data centers). -->
<style>
li {
  font-size: 1em;
  padding:0em;
  margin-top: 0em;
  margin-bottom: 0em;

}
</style>

---
zoom: 0.95
---

# 7. Beyond the environment, a cascade of risks

<div class="grid grid-cols-3 gap-4 text-sm mt-2">

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🎯 Reliability & hallucinations</div>
  <ul class="space-y-1">
    <li>False yet very convincing answers</li>
    <li>Hard to detect without human expertise</li>
    <li>Increased risk when the agent <b>acts</b> autonomously</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🔒 Security & sovereignty</div>
  <ul class="space-y-1">
    <li>Leaks of sensitive data via the requests</li>
    <li>Dependence on foreign private players</li>
    <li>Agents capable of actions: broader attack surface</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🧑‍💻 Employment & skills</div>
  <ul class="space-y-1">
    <li>Deep transformation of some professions</li>
    <li>Risk of deskilling / erosion of know-how</li>
    <li>Unequal access to training and tools</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🧭 Bias & discrimination</div>
  <ul class="space-y-1">
    <li>Biases inherited from the training data</li>
    <li>Amplification of stereotypes at scale</li>
    <li>Difficulty of auditing and guaranteeing fairness</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">📰 Disinformation</div>
  <ul class="space-y-1">
    <li>Mass generation of false or misleading content</li>
    <li>Fraud, deepfakes, manipulation of opinion</li>
    <li>Cost of verification and trust</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">⚖️ Responsibility & ethics</div>
  <ul class="space-y-1">
    <li>Who is responsible for an agentic decision?</li>
    <li>Lack of transparency and explainability</li>
    <li>Ethical and regulatory framework still incomplete</li>
  </ul>
</div>

</div>

<div class="mt-2 p-2 bg-red-50 border border-red-200 rounded-lg text-sm text-center">
🚨 So many reasons neither to get carried away nor to reject: but to <b>frame, measure and use with sobriety and a critical mind</b>.
</div>

<!-- Notes : Third part: the other risks. Continues onto "What now?" — an agenda of research and responsible use (mitigation, charter, training). -->

<style>
li {
  font-size: 1em;
  padding:0em;
  margin-top: 0em;
  margin-bottom: 0em;

}
</style>

---

# 8. The software supply chain under pressure from agents

<div class="text-sm text-gray-600 mb-2">
Agents compress the "write → commit → push" cycle: a productivity gain, but one that bypasses the guardrails of the software supply chain.
</div>

<div class="grid grid-cols-3 gap-4 text-sm mt-2">

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🔀 Stochastic reuse</div>
  <ul class="space-y-1">
    <li>The agent picks, by resemblance, from packages and snippets it understands poorly</li>
    <li>Risk of <b>dependency confusion</b>: an internal component replaced by a malicious homonym on a public registry</li>
    <li>Mass-generated and replicated code = amplification of the attack surface</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">🧾 Unverified provenance chain</div>
  <ul class="space-y-1">
    <li>Origin and integrity of code and dependencies unverified (SBOM, signatures)</li>
    <li>Weak traceability: who produced what, when, from which source?</li>
    <li>Possible upstream poisoning: traps the agent reuses "by trust"</li>
  </ul>
</div>

<div class="border-t-2 border-red-500 rounded-lg p-2 shadow-sm">
  <div class="font-bold text-red-700 mb-2">⚡ Accelerated commit / push</div>
  <ul class="space-y-1">
    <li>The agent commits and pushes at high speed, often without systematic human review</li>
    <li>Near-instant propagation of vulnerabilities across the whole fleet</li>
    <li>Invisible security debt: automated "fixes" that introduce new ones</li>
  </ul>
</div>

</div>

<div class="mt-2 p-2 bg-red-50 border border-red-200 rounded-lg text-sm text-center">
🚨 Agents shift the risk: from a vulnerability <b>analysis by analysis</b> toward a <b>systemic contamination of the supply chain</b>.
</div>

---
layout: center
---

# 9. What now ?

1. 🔬 **Continue the research** — <i>e.g.</i> creation of 2 new joint research teams **IRISA/INRIA center** (generative AI, reproducibility & scientific discoveries) ; **a PEPR being written**

   <div class="flex items-center justify-center gap-8 mt-4">
     <a href="https://hywokx.alaua.fr/" target="_blank" class="flex flex-col items-center gap-2">
       <img src="/img/qrcode-eq1.png" class="h-24 w-24" alt="Team 1"/>
       <span class="text-xs font-bold text-emerald-300">team 1 site</span>
     </a>
     <a href="https://blog.mathieuacher.com/talk-enhancer-2026" target="_blank" class="flex flex-col items-center gap-2">
       <img src="/img/qrcode-eq2.png" class="h-24 w-24" alt="Team 2"/>
       <span class="text-xs font-bold text-sky-300">team 2 pres</span>
     </a>
   </div>

2. 📈 **Extend** experimentation in a reasoned way — PhD students, teams, services
3. 🤝 **Pool** resources at national scale — CINES (GENCI), AMUE, DINUM
4. 📋 **Formalize** usages — charter, usage framework
5. 🎓 **Train** staff and students (on the technology and its use)
6. ⚠️ **Understand and try to mitigate** all the risks linked to agentics
7. 🧩 **Reinvent our system** — Race for papers, citations, calls for projects, ...



<!-- Notes : Opening. If the rector wishes, propose a hands-on workshop for her teams. -->



---
layout: cover
---

<div class="mt-8 text-xl font-bold">

## Thank you — time for your questions.

</div>

<div v-click class="mt-8 text-sm font-bold">

[And if we go further ...](https://olivier.barais.fr/agentic.module0)


</div>
