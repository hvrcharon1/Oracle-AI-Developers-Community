# Oracle AI Developer Skills

This folder contains a curated library of **practical developer skills** for building with Oracle AI Database, OCI, MCP, and AI agents. Each skill is a self-contained guide covering a specific capability — from vector search and Select AI to core SQL/PL/SQL mastery.

---

## 🤖 AI-Powered Skills

| # | Skill | Description |
|---|---|---|
| 01 | [Oracle AI Vector Search](01_oracle_ai_vector_search.md) | Store, index, and query vector embeddings natively in Oracle Database |
| 02 | [Select AI — Natural Language to SQL](02_select_ai_natural_language_to_sql.md) | Query Oracle Database using plain English with Select AI |
| 03 | [MCP Server Setup — Autonomous AI Database](03_mcp_server_setup_autonomous_ai_database.md) | Enable and configure the built-in MCP Server on Oracle Autonomous AI Database |
| 04 | [Building AI Agents with DBMS_CLOUD_AI_AGENT](04_building_ai_agents_dbms_cloud_ai_agent.md) | Create and register custom agent tools using Oracle's agent PL/SQL package |
| 05 | [Claude Code + Oracle MCP Integration](05_claude_code_oracle_mcp_integration.md) | Connect Claude Code to Oracle databases via MCP for agentic coding workflows |
| 06 | [Oracle APEX AI Assistant](06_oracle_apex_ai_assistant.md) | Use APEX AI Assistant to generate low-code apps and SQL with natural language |
| 07 | [OCI Generative AI Service — Getting Started](07_oci_generative_ai_service.md) | Call OCI-hosted LLMs (Cohere, Meta Llama, etc.) from your applications |
| 08 | [RAG with Oracle AI Vector Search](08_rag_oracle_ai_vector_search.md) | Build Retrieval-Augmented Generation pipelines using Oracle as the vector store |
| 09 | [OAuth 2.0 Authentication for Oracle MCP](09_oauth2_authentication_oracle_mcp.md) | Secure MCP Server access with OCI IAM OAuth 2.0 client credentials |
| 10 | [Agentic Workflows with Oracle AI Database](10_agentic_workflows_oracle_ai_database.md) | Design and orchestrate multi-step AI agent workflows backed by Oracle data |
| 11 | [Oracle AI Database 26ai Unified Memory](11_oracle_ai_database_26ai_unified_memory.md) | Leverage Oracle AI Database 26ai's unified memory architecture for AI workloads |
| 12 | [JSON Relational Duality Views](12_json_relational_duality_views.md) | Access the same Oracle data simultaneously as JSON documents and SQL rows — zero duplication |
| 13 | [SQL/PGQ Property Graph Queries](13_sql_pgq_property_graph_queries.md) | Run ISO-standard graph pattern matching (fraud detection, network analysis) inside Oracle SQL |
| 14 | [Oracle Machine Learning (OML) AutoML](14_oracle_machine_learning_automl.md) | Train, evaluate, and deploy ML models entirely in-database — no Python server required |
| 15 | [PL/SQL Toolbox for AI Agents](15_plsql_toolbox_for_ai_agents.md) | Build robust, type-safe, observable function tools in PL/SQL for AI agent frameworks |
| 16 | [Blockchain Tables + AI Compliance Audit](16_blockchain_tables_ai_compliance_audit.md) | Create cryptographically tamper-evident audit trails and query them with AI |
| 23 | [DBMS_VECTOR_CHAIN: Document Chunking & Text Processing](23_dbms_vector_chain_text_processing.md) | Ingest, chunk, embed, and store documents for RAG pipelines — entirely in-database |
| 24 | [OCI Object Storage: Loading Data into Oracle AI Pipelines](24_oci_object_storage_ai_pipeline.md) | Load CSV, JSON, and Parquet files from OCI Object Storage into Oracle with DBMS_CLOUD |
| 28 | [Identity-Aware Row-Level Security for AI / MCP Agents](28_identity_aware_row_level_security_ai_agents/SKILL.md) | Propagate OAuth caller identity into the DB session via MCP, then enforce it with VPD/Row-Level Security — any provider, any model |
| 29 | [Maximizing Coding Agents as an Oracle AI Database Developer](29_maximizing_coding_agents_oracle_developer.md) | The complete practitioner loop: SQLcl MCP setup, schema intent via COMMENT ON + ANNOTATIONS, doc-backed prompting, /plan-first discipline, and the 6-step Oracle AI Database agent workflow |
| 34 | [Converged Database Architecture](34_converged_database_architecture.md) | The five guarantees — one transaction boundary, one optimizer, one consistency model, one governance domain, shared access surfaces — that separate a converged database from one that merely stores multiple models |
| 36 | [APEXlang: Declarative Application Definitions for AI-Generated Enterprise Apps](36_apexlang_ai_application_generator.md) | Why an AI coding agent should target APEXlang's declarative application definition instead of implementation code — the three ways to generate it, and how conversational requests become scoped, reviewable edits |
| 37 | [Evaluating AI-Generated Enterprise Applications: A Governance-First Framework](37_evaluating_ai_generated_enterprise_apps.md) | A seven-point check, distilled from eleven independent industry analysts, for judging whether any AI application-generation approach is actually enterprise-ready |
| 39 | [Integrating AI Providers with Select AI on Oracle AI Database 26ai Free](39_ai_provider_integration_select_ai.md) | Connect Select AI to OCI Generative AI, AWS Bedrock (Claude Opus/Sonnet), OpenAI, Azure OpenAI (Microsoft Copilot's engine), Anthropic, Google Gemini, Hugging Face, and OpenAI-compatible providers (xAI Grok, DeepSeek) — including the on-prem DBMS_CLOUD install 26ai Free requires |
| 40 | [GraphQL Table Function in Oracle AI Database](40_graphql_table_function_oracle_ai_database/SKILL.md) | Shape relational rows into nested JSON with GraphQL syntax through the SQL `GRAPHQL` table function — directives, `PASSING` variables, known limitations, and when to choose it over duality views or ORDS GraphQL |
| 41 | [Image-Aware Agent Memory with Oracle AI Agent Memory](41_image_aware_agent_memory/SKILL.md) | Persist screenshots, receipts, and forms as searchable image records, find them through text descriptions, keep default readback free of raw bytes, and hydrate explicitly with `include_bytes=True` |
| 42 | [Select AI on Autonomous AI Database Dedicated: What's New](42_select_ai_adb_dedicated_whats_new/SKILL.md) | Move the AI to the data on ADB-D — AWS Bedrock provider, in-database ONNX embeddings for RAG, synthetic data, feedback, conversations, NL2GRAPH, and Select AI Agent, plus the release-level, egress, privilege, and capacity checks Dedicated requires |
| 43 | [Durable Application Memory with Mem0 Python and Oracle AI Database](43_mem0_oracle_ai_database_application_memory/SKILL.md) | Give a Python app scoped, searchable, updatable memory with Mem0 on Oracle AI Database — user- and agent-scoped retrieval, metadata filters, update/delete lifecycle, and table/payload inspection for debugging |
| 44 | [AI-Assisted Development in Oracle APEX 26.2: The Lifecycle and the Validate, Review, Import Gate](44_ai_assisted_apex_development_lifecycle/SKILL.md) | Where AI helps across the APEX lifecycle and where a human signs off — the `apex validate` → CodeScan → diff review → `apex import` gate for AI-generated APEXlang changes, task-level assists with guardrails, routing for in-app AI features, and pilot metrics that separate structural benefits from unmeasured productivity claims |

---

## 🛠️ Core Developer Skills

| # | Skill | Description |
|---|---|---|
| 17 | [Analytical / Window Functions](17_analytical_window_functions.md) | RANK, DENSE_RANK, LAG, LEAD, running totals, moving averages, LISTAGG — the full toolkit |
| 18 | [Bulk PL/SQL: BULK COLLECT & FORALL](18_bulk_plsql_processing.md) | Process millions of rows with 10×–100× less context-switching overhead |
| 19 | [Table Partitioning Strategies](19_table_partitioning_strategies.md) | Range, List, Interval, and Composite partitioning for large table management |
| 20 | [Index Mastery](20_index_mastery.md) | B-tree, function-based, composite, and invisible indexes — choose and test the right one |
| 21 | [Advanced SQL: CTE, PIVOT, MERGE, CONNECT BY](21_advanced_sql_cte_pivot_merge.md) | Hierarchical queries, dynamic cross-tabs, upserts, and spreadsheet-style calculations |
| 22 | [PL/SQL Error Handling & Debugging](22_plsql_error_handling_debugging.md) | Exception framework, call stack capture, autonomous-transaction error logger |
| 25 | [Reading EXPLAIN PLAN & SQL Monitoring](25_explain_plan_sql_monitoring.md) | Diagnose slow queries using execution plans, DISPLAY_CURSOR, and SQL Monitor |
| 26 | [Dynamic SQL: EXECUTE IMMEDIATE & DBMS_SQL](26_dynamic_sql_execute_immediate.md) | Build runtime SQL safely — bind variables, injection prevention, and DBMS_SQL for unknown schemas |
| 27 | [Materialized Views & Query Rewrite](27_materialized_views_query_rewrite.md) | Pre-compute aggregations and joins; let Oracle rewrite queries transparently for 10×–1000× speedups |
| 30 | [SQL Assertions: Guaranteeing At-Least-One Relationships](30_sql_assertions_at_least_one_relationships.md) | Enforce "every parent needs at least one child" rules with 23.26.1+ assertions, plus a composite-FK fallback for earlier releases |
| 31 | [Diagnosing Hidden Characters with DUMP()](31_diagnosing_hidden_characters_with_dump.md) | Spot and fix exact-match failures (APEX Popup LOV, WHERE-clause equality, unique keys, joins) caused by invisible CR/LF or trailing whitespace |
| 32 | [Real-Time GPS Tracking in Oracle APEX with Supabase and Leaflet](32_realtime_gps_tracking_apex_supabase_leaflet.md) | Add a live-updating map to an APEX app — Oracle as system of record, Supabase Realtime for WebSocket push, Leaflet for rendering, OSRM for free road-network routing |
| 33 | [Root-Cause Diagnosis: Design Problem or Database Problem?](33_root_cause_diagnosis_design_vs_database.md) | Decompose "slow" into cost-per-execution × execution count, and diagnose which factor is actually inflated before reaching for an index |
| 38 | [Migrating Oracle Database 23ai Free to Oracle AI Database 26ai Free on Windows](38_migrating_23ai_free_to_26ai_free_windows.md) | Complete Data Pump export/import walkthrough for moving a Windows Oracle Database Free install forward a release — the only supported path, since RU patching, DBUA, and DBCA plug-in upgrades are all unavailable for the Free edition |

---

## 📝 Attribution

**Skill 28 — Identity-Aware Row-Level Security for AI / MCP Agents** is adapted from the article
**["Who is using your Oracle data (AI!), and how to secure it!"](https://www.thatjeffsmith.com/archive/2026/05/who-is-using-your-oracle-data-ai-and-how-to-secure-it/)**
by **Jeff Smith** ([@thatjeffsmith](https://twitter.com/thatjeffsmith)), Oracle Distinguished Product Manager, published May 28, 2026.

The original technique — propagating OAuth identity automatically into `SYS_CONTEXT` via an OCI Database Tools MCP Server, reading it with `CLIENTCONTEXT.OAUTH_SUB`, and enforcing data access rules at the database layer using `DBMS_RLS` (Virtual Private Database) — was first demonstrated by Jeff Smith on his blog [ThatJeffSmith.com](https://www.thatjeffsmith.com). The `who` diagnostic tool concept also originates from that article. All SQL examples and architectural patterns in Skill 28 are adapted from or directly inspired by his original work.

---

**Skill 29 — Maximizing Coding Agents as an Oracle AI Database Developer** is inspired by the article
**["Get More Out of Your Coding Agents (as an Oracle Developer)"](https://andersswanson.dev/2026/06/15/get-more-out-of-your-coding-agents-as-an-oracle-developer/)**
by **Anders Swanson** ([@anders__swanson](https://twitter.com/anders__swanson)), published June 15, 2026 on [andersswanson.dev](https://andersswanson.dev).

The foundational ideas in Skill 29 — using agent skills as token-efficient modules, connecting agents via SQLcl MCP with low-privilege schemas, embedding prose intent in `COMMENT ON` and machine-readable hints in the Oracle `ANNOTATIONS` clause, enriching context with exact Oracle documentation, using `/plan` as the primary error-correction gate, and the complete 6-step Oracle AI Database agent loop — all originate from Anders Swanson's article. The SQL examples, prompt templates, plan review checklist, and Oracle-vs-PostgreSQL comparison guide in Skill 29 are expanded from or directly inspired by his original work. Anders Swanson is a regular contributor to Oracle AI Database developer education and maintains code samples at [anders-swanson.github.io/oracle-database-code-samples](https://anders-swanson.github.io/oracle-database-code-samples/#/).

---

**Skill 30 — SQL Assertions: Guaranteeing At-Least-One Relationships** is adapted from the article
**["Guarantee at least one in one-to-many relationships in Oracle AI Database"](https://blogs.oracle.com/sql/guarantee-at-least-one-in-one-to-many-relationships-in-oracle-ai-database)**
by **Chris Saxon**, Oracle Developer Advocate for SQL ([All Things SQL](https://blogs.oracle.com/sql/authors/chris-saxon/)), published June 25, 2026.

The core technique — using the 23.26.1+ `CREATE ASSERTION ... ALL ... SATISFY` syntax with `DEFERRABLE INITIALLY DEFERRED` to guarantee a parent row has at least one child, and the composite-foreign-key fallback (with its "wrong-parent" scoping gotcha) for releases before 23.26.1 — originates from Chris Saxon's article. The SQL examples, error-code reference, and decision guide in Skill 30 are adapted from or directly inspired by his original work.

---

**Skill 31 — Diagnosing Hidden Characters with DUMP()** is based on the debugging write-up
**["Same Row. Same Value. Two Different Results. Here's Why."](https://oracleapexhub.in/same-row-same-value-two-different-results-heres-why/)**
by **Ayush**, Oracle ACE Associate ([Oracle APEX hub](https://oracleapexhub.in/author/ayushsingh290304gmail-com/)), published June 29, 2026.

The core scenario — an APEX Popup LOV silently failing to match a value that a Select List built from the same query displays without complaint, traced to hidden `CHR(13)`/`CHR(10)` bytes appended to the stored value and confirmed with `DUMP()` — originates from Ayush's article. The diagnostic query pattern, the cleanup approach, and the explanation of why rendering tolerates invisible bytes while exact-match comparisons don't are adapted from or directly inspired by his original work. All code examples, table/column names, and prose in Skill 31 were independently written and are not reproduced from the original post.

---

**Skill 32 — Real-Time GPS Tracking in Oracle APEX with Supabase and Leaflet** is based on the article
**["Real-Time GPS Tracking in Oracle APEX Using Supabase and Leaflet"](https://medium.com/@kamrulfardaus/real-time-gps-tracking-in-oracle-apex-using-supabase-and-leaflet-106bcf24c6aa)**
by **Md.Kamrul Fardaus**, published on Medium, July 4, 2026.

The core architecture — using Oracle APEX as the enterprise frontend and system of record while Supabase's Realtime WebSocket channel carries the live-position stream and Leaflet.js renders the map — along with the ID-keyed marker-registry fix for duplicate markers, the Supabase Row Level Security anonymous-write gotcha, the APEX PWA + `wakeLock` tracker pattern and its background-tracking limitation, and the free OSRM routing / coordinate-order gotcha, originates from Md.Kamrul Fardaus's article. All code examples, table/column names, and prose in Skill 32 were independently written and are not reproduced from the original post.

---

**Skill 34 — Converged Database Architecture** is based on the article
**["What Is a Converged Database? Definition, Five Tests, and AI Use Cases"](https://blogs.oracle.com/developers/what-is-a-converged-database-definition-five-tests-and-ai-use-cases)**
by **Rick Houlihan**, Principal Technologist, Oracle Data & AI Platform, published on the [Oracle Developers Blog](https://blogs.oracle.com/developers/), June 24, 2026.

The five-tests framework — one transaction boundary, one optimizer, one consistency model, one governance domain, and shared access surfaces as the criteria that separate a converged database from a system that merely stores multiple data models — originates from Rick Houlihan's article, along with its companion proof repository, [oracle-devrel/oracle-umt-developer-hub](https://github.com/oracle-devrel/oracle-umt-developer-hub). All code examples, the patient-care domain used to illustrate each test, and prose in Skill 34 were independently written and are not reproduced from the original post.

---

**Skill 36 — APEXlang: Declarative Application Definitions for AI-Generated Enterprise Apps** is based on the article
**["Oracle APEX AI Application Generator: Bringing AI to Enterprise App Development"](https://blogs.oracle.com/database/oracle-apex-ai-application-generator-bringing-ai-to-enterprise-app-development)**
by **Michael Hichwa**, SVP, Software Development, Oracle, published on [Oracle Database Insider](https://blogs.oracle.com/database/), August 12, 2026.

APEXlang — the Application Definition Language that lets AI agents generate a structured, declarative application definition (pages, navigation, forms, reports, business logic) instead of implementation code, executed by Oracle APEX's managed runtime — along with the three development paths (AI-assisted App Builder, native AI coding agent, VS Code with the Oracle SQL Developer extension) and the conversational-editing examples, originates from Michael Hichwa's article. All code examples, the definition-edit scoping guidance, and prose in Skill 36 were independently written and are not reproduced from the original post.

---

**Skill 37 — Evaluating AI-Generated Enterprise Applications: A Governance-First Framework** is based on the article
**["What Industry Analysts are Saying about Oracle APEX AI Application Generator"](https://blogs.oracle.com/database/what-industry-analysts-are-saying-about-oracle-apex-ai-application-generator)**
by **Ron Craig**, Senior Principal Product Marketing Director, Oracle, published on [Oracle Database Insider](https://blogs.oracle.com/database/), August 12, 2026, compiling independent commentary from analysts **Ashish Chaturvedi** (HFS Research), **Steven Dickens** (HyperFRAME Research), **Steve McDowell** (NAND Research), **Holger Mueller** (Constellation Research), **Matt Kimball** (Moor Insights & Strategy), **Bradley Shimmin** (Futurum), **Dave Vellante** (theCUBE Research), **Stephen Catanzano** (Omdia), **Marc Staimer** (theCUBE Research), **Ron Westfall** (HyperFRAME Research), and **Carl Olofson** (DBMSGuru).

The recurring themes across these independent assessments — that AI-generated applications must be judged on how they are secured, governed, and maintained after generation, not just on generation speed — were distilled into the seven-point enterprise-readiness check in Skill 37. The framework's structure, its scoring questions, and all prose in Skill 37 were independently written and are not reproduced from the original post or any individual analyst's remarks.

---

**Skill 38 — Migrating Oracle Database 23ai Free to Oracle AI Database 26ai Free on Windows** is compiled from Oracle's own official documentation rather than a single third-party article: primarily the [Oracle AI Database Free Installation Guide, 26ai for Microsoft Windows](https://docs.oracle.com/en/database/oracle/oracle-database/26/xeinw/index.html) (Chapter 8, "Moving from Previous Versions of Oracle Database XE or Free to Oracle AI Database Free"), the [Oracle AI Database 26ai Free FAQ](https://www.oracle.com/database/free/faq/), and [ORACLE-BASE's 26ai upgrade overview](https://oracle-base.com/articles/26/oracle-26-upgrade-overview). The confirmation that Release Update patching specifically fails on the Free edition (as opposed to being merely undocumented) draws on independent real-world testing published by **Alex Zaballa** in ["Moving Older Oracle XE Versions to Oracle AI Database Free 26ai — Is it possible?"](https://alexzaballa.com/moving-older-oracle-xe-versions-to-oracle-ai-database-free-26ai-is-it-possible/). All steps, commands, and prose in Skill 38 were independently written for a Windows 23ai Free → 26ai Free scenario specifically, adapting the general export/import pattern these sources document.

---

**Skill 39 — Integrating AI Providers with Select AI on Oracle AI Database 26ai Free** is compiled from Oracle's own official documentation and provider documentation rather than a single third-party article: primarily the [Oracle AI Database Select AI User's Guide, 26ai](https://docs.oracle.com/en/database/oracle/oracle-database/26/selai/oracle-database-select-ai-users-guide.pdf), the Oracle blog post ["Announcing Additional AI Providers for Oracle Autonomous Database Select AI"](https://blogs.oracle.com/machinelearning/announcing-additional-ai-providers-for-oracle-autonomous-database-select-ai) by **Mark Hornick**, Senior Director, AI and Machine Learning Product Management, Oracle, the [DBMS_CLOUD Family of Packages installation guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/sutil/dbms_cloud-family-packages.html) (manual installation requirement specific to customer-managed/Free editions), the AWS Database Blog post ["Natural language queries on Oracle Database 26ai: Getting started with Select AI on Amazon RDS for Oracle with Amazon Bedrock"](https://aws.amazon.com/blogs/database/natural-language-queries-on-oracle-database-26ai-getting-started-with-select-ai-on-amazon-rds-for-oracle-with-amazon-bedrock/), and Microsoft's January 2026 Product Terms documenting the Azure AI Foundry → Microsoft Foundry rebrand. All steps, profile examples, and prose in Skill 39 were independently written and adapted from the general patterns these sources document; provider model names (OpenAI, xAI, DeepSeek) are noted as subject to frequent change and should be verified against each provider's current documentation before production use.

---

**Skill 40 — GraphQL Table Function in Oracle AI Database** is based on the article
**["GraphQL in Oracle Database 23ai/26ai"](https://oracle-base.com/articles/23/graphql-23)**
by **Tim Hall**, [ORACLE-BASE](https://oracle-base.com), created September 29, 2024 and last updated November 14, 2025.

The topic coverage — the `GRAPHQL` table function, its directives, `PASSING` variables, QBE filter specifications, and the relationship to duality views and ORDS — along with the documented-but-failing `limit` argument noted in the skill's limitations section, originates from Tim Hall's article. The sample schema, all code examples, and all prose in Skill 40 were independently written and are not reproduced from the original post.

---

**Skill 41 — Image-Aware Agent Memory with Oracle AI Agent Memory** is based on the article
**["Image-Aware AI Agent Memory: From Visual Inputs to Searchable Context"](https://blogs.oracle.com/developers/image-aware-ai-agent-memory-from-visual-inputs-to-searchable-context)**
by **Daniela Pavlenco**, Developer Advocate, Oracle, published on the [Oracle Developers Blog](https://blogs.oracle.com/developers/), October 12, 2026.

The core ideas — images persisted as managed `DOCUMENT` records, text-based (description or caption) image search rather than pixel similarity, default omission of raw bytes on readback with explicit hydration via `include_bytes=True`, ordered text-plus-image message content, and the reminder that metadata scoping is not authorization — originate from Daniela Pavlenco's article and its companion notebook in [oracle-devrel/oracle-ai-developer-hub](https://github.com/oracle-devrel/oracle-ai-developer-hub/blob/main/notebooks/agent_memory/oracle_agent_memory_image_aware_memory.ipynb). The workflow structure, sample scenario, SQL, code examples, and all prose in Skill 41 were independently written and are not reproduced from the original post.

---

**Skill 42 — Select AI on Autonomous AI Database Dedicated: What's New** is based on the article
**["Move the AI to the Data: What's New in Select AI for Autonomous AI Database on Dedicated Infrastructure"](https://blogs.oracle.com/developers/move-the-ai-to-the-data-whats-new-in-select-ai-for-autonomous-ai-database-on-dedicated-infrastructure)**
by **Saurabh Shah**, Principal Product Manager, Oracle, published on the [Oracle Developers Blog](https://blogs.oracle.com/developers/) on September 5, 2026 (a syndicated copy of the [original post on the Oracle Autonomous AI Database blog](https://blogs.oracle.com/autonomous-ai-database/move-the-ai-to-the-data-whats-new-in-select-ai-for-autonomous-ai-database-on-dedicated-infrastructure)).

The framing — the AI profile as the single unit of configuration; the ten capabilities (AWS Bedrock provider, in-database ONNX embeddings, synthetic data, feedback, conversations, NL2GRAPH, metadata-aware generation, translation, summarization, Select AI Agent); and the ADB-D-specific checks (release update level, egress, privileges, capacity) — originates from Saurabh Shah's article. The workflow structure, sample retail schema, SQL and PL/SQL examples, decision tables, and all prose in Skill 42 were independently written and are not reproduced from the original post.

---

**Skill 43 — Durable Application Memory with Mem0 Python and Oracle AI Database** is based on the article
**["Using Mem0 Python with Oracle AI Database for Durable Application Memory"](https://blogs.oracle.com/developers/using-mem0-python-with-oracle-ai-database-for-durable-application-memory)**
by **Srinidhi Sathyamurthy**, AI Developer Advocate, Oracle, published on the [Oracle Developers Blog](https://blogs.oracle.com/developers/), November 9, 2026.

The core ideas — application memory as curated, scoped, retrievable records rather than chat history; the Mem0 `oracledb` vector store provider that stores each memory as one Oracle row (id, `VECTOR` column, JSON payload); user-scoped and agent-scoped retrieval combined with metadata filters; `infer=False` for predictable writes before adding LLM extraction; update and delete as first-class lifecycle operations; direct inspection of the table and raw payload for debugging; and the demo-to-production checklist — originate from Srinidhi Sathyamurthy's article and its companion notebook in [oracle-devrel/oracle-ai-developer-hub](https://github.com/oracle-devrel/oracle-ai-developer-hub/blob/main/notebooks/mem0_python_oracle_ai_database.ipynb). The support-assistant scenario, code examples, SQL, and all prose in Skill 43 were independently written and are not reproduced from the original post.

---

**Skill 44 — AI-Assisted Development in Oracle APEX 26.2: The Lifecycle and the Validate, Review, Import Gate** is based on the article
**["From Low-Code to AI-Assisted Development: How Oracle APEX Is Changing the Way Applications Are Built"](https://waykitech.com/blog/from-low-code-to-ai-assisted-development-oracle-apex/)**
by **Diego Calderón**, [Waykitech](https://waykitech.com) (an Oracle consulting firm based in Los Angeles), published on the [Waykitech blog](https://waykitech.com/blog/), December 17, 2026.

The core ideas — AI-assisted development as a model in which the developer keeps the technical decisions; AI generating and modifying a declarative APEXlang definition rather than implementation code, so the result can be inspected, compared, reviewed, and approved; the recommended workflow of validating and importing only when validation succeeds; the APEX 26.2 additions (file-level import, static analysis of APEXlang with SQLcl CodeScan, AI Interactive Reports with natural-language computed columns, model choice, Reasoning Effort, and the Deep Data Security integration for AI Agent tools); the task-level assists (translations, help text, PL/SQL refactoring, personal-data identification); and the list of AI features that can be built into applications — originate from Diego Calderón's article. Because the article is a practitioner overview rather than Oracle documentation, the SQLcl commands and version statements in Skill 44 were cross-checked against Oracle's own documentation. The lifecycle map, gate procedure, review checklist, routing table, pilot-metrics guidance, and all prose in Skill 44 were independently written and are not reproduced from the original post.

---

*Skills are maintained by the Oracle AI Developers Community. Contributions welcome — see [CONTRIBUTING.md](../CONTRIBUTING.md).*
