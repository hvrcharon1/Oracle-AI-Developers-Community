---
name: mem0-oracle-ai-database-application-memory
description: >
  Use this skill whenever a task involves giving a Python application durable, scoped, searchable
  memory with Mem0 (the mem0ai package) using Oracle AI Database as the vector store: configuring
  Memory.from_config with the "oracledb" provider, adding explicit memories with user_id or agent_id
  scope and metadata, searching with scope and metadata filters, updating and deleting memory records,
  assembling a response from retrieved memories, and inspecting the Oracle table and raw JSON payload
  to debug retrieval. Trigger on Memory.from_config, provider "oracledb", memory.add / memory.search /
  memory.update / memory.delete, infer=False, embedding_model_dims, or requests like "make my support
  assistant remember customer preferences in Oracle" or "why did Mem0 return the wrong user's memory".
  Works with any embedding provider or LLM.
---

<!--
  CREDIT / ATTRIBUTION (kept here as a comment on purpose, not part of the skill body)

  Based on the article "Using Mem0 Python with Oracle AI Database for Durable Application Memory"
  by Srinidhi Sathyamurthy, AI Developer Advocate, Oracle, published November 9, 2026 on the Oracle
  Developers Blog:
  https://blogs.oracle.com/developers/using-mem0-python-with-oracle-ai-database-for-durable-application-memory

  The article's companion notebook (oracle-devrel/oracle-ai-developer-hub,
  notebooks/mem0_python_oracle_ai_database.ipynb) is also the work of the Oracle Developer
  Relations team.

  The core ideas in this skill originate from Srinidhi Sathyamurthy's article: application memory
  as curated, scoped, retrievable records rather than chat history; the Mem0 + oracledb provider
  pairing where each memory is one Oracle row (id, VECTOR column, JSON payload); user-scoped and
  agent-scoped retrieval combined with metadata filters; infer=False for predictable, testable
  writes before adding LLM extraction; update/delete as first-class lifecycle operations; direct
  inspection of the table and the raw payload for debugging; and the demo-to-production checklist.
  The support-assistant scenario, workflow structure, code examples, SQL, and all prose here were
  independently written and are not reproduced from the original post.
-->

# Durable Application Memory with Mem0 Python and Oracle AI Database

## What you are doing here

You are giving a Python application a memory layer that survives restarts and can be queried by
scope. Mem0 supplies the Python API (`add`, `search`, `update`, `delete`). Oracle AI Database is the
durable store: each memory becomes one row holding an **id**, an embedding in a **VECTOR** column,
and a **JSON payload** carrying the memory text plus scope and metadata. The `oracledb` vector store
provider in Mem0 connects the two, so your code never writes vector SQL for normal operations.

Follow the steps in order. Do not report success until Step 9 is done.

---

## Mental model

| Concern | How it works | Consequence |
|---|---|---|
| What "application memory" is | Curated, structured facts the app can reuse across requests | It is **not** chat history; most apps need the right fact, not every old message |
| Storage shape | One Oracle table per Mem0 collection: `ID` (VARCHAR2), `VECTOR` (VECTOR), `PAYLOAD` (JSON) | The vector finds similar meaning; the payload keeps the app in control and makes rows debuggable |
| Retrieval | Two things happen together: filters decide which records may be considered, vector similarity ranks them | Similarity without scope can leak another user's memory; scope without similarity returns too much |
| Scope | `user_id`, `agent_id`, and any field you put in metadata (tenant, project, workflow, category) | Scope is the first relevance boundary, applied **before** asking "is this semantically close?" |
| Lifecycle | Memory is application state: it goes stale, gets duplicated, gets wrong | Update and delete are required operations, not extras |

**Keep the memory layer outside the prompt.** A prompt is immediate context, not a system of record.
Retrieve a small scoped set of records and pass only that to the next model call.

---

## Step 1 — Confirm prerequisites

- Python packages: `mem0ai`, `oracledb`, and `python-dotenv` (for local development). The source
  notebook was verified with `mem0ai==2.1.0`; pin the version you test against and re-check the
  method signatures below if you use a different release.
- An Oracle AI Database the application user can create and write a table in (Autonomous AI Database
  or another Oracle AI Database environment with AI Vector Search).
- An embedding model, and its **output dimension** written down. You need that number in Step 2.
- Connection values (`ORACLE_USER`, `ORACLE_PASSWORD`, `ORACLE_DSN`) in environment variables, a
  secret manager, or a wallet configuration. Never in source files.

---

## Step 2 — Configure Mem0 with the `oracledb` provider

```python
import os
from dotenv import load_dotenv
from mem0 import Memory

load_dotenv()

EMBEDDING_DIMS = 1536  # MUST equal the output size of the embedding model you actually use

config = {
    "vector_store": {
        "provider": "oracledb",
        "config": {
            "collection_name": "APP_MEMORY",          # becomes the Oracle table name
            "embedding_model_dims": EMBEDDING_DIMS,
            "connection_params": {
                "user": os.environ["ORACLE_USER"],
                "password": os.environ["ORACLE_PASSWORD"],
                "dsn": os.environ["ORACLE_DSN"],
            },
            "distance_metric": "COSINE",
            "do_create_index": False,                 # fine for small collections; see Step 10
        },
    },
    # Configure your embedder (and an LLM, only if you will use infer=True)
    # in this same config, following the Mem0 documentation for your provider.
}

memory = Memory.from_config(config)
```

This block is the contract between Mem0 and Oracle: which provider, how to connect, which
collection, how wide each vector is. If any of it is wrong the API still *looks* simple, but writes
fail.

**The dimension rule.** `embedding_model_dims` must match the embedding model's output exactly. A
1536-dimension model needs `1536`; a different model needs its own number. A mismatch breaks the
storage path.

For tests and CI you can use a deterministic local embedder so the run needs no external model
credits. The source notebook registers one through Mem0's embedder factory. For real environments,
use the approved embedding provider and set the matching dimension.

---

## Step 3 — Decide your scope fields before writing any memory

Pick the dimensions every record must carry, and use the same names everywhere:

| Memory belongs to | Scope field | Example |
|---|---|---|
| An end user or customer | `user_id` | `"cust_1042"` |
| An assistant, bot, or agent runtime | `agent_id` | `"support_agent"` |
| A tenant, project, or workflow | metadata key | `{"tenant": "acme", "workflow": "refunds"}` |
| A kind of fact | metadata key | `{"category": "contact_preference"}` |
| Where the fact came from | metadata key | `{"source": "crm"}` |

Rules: be **explicit** (the memory layer must never guess which records a request may see), keep
names consistent (a record stored under `"Category"` will not match a filter on `"category"`), and
decide up front which metadata fields are required, because you cannot filter on a field you did not
store.

---

## Step 4 — Add explicit, scoped memories first

```python
memory.add(
    "Customer prefers email over phone for follow-ups.",
    user_id="cust_1042",
    metadata={"category": "contact_preference", "source": "crm"},
    infer=False,
)
```

`infer=False` stores the text you pass, exactly as given. Start there: you decide what is stored,
so writes are predictable and easy to verify. Add LLM-based extraction (`infer=True`) only after the
write → search → update → delete path is reliable, so a storage bug and an extraction bug are never
debugged at the same time. Most production systems end up needing a policy for both: when the
application writes a fact itself, and when a model may propose one.

---

## Step 5 — Search with scope and metadata filters

```python
hits = memory.search(
    "How should we contact this customer?",
    top_k=5,
    filters={
        "user_id": "cust_1042",
        "category": "contact_preference",
    },
)
```

Always include the scope field in `filters`. The collection holds many users' records; the filter is
what keeps this call inside one customer's memory. Add metadata filters (category, tenant, project,
workflow) to narrow further.

Metadata filtering also makes behavior explainable: if a result appears, you can see which filters
admitted it; if one is missing, inspect the stored payload (Step 9) and check it was saved under the
expected scope and category.

Print one full result before writing code that depends on its shape; the structure of search results
can differ between `mem0ai` releases.

---

## Step 6 — Add agent-scoped memory when the memory belongs to an assistant

Not all memory belongs to an end user. Operating instructions for a bot or workflow belong to the
agent:

```python
AGENT_ID = "support_agent"

memory.add(
    "Summarize retrieved memories before suggesting the next action.",
    agent_id=AGENT_ID,
    metadata={"category": "agent_instruction", "source": "system"},
    infer=False,
)

instructions = memory.search(
    "How should I use retrieved memories?",
    top_k=3,
    filters={"agent_id": AGENT_ID},
)
```

The same Oracle collection holds user-scoped and agent-scoped records side by side. They stay
separate only because every search passes the right filter. The same pattern extends to `run_id`,
tenant, project, or account scope fields.

---

## Step 7 — Build the response from retrieved memory

Treat retrieval as a deliberate step in the request path:

1. Identify the correct scope for this request (user, agent, tenant, workflow).
2. Search with that scope plus the metadata filters that matter.
3. **Review** what came back; drop anything the request should not use.
4. Group results by category, then pass only the useful facts to the next model call, response
   builder, or workflow action.

```python
def memories_for_request(user_id: str, question: str, categories: list[str]) -> dict[str, list]:
    """Return a small, scoped, category-grouped context instead of a transcript."""
    context = {}
    for category in categories:
        context[category] = memory.search(
            question,
            top_k=3,
            filters={"user_id": user_id, "category": category},
        )
    return context
```

This is the payoff of the design: the prompt carries a few records that already passed scope and
metadata filters, instead of a long history the model has to sift through.

---

## Step 8 — Manage the lifecycle: update and delete

```python
memory.update(
    memory_id,
    text="Customer prefers email, and SMS only for delivery alerts.",
    metadata={"category": "contact_preference", "source": "support_chat"},
)

memory.delete(stale_memory_id)
```

You need the record's **memory id** to update or delete it; capture it from the `add` result or from
search results (confirm the exact result shape for your `mem0ai` release). Plan for these cases:

- A preference changes → `update` it, do not add a contradicting duplicate.
- A user asks to be forgotten, or a retention rule expires a record → `delete` it.
- A fact is superseded by a decision or a project change → update or delete so stale context stops
  participating in retrieval.

In production the policy is usually stricter than the raw calls: versioning for some records, deletes
driven by retention rules, review before certain updates. Define it before memory grows.

---

## Step 9 — Inspect what Oracle stored, then validate

Do not rely only on what the SDK returned. Look at the table. The table is named after your
`collection_name`; confirm the exact name in your schema.

```sql
-- 1. Confirm the shape: expect ID (VARCHAR2), VECTOR (VECTOR), PAYLOAD (JSON)
select column_name, data_type
from   user_tab_columns
where  table_name = 'APP_MEMORY'
order  by column_id;

-- 2. Count and sample rows, with scope fields pulled out of the payload
select id,
       json_value(payload, '$.user_id')  as user_id,
       json_value(payload, '$.agent_id') as agent_id,
       json_value(payload, '$.category') as category,
       json_serialize(payload returning varchar2(4000)) as payload_json
from   APP_MEMORY
fetch  first 10 rows only;
```

Print one raw payload from Python or SQL as well. In the source notebook it contained fields such as
the category, source, user id, role, memory text, a hash, created and updated timestamps, and
lemmatized text; use your own output as the source of truth for exact key names in your version.

**Validation checklist. Do not claim success until each is confirmed:**

1. **Write works.** After `add`, the row exists and `user_id` / `agent_id` / `category` in the
   payload match what you passed.
2. **Scoped search works.** A paraphrased query with the right filters returns the expected memory.
3. **Isolation holds.** The same query filtered to a *different* `user_id` does not return it.
4. **Update works.** After `update`, a search returns the revised text and the payload shows the new
   metadata and an updated timestamp.
5. **Delete works.** After `delete`, the user's result count drops by exactly one and the row is gone.
6. **Dimension is right.** Writes succeed with your production embedder, not only the test one.
7. If any check could not be run, say so instead of declaring the memory layer working.

**Troubleshooting pattern when retrieval looks wrong:** inspect the payload. Is the scope field
correct? Was the category saved as expected? Was the text actually updated? Is the memory id the one
your code is passing to `update` or `delete`?

---

## Step 10 — Harden before production

- Replace any test embedder with the approved production embedding provider and set
  `embedding_model_dims` to its true dimension.
- Move credentials to a secret manager, wallet configuration, or managed connection profile.
- If your service already manages database connections, use an application-managed Oracle
  connection pool rather than opening ad-hoc connections.
- Fix the scope fields and the required metadata fields, and document them.
- For larger collections, create and tune Oracle vector indexes (such as HNSW or IVF) instead of
  relying on the exact-search default used in small demos, and set `do_create_index` accordingly.
- Define retention, update, and delete policy before memory grows.
- Log memory operations (scope, filters, ids, counts) enough to debug unexpected retrieval, without
  logging sensitive memory text.
- Keep cleanup explicit. Demo rows should be deleted deliberately, not by accident.

---

## Security and governance

- **Filters are relevance scoping, not authorization.** `user_id`, `agent_id`, and tenant filters
  narrow what a search returns; they do not decide who may read or write. Enforce access in your
  application and database. For identity-aware enforcement see
  [Skill 28](../28_identity_aware_row_level_security_ai_agents/SKILL.md).
- **Memory text is data that flows into prompts.** Do not store secrets, full card numbers, or
  anything you would not allow in a model prompt, and treat retrieved memory as untrusted input to
  the model.
- **Model-written memories can be wrong.** If you later use `infer=True`, treat extracted memories as
  unverified and keep update/delete paths ready.
- **Right to delete.** Build a way to delete all memories for a given `user_id`, and test it.
- **Test data.** Use synthetic users and facts in demos and CI.

---

## Common pitfalls

| Symptom | Likely cause | Fix |
|---|---|---|
| Writes fail or search errors on first use | `embedding_model_dims` does not match the embedding model | Set it to the model's real output size |
| Another user's memory appears in results | Search called without a scope filter | Always pass `user_id` / `agent_id` (and tenant, if used) in `filters` |
| A memory never matches a filtered search | Stored under a different key or value (`"Category"` vs `"category"`) | Inspect the payload; standardize field names and values |
| Contradicting memories accumulate | Every change was added as a new record | `update` the existing record by id |
| Deleted fact still influences answers | It was copied into the prompt, a cache, or a summary elsewhere | Delete at the source and clear derived copies |
| Hard to tell whether failures are storage or extraction | `infer=True` used from day one | Prove the path with `infer=False` first, then add extraction |
| Slow search as the collection grows | No vector index on a large collection | Create and tune an Oracle vector index |
| Result handling breaks after upgrading | Result shape changed between `mem0ai` releases | Pin the version and print one result before parsing |

---

## When to use this versus other approaches

| Need | Use |
|---|---|
| Durable, scoped, updatable facts for a Python app, via the Mem0 API on Oracle | This skill |
| Image or screenshot memory with Oracle AI Agent Memory | [Skill 41](../41_image_aware_agent_memory/SKILL.md) |
| Oracle's unified memory architecture for AI workloads | [Skill 11](../11_oracle_ai_database_26ai_unified_memory.md) |
| Retrieving passages from a document corpus | RAG over vector search: [Skill 08](../08_rag_oracle_ai_vector_search.md) |
| Replaying the last few turns of one session | Plain chat history; no memory store needed |

---

## Non-negotiable rules

- Match `embedding_model_dims` to the embedding model.
- Every search passes a scope filter; never search the whole collection for a user-facing request.
- Treat filters as relevance scoping and enforce authorization separately.
- Start with `infer=False`; add extraction only after the storage path is proven.
- Update and delete stale memory; never let the store become an append-only pile.
- Never claim the workflow works until Step 9 has been run.

---

## Related skills in this repository

- [Skill 01: Oracle AI Vector Search](../01_oracle_ai_vector_search.md)
- [Skill 08: RAG with Oracle AI Vector Search](../08_rag_oracle_ai_vector_search.md)
- [Skill 10: Agentic Workflows with Oracle AI Database](../10_agentic_workflows_oracle_ai_database.md)
- [Skill 11: Oracle AI Database 26ai Unified Memory](../11_oracle_ai_database_26ai_unified_memory.md)
- [Skill 28: Identity-Aware Row-Level Security for AI / MCP Agents](../28_identity_aware_row_level_security_ai_agents/SKILL.md)
- [Skill 41: Image-Aware Agent Memory](../41_image_aware_agent_memory/SKILL.md)

---

## References

- [Original article — Using Mem0 Python with Oracle AI Database for Durable Application Memory (Srinidhi Sathyamurthy)](https://blogs.oracle.com/developers/using-mem0-python-with-oracle-ai-database-for-durable-application-memory)
- [Companion notebook — oracle-devrel/oracle-ai-developer-hub](https://github.com/oracle-devrel/oracle-ai-developer-hub/blob/main/notebooks/mem0_python_oracle_ai_database.ipynb)
- [Mem0 Python integration with Oracle AI Database](https://docs.oracle.com/en/database/oracle/oracle-database/26/aintg/mem0-oracledb-integration-guide/mem0-python.html)
- [Mem0 with Oracle AI Vector Search](https://docs.oracle.com/en/database/oracle/oracle-database/26/aintg/mem0-oracledb-integration-guide/mem0.html)
- [Oracle AI Vector Search overview](https://docs.oracle.com/en/database/oracle/oracle-database/26/vecse/overview-ai-vector-search.html)
- [python-oracledb on PyPI](https://pypi.org/project/oracledb/)
- [mem0ai on PyPI](https://pypi.org/project/mem0ai/)
- [Oracle AI Database 26ai documentation](https://docs.oracle.com/en/database/oracle/oracle-database/26/)

**#OracleAI #Mem0 #AgentMemory #AIAgents #OracleAIDatabase #VectorSearch #Oracle26ai #Python**
