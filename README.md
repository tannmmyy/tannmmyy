![Tanmoy Ghosh](./banner.svg)

<div align="center">

**AI Engineering · Machine Learning · Language Model Internals**

<sub>Currently building Llama 3.2 from scratch.</sub>

[Focus](#focus) &nbsp;·&nbsp; [Current Work](#current-work) &nbsp;·&nbsp; [Featured Project](#featured-project) &nbsp;·&nbsp; [Technical Toolkit](#technical-toolkit)

</div>

---

## Focus

I'm Tanmoy Ghosh. My interests are in AI engineering, machine learning, and understanding how large language models work beneath their APIs. I'm interested in the connection between the mathematical ideas behind a model and the code that makes those ideas executable.

| Area | Questions I want to understand |
| :--- | :--- |
| **AI engineering** | How do model components become usable software systems? |
| **Machine learning** | How do models represent information and learn patterns from data? |
| **LLM internals** | How does a transformer turn a sequence of tokens into a distribution over the next token? |

## Current Work

<sub>01 / MODEL ENGINEERING · IN DEVELOPMENT</sub>

### Llama 3.2 — From Scratch

I'm building Llama 3.2 from scratch to understand the architecture at the implementation level. The focus is on how its components fit together, not just how to call an existing model.

**Architecture at a glance**

```mermaid
flowchart LR
    A[Input tokens] --> B[Embeddings]
    B --> C[Decoder blocks x N]
    C --> D[Final RMSNorm]
    D --> E[LM head]
    E --> F[Next-token logits]
```

<details>
<summary><strong>Inside a decoder block</strong></summary>

<br>

```mermaid
flowchart TD
    X[Block input] --> N1[RMSNorm]
    N1 --> A[Grouped-query attention with RoPE]
    A --> R1[Residual addition]
    X --> R1
    R1 --> N2[RMSNorm]
    N2 --> M[SwiGLU feed-forward network]
    M --> R2[Residual addition]
    R1 --> R2
    R2 --> Y[Block output]
```

| Mechanism | What it does |
| :--- | :--- |
| Rotary position embeddings | Introduce relative positional information through rotations of queries and keys. |
| Grouped-query attention | Shares key/value heads among groups of query heads. |
| RMSNorm | Rescales activations using their root mean square. |
| SwiGLU | Uses a gated feed-forward transformation. |
| KV cache | Reuses key/value states during autoregressive generation. |

</details>

---

## Featured Project

<sub>02 / DISTRIBUTED SYSTEMS · COLLABORATIVE SOFTWARE</sub>

### [Synora Docs](https://github.com/tannmmyy/google-docs-crdt)

A real-time collaborative document editor built around Yjs conflict-free replicated data types (CRDTs). The central engineering problem is keeping a shared document consistent when multiple people edit independently, including during network interruptions.

`Yjs` &nbsp; `TipTap` &nbsp; `WebSockets` &nbsp; `IndexedDB` &nbsp; `React` &nbsp; `Node.js`

<table>
<tr>
<td width="50%" valign="top">
<strong>Concurrent editing</strong><br>
Merge independent document changes using CRDT operations.
</td>
<td width="50%" valign="top">
<strong>Offline persistence</strong><br>
Store local changes in IndexedDB and synchronize missing updates on reconnect.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>Collaborative awareness</strong><br>
Display remote cursors and identify areas where editing activity overlaps.
</td>
<td width="50%" valign="top">
<strong>Network simulation</strong><br>
Explore system behavior under latency, disconnection and concurrent edits.
</td>
</tr>
</table>

<details>
<summary><strong>How the synchronization system fits together</strong></summary>

<br>

```mermaid
flowchart LR
    subgraph A[Client A]
        EA[TipTap editor] <--> YA[Yjs document]
        YA <--> IA[IndexedDB]
    end
    subgraph S[Server]
        W[WebSocket sync] <--> YS[Yjs state]
        YS <--> DS[Disk storage]
    end
    subgraph B[Client B]
        EB[TipTap editor] <--> YB[Yjs document]
        YB <--> IB[IndexedDB]
    end
    YA <--> W
    YB <--> W
```

</details>

**[Explore source code and documentation](https://github.com/tannmmyy/google-docs-crdt)**

---

## Technical Toolkit

<div align="center">

<img src="https://img.shields.io/badge/Python-182333?style=flat-square&logo=python&logoColor=F4D77E" alt="Python" height="27" />
<img src="https://img.shields.io/badge/C%2B%2B-182333?style=flat-square&logo=cplusplus&logoColor=8CB7E8" alt="C++" height="27" />
<img src="https://img.shields.io/badge/C-182333?style=flat-square&logo=c&logoColor=B9C5DC" alt="C" height="27" />
<img src="https://img.shields.io/badge/Java-182333?style=flat-square&logo=openjdk&logoColor=E8A38D" alt="Java" height="27" />

</div>

