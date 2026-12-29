# Notebook plan: simple recipe generator

Plan for the Colab notebook described in `SimpleNotebookTest.md`.

## Scope

- In scope: ingredients and/or a description go in; a generated recipe comes out; an independent check runs on that recipe.
- Out of scope for now: dietary knowledge, RAG, rules engine, Supabase, web search.

## Model choices

| Role | Model | Provider | Why |
|---|---|---|---|
| Generator | Claude Opus 5.5 (`claude-opus-5-5`) | Anthropic | Most capable model available to us. Strong at structured output. |
| Checker | GPT-6.3 Astra (`gpt-6.3-astra`) | OpenAI | OpenAI's current flagship. It comes from a different provider than the generator, so the checker does not share the generator's blind spots. |

OpenRouter is not used. Direct SDKs keep the code simple and give access to each provider's native structured-output features. OpenRouter stays available as a fallback.

## Flow

1. The user enters ingredients and/or a description of what they want to make. This is one Gradio textbox.
2. **Generate:** Opus returns a recipe as JSON (schema below).
3. **Check:** GPT-6.3 Astra receives the user's request and the recipe, and returns a pass/fail verdict with reasons.
4. If the check fails, regenerate once, passing the checker's feedback to Opus.
5. Display the recipe and the check result in Gradio.

## Recipe schema

- `title`, `description`
- `servings`, `prep_minutes`, `cook_minutes`
- `ingredients`: list of `{name, quantity, unit, supplied_by_user}`
- `instructions`: list of steps
- `notes`: assumptions or substitutions, such as pantry staples added

## Check criteria

1. Uses the ingredients the user supplied, adding only common pantry staples.
2. Matches the user's description, if one was given.
3. Is practical: the quantities, times and steps are coherent and complete.
4. Is internally consistent: every ingredient used in the steps is listed, and every listed ingredient is used.

## Notebook structure

1. Install packages (`anthropic`, `openai`, `gradio`, `pydantic`).
2. Load API keys from Colab Secrets (`google.colab.userdata`).
3. Pydantic models for the recipe and the verdict.
4. `generate_recipe(request, feedback=None)`.
5. `check_recipe(request, recipe)`.
6. `run(request)`: generate, check, retry once, return the result.
7. Gradio UI.

Each cell stays short and can be tested on its own before the UI is added.

## Before building

- Confirm the model IDs against the providers' live model pages.
- Look up the current SDK APIs for structured output (Anthropic, OpenAI) and the current Gradio API.
