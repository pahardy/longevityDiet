# Longevity Recipe Engineer

## Project plan and AI engineering roadmap

## 1. Project overview

Build a source-grounded AI recipe generation application. Users provide
a few ingredients, and the application produces practical recipes that
follow dietary principles drawn from selected longevity-oriented
sources.

The application should not simply ask an LLM to generate something that
sounds healthy. It should maintain an explicit representation of dietary
principles, preferred foods, restrictions, and nutritional priorities.
The LLM uses that knowledge to create recipes, while a separate
validation process checks the result.

### Example

**User input** - Canned chickpeas - Canned sardines - Olive oil -
Garlic - Lemon

**Application output** - A complete recipe with preparation
instructions. - Ingredients and quantities. - Nutritional information,
where available. - An explanation of how the recipe aligns with the
selected longevity principles. - Identification of any dietary
compromises or restrictions.

### Core capabilities

  -----------------------------------------------------------------------
  Capability                          Description
  ----------------------------------- -----------------------------------
  Ingredient input                    Accept ingredients in natural
                                      language.

  Dietary knowledge                   Understand principles established
                                      by selected sources.

  Restrictions                        Identify and exclude prohibited
                                      ingredients.

  Recipe generation                   Generate recipes using supplied
                                      ingredients.

  Compliance checking                 Check the generated recipe against
                                      dietary rules.

  Explanation                         Explain how the recipe aligns with
                                      the guidelines.

  Source attribution                  Identify which sources support
                                      dietary recommendations.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 2. Establish the knowledge base

This is arguably the most important part of the project.

Rather than relying on an LLM's general knowledge about longevity,
establish a controlled knowledge base from particular sources. Start
with two or three sources, with the ability to expand later.

### Possible starting sources

These are candidates, not necessarily a single compatible dietary
prescription:

-   **Fadnes et al. (2022), "Estimating impact of food choices on life
    expectancy: A modeling study," *PLOS Medicine* 19(2): e1003889:**
    Estimates life-expectancy gains from sustained dietary changes,
    such as more legumes, whole grains and nuts, and less red and
    processed meat.
    <https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.1003889>
-   **The Longevity Diet --- Valter Longo:** Dietary recommendations
    that include plant-based eating, legumes, fish, and protein
    considerations.
-   **Harvard Healthy Eating Plate:** Evidence-oriented guidance on food
    groups, dietary balance, whole grains, healthy fats, and protein.

Differences between sources should be preserved rather than silently
reconciled.

### Extracting dietary knowledge

Convert source material into structured dietary knowledge. For example:

  -----------------------------------------------------------------------
  Category                            Example rule
  ----------------------------------- -----------------------------------
  Preferred foods                     Legumes, vegetables, nuts, whole
                                      grains

  Preferred fats                      Extra virgin olive oil

  Protein                             Emphasis on plant proteins, with
                                      specified fish allowances

  Restricted foods                    Processed meats, depending on the
                                      source

  Limited foods                       Added sugars and refined grains,
                                      depending on the source

  Preparation                         Prefer minimally processed
                                      ingredients
  -----------------------------------------------------------------------

Each rule should have metadata:

-   Source and author.
-   Relevant passage or page.
-   Dietary category.
-   Rule type: preferred, required, restricted, or limited.
-   Severity or priority.
-   Conditions or exceptions.

**Important design decision:** Do not collapse everything into a single
universal longevity diet. Maintain source-specific guidelines, and allow
the application to select one source or a combined profile.

### AI engineering concepts

-   Document ingestion.
-   Text extraction and chunking.
-   Embeddings.
-   Vector databases.
-   Retrieval-Augmented Generation (RAG).
-   Metadata filtering.
-   Structured data extraction.

------------------------------------------------------------------------

## 3. Build a dietary rules engine

RAG is useful for retrieving dietary knowledge, but it should not be
responsible for enforcing dietary restrictions.

For example, if the selected dietary profile prohibits processed meats
and the user supplies chickpeas, canned tuna, and bacon, the application
should identify bacon as restricted and exclude it from the recipe.

A conceptual rule structure:

``` json
{
  "category": "restricted",
  "ingredient": "processed meat",
  "examples": [
    "bacon",
    "salami",
    "hot dogs"
  ],
  "action": "exclude",
  "source": "selected_dietary_profile"
}
```

The implementation should support:

-   Ingredient categories and synonyms.
-   Conditional restrictions.
-   Maximum recommended quantities.
-   Preparation methods.
-   Source-specific exceptions.

The distinction between the knowledge base and the rules engine is
important:

-   The **knowledge base** explains the dietary principles.
-   The **rules engine** enforces the applicable constraints.

### AI engineering concepts

-   Structured outputs.
-   JSON schemas.
-   Function/tool calling.
-   Entity extraction.
-   Classification.
-   Deterministic validation.
-   Hybrid AI and conventional application logic.

------------------------------------------------------------------------

## 4. Ingredient processing

The user should be able to provide ingredients in ordinary language.

Example:

> I've got canned chickpeas, a tin of sardines in olive oil, some
> spinach, red onion and lemons.

The application converts that into a structured ingredient inventory:

``` json
{
  "ingredients": [
    {
      "name": "chickpeas",
      "form": "canned",
      "quantity": null
    },
    {
      "name": "sardines",
      "form": "canned",
      "preservation": "olive oil",
      "quantity": null
    },
    {
      "name": "spinach",
      "form": "fresh"
    },
    {
      "name": "red onion",
      "form": "fresh"
    },
    {
      "name": "lemon",
      "form": "fresh"
    }
  ]
}
```

The application should distinguish between:

-   Ingredients the user has.
-   Ingredients they are willing to purchase.
-   Ingredients that are optional.
-   Ingredients that must not be used.

For the initial version, assume the user wants to use the ingredients
they supplied, with a small allowance for common pantry staples.

------------------------------------------------------------------------

## 5. Recipe generation

The LLM is the creative component. The application provides it with:

1.  The normalized ingredient list.
2.  The selected dietary profile.
3.  Retrieved dietary guidelines.
4.  Explicit restrictions from the rules engine.
5.  The desired recipe output format.

A conceptual prompt:

``` text
You are a recipe development assistant.

Create a recipe using the supplied ingredients.

DIETARY PROFILE:
Follow the supplied longevity dietary guidelines.

PREFERRED FOODS:
[Retrieved dietary preferences]

RESTRICTIONS:
[Retrieved dietary restrictions]

AVAILABLE INGREDIENTS:
[Normalized ingredient list]

REQUIREMENTS:
- Do not use restricted ingredients.
- Prioritize preferred ingredients.
- Respect any quantity limitations.
- Do not invent dietary claims.
- Explain how the recipe aligns with the guidelines.
- Identify any deviations or compromises.

Return the recipe using the specified JSON schema.
```

Insist on structured recipe output rather than free-form text. This
makes recipes easier to validate, display, and evaluate.

### Suggested recipe output

-   Recipe title.
-   Short description.
-   Preparation and cooking times.
-   Servings.
-   Ingredients and quantities.
-   Instructions.
-   Nutritional estimates.
-   Longevity alignment.
-   Source references.
-   Any dietary compromises.

------------------------------------------------------------------------

## 6. Independent recipe validation

Never assume that the LLM followed its instructions simply because it
says it did.

After generating a recipe, send it through a separate validation
process.

### Recipe validation pipeline

1.  **Restriction check:** Check ingredients against prohibited foods.
2.  **Guideline check:** Check alignment with dietary rules.
3.  **Ingredient check:** Check whether supplied ingredients are
    appropriately used.
4.  **Source check:** Check whether dietary explanations have supporting
    references.
5.  **Decision:** Accept the recipe or regenerate it if mandatory checks
    fail.

Some checks should be deterministic, such as prohibited ingredients.
Others, such as whether the recipe adequately reflects a dietary
principle, may require an LLM-based evaluator.

This introduces **LLM-as-judge**, supplemented by conventional
validation logic.

------------------------------------------------------------------------

## 7. Proposed technical architecture

Keep the initial architecture relatively simple, but make it modular
enough to expand.

### Logical architecture

``` text
Web application
  - Ingredient input
  - Dietary profile selection
  - Recipe display
          |
          v
Application backend / orchestration
  - Coordinates the processing pipeline
          |
          +-------------------+
          |                   |
          v                   v
      LLM services        Rules engine
      - Extraction        - Restrictions
      - Generation        - Preferences
      - Evaluation        - Compliance
          |                   |
          +---------+---------+
                    |
                    v
                 Supabase
              - Dietary rules
              - Source metadata
              - Vector storage

Source library
  - Books
  - Papers
  - Dietary guidelines
```

### Suggested technology choices

  Component             Technology
  --------------------- ----------------------------
  Frontend              React / Next.js
  Backend               Python / FastAPI
  LLM                   OpenAI API
  Embeddings            OpenAI embeddings
  Vector database       Supabase / pgvector
  Structured database   Supabase PostgreSQL
  Orchestration         Python initially
  Deployment            Vercel + Render or similar

Avoid introducing an agent framework immediately. Build the pipeline
yourself first. This provides a better understanding of how the
individual components work.

LangGraph or another orchestration framework can be introduced later if
the application becomes sufficiently complex.

------------------------------------------------------------------------

## 8. Project development roadmap

Break the work into six stages, each producing something functional.

### Phase 1 --- Basic recipe generation

Build a simple interface that accepts ingredients and generates a recipe
using a manually written set of dietary instructions.

**Learn:** - LLM API calls. - Prompting. - Structured outputs. - Basic
application development.

**Deliverable:** A working recipe generator.

### Phase 2 --- Source ingestion and RAG

Ingest selected dietary documents, chunk them, generate embeddings, and
store them in Supabase.

**Learn:** - Document pipelines. - Embeddings. - Retrieval. -
Metadata. - RAG.

**Deliverable:** Recipes generated using retrieved source material
rather than generic instructions.

### Phase 3 --- Structured dietary rules

Extract dietary recommendations and restrictions into a structured
database.

**Learn:** - LLM extraction. - Schemas. - Entity classification. - Rule
evaluation. - Database design.

**Deliverable:** A source-specific dietary rules engine.

### Phase 4 --- Recipe validation

Add an independent validation pipeline to evaluate recipes and reject
noncompliant results.

**Learn:** - Evaluation. - LLM-as-judge. - Deterministic checks. -
Retries. - Error handling.

**Deliverable:** A recipe generator with enforceable dietary
constraints.

### Phase 5 --- Multiple dietary profiles

Allow users to select different sources or combine multiple dietary
profiles.

**Learn:** - Metadata filtering. - Multi-source retrieval. - Conflict
resolution. - Configuration management.

**Deliverable:** A configurable longevity recipe application.

### Phase 6 --- Advanced features

Introduce:

-   Nutritional analysis.
-   Recipe scoring.
-   Ingredient substitutions.
-   Shopping lists.
-   Recipe history and favourites.
-   Automated evaluation test suites.

**Learn:** - Tool calling. - External APIs. - Agentic workflows. -
Production-oriented AI engineering.

**Deliverable:** A more complete application.

------------------------------------------------------------------------

## 9. Evaluation

Introduce evaluation relatively early rather than treating it as an
afterthought.

Create a test dataset containing perhaps 30--50 ingredient combinations.

### Example test cases

  -----------------------------------------------------------------------
  Ingredients                         Expected behaviour
  ----------------------------------- -----------------------------------
  Chickpeas, sardines, spinach        Generate a compliant recipe

  Lentils, tomatoes, olive oil        Generate a plant-focused recipe

  Chickpeas, bacon, spinach           Exclude bacon if restricted

  Tuna, white beans, lemon            Generate an appropriate fish and
                                      legume recipe

  Processed meat, vegetables          Reject or exclude restricted meat

  Nuts, oats, berries                 Generate a suitable breakfast
                                      recipe
  -----------------------------------------------------------------------

Evaluate each generated recipe against:

1.  Compliance with mandatory restrictions.
2.  Alignment with dietary preferences.
3.  Appropriate use of supplied ingredients.
4.  Accuracy of source attribution.
5.  Recipe practicality.
6.  Quality and variety.

Keep a record of failures. This allows comparisons of prompts, models,
and retrieval strategies as the application improves.

Nutritional calculations should eventually use a reliable nutritional
database or API rather than asking an LLM to invent calorie, protein, or
micronutrient values.

------------------------------------------------------------------------

## 10. Initial MVP

Resist the temptation to build the entire system immediately.

The first milestone should be deliberately small:

**A recipe generator with one dietary profile, one source of dietary
guidance, and a basic ingredient restriction mechanism.**

Its workflow:

1.  User enters three to five ingredients.
2.  Application identifies the ingredients.
3.  Application retrieves the relevant dietary guidance.
4.  Application checks the ingredients against restrictions.
5.  LLM generates a recipe.
6.  Application validates the recipe.
7.  Application presents the recipe and explains its dietary alignment.

That is enough to establish the fundamental architecture.

### Decisions before implementation

#### 1. Dietary source strategy

Start with one primary source, such as Valter Longo's *The Longevity
Diet*, and potentially add the Fadnes et al. study or Harvard guidance later. This
avoids mixing potentially conflicting recommendations at the outset.

#### 2. Strictness of dietary rules

Distinguish between:

-   **Prohibited:** Must never appear.
-   **Discouraged:** Avoid unless explicitly requested.
-   **Limited:** Permissible within specified limits.
-   **Preferred:** Prioritize when possible.

This is more useful than a simple allowed/prohibited list.

#### 3. Development approach

Build this as a proper standalone application, using Python, an LLM API,
and Supabase. n8n can be used for experimentation or ingestion
workflows, but keep the actual application logic in code.

------------------------------------------------------------------------

## Recommended first step

Treat this as a progressive AI engineering project. Each phase should
teach a new capability and leave you with a functioning application,
rather than spending weeks building infrastructure before having
anything useful.

**The first practical step should be defining the dietary knowledge
model:** choose the initial source and determine exactly how its
recommendations will be represented in the application. Everything else
builds on that foundation.
