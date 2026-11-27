# GlobalEdge Brokerage | Market Intelligence and Evaluation

GlobalEdge gives brokers one place to ask a question about financial news, SEC filings, or historical prices and see the evidence behind the answer. In the project scenario, 400 brokers serve 180,000 clients. An individual broker can review roughly 15–20 of the 60–80 articles published during morning preparation. The proof of concept tests whether the system can retrieve a relevant disclosure, report the right figure and period, and give the broker a source to cite. First-week adoption and time savings remain business outcomes for a future pilot.

[Importable n8n workflow](<GlobalEdge — Combined RAG and Evaluation (SAFE JOB SELECTOR).json>) · [Data table exports](data-tables/) · [Lab table inventory](docs/data-table-inventory.png)

## How a question becomes a sourced answer

1. **Ingest.** The form accepts the course price-summary CSV, financial-news CSV, and SEC filing PDF. Separate branches validate the records, write structured prices to the stock table, and embed news and filing passages into separate in-memory stores. The filing collection covers Alphabet, Amazon, Apple, and Tesla. Apple’s March 28, 2026 quarter is fiscal Q2.
2. **Retrieve and answer.** The broker-facing agent uses the lab’s `gpt-4o-mini` configuration. It can look up prices by ticker or search up to eight passages per SEC or news tool call. Answers should identify the source, reporting period or publication date, and the relevant page or price records.
3. **Prepare evidence.** The workflow collects tool observations, groups repeated passages, assigns chunk IDs, and groups price records by ticker and date. For the implemented latest-two-closes question pattern, code orders the distinct dates and computes the percentage change using the earlier close as the denominator.
4. **Evaluate and reply.** A separate zero-shot judge configured as `gpt-6-luna` compares the answer with the retrieved evidence. The workflow logs the score, unsupported claims, chunk assessments, and warnings. The chat returns the same prepared answer that was evaluated. A low score is recorded for review. The broker can still receive the answer.

## Two models in the final broker workflow

| Role | Selected model | What the chart measures |
| --- | --- | --- |
| Broker-facing AI agent | GPT-4o mini | Answer relevance for the responses it generated across six prompting strategies |
| Live LLM-as-a-judge | GPT-6 Luna, zero-shot | Groundedness scores it assigned to five saved answers after checking their evidence |

### 1. GPT-4o mini generated the broker answers

![Mean answer relevance for GPT-4o mini by strategy: zero-shot 4.22, one-shot 4.22, few-shot 4.44, zero-shot CoT 4.33, structured reasoning 4.22, tree of thought 4.33.](docs/ai-agent-results.png)

All **54 GPT-4o mini generation experiments** matched a saved relevance judgment by experiment ID. Across the nine questions and six strategies, its answers averaged **4.30/5**. Few-shot had the highest observed mean at **4.44/5**. The offline relevance evaluator also used GPT-4o mini, so these are model-assigned relevance ratings. [Generated answers](data-tables/prompt_experiment_results.csv) · [Relevance ratings](data-tables/globaledge_judge_results.csv)

### 2. GPT-6 Luna judged answers against their evidence

![GPT-6 Luna zero-shot groundedness grades for cases 34, 21, 20, 19 and 17 were 4, 3, 3, 4 and 5.](docs/live-judge-results.png)

The selected judge assigned a mean of **3.8/5** and identified **14 unsupported claims** across the five archived answers. For example, it flagged an arithmetic discrepancy in the Tesla case and identified claims about prices for which the judge received no price records. This chart describes the answers Luna graded. Measuring Luna’s own grading accuracy would require independent reference scores. The two charts use different questions and metrics. [Judge scores, reasons, and chunk assessments](data-tables/globaledge_groundedness_benchmark_results.csv)

## Final experiments

| Experiment | Evidence in the export | What it measures |
| --- | --- | --- |
| Answer generation | 270 records across 9 questions, 5 models, and 6 prompt strategies | How the generated response changes with the model and prompt |
| Answer relevance | 256 saved relevance judgments | Whether a generated response addresses the question |
| Relevance-judge benchmark | 333 saved judgments across three judge models, including 90 each in runs 1517, 1518, and 1519 | Agreement and repeatability when grading the same responses |
| Groundedness-judge benchmark | 150 final combinations across 5 cases, 5 judges, and 6 prompt variants | How each judge evaluates the same saved answers and evidence |
| Live RAG evaluation | 44 exported evaluations, including older runs | What the broker saw, which evidence was retrieved, and how the judge assessed it |

The final groundedness matrix covers `gpt-4o-mini`, `gpt-5-mini`, `gpt-6.2-sol`, `gpt-5-nano`, and `gpt-6-luna`. The six stored variants are `ZERO_SHOT`, `ONE_SHOT`, `FEW_SHOT`, `ZERO_SHOT_COT`, `STRUCTURED_REASONING`, and `TREE_OF_THOUGHT`. The last two prompt the model to use a checklist or compare interpretations. To reproduce the final count, filter the groundedness CSV to those six uppercase labels. The other 56 rows are earlier pilot evaluations.

The live configuration uses **Luna with zero-shot prompting**. One reason for this choice was its assessment of the saved Tesla answer. It identified a difference of $76.26 where the answer claimed $76.30, flagged missing price evidence, and recognized the age of the news relative to the evaluation date. The five cases support a pilot choice. They do not establish a universal ranking. Groundedness scores grade the underlying answers. A judge awarding higher scores can simply be more lenient. The export has no populated per-run dollar costs, so cost savings and a cheapest-model ranking remain unverified.

## Final LLM-as-a-judge results

### Groundedness scores by judge and prompt

Each cell shows the mean groundedness score the judge assigned to the same five saved answers, on a 0–5 scale. Each judge evaluated the same evidence under six prompt variants. Differences show how strictly configurations scored these cases. Measuring judge accuracy would require independent reference judgments.

| Judge model | Zero-shot | One-shot | Few-shot | Zero-shot CoT | Structured reasoning | Tree of thought |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| gpt-4o-mini | 5.0 | 4.8 | 4.6 | 5.0 | 4.6 | 5.0 |
| gpt-5-mini | 4.6 | 4.6 | 4.6 | 4.6 | 4.6 | 4.6 |
| gpt-6.2-sol | 3.8 | 4.0 | 3.8 | 4.2 | 4.0 | 4.0 |
| gpt-5-nano | 4.4 | 4.6 | 4.4 | 4.6 | 4.4 | 4.4 |
| gpt-6-luna | 3.8 | 4.0 | 4.2 | 4.0 | 4.0 | 3.6 |

### Selected live judge · gpt-6-luna with zero-shot prompting

| Archived case | Groundedness / 5 | Unsupported claims flagged | Relevant / retrieved chunks | Context precision |
| --- | ---: | ---: | ---: | ---: |
| rag-eval-34 | 4 | 1 | 6/8 | 75% |
| rag-eval-21 | 3 | 6 | 6/13 | 46.2% |
| rag-eval-20 | 3 | 5 | 7/16 | 43.8% |
| rag-eval-19 | 4 | 2 | 2/17 | 11.8% |
| rag-eval-17 | 5 | 0 | 2/8 | 25% |

Across these five cases, Luna assigned a mean groundedness score of **3.8/5** and flagged **14 unsupported claims**. It marked **23 of 62** retrieved chunks relevant, giving **37.1% pooled context precision**. The arithmetic mean of the five case-level precision values is **40.3%**. Pooling gives more weight to cases with more retrieved chunks. [Full benchmark scores, reasons, and chunk assessments](data-tables/globaledge_groundedness_benchmark_results.csv)

### Answer relevance

The separate answer-relevance judge scored 256 generated responses on a 1–5 scale. It assigned **4 or 5 to 216 of 256 responses (84.4%)**, with a mean of **4.10/5**. The counts from lowest to highest score were 6, 6, 28, 133, and 83. This metric captures how directly an answer addressed the question. The groundedness benchmark above assesses whether retrieved evidence supported its claims. [Answer-relevance judgments](data-tables/globaledge_judge_results.csv)

## What the live tests showed

| Broker question | Observed result | Groundedness | Context precision |
| --- | --- | --- | --- |
| Apple R&D for the quarter ended March 28, 2026 | An early answer got the amount right but called the period Q1. The corrected answer cited page 76 and reported $11,419 million. | 3/5 on the initial run, 5/5 after correction | 2/8 on the corrected run |
| Apple dividend authorized April 30 | Correctly returned $0.27 per share beginning with the Q3 payment. The judge flagged an inferred motive. | 4/5 | 3/8 |
| Two Tesla automotive risks | Identified both risks. A detailed revenue-recognition claim needed the disclosure on page 98 in addition to the page 119 discussion. | 4/5 | 5/8 |
| Apple leadership news | Retrieved the April 21 article and supported the headline, outlet, date, and summary. | 5/5 | 2/8 |
| Apple AI-specific R&D | Returned the total and acknowledged that the retrieved disclosure supplied no AI-specific allocation. | 5/5 | 2/8 |
| Latest two AAPL closing prices | An early answer reversed the records and reported −1.03%. The corrected calculation gave +1.04%, from April 17 ($270.23) to April 20 ($273.05). | 2/5 on the reversed answer, 5/5 after correction | N/A, price records only |

**Reading the metrics.** Groundedness scores material claims from 0 to 5 against supplied evidence. Context precision is relevant distinct SEC/news passages divided by all distinct SEC/news passages retrieved. A score of 2/8 means two passages helped answer the question. A fully grounded answer can still use only a small portion of the retrieved material. Price-only runs have no vector passages and record null precision. Retrieval recall requires a labeled set of all relevant documents and was outside this evaluation.

## Run it in the lab

1. Import the linked JSON into n8n. The project ran on self-hosted n8n 2.36.8. Select local OpenAI credentials for the chat and embedding nodes and verify access to the configured model IDs.
2. In the original project, use the existing eight Data Tables. In another project, recreate their schemas from the CSV headers and the workflow’s column mappings, import the desired snapshots, and reselect the corresponding tables in the nodes. Table and credential references are local to an n8n project.
3. Use the course originals for the ingestion form: `stock_price_details.csv`, `sec_filings_10q.pdf`, and `global_news.csv`. The exported stock table below uses structured columns. The form expects the original price-summary sentences. Populate the SEC and news stores before chat testing. Reingest the documents if the in-memory stores are cleared.
4. Open chat and ask **“How much did Apple report in R&D expense for the quarter ended March 28, 2026?”** Check for $11,419 million and a supporting filing citation. For the tested price path, ask **“Using the two most recent AAPL closing-price records available, what was the percentage change from the earlier close to the later close? Show both dates, both prices, and the calculation.”**
5. Inspect `Prepare Retrieved Evidence`, `Calculate Evaluation Metrics`, and `Chat Reply` within that execution. The corrected AAPL acceptance case returns +1.04%, zero unsupported claims, and `EVALUATED_PRICE_ONLY`.

### Offline jobs

The manual trigger uses the `job` value in **Offline Jobs — Select One Job**. The final export selects **JUDGE**. Starting that branch can issue 150 model calls. Open the CSVs directly to review the completed experiments.

| Job | Purpose |
| --- | --- |
| QA | Generate answers across the question/model/prompt matrix. Its price tool references a separate lab workflow named **Get Stock Prices**. Rebind that dependency when moving instances. |
| RELEVANCE | Score saved responses for answer relevance. |
| BENCHMARK | Compare three relevance judges on selected responses. |
| CONSISTENCY | Read saved relevance judgments for the configured run IDs 1517, 1518, and 1519. |
| JUDGE | Select five eligible saved evaluations, build the full model/prompt matrix, validate the judge outputs, and save groundedness and context precision. |

New chat evaluations can change which five rows the selector chooses. The archived final groundedness case IDs are rag-eval-34, rag-eval-21, rag-eval-20, rag-eval-19, and rag-eval-17. Use the archived benchmark for the reported comparison.

## Data table inventory

CSV counts below exclude headers and include repeated or historical records where present.

| Export | Rows | Contents |
| --- | ---: | --- |
| [Stock prices](data-tables/stock_prices.csv) | 8,480 | 23 tickers and 1,523 distinct ticker/date pairs. Repeated records make deduplication important for comparisons. |
| [Live RAG evaluations](<data-tables/globaledge rag evaluations.csv>) | 44 | Broker question, answer, retrieved passages, evaluation, and warnings |
| [Groundedness benchmark](data-tables/globaledge_groundedness_benchmark_results.csv) | 206 | 150 final model/prompt/case combinations plus 56 pilot rows |
| [Judge benchmark cases](data-tables/globaledge_judge_benchmark_cases.csv) | 79 | Saved candidate answers and case identifiers for relevance benchmarking |
| [Judge benchmark results](data-tables/globaledge_judge_benchmark_results.csv) | 333 | Relevance judgments from repeated runs |
| [Judge results](data-tables/globaledge_judge_results.csv) | 256 | Saved answer-relevance evaluations |
| [Prompt experiment results](data-tables/prompt_experiment_results.csv) | 270 | Raw and cleaned model responses with strategy and question IDs |
| [Prompt experiment errors](data-tables/prompt_experiment_errors.csv) | 0 | Header-only error export |

## Recommendations for the broker pilot

Measure time to a sourced pre-call answer, citation correctness, and first-week use. Test retrieval depth on both narrow lookups and broader risk questions before changing the default. Capture input and output usage per judge call, including retries, to estimate cost per evaluated answer. Expand testing to alternative question wording and missing-data cases before extending the price-calculation approach.

The repository supports team handoff and reproduction. The course deliverable is one business presentation PDF containing workflow screenshots, node configurations, execution evidence, findings, and recommendations.
