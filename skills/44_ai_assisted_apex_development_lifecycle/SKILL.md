---
name: ai-assisted-apex-development-lifecycle
description: >
  Use this skill whenever a task involves planning, adopting, or governing AI-assisted development on
  Oracle APEX 26.2: deciding where AI helps across the application lifecycle (specification, generation,
  validation, review, import, translation, help text, PL/SQL refactoring, personal-data handling); running
  the validate, scan, diff-review, import gate on AI-generated APEXlang changes with SQLcl (apex validate,
  codescan, apex import, apex import -files); routing AI features inside an application (AI Agents, AI
  Interactive Reports, vector search, summarization, classification) to the right skill; or turning vendor
  productivity claims into measurable pilot metrics. Trigger on "AI-assisted development in APEX", "low-code
  to AI", "apex validate", "CodeScan APEXlang", "review AI-generated APEX changes", or "how do we govern
  an AI coding agent on APEX". Works with any coding agent or model.
---

<!--
  CREDIT / ATTRIBUTION (kept here as a comment on purpose, not part of the skill body)

  Based on the article "From Low-Code to AI-Assisted Development: How Oracle APEX Is Changing the Way
  Applications Are Built" by Diego Calderon (Diego Calderón), published on the Waykitech blog, dated
  December 17, 2026 on the page byline (the page metadata shows first publication on December 16, 2026
  UTC and labels the author field generically as "admin"; the visible byline credits Diego Calderón):
  https://waykitech.com/blog/from-low-code-to-ai-assisted-development-oracle-apex/

  Waykitech is an Oracle consulting firm based in Los Angeles. The article is a practitioner overview,
  not Oracle product documentation, so every command and version statement in this skill was
  cross-checked against Oracle's own documentation, listed in References below.

  The core ideas in this skill originate from Diego Calderón's article: the framing of AI-assisted
  development as a model in which the developer keeps the technical decisions; AI generating and
  modifying a declarative application definition instead of implementation code, so the result can be
  inspected, compared, reviewed and approved; the recommended workflow of validating and importing only
  when validation succeeds; the APEX 26.2 additions (file-level import, static analysis of APEXlang with
  SQLcl CodeScan, AI Interactive Reports with natural-language computed columns, model choice,
  Reasoning Effort, and the Deep Data Security integration for AI Agent tools); the task-level assists
  (translations, help text, PL/SQL refactoring, personal-data identification); and the list of AI
  features that can be built into applications. The lifecycle map, the gate procedure, the review
  checklist, the routing table, the pilot-metrics guidance and all prose here were independently
  written and are not reproduced from the original post.
-->

# AI-Assisted Development in Oracle APEX 26.2: The Lifecycle and the Validate, Review, Import Gate

## What you are doing here

You are helping a team move from low-code to **AI-assisted development** on Oracle APEX 26.2 without
losing control of what ships. The model is easy to state and easy to get wrong in practice: the developer
keeps every technical decision, AI speeds up the work, and what AI produces is a **declarative, text-based
application definition (APEXlang)**, not hand-written implementation code. Because the output is text, a
person can inspect it, compare it with the previous version, review it, and approve it before anything is
deployed.

This skill gives you four things: a lifecycle map showing where AI helps and which skill goes deeper, the
gate every AI-generated change should pass, a routing table for AI features that live *inside* an
application, and a way to turn productivity claims into measured results.

Do not report an AI-assisted change as ready until the checks in **Verify before reporting success** have
been run.

---

## Mental model

| Question | Answer | Consequence |
|---|---|---|
| Who decides? | The developer. AI accelerates tasks; it does not own architecture | Quality still depends on the person's judgment about design, on validating AI suggestions, and on applying APEX best practice |
| What does AI produce? | A change to the APEXlang definition, which the APEX engine executes with its own security and performance controls | You review a definition, not a pile of generated PL/SQL, JavaScript, and HTML |
| Why is that reviewable? | The definition is plain text | It can sit in source control, be diffed, be reviewed, and be approved before deployment |
| Where does AI apply? | Two directions: AI that helps **build** the app, and AI features **inside** the app | Govern them separately: build-time AI needs a review gate; run-time AI needs identity and data controls |
| What is the unit of trust? | A change that passed validation, scanning, and human review | Speed of generation is not evidence of correctness |

---

## Lifecycle map: where AI helps and where a human signs off

| Stage | What AI does | Human checkpoint | Go deeper |
|---|---|---|---|
| 1. Specify | The AI Application Generator walks from requirements and a data model to a written specification the team agrees on; the application is generated from that specification | The team agrees the specification **before** generation. It is the contract | [Skill 36](../36_apexlang_ai_application_generator.md), [Playbook, Skill 3](../../apexlang/apexlang-ai-app-development-playbook.md) |
| 2. Generate or edit | A coding agent the team prefers creates or modifies the APEXlang definition, working through SQLcl, its MCP server, and the APEXlang skills Oracle publishes | Scope each request to the smallest set of definition elements it touches | [Skill 36](../36_apexlang_ai_application_generator.md), [Skill 29](../29_maximizing_coding_agents_oracle_developer.md) |
| 3. Version | The definition is committed as text | Every AI change is a commit or pull request, never a direct edit to a shared environment | [Playbook, Skill 9](../../apexlang/apexlang-ai-app-development-playbook.md) |
| 4. Validate and scan | `apex validate` compiles the definition; CodeScan statically analyzes it (APEX 26.2 onward, per the article) | Zero validation errors; scan findings triaged, not ignored | The gate below |
| 5. Review | A person reads the diff | Approval is a required step before import, not an optional one | The review checklist below |
| 6. Import | File-level import applies one page or shared component without redeploying the whole application | Import only when validation succeeded; use full-application deployment for production | [APEX 26.2 skill](../../oracle_apex/oracle-apex-262-whats-new.md), Feature 1 |
| 7. Assist on tasks | Translations, help text, PL/SQL refactoring, personal-data identification | A person verifies the result; see the task table below | [Playbook, Skills 8 and 13](../../apexlang/apexlang-ai-app-development-playbook.md) |
| 8. Run | AI features inside the application | Identity and data access enforced in the database | The routing table below, [Skill 28](../28_identity_aware_row_level_security_ai_agents/SKILL.md) |

---

## The gate: validate, scan, review, import

The article's recommended workflow is to validate the application and import changes only when validation
succeeds. The commands below were checked against Oracle's SQLcl and APEX documentation.

**Step 0. Confirm the release.** File-level import and the other 26.2 features need APEX 26.2.

```sql
select version_no from apex_release;   -- expect a 26.2.x value
```

**Step 1. Export a baseline as APEXlang.** Connect SQLcl to the workspace's parsing schema, then export.
Commit the result before the agent touches anything, so the diff shows only the agent's work.

```
apex export -applicationid 104 -exptype apexlang
```

**Step 2. Let the agent make a scoped change** on a branch, not in a shared environment.

**Step 3. Validate.** `apex validate` compiles the definition and reports syntax and compilation errors
with the file, line, column, error type, and message. It takes a directory, a zip file, or a single file as
`-input`; if you run it from the application's root directory you can omit `-input`.

```
apex validate -input ./orders-app
```

Validation does not need a database connection, so it can run in CI after `sql /nolog`. To keep the
findings, capture the console with SQLcl's `spool` command. A successful run reports validation success;
anything else is a stop.

**Step 4. Scan.** CodeScan applies code-quality rules. Its documented flags are `-path`, `-format`
(`json` or `text`), `-output`, `-ignore`, and `-settings`:

```
codescan -path ./orders-app -format json -output codescan-report.json
```

Not verified for this skill: that `-path` picks up `.apx` files in every SQLcl release. The article ties
static analysis of APEXlang to APEX 26.2, and SQLcl's changelog lists a rule set of 30 or more checks for
`.apx` files in SQLcl 26.3.0. Use a current SQLcl and confirm the CODESCAN section of the documentation for
your version before wiring this into a pipeline. Triage each finding: fix it, or record why it is accepted.
Do not add rules to `-ignore` just to get a clean report.

**Step 5. Review the diff.** Use the checklist below.

**Step 6. Import.** `apex import` always validates first, so a failed validation stops the import. For a
single page or shared component, pass the changed files:

```
apex import -input ./orders-app -files ./orders-app/pages/p00010-orders.apx
```

If the current directory is the application root, `-input` can be omitted. File-level import is a
development and test tool; promote to production through your normal full-application deployment. The
limits (supported component types, dependency handling, a known issue with single-file deploys of
`application.apx`) are in the [APEX 26.2 skill](../../oracle_apex/oracle-apex-262-whats-new.md).

### Review checklist for an AI-generated change

This list is a synthesis for this library, not taken from the article.

1. **Scope.** The diff touches only the files the request implies. Unrelated pages, shared components, or
   application settings changed means the request was not scoped; send it back.
2. **Unrequested additions.** New tables, constraints, tests, or components the agent added on its own are
   behavior changes. Keep or remove them deliberately.
3. **Security attributes.** Authentication, authorization schemes, and session state protection are
   unchanged unless the request was about them.
4. **Data access.** Any SQL the change introduces, including SQL behind AI Agent tools, is reviewed for
   scope and sensitivity. The tool's query defines what the agent can ever see.
5. **Secrets.** No credentials, keys, or tokens appear in the definition.
6. **Human-readable text.** Generated labels, help text, and translations are read by a person who knows
   the domain.

---

## Task-level assists worth delegating, with a guardrail for each

The article lists these as everyday tasks where AI saves time. Each still needs a person to verify the result.

| Task | Why it suits AI | Guardrail |
|---|---|---|
| Translations | Mechanical, high volume, easy to apply across a whole application | A speaker of the target language reviews domain terms; test with a session language override |
| Help text | Repetitive drafting across many items | A person checks accuracy against actual behavior; generic text that misdescribes a field is worse than none |
| PL/SQL refactoring | Restructuring is well bounded | Run the tests and compare behavior before and after; a refactor must not change results |
| Identifying personal data (PII) | AI can surface candidate columns and items quickly | A person confirms the list; **protection is enforced in the database**, not by the AI's flag. See [Skill 28](../28_identity_aware_row_level_security_ai_agents/SKILL.md) |

For tiny edits, a quick text change or Page Designer is cheaper than a prompt.

---

## AI inside the application: where to go

The article describes AI as something an application can contain, not only something that builds it. Route
each capability to the skill that covers its mechanics.

| Capability named in the article | Where to go |
|---|---|
| Document summarization and content generation | [APEX 26.2 skill](../../oracle_apex/oracle-apex-262-whats-new.md) (Generative AI Services, `APEX_AI`), [Skill 06](../06_oracle_apex_ai_assistant.md), [Skill 07](../07_oci_generative_ai_service.md) |
| Semantic search with AI Vector Search | [Skill 01](../01_oracle_ai_vector_search.md), [Skill 08](../08_rag_oracle_ai_vector_search.md) |
| Conversational assistants and AI Agents that use tools the application defines | [Playbook, Skill 7](../../apexlang/apexlang-ai-app-development-playbook.md), [Skill 04](../04_building_ai_agents_dbms_cloud_ai_agent.md), [Skill 15](../15_plsql_toolbox_for_ai_agents.md) |
| Interactive Reports queried in natural language; in 26.2, computed columns created from natural-language instructions | [APEX 26.2 skill](../../oracle_apex/oracle-apex-262-whats-new.md), "Also new in 26.2" |
| Classification and extraction, process automation | [Skill 02](../02_select_ai_natural_language_to_sql.md), [Skill 39](../39_ai_provider_integration_select_ai.md) |
| Security context of the requesting user applied to SQL run by an AI Agent's tools (Deep Data Security integration) | [APEX 26.2 skill](../../oracle_apex/oracle-apex-262-whats-new.md), Feature 2; [Skill 28](../28_identity_aware_row_level_security_ai_agents/SKILL.md) |
| Choosing a model and adjusting Reasoning Effort per agent or per request | [APEX 26.2 skill](../../oracle_apex/oracle-apex-262-whats-new.md), Features 3 and 4 |

**Model list caution.** The article names OCI Generative AI, OpenAI, and Google Gemini as the supported
model sources from 26.2. Other providers may also be configurable in your release. Check **Workspace
Utilities, Generative AI Services** in your own environment rather than treating the article's list as
complete.

---

## Adopting with evidence

The article lists organizational benefits: shorter development time, higher productivity, less repetitive
effort, faster prototyping, faster onboarding, more consistent development across projects, and AI changes
that are traceable, reviewable, and versionable. It gives no measurements. Treat them in two groups.

| Benefit | Kind | What to do |
|---|---|---|
| Traceable, reviewable, versionable changes | **Structural.** Follows directly from the definition being text in source control | Confirm the gate above is actually enforced |
| Shorter delivery time, higher productivity, faster onboarding, consistency | **Claimed.** Plausible, but depends on your team and codebase | Measure them in a pilot |

Run a pilot on one application and record, before and after:

- Elapsed time from approved request to import in a test environment, per page-level change
- Share of AI-generated changes that fail `apex validate` on the first try
- Share of changes sent back at review, and the most common reason
- Defects found after import that review should have caught
- Time for a new developer to make a first reviewed change

Decide to expand, adjust, or stop based on those numbers, not on the vendor narrative.

---

## Common pitfalls

| Symptom | Likely cause | Fix |
|---|---|---|
| AI-generated change goes live with an unnoticed side effect | Review skipped because the app "looks right" in the browser | Make the diff review a required step before import |
| Whole application regenerated for a small request | Request not scoped | Ask for the smallest change; see [Skill 36](../36_apexlang_ai_application_generator.md) |
| Features from this skill fail on an older workspace | Workspace is on 26.1 | Run the release query in Step 0 and upgrade first |
| Agent output degrades after an upgrade | Agent skills went stale | Refresh Oracle's APEXlang skills whenever APEX, SQLcl, or the model changes |
| File-level import used as the production path | Convenience over control | Keep it to development and test |
| A clean scan treated as proof of safety | Rules were ignored to silence findings | Review the ignore list; scanning supplements review, it does not replace it |
| PII "protected" only because AI flagged it | Enforcement left to the application layer | Enforce in the database |
| Team assumes the model list in the article is complete | Article names three sources | Check Generative AI Services in the workspace |

---

## Verify before reporting success

1. **Release.** `apex_release` reports 26.2.x for any 26.2-only step.
2. **Gate works.** On a throwaway copy, introduce a deliberate error into a definition file and confirm
   `apex validate` fails and the import does not proceed. A gate you have never seen fail is not yet a gate.
3. **Scope.** The real change's diff contains only the intended files.
4. **Scan.** The CodeScan run completed on the real change, and each finding is fixed or recorded.
5. **Import.** After a file-level import in a test workspace, unrelated components are unchanged.
6. **Pilot data.** If you claim a productivity gain, the numbers behind it exist.
7. If any check could not be run, say so instead of declaring the workflow in place.

---

## Non-negotiable rules

- The developer owns the decision; AI output is a proposal until it passes the gate.
- Target the APEXlang definition for anything the grammar covers; do not drop to hand-written
  implementation code without a reason.
- Never import AI-generated changes that have not passed `apex validate`.
- Never use file-level import as a production deployment method.
- Never rely on an AI flag for data protection; enforce it in the database.
- Do not present unmeasured productivity claims as results.
- Confirm the APEX release and the SQLcl version before relying on a 26.2 feature or on CodeScan for `.apx` files.

---

## Related skills in this repository

- [Skill 36: APEXlang, Declarative Application Definitions for AI-Generated Enterprise Apps](../36_apexlang_ai_application_generator.md)
- [Skill 37: Evaluating AI-Generated Enterprise Applications](../37_evaluating_ai_generated_enterprise_apps.md)
- [Skill 29: Maximizing Coding Agents as an Oracle AI Database Developer](../29_maximizing_coding_agents_oracle_developer.md)
- [Skill 28: Identity-Aware Row-Level Security for AI / MCP Agents](../28_identity_aware_row_level_security_ai_agents/SKILL.md)
- [Skill 06: Oracle APEX AI Assistant](../06_oracle_apex_ai_assistant.md)
- [APEXlang AI Application Development Playbook](../../apexlang/apexlang-ai-app-development-playbook.md)
- [What's New in Oracle APEX 26.2](../../oracle_apex/oracle-apex-262-whats-new.md)

---

## References

- Diego Calderón, ["From Low-Code to AI-Assisted Development: How Oracle APEX Is Changing the Way Applications Are Built"](https://waykitech.com/blog/from-low-code-to-ai-assisted-development-oracle-apex/), Waykitech, December 17, 2026 (source article)
- [Using SQLcl with APEXlang, Oracle APEX 26.2 documentation](https://docs.oracle.com/en/database/oracle/apex/26.2/apxdc/using-sqlcl-apexlang.html) (export, validate, import, `-files`, validation without a connection)
- [SQLcl APEXlang commands, SQLcl 26.1 documentation](https://docs.oracle.com/en/database/oracle/sql-developer-command-line/26.1/sqcug/apexlang.html) (`apex validate`, `apex export`)
- [CODESCAN command reference, SQLcl documentation](https://docs.oracle.com/en/database/oracle/sql-developer-command-line/26.1/sqcug/codescan.html)
- [SQLcl changelog](https://www.oracle.com/ae/tools/sqlcl/sqlcl-changelog.html) (APEXlang rule set for CodeScan in SQLcl 26.3.0)
- [APEXlang in practice: export, edit, validate, and import Oracle APEX applications](https://blogs.oracle.com/apex/apexlang-in-practice-export-edit-validate-and-import-oracle-apex-applications), Oracle APEX blog
- [Oracle APEX 26.2: What's New](https://www.oracle.com/apex/whats-new/)

**#OracleAPEX #APEX262 #APEXlang #AIAssistedDevelopment #SQLcl #OracleAI**
