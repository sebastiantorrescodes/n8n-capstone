# GlobalEdge — Combined RAG and Evaluation (n8n)

An n8n workflow for a financial research assistant built for brokers at the fictional **GlobalEdge Brokerage**. It answers questions about stock prices, SEC 10-Q filings and recent financial news using retrieval-augmented generation (RAG). It also includes offline jobs that test models and prompts and benchmark LLM-as-a-judge evaluators.

The whole system is one importable file: [GlobalEdge — Combined RAG and Evaluation (SAFE JOB SELECTOR).json](<GlobalEdge — Combined RAG and Evaluation (SAFE JOB SELECTOR).json>).

---

## What the workflow does

The workflow has **three separate entry points**. Each one runs on its own.

### 1. Form: data ingestion (`On form submission`)
A form with three file uploads that loads the knowledge base:

| Form field | Expected file | What happens |
|---|---|---|
| **Stock Price details** | CSV with a `price_summary` column of the form `Date is …, ticker is …, name is …, Open is …, High is …, Low is …, Close is …, Volume is ….` | Parsed, validated, and **upserted into the `stock price details` Data Table**. Prices are not embedded. |
| **SEC Filings** | Q1 2026 Form 10-Q PDFs (Alphabet, Amazon, Apple, Tesla) | Text extracted page by page, chunked by a custom code node, validated, embedded with OpenAI, and stored in the in-memory vector store `sec_filing` |
| **Global News** | CSV of articles (`title, description, content, source, url, published_at, query`) | Cleaned, de-duplicated, tagged with tickers, validated (expects ~489 articles), embedded, and stored in the in-memory vector store `Global_News` |

### 2. Chat: broker Q&A plus live evaluation (`When chat message received`)
- An **AI Agent** (`gpt-5-mini`, with window memory) has three tools:
  - `Get prices` reads from the stock price Data Table
  - `SEC Store1` searches the 10-Q filings (top 8)
  - `News Store1` searches the news (top 8)
- After each answer, a **judge** (`gpt-4o-mini`) scores **groundedness** and **context precision** against the chunks that were retrieved.
- `Calculate Evaluation Metrics` computes the metrics, and the row is saved to the `globaledge rag evaluations` Data Table.
- The answer goes back to the chat through `Chat Reply`.

### 3. Offline jobs (`Offline Jobs — Manual Start`)
These are research and evaluation jobs. Pick **one** job in the `Offline Jobs — Select One Job` node by setting the `job` field:

| `job` value | What it does | Cost |
|---|---|---|
| `NONE` | Nothing (the safe default) | free |
| `QA` | Prompt experiments: 5 models × 6 prompting techniques × 9 questions (about 270 agent runs). Writes `prompt_experiment_results` / `prompt_experiment_errors` | **expensive** |
| `RELEVANCE` | Legacy single-judge answer-relevance scoring of saved QA results with `gpt-4o-mini`. Writes `globaledge_judge_results` | moderate |
| `BENCHMARK` | Three-judge benchmark (`gpt-4o-mini`, `gpt-5-mini`, `gpt-6.2-sol`) on a fixed set of 30 responses. Writes `globaledge_judge_benchmark_cases` / `globaledge_judge_benchmark_results` | moderate |
| `CONSISTENCY` | Read-only. Compares saved benchmark run IDs `1299`, `1301`, `1303`. No LLM calls. Fails if those run IDs are not in the table | free |

> ⚠️ The exported file currently has `job` set to **`CONSISTENCY`**. Set it to `NONE` (or the job you want) before you click Execute.

---

## Repository contents

```
.
├── GlobalEdge — Combined RAG and Evaluation (SAFE JOB SELECTOR).json   # the n8n workflow
└── data-tables/                                                         # CSV exports of the n8n Data Tables
    ├── stock_prices.csv                          # ~7,480 price rows
    ├── globaledge rag evaluations.csv            # chat groundedness / context-precision results
    ├── prompt_experiment_results.csv             # QA job output
    ├── prompt_experiment_errors.csv              # QA job errors (empty)
    ├── globaledge_judge_results.csv              # RELEVANCE job output
    ├── globaledge_judge_benchmark_cases.csv      # BENCHMARK input cases
    └── globaledge_judge_benchmark_results.csv    # BENCHMARK output (used by CONSISTENCY)
```

The raw source files for the form (10-Q PDFs, news CSV, price summary CSV) are **not** in this repo. You need to supply them yourself.

---

## Uploading to n8n

### Prerequisites
- An n8n instance (n8n Cloud or self-hosted) recent enough to support **Data Tables** and the LangChain AI nodes.
- An **OpenAI API key** with access to the models used: `gpt-5-mini`, `gpt-4o-mini`, and, for the offline jobs, `gpt-5-nano`, `gpt-6-luna`, `gpt-6.2-sol`, plus the default OpenAI embeddings model.

### Step 1: Import the workflow
1. In n8n, open **Overview → Create Workflow** (or open an empty workflow).
2. Click the **⋯** menu (top right) → **Import from File…** and pick the `.json` file from this repo.
   *(Or open the JSON, copy all of it, and paste it onto the n8n canvas with Ctrl/Cmd+V.)*
3. **Save** the workflow.

### Step 2: Create the OpenAI credential
1. Go to **Credentials → Add credential → OpenAI**, paste your API key, and save.
2. Open each node below and select your credential. The export points to a credential called `STJ` that won't exist on your instance.
   - `Embeddings OpenAI`, `OpenAI Chat Model`, `OpenAI Chat Model1`
   - `QA · Embeddings OpenAI`, `QA · OpenAI Chat Model`
   - `Relevance · OpenAI Chat Model`
   - `Benchmark · OpenAI Chat Model`, `Benchmark · OpenAI Chat Model1`, `Benchmark · OpenAI Chat Model2`

### Step 3: Create the Data Tables
Data Table IDs are tied to a project, so the IDs in the export will not resolve on your instance. In the **same project** as the workflow, go to **Data tables → Create** and create the tables below. Use the CSV headers in [data-tables/](data-tables/) as the schema. You can skip `id`, `createdAt` and `updatedAt` because n8n adds them.

| Data Table | Used by |
|---|---|
| `stock price details` | Upsert row(s) (form), Get prices / Get prices1 (chat agent tool) |
| `globaledge rag evaluations` | Insert row1 (chat evaluation) |
| `prompt_experiment_results` | QA · Results Storage, Relevance · Get row(s), Benchmark · Get row(s) |
| `prompt_experiment_errors` | QA · Error Storage |
| `globaledge_judge_results` | Relevance · Save Judge Results |
| `globaledge_judge_benchmark_cases` | Benchmark · Upsert row(s) |
| `globaledge_judge_benchmark_results` | Benchmark · Save Judge Benchmark Results, Consistency · Get row(s) |

To reuse the existing results, open a table and use **Import CSV** with the matching file from `data-tables/`. Then open **every Data Table node** listed above and select the correct table from the dropdown.

### Step 4: Fix the external dependencies used by the QA job
- **`QA · get_stock_prices`** calls a separate sub-workflow named **`Get Stock Prices`**, which is not in this repo. Either build a small sub-workflow (Execute Workflow Trigger with a `ticker` input → Data Table *Get* on `stock price details` filtered by ticker) and select it, or replace this tool with a Data Table tool like the chat agent's `Get prices`.
- **`QA · Insert row`** points to a `stock_prices_details` table in a *different* project. Point it at `stock price details`.

### Step 5: Load the data
1. Open the **`On form submission`** node and copy the **Test URL** (or the Production URL once the workflow is active).
2. Open the form in a browser and upload the price CSV, the 10-Q PDFs and the news CSV.
3. Check that the `Validate Prices`, `Validate SEC Chunks` and `Validate News` nodes pass.

> **Important:** the SEC and news stores are **in-memory vector stores**. They are lost whenever n8n restarts. Re-submit the form after each restart, before using the chat or running the `QA` job.

### Step 6: Use it
- **Chat:** click **Open chat** on the canvas, or activate the workflow and use the Chat Trigger's public URL. Example: *"How did Tesla's revenue change in Q1 2026, and what's the latest news on robotaxis?"* Each answer is scored and logged to `globaledge rag evaluations`.
- **Offline jobs:** set `job` in `Offline Jobs — Select One Job`, then click **Execute Workflow**. Run **one job at a time**.

---

## Notes and caveats
- The chat pipeline is intentionally **not connected** to the offline benchmark, so normal chat use never starts expensive experiment runs.
- The in-canvas sticky notes (`GUIDE · …`) contain the same guidance and warnings as this README.
- Data coverage is limited: 10-Qs for **AAPL, AMZN, GOOGL, TSLA** (Q1 2026; Apple's fiscal Q2 ended Mar 28, 2026) and news from **April 17–22, 2026**. The agent is told to say when the data doesn't contain an answer.
