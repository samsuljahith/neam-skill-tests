# Neam Skills Validation

End-to-end validation of the [NeamSkills](https://github.com/neam-lang/NeamSkills) for Claude Code. All 8 structured test prompts pass, covering every major feature of the [Neam language](https://neam.dev).

## Skills Tested

| Skill | Source |
|-------|--------|
| `claude-neam-programming` | [NeamSkills/skills/claude-neam-programming](https://github.com/neam-lang/NeamSkills/tree/main/skills/claude-neam-programming) |
| `claude-neam-dio` | [NeamSkills/skills/claude-neam-dio](https://github.com/neam-lang/NeamSkills/tree/main/skills/claude-neam-dio) |

## Results — 8/8 Prompts Passing

### Prompt 1 — Basic Agent [`weather_bot.neam`](./weather_bot.neam)
> Create a simple Neam agent called WeatherBot that uses openai gpt-4o-mini, has a system prompt "You are a helpful weather assistant", and includes a Calculator skill.

- `agent` keyword, `provider`, `model`, `system`, `skills` fields
- `tool Calculator` with `impl` block
- `emit` for output

---

### Prompt 2 — Claw Agent [`bookstore_claw.neam`](./bookstore_claw.neam)
> Build a Neam Claw agent called SupportBot for a bookstore with session persistence, two channels, a skill, and a RAG knowledge base.

- `claw agent` with `session` and `semantic_memory` (sqlite backend)
- Two channels: `cli` and `http` on port 8080
- `skill search_books_by_genre` with `params` + `impl`
- `knowledge BooksCatalog` with `retrieval_strategy: "hybrid"` and `books.json` seed

---

### Prompt 3 — Forge Agent [`resume_forge.neam`](./resume_forge.neam)
> Create a Neam Forge agent called ResumeBuilder that generates a tailored resume, with a verify step, git checkpointing, and max 3 iterations.

- `forge agent` with `verify:` function
- Verify checks section formatting and keyword match rate
- `checkpoint: "git"`
- `loop { max_iterations: 3 }`
- `match outcome { Completed | MaxIterations | Aborted | BudgetExhausted }`

---

### Prompt 4 — Multi-Agent System [`content_pipeline.neam`](./content_pipeline.neam)
> Build a multi-agent system with Researcher, Writer, and Reviewer agents orchestrated in sequence.

- Three agents: `Researcher`, `Writer`, `Reviewer`
- `runner ContentPipeline` with tracing
- `dag_execute` with `depends_on` for sequential orchestration

---

### Prompt 5 — DIO Data Pipeline [`churn_dio.neam`](./churn_dio.neam)
> Create a Neam DIO program for predicting customer churn with budget, postgres infrastructure, datascientist agent, analyst agent, and dio agent in config mode.

- `budget`, `infrastructure_profile` (postgres)
- `datascientist agent` with EDA budget
- `analyst agent` with `sql_connection` and `domain_context`
- `dio agent` in `mode: "config"`
- `dio_solve(ChurnDIO, "full_system")`

---

### Prompt 6 — OOP + Traits [`product_system.neam`](./product_system.neam)
> Define a Product struct, a Discountable trait, implement it, filter products over $50, and apply a 10% discount.

- `mut struct Product` with 3 fields
- `trait Discountable` with `apply_discount` method
- `impl Discountable for Product`
- List comprehensions, filter, `emit`

---

### Prompt 7 — RAG Knowledge Base [`hr_rag.neam`](./hr_rag.neam)
> Create a knowledge base called CompanyDocs with hybrid retrieval, 512-token chunks, cosine similarity, and a local vector store for HR policy Q&A.

- `knowledge CompanyDocs` with `chunk_size: 512`, `chunk_overlap: 50`
- `retrieval_strategy: "hybrid"`, `similarity: "cosine"`
- `vector_store: "usearch"` (local)
- `agent HRPolicyBot` with `connected_knowledge`

---

### Prompt 8 — Full Production App [`support-app/`](./support-app/)
> Build a complete customer support system with a Claw agent, 3 skills, input validation and PII detection guards, a $10/100k-token budget, HTTP channel on port 3000, RAG, and neam.toml for deployment.

| File | Purpose |
|------|---------|
| [`support-app/main.neam`](./support-app/main.neam) | Full Claw agent with skills, guards, RAG, budget, channel |
| [`support-app/neam.toml`](./support-app/neam.toml) | Deployment manifest (Docker/Kubernetes) |

- `claw agent CustomerSupportBot` with session management
- 3 skills: `faq_lookup`, `create_ticket`, `order_status`
- `guard InputValidator` — blocks prompt injection
- `guard PIIDetector` — redacts emails and card numbers from responses
- `guardchain SupportChain`
- `budget` — $10 / 100,000 tokens daily
- HTTP channel on port 3000
- `knowledge ProductsKB` with hybrid RAG

---

## Installation

```bash
# Install Claude Code
npm install -g @anthropic-ai/claude-code

# Install Neam Programming skill
mkdir -p ~/.claude/skills/claude-neam-programming
curl -sL https://raw.githubusercontent.com/neam-lang/NeamSkills/main/skills/claude-neam-programming/SKILL.md \
  -o ~/.claude/skills/claude-neam-programming/SKILL.md

# Install Neam DIO skill
mkdir -p ~/.claude/skills/claude-neam-dio
curl -sL https://raw.githubusercontent.com/neam-lang/NeamSkills/main/skills/claude-neam-dio/SKILL.md \
  -o ~/.claude/skills/claude-neam-dio/SKILL.md
```

## Resources

- [Neam Language](https://neam.dev)
- [NeamSkills Repository](https://github.com/neam-lang/NeamSkills)
- [Neam GitHub Organization](https://github.com/neam-lang)
