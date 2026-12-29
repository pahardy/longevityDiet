# Longevity Recipe Engineer

A source-grounded AI recipe generator. Users supply a few ingredients; the app produces practical recipes that follow dietary principles from selected longevity sources, explains the alignment, and cites sources.

Full plan: `longevity_recipe_engineer_project_plan.md`. Check it before making design decisions.

## Status

Planning stage. There is no code yet. The first step is to define the dietary knowledge model: choose the initial source and decide how its recommendations are represented.

## Core principles

- **Ground the recipes in sources, not in general LLM knowledge.** Use a controlled knowledge base built from specific sources.
- **Keep each source's guidelines separate.** Never merge them into one universal longevity diet. Preserve the differences between sources instead of quietly reconciling them.
- **Keep the knowledge base and the rules engine separate.**
  - The knowledge base (RAG) explains the dietary principles.
  - The rules engine (deterministic) enforces the restrictions. RAG must never be what enforces a restriction.
- **The LLM is the creative component only.** Give it normalized ingredients, the dietary profile, the retrieved guidelines and the explicit restrictions. Require structured JSON output.
- **Validate independently.** Never trust that the LLM followed its instructions. Use deterministic checks for prohibited ingredients and an LLM-as-judge for how well a recipe reflects a guideline. Regenerate the recipe when a mandatory check fails.
- **Never let the LLM invent nutrition values.** Eventually, use a nutritional database or API.

## Rule strictness levels

- `prohibited`: must never appear.
- `discouraged`: avoid unless explicitly requested.
- `limited`: allowed within specified limits.
- `preferred`: prioritize when possible.

Each rule carries metadata: source and author, passage or page, category, rule type, priority, and conditions or exceptions.

## Sources

Start with one primary source: Valter Longo, *The Longevity Diet*. Candidates to add later:

- Fadnes et al. (2022), *PLOS Medicine* 19(2): e1003889 (food choices and life expectancy).
- Harvard Healthy Eating Plate.

## Tech stack (planned)

- Frontend: React / Next.js
- Backend: Python / FastAPI (use `uv`)
- Recipe generation: Anthropic API (Claude Opus 5.5)
- Recipe checking and embeddings: OpenAI API (GPT-6.3 Astra as checker)
- Database and vectors: Supabase PostgreSQL + pgvector
- Orchestration: plain Python. Don't use an agent framework (LangGraph, for example) until the complexity justifies it.
- n8n is acceptable for experiments and ingestion only. Keep the application logic in code.

## MVP scope

Build one dietary profile, one source and a basic restriction mechanism. The flow:

1. Enter 3-5 ingredients.
2. Parse them into a structured inventory.
3. Retrieve the relevant guidance.
4. Check the ingredients against the restrictions.
5. Generate the recipe.
6. Validate it.
7. Present the recipe and explain how it aligns with the guidance.

Assume the user wants to use the ingredients they supplied, plus common pantry staples.

## Roadmap

1. Basic recipe generation with manual dietary instructions.
2. Source ingestion and RAG.
3. Structured dietary rules engine.
4. Recipe validation pipeline.
5. Multiple and combined dietary profiles.
6. Advanced features: nutrition, scoring, substitutions, shopping lists, history.

Each phase must leave a working application.

## Evaluation

Start evaluation early. Keep a test set of 30-50 ingredient combinations, for example "chickpeas, bacon, spinach" should exclude the bacon. Score each recipe on:

- compliance with the restrictions
- alignment with the preferences
- use of the supplied ingredients
- accuracy of the source attribution
- practicality
- variety

Record the failures so prompts, models and retrieval strategies can be compared.
