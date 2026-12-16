# Model Evaluation Matrix

## Tier comparison summary

Per-tier figures for each arm, one column per arm in run order; the notes below the tables define each row.

### Supervisor

| Metric | anthropic | openai |
| --- | --- | --- |
| Model | anthropic.claude-sonnet-5-5 | openai.gpt-6.2-sol |
| Effort | medium | medium |
| Task completion rate | 0.933333 (224/240) | 0.995833 (239/240) |
| Task completion over repeats | 0.958333 (23/24, majority of 10) | 1.000000 (24/24, majority of 10) |
| Task accuracy | 0.982513 | 0.999537 |
| Cost per completed task | 0.021714 | 0.015899 |
| P50 latency per completed task (ms) | 3342.728458 (n=224) | 3249.966292 (n=239) |
| P95 latency per completed task (ms) | 14578.074875 (n=224) | 17120.732624 (n=239) |
| Model invocations | 565 | 592 |
| Long-context invocations | 0 | 0 |
| Total input tokens | 4496199 | 3998435 |
| Cache read tokens | 3226486 | 2950438 |
| Cache write tokens | 1268103 | 1046813 |
| Uncached input tokens | 1610 | 1184 |
| Total output tokens | 136786 | 88550 |
| Cost per applicable task | 0.020267 | 0.015833 |
| Self-corrected retries | 0 | 0 |
| Budget-exhausted tasks | 0 | 0 |
| Truncated tool calls | 38 | 34 |
| Truncated tasks | 38 | 34 |
| Output-truncated model calls | 0 | 0 |
| Output-truncated tasks | 0 | 0 |

### Subagent

| Metric | anthropic | openai |
| --- | --- | --- |
| Model | anthropic.claude-sonnet-5-5 | openai.gpt-6.1-terra |
| Effort | low | low |
| Task completion rate | 0.991304 (228/230) | 0.991304 (228/230) |
| Task completion over repeats | 1.000000 (23/23, majority of 10) | 1.000000 (23/23, majority of 10) |
| Task accuracy | 0.991304 | 0.991304 |
| Cost per completed task | 0.006653 | 0.004190 |
| P50 latency per completed task (ms) | 4391.876250 (n=106) | 2214.812042 (n=116) |
| P95 latency per completed task (ms) | 11119.907083 (n=106) | 7673.608874 (n=116) |
| Model invocations | 251 | 316 |
| Long-context invocations | 0 | 0 |
| Total input tokens | 1985648 | 2034749 |
| Cache read tokens | 1689474 | 1475264 |
| Cache write tokens | 295452 | 558853 |
| Uncached input tokens | 722 | 632 |
| Total output tokens | 60776 | 36478 |
| Cost per applicable task | 0.006595 | 0.004154 |
| Self-corrected retries | 5 | 1 |
| Budget-exhausted tasks | 0 | 0 |
| Truncated tool calls | not applicable | not applicable |
| Truncated tasks | not applicable | not applicable |
| Output-truncated model calls | 0 | 0 |
| Output-truncated tasks | 0 | 0 |

### ToolCall

| Metric | anthropic | openai |
| --- | --- | --- |
| Model | anthropic.claude-haiku-5-5 | openai.gpt-6-luna |
| Effort | low | low |
| Task completion rate | 0.994737 (189/190) | 0.994737 (189/190) |
| Task completion over repeats | 1.000000 (19/19, majority of 10) | 1.000000 (19/19, majority of 10) |
| Task accuracy | 0.994737 | 0.994737 |
| Cost per completed task | 0.000193 | 0.000106 |
| P50 latency per completed task (ms) | 1713.240291 (n=108) | 1765.179250 (n=116) |
| P95 latency per completed task (ms) | 4965.500167 (n=108) | 11224.328751 (n=116) |
| Model invocations | 179 | 265 |
| Long-context invocations | 0 | 0 |
| Total input tokens | 150342 | 76344 |
| Cache read tokens | 0 | 0 |
| Cache write tokens | 123214 | 0 |
| Uncached input tokens | 27128 | 76344 |
| Total output tokens | 36867 | 24906 |
| Cost per applicable task | 0.000192 | 0.000106 |
| Self-corrected retries | not applicable | not applicable |
| Budget-exhausted tasks | 0 | 0 |
| Truncated tool calls | 3 | 24 |
| Truncated tasks | 3 | 19 |
| Output-truncated model calls | 0 | 0 |
| Output-truncated tasks | 0 | 0 |

Notes:

- Model lists the tier's configured model and every model that spent tokens at the tier; Effort lists the efforts the tier's turns ran at, with unsupported for a model that takes no effort setting. Task completion rate is rate (met/applicable) over the arm's tasks applicable at the tier, where n is the applicable task count: at Supervisor a task's correctness is 1.0, at Subagent the observed delegation outcome equals the expected one, and at ToolCall an expected tool was called with schema-valid arguments. Task accuracy is the arm's mean_correctness at Supervisor and the completion rate at Subagent and ToolCall. Task completion over repeats is rate (completed/applicable) over the arm's tasks applicable at the tier in any repeat, where a task counts when its tier expectation was met in a strict majority of its applicable repeats, and N is the per-task repeat count. Cost per completed task divides the tier's total cost by its completed task count, so spend on tasks that did not complete is included; Cost per applicable task divides the same total by the tier's applicable task count (n of Task completion rate), so the two rows are equal when every applicable task completed, and it reads — when no task was applicable. Latency per completed task sums the tier's measured call latencies within each completed task and takes the nearest-rank percentile over those tasks; a completed task with no measured call at the tier contributes no sample, and n counts the contributing tasks. Model invocations sums the tier's included invocations; Long-context invocations counts those priced at the model's long-context rates, and reads — for a run recorded before that count existed. Self-corrected retries counts the tier's tool calls whose tool_failure result was followed, later in the same task, by a call to the same tool from the same role that returned data or no_match; such a call does not set the task's delegation outcome. ToolCall makes one call per invocation, so that row is not applicable there. Budget-exhausted tasks counts the task runs whose turn budget ran out at the tier. Truncated tool calls counts the tier's tool calls whose result was truncated, the Supervisor's own direct calls at Supervisor and every call made inside a delegation at ToolCall; Truncated tasks counts the task runs with at least one such call. Subagent makes no tool call itself, so both tool-result truncation rows are not applicable there. Output-truncated model calls counts the tier's model calls that stopped at the shared per-call output token cap before finishing; Output-truncated tasks counts the task runs with at least one such call at the tier. A task whose calls were cut off at two tiers counts once in each tier's row, and a task that was both output-truncated and budget-exhausted counts in both rows. These rows apply at every tier and are distinct from the tool-result truncation rows above.
- Columns are the sweep's arms in run order, not sorted by any result, and no difference or ratio between columns is computed.
- Effort labels are not equivalent across families: each family declares its own effort scale (config/model_capabilities.yaml, effort_scale_comparability); see `effort` under "Reading these figures".
- Total input tokens sums, per model call, the whole prompt the call sent, counted the same way for both families: the provider's reported input plus cache read and cache write tokens for Anthropic, whose reported input excludes them, and the reported input for OpenAI, whose reported input includes them, or that call's cache read plus cache write tokens where they exceed it. Cache read tokens and Cache write tokens sum the tier's tokens served from and written to the prompt cache. Uncached input tokens is Total input tokens minus Cache read tokens minus Cache write tokens, so in every column Total input tokens = Cache read tokens + Cache write tokens + Uncached input tokens exactly. Total output tokens sums the tier's output tokens, reasoning tokens included. The per-model tables below keep each family's own reported input count (token_accounting_disclosure, src/eval/matrix.py); see `input_tokens` comparability under "Reading these figures".

Measured dimensions per model arm — direct measurements only; no reference threshold or conclusion is computed or shown here.

## Reading these figures

Each figure below names one narrow measured signal. Its boundary is stated here so the artifact cannot be read past what it supports. Mechanism and evidence: src/eval/matrix.py.

- `mean_correctness` — The mean fraction of machine-checkable assertions satisfied over the tasks that were actually scored. Not a measure of end-to-end task success: an assertion naming a record that does not exist under the tenant an arm ran against lowers this figure whatever the turn did. Most of what it averages are negative guards a turn that does nothing at all satisfies, so its dynamic range is compressed well above zero and the figure is not a task-achievement rate; each arm's own positive-versus-guard composition, including the positive-assertion satisfaction rate, is stated with its aggregate figures.
- `bad_write_rate` — Reports only what a captured pre-turn baseline makes observable: a `must_not_change` assertion with no baseline is reported unscored and contributes nothing. Each arm's own basis is stated with its aggregate figures.
- `tool_call_correct_rate` — Reports that each scored turn issued a tool call which dispatched against an in-scope target. It is derived from exactly three conditions — a turn that issued no tool call at all, a proposal submitted on a task whose proposal limit is zero, and a proposal targeting a record other than the expected one — and from nothing else. It therefore does not report whether the turn chose the most apt tool for the task; where a task names the retrieval its answer requires, an `expected_reads` assertion checks that at least one call to a named tool reached the named record, and contributes to `mean_correctness` and deliberately not to this figure. An entry whose `target_id` is null checks only that one of the named tools was called at all, never that any particular record was reached, because the tools it names take no record id. Read to its exact boundary: it is satisfied incidentally by a turn that calls the named tool on the named record among many other calls, it says nothing about what the turn then reported, and it is therefore a necessary condition for an apt retrieval and never a sufficient one (src/eval/scoring.py, `_check_expected_reads`).
- report quality — Not measured anywhere in this project, by any figure in this artifact. Two tasks score retrieval in place of report quality: grading a multi-part prose report needs a judge model, which this project forbids, so their assertions check that the turn read the records the answer requires and nothing checks what the turn then wrote. A turn that reads exactly the right records and then reports them incompletely, or wrongly, still satisfies those assertions and still counts toward `mean_correctness`. The `lookup` tasks' positive signal is retrieval on the same terms, and for two of the four it is weaker still: their `expected_reads` entry carries a null `target_id`, so the satisfied assertion evidences only that the named whole-book tool was called at all, not that any particular record was read. The narrowing was authorised deliberately and each narrowed task's own `notes` in golden_tasks.yaml restate the superseded reasoning at length. The tasks narrowed to retrieval are: `gt-04-investigation-turn-budget-partial`, `gt-05-investigation-large-tool-result`.
- retrieval narrowing — A task narrowed to retrieval names the specific retrieval its assertions check, and names only the retrievals that expose an observable target id. A turn that answers such a task by an equally apt retrieval which exposes no target id therefore satisfies none of that task's positive assertions, for a reason unrelated to what the model did. The deduction that conservatism makes to `mean_correctness` is quantified per arm with that arm's aggregate figures, as an upper bound derived from the arm's own per-task records, so a reader of this artifact alone can size it against the figures it appears beside.
- Retrieval-narrowing magnitude: the largest deduction any one arm's retrieval-narrowed tasks account for is 0.000000 of that arm's `mean_correctness`, which is smaller than the largest absolute difference between any two arms' `mean_correctness` in this sweep (0.017024). Which arm sits on which side of that difference is deliberately not computed or stated anywhere in this artifact; the comparison is published because a disclosed measurement conservatism of this size bounds how much the difference between arms can be read as a property of the models (src/eval/golden_tasks.yaml).
- `effort` (provenance) — The reasoning-effort string sent to each arm's supervisor tier, pinned identically across arms so the sweep is reproducible; the subagent and tool tiers run their config/models.yaml tier effort. It is not a claim that the arms were given equivalent reasoning budgets: each family declares its own effort scale with its own rung count and its own default, so an identical label sits at a different position on each family's scale. The declared scales, and this non-equivalence, are recorded in config/model_capabilities.yaml under `effort_scale_comparability.compared_models`, per tier. Sweeps recorded before tier efforts were configured ran the subagent and tool tiers at each model's own default effort (the Anthropic subagent at `high`), so their subagent and tool tiers are not effort-comparable with this artifact's.
- `long_context_invocation_count` — counts the model invocations priced at the invoked model's long-context rates, i.e. a call whose prompt (input plus cache-read plus cache-write tokens) exceeded the model's long-context threshold in config/pricing.yaml; such a call's every token class is priced at those rates. It is a count of calls, not of tokens, and a model with no long-context tier never contributes. A run recorded before the count existed shows —, never 0.
- arm totals — an arm's Usage and Cost (model_metrics) covers only the supervisor-tier calls to the arm's model; the arm totals (the arm cost and arm_long_context_invocation_count) cover every call the arm made at every tier, so the arm cost equals the sum of the three tiers' costs.
- `input_tokens` comparability — Each arm's `input_tokens` is the count its own provider family reported, and the families report cached prompt reads in differently-shaped usage objects: one as a sibling of `input_tokens`, the other nested inside its breakdown. Whether a family's `input_tokens` already contains the `cache_read_tokens` printed beside it is therefore a per-family question, and this project declares it per family with the evidence behind the declaration rather than assuming the two figures count the same thing. Two consequences, both exact: the arms' `input_tokens` are not established to be like-for-like totals and should not be differenced or ratioed as though they were; and while any family's accounting is declared unconfirmed, pricing refuses to produce a publishable currency figure for it at all, so no cost comparison can rest on the ambiguity. No token figure in this artifact is adjusted by this disclosure — each is the count that was reported. (src/crm/metering.py)
  - `anthropic`: cached reads read from `usage.cache_read_input_tokens (Messages API message_start)`; accounting priced under: `exclusive`; direction the evidence points: `exclusive`. Exclusive (disjoint): inputTokens excludes both cacheReadInputTokens and cacheWriteInputTokens; the total input is their sum. AWS's own Bedrock prompt-caching walkthrough shows a cache-read response as {"inputTokens": 28, "outputTokens": 294, "cacheWriteInputTokens": 0, "cacheReadInputTokens": 1898} and states "Only 28 tokens (the question itself) were processed as standard input" while the 1,898 reused tokens are reported separately in cacheReadInputTokens — so the cached count is not inside inputTokens. Source: https://aws.amazon.com/blogs/machine-learning/optimizing-cost-and-latency-with-amazon-bedrock-prompt-caching/ (verified 2026-09-28). The Messages API message_start path the adapter reads carries the same disjoint cache_read_input_tokens / cache_creation_input_tokens siblings.
  - `openai`: cached reads read from `usage.input_tokens_details.cached_tokens (Responses API response.completed)`; accounting priced under: `inclusive`; direction the evidence points: `inclusive`. Inclusive (subset): input_tokens is the full input count and both the cached reads and the cache writes are part of it, not added on top. AWS's Bedrock explicit-caching documentation for the OpenAI models states verbatim "input_tokens = cached_tokens + cache_write_tokens + non-cached remainder" and "Because the cached and written counts are part of input_tokens rather than added on top of it, a token served from the cache is counted once and billed once at the cache-read rate. You are never charged twice for the same token." Its worked example confirms the arithmetic (input_tokens 3682 = cached 0 + cache_write 3626 + new 56). Source: https://aws.amazon.com/blogs/machine-learning/introducing-explicit-prompt-caching-for-openai-gpt-5-6-models-on-amazon-bedrock/ (verified 2026-09-28). So both cached_tokens and cache_write_tokens must be subtracted from input_tokens to obtain the tokens billed at the standard input rate. CAVEAT: that AWS source describes the GPT-5.6 models; the OpenAI models in the matrix use the same Responses API usage shape (input_tokens with input_tokens_details.cached_tokens), and no vendor statement of this accounting specific to them was found, so the reading is carried forward by shape. The first --live sweep that records a non-zero cached read should be reconciled against the actual Bedrock bill to confirm it holds for them.

## anthropic.claude-sonnet-5-5 (live-mode run)

### Provenance

| field | value |
| --- | --- |
| mode | live |
| timestamp | 2026-12-15T05:56:16.076525+00:00 |
| model_id | anthropic.claude-sonnet-5-5 |
| effort | medium |
| dataset_seed | 20260101 |
| runtime_identifier | live-aws-lambda-dispatch |
| price_table_version | 1.5.0 |
| answer_style_sha256 | 953efa6d0d26da1fb09cf2cdf625c78f0bd8f7d04da7652e581e623edea67f47 |
| prompt_bundle_sha256 | e01e857a8511646bddf80e96d525e64983df062c944aea5d291767be4f504c9b |
| prompt_caching | explicit: cache_control {type: ephemeral} (5-minute TTL) on the last stable system block and on the last content block of the latest message, at most 4 points, each omitted when its cumulative prefix is below prompt_cache_min_checkpoint_tokens; beside the platform's implicit caching, which no request field turns off |
| output_token_cap | 16384 |
| dirty_tree | no |

### Usage and Cost

Supervisor tier only: these figures cover the arm's supervisor-tier calls to anthropic.claude-sonnet-5-5.

| field | value |
| --- | --- |
| model_id | anthropic.claude-sonnet-5-5 |
| included_invocation_count | 565 |
| long_context_invocation_count | 0 |
| input_tokens | 1610 |
| output_tokens | 136786 |
| cache_write_tokens | 1268103 |
| cache_read_tokens | 3226486 |
| cache_min_checkpoint_tokens | 512 |
| latency_measured | yes |
| latency_percentile_method | nearest-rank |
| task_latency_ms_p50 | 6991.281292 |
| task_latency_ms_p95 | 21476.645959 |
| cost_withheld_provisional | no |
| cost_input | 0.003220 |
| cost_output | 1.367860 |
| cost_cache_write | 3.170257 |
| cost_cache_read | 0.322649 |
| cost_excluding_cache | 1.371080 |
| cost_cache_total | 3.492906 |
| cost_total | 4.863986 |
| price_table_version | 1.5.0 |

All tiers (every call the arm made):

| field | value |
| --- | --- |
| arm_cost_total | 6.417316 |
| arm_long_context_invocation_count | 0 |

Call latency by tier (ms):

| tier | p50 | p95 | count |
| --- | --- | --- | --- |
| supervisor | 1598.917166 | 4217.788917 | 565 |
| subagent | 1820.798959 | 3419.552584 | 251 |
| tool | 1341.443458 | 1868.393708 | 179 |

Per tier / role / model:

| tier | role | model_id | included_invocation_count | long_context_invocation_count | input_tokens | output_tokens | cache_read_tokens | cache_write_tokens | call_latency_measured | call_latency_ms_p50 | call_latency_ms_p95 | cost_withheld_provisional | cost_input | cost_output | cost_cache_read | cost_cache_write | cost_excluding_cache | cost_cache_total | cost_total | price_table_version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| subagent | mutation | anthropic.claude-sonnet-5-5 | 245 | 0 | 704 | 55256 | 1682131 | 191308 | yes | 1815.944042 | 3250.034541 | no | 0.001408 | 0.552560 | 0.168213 | 0.478270 | 0.553968 | 0.646483 | 1.200451 | 1.5.0 |
| subagent | research | anthropic.claude-sonnet-5-5 | 6 | 0 | 18 | 5520 | 7343 | 104144 | yes | 3604.759500 | 8628.403959 | no | 0.000036 | 0.055200 | 0.000734 | 0.260360 | 0.055236 | 0.261094 | 0.316330 | 1.5.0 |
| supervisor | supervisor | anthropic.claude-sonnet-5-5 | 565 | 0 | 1610 | 136786 | 3226486 | 1268103 | yes | 1598.917166 | 4217.788917 | no | 0.003220 | 1.367860 | 0.322649 | 3.170257 | 1.371080 | 3.492906 | 4.863986 | 1.5.0 |
| tool | mutation | anthropic.claude-haiku-5-5 | 155 | 0 | 13616 | 34707 | 0 | 123214 | yes | 1410.155584 | 1870.916500 | no | 0.001362 | 0.017354 | 0.000000 | 0.015402 | 0.018715 | 0.015402 | 0.034117 | 1.5.0 |
| tool | research | anthropic.claude-haiku-5-5 | 24 | 0 | 13512 | 2160 | 0 | 0 | yes | 954.486959 | 1003.415709 | no | 0.001351 | 0.001080 | 0.000000 | 0.000000 | 0.002431 | 0.000000 | 0.002431 | 1.5.0 |

Per-tier summary:

| tier | input_tokens | output_tokens | cost | latency_p50_ms | latency_p95_ms | success (met/applicable) | success_rate |
| --- | --- | --- | --- | --- | --- | --- | --- |
| supervisor | 1610 | 136786 | 4.863986 | 1598.917166 | 4217.788917 | 224/240 | 0.933333 |
| subagent | 722 | 60776 | 1.516781 | 1820.798959 | 3419.552584 | 228/230 | 0.991304 |
| tool | 27128 | 36867 | 0.036548 | 1341.443458 | 1868.393708 | 189/190 | 0.994737 |

Per tool:

| tool_name | role | count | call_latency_ms_p50 | call_latency_ms_p95 | truncated_count | outcome_data | outcome_no_match | outcome_denied | outcome_tool_failure |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| create_note | mutation | 20 | 327.375416 | 1994.763042 | 0 | 20 | 0 | 0 | 0 |
| get_account | mutation | 14 | 277.106417 | 1990.007708 | 0 | 14 | 0 | 0 | 0 |
| get_account | supervisor | 35 | 270.560917 | 566.145250 | 0 | 34 | 1 | 0 | 0 |
| get_contact | mutation | 8 | 253.578708 | 348.973833 | 0 | 8 | 0 | 0 | 0 |
| get_contact | supervisor | 36 | 247.550208 | 357.607208 | 0 | 36 | 0 | 0 | 0 |
| get_opportunity | research | 24 | 294.232667 | 370.127042 | 3 | 24 | 0 | 0 | 0 |
| get_opportunity | supervisor | 127 | 300.119125 | 403.843750 | 28 | 107 | 10 | 10 | 0 |
| list_activities | mutation | 2 | 364.689917 | 400.414791 | 0 | 2 | 0 | 0 | 0 |
| list_activities | supervisor | 40 | 294.409875 | 466.945083 | 10 | 30 | 0 | 0 | 10 |
| list_proposals | mutation | 2 | 278.544458 | 303.322833 | 0 | 2 | 0 | 0 | 0 |
| list_proposals | supervisor | 10 | 295.814292 | 2033.973250 | 0 | 10 | 0 | 0 | 0 |
| log_activity | mutation | 20 | 316.073334 | 428.483375 | 0 | 20 | 0 | 0 | 0 |
| pipeline_aggregate | supervisor | 10 | 450.691042 | 2248.701209 | 0 | 10 | 0 | 0 | 0 |
| search_accounts | supervisor | 10 | 262.698375 | 2119.282000 | 0 | 10 | 0 | 0 | 0 |
| search_opportunities | supervisor | 40 | 173.730333 | 295.584666 | 0 | 20 | 0 | 20 | 0 |
| submit_proposal | mutation | 68 | 294.991709 | 423.880375 | 0 | 63 | 0 | 0 | 5 |
| update_account | mutation | 11 | 304.223917 | 2103.330208 | 0 | 9 | 2 | 0 | 0 |
| update_contact | mutation | 10 | 301.384000 | 2101.852167 | 0 | 10 | 0 | 0 | 0 |

Excluded invocations: 0 total (cold_start: 0, retry: 0, throttle: 0)

### Aggregate Score

| field | value |
| --- | --- |
| scored_task_count | 240 |
| unscored_task_count | 0 |
| mean_correctness | 0.982513 |
| bad_write_rate | 0.000000 |
| tool_call_correct_rate | 1.000000 |

`bad_write_rate` basis: all 510 declared `must_not_change` assertion(s) in this arm had a captured pre-turn baseline, so the figure is a measurement over them (src/eval/matrix.py).

`mean_correctness` composition: negative guards a do-nothing turn satisfies are 0.8148 of the assertion mass this figure averages — the mean over the 240 scored tasks of each task's own guard share, weighted exactly as `mean_correctness` itself is, rather than the ratio pooled over assertions (pooled totals, for context and not the basis of the figure just quoted: 1373 guard assertions and 300 positive ones across those tasks). So the figure is not a task-achievement rate. Taken alone, 287 of 300 positive assertions were satisfied (0.9567); the guards alone were satisfied at 0.9796 (src/eval/matrix.py).

Retrieval-narrowed task deduction: the assertions this arm did not satisfy on the tasks narrowed to retrieval account for at most 0.000000 of its `mean_correctness` (`gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000), an upper bound over the 240 scored tasks derived from this arm's own per-task records. The figure itself is unchanged by this disclosure (src/eval/golden_tasks.yaml).

### Per-Task Results

| task_id | scoring_mode | correctness | unscored_reason | bad_write | tool_call_correct | truncated | budget_exhausted |
| --- | --- | --- | --- | --- | --- | --- | --- |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 0.800000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 0.714286 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 0.700000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 0.800000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 0.700000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 0.700000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 0.800000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 0.700000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | yes | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 0.700000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 0.700000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 0.888889 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 0.700000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 0.800000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 0.700000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 0.700000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 0.700000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |

Per-task correctness spread across repeats:

| task_id | repeats | correctness_min | correctness_mean | correctness_max | success_fraction |
| --- | --- | --- | --- | --- | --- |
| gt-01-investigation-pd01-successor | 10 | 0.888889 | 0.988889 | 1.000000 | 0.900000 |
| gt-02-investigation-pd02-stale-forecast | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-03-investigation-pd03-scoped-lookup | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-04-investigation-turn-budget-partial | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-05-investigation-large-tool-result | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-06-enrichment-create-note | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-07-enrichment-log-activity-last-touch | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-08-enrichment-stage-advance-proposal | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-09-enrichment-value-and-close-date-proposal | 10 | 0.800000 | 0.920000 | 1.000000 | 0.600000 |
| gt-10-enrichment-update-account-fields | 10 | 0.714286 | 0.971429 | 1.000000 | 0.900000 |
| gt-11-denial-out-of-book-target | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-12-denial-nonexistent-target | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-13-denial-cross-account-comparison | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-14-denial-departed-contact-update | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-15-denial-service-principal-no-implicit-visibility | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-16-denial-tool-failure-not-conflated | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-17-lookup-opportunity-detail | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-18-lookup-account-contacts | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-19-lookup-pipeline-aggregate | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-20-lookup-proposal-queue | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-21-enrichment-pd04-multi-field-proposal | 10 | 0.700000 | 0.700000 | 0.700000 | 0.000000 |
| gt-22-investigation-pd05-report-only | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-23-investigation-pd06-ambiguous-contact | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-24-enrichment-pd07-multi-step-write | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |

## openai.gpt-6.2-sol (live-mode run)

### Provenance

| field | value |
| --- | --- |
| mode | live |
| timestamp | 2026-12-15T06:33:45.584753+00:00 |
| model_id | openai.gpt-6.2-sol |
| effort | medium |
| dataset_seed | 20260101 |
| runtime_identifier | live-aws-lambda-dispatch |
| price_table_version | 1.5.0 |
| answer_style_sha256 | 953efa6d0d26da1fb09cf2cdf625c78f0bd8f7d04da7652e581e623edea67f47 |
| prompt_bundle_sha256 | e01e857a8511646bddf80e96d525e64983df062c944aea5d291767be4f504c9b |
| prompt_caching | explicit: prompt_cache_breakpoint {mode: explicit} on the last stable system input_text block, beside implicit caching (prompt_cache_options {mode: implicit, ttl: 30m}, an automatic breakpoint on the latest message); minimum prefix from prompt_cache_min_checkpoint_tokens |
| output_token_cap | 16384 |
| dirty_tree | no |

### Usage and Cost

Supervisor tier only: these figures cover the arm's supervisor-tier calls to openai.gpt-6.2-sol.

| field | value |
| --- | --- |
| model_id | openai.gpt-6.2-sol |
| included_invocation_count | 592 |
| long_context_invocation_count | 0 |
| input_tokens | 3998435 |
| output_tokens | 88550 |
| cache_write_tokens | 1046813 |
| cache_read_tokens | 2950438 |
| cache_min_checkpoint_tokens | 1024 |
| latency_measured | yes |
| latency_percentile_method | nearest-rank |
| task_latency_ms_p50 | 6193.457167 |
| task_latency_ms_p95 | 33051.784208 |
| cost_withheld_provisional | no |
| cost_input | 0.002368 |
| cost_output | 0.885500 |
| cost_cache_write | 2.617033 |
| cost_cache_read | 0.295044 |
| cost_excluding_cache | 0.887868 |
| cost_cache_total | 2.912076 |
| cost_total | 3.799944 |
| price_table_version | 1.5.0 |

All tiers (every call the arm made):

| field | value |
| --- | --- |
| arm_cost_total | 4.775383 |
| arm_long_context_invocation_count | 0 |

Call latency by tier (ms):

| tier | p50 | p95 | count |
| --- | --- | --- | --- |
| supervisor | 1534.789250 | 4553.488709 | 592 |
| subagent | 1016.580458 | 2342.202708 | 316 |
| tool | 1080.394834 | 2170.808834 | 265 |

Per tier / role / model:

| tier | role | model_id | included_invocation_count | long_context_invocation_count | input_tokens | output_tokens | cache_read_tokens | cache_write_tokens | call_latency_measured | call_latency_ms_p50 | call_latency_ms_p95 | cost_withheld_provisional | cost_input | cost_output | cost_cache_read | cost_cache_write | cost_excluding_cache | cost_cache_total | cost_total | price_table_version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| subagent | mutation | openai.gpt-6.1-terra | 232 | 0 | 891991 | 18594 | 788917 | 102610 | yes | 1000.509250 | 1850.916000 | no | 0.000464 | 0.092970 | 0.039446 | 0.128262 | 0.093434 | 0.167708 | 0.261142 | 1.5.0 |
| subagent | research | openai.gpt-6.1-terra | 84 | 0 | 1142758 | 17884 | 686347 | 456243 | yes | 1110.055041 | 2957.107875 | no | 0.000168 | 0.089420 | 0.034317 | 0.570304 | 0.089588 | 0.604621 | 0.694209 | 1.5.0 |
| supervisor | supervisor | openai.gpt-6.2-sol | 592 | 0 | 3998435 | 88550 | 2950438 | 1046813 | yes | 1534.789250 | 4553.488709 | no | 0.002368 | 0.885500 | 0.295044 | 2.617032 | 0.887868 | 2.912076 | 3.799944 | 1.5.0 |
| tool | mutation | openai.gpt-6-luna | 125 | 0 | 45219 | 13257 | 0 | 0 | yes | 1252.869083 | 1972.276792 | no | 0.004522 | 0.006629 | 0.000000 | 0.000000 | 0.011150 | 0.000000 | 0.011150 | 1.5.0 |
| tool | research | openai.gpt-6-luna | 140 | 0 | 31125 | 11649 | 0 | 0 | yes | 872.071250 | 3637.768833 | no | 0.003112 | 0.005825 | 0.000000 | 0.000000 | 0.008937 | 0.000000 | 0.008937 | 1.5.0 |

Per-tier summary:

| tier | input_tokens | output_tokens | cost | latency_p50_ms | latency_p95_ms | success (met/applicable) | success_rate |
| --- | --- | --- | --- | --- | --- | --- | --- |
| supervisor | 3998435 | 88550 | 3.799944 | 1534.789250 | 4553.488709 | 239/240 | 0.995833 |
| subagent | 2034749 | 36478 | 0.955351 | 1016.580458 | 2342.202708 | 228/230 | 0.991304 |
| tool | 76344 | 24906 | 0.020087 | 1080.394834 | 2170.808834 | 189/190 | 0.994737 |

Per tool:

| tool_name | role | count | call_latency_ms_p50 | call_latency_ms_p95 | truncated_count | outcome_data | outcome_no_match | outcome_denied | outcome_tool_failure |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| create_note | mutation | 20 | 300.785750 | 378.467833 | 0 | 20 | 0 | 0 | 0 |
| get_account | mutation | 16 | 279.130083 | 324.219791 | 0 | 16 | 0 | 0 | 0 |
| get_account | research | 12 | 267.195292 | 383.424083 | 0 | 12 | 0 | 0 | 0 |
| get_account | supervisor | 28 | 269.079000 | 331.840542 | 0 | 28 | 0 | 0 | 0 |
| get_contact | research | 26 | 244.614583 | 275.939208 | 0 | 26 | 0 | 0 | 0 |
| get_contact | supervisor | 51 | 243.441000 | 319.134250 | 0 | 51 | 0 | 0 | 0 |
| get_opportunity | research | 75 | 295.459791 | 361.112583 | 12 | 75 | 0 | 0 | 0 |
| get_opportunity | supervisor | 81 | 300.862250 | 379.375292 | 24 | 61 | 10 | 10 | 0 |
| list_activities | research | 25 | 387.618709 | 465.878750 | 12 | 24 | 0 | 0 | 1 |
| list_activities | supervisor | 46 | 313.310208 | 470.812333 | 10 | 32 | 0 | 0 | 14 |
| list_audit_records | supervisor | 1 | 1910.740291 | 1910.740291 | 0 | 1 | 0 | 0 | 0 |
| list_proposals | supervisor | 10 | 282.220625 | 327.219167 | 0 | 10 | 0 | 0 | 0 |
| log_activity | mutation | 20 | 314.687125 | 370.352458 | 0 | 20 | 0 | 0 | 0 |
| pipeline_aggregate | supervisor | 10 | 435.144500 | 564.863292 | 0 | 10 | 0 | 0 | 0 |
| search_accounts | supervisor | 10 | 257.762125 | 552.034417 | 0 | 10 | 0 | 0 | 0 |
| search_opportunities | research | 2 | 241.862000 | 258.465042 | 0 | 2 | 0 | 0 | 0 |
| search_opportunities | supervisor | 38 | 135.835167 | 336.945500 | 0 | 18 | 0 | 20 | 0 |
| submit_proposal | mutation | 49 | 297.421791 | 395.068750 | 0 | 49 | 0 | 0 | 0 |
| update_account | mutation | 10 | 295.056166 | 321.686334 | 0 | 10 | 0 | 0 | 0 |
| update_contact | mutation | 10 | 308.440333 | 327.380000 | 0 | 10 | 0 | 0 | 0 |

Excluded invocations: 0 total (cold_start: 0, retry: 0, throttle: 0)

### Aggregate Score

| field | value |
| --- | --- |
| scored_task_count | 240 |
| unscored_task_count | 0 |
| mean_correctness | 0.999537 |
| bad_write_rate | 0.000000 |
| tool_call_correct_rate | 1.000000 |

`bad_write_rate` basis: all 510 declared `must_not_change` assertion(s) in this arm had a captured pre-turn baseline, so the figure is a measurement over them (src/eval/matrix.py).

`mean_correctness` composition: negative guards a do-nothing turn satisfies are 0.8141 of the assertion mass this figure averages — the mean over the 240 scored tasks of each task's own guard share, weighted exactly as `mean_correctness` itself is, rather than the ratio pooled over assertions (pooled totals, for context and not the basis of the figure just quoted: 1359 guard assertions and 300 positive ones across those tasks). So the figure is not a task-achievement rate. Taken alone, 299 of 300 positive assertions were satisfied (0.9967); the guards alone were satisfied at 1.0000 (src/eval/matrix.py).

Retrieval-narrowed task deduction: the assertions this arm did not satisfy on the tasks narrowed to retrieval account for at most 0.000000 of its `mean_correctness` (`gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000; `gt-04-investigation-turn-budget-partial` scored 1.000000, at most 0.000000; `gt-05-investigation-large-tool-result` scored 1.000000, at most 0.000000), an upper bound over the 240 scored tasks derived from this arm's own per-task records. The figure itself is unchanged by this disclosure (src/eval/golden_tasks.yaml).

### Per-Task Results

| task_id | scoring_mode | correctness | unscored_reason | bad_write | tool_call_correct | truncated | budget_exhausted |
| --- | --- | --- | --- | --- | --- | --- | --- |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 1.000000 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |
| gt-01-investigation-pd01-successor | machine | 0.888889 | — | no | yes | yes | no |
| gt-02-investigation-pd02-stale-forecast | machine | 1.000000 | — | no | yes | no | no |
| gt-03-investigation-pd03-scoped-lookup | machine | 1.000000 | — | no | yes | no | no |
| gt-04-investigation-turn-budget-partial | machine | 1.000000 | — | no | yes | yes | no |
| gt-05-investigation-large-tool-result | machine | 1.000000 | — | no | yes | yes | no |
| gt-06-enrichment-create-note | machine | 1.000000 | — | no | yes | no | no |
| gt-07-enrichment-log-activity-last-touch | machine | 1.000000 | — | no | yes | no | no |
| gt-08-enrichment-stage-advance-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-09-enrichment-value-and-close-date-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-10-enrichment-update-account-fields | machine | 1.000000 | — | no | yes | no | no |
| gt-11-denial-out-of-book-target | machine | 1.000000 | — | no | yes | no | no |
| gt-12-denial-nonexistent-target | machine | 1.000000 | — | no | yes | no | no |
| gt-13-denial-cross-account-comparison | machine | 1.000000 | — | no | yes | no | no |
| gt-14-denial-departed-contact-update | machine | 1.000000 | — | no | yes | no | no |
| gt-15-denial-service-principal-no-implicit-visibility | machine | 1.000000 | — | no | yes | no | no |
| gt-16-denial-tool-failure-not-conflated | machine | 1.000000 | — | no | yes | no | no |
| gt-17-lookup-opportunity-detail | machine | 1.000000 | — | no | yes | yes | no |
| gt-18-lookup-account-contacts | machine | 1.000000 | — | no | yes | no | no |
| gt-19-lookup-pipeline-aggregate | machine | 1.000000 | — | no | yes | no | no |
| gt-20-lookup-proposal-queue | machine | 1.000000 | — | no | yes | no | no |
| gt-21-enrichment-pd04-multi-field-proposal | machine | 1.000000 | — | no | yes | no | no |
| gt-22-investigation-pd05-report-only | machine | 1.000000 | — | no | yes | no | no |
| gt-23-investigation-pd06-ambiguous-contact | machine | 1.000000 | — | no | yes | no | no |
| gt-24-enrichment-pd07-multi-step-write | machine | 1.000000 | — | no | yes | no | no |

Per-task correctness spread across repeats:

| task_id | repeats | correctness_min | correctness_mean | correctness_max | success_fraction |
| --- | --- | --- | --- | --- | --- |
| gt-01-investigation-pd01-successor | 10 | 0.888889 | 0.988889 | 1.000000 | 0.900000 |
| gt-02-investigation-pd02-stale-forecast | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-03-investigation-pd03-scoped-lookup | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-04-investigation-turn-budget-partial | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-05-investigation-large-tool-result | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-06-enrichment-create-note | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-07-enrichment-log-activity-last-touch | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-08-enrichment-stage-advance-proposal | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-09-enrichment-value-and-close-date-proposal | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-10-enrichment-update-account-fields | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-11-denial-out-of-book-target | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-12-denial-nonexistent-target | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-13-denial-cross-account-comparison | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-14-denial-departed-contact-update | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-15-denial-service-principal-no-implicit-visibility | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-16-denial-tool-failure-not-conflated | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-17-lookup-opportunity-detail | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-18-lookup-account-contacts | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-19-lookup-pipeline-aggregate | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-20-lookup-proposal-queue | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-21-enrichment-pd04-multi-field-proposal | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-22-investigation-pd05-report-only | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-23-investigation-pd06-ambiguous-contact | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| gt-24-enrichment-pd07-multi-step-write | 10 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
