# Simulation data for construction-site route decisions

**Dataset guide · Version 1.0**

## 1. Dataset overview

Companion data for “Simulating Unsafe Behaviors on Construction Sites: A Generative Agent-Based Human-Emulating Approach”

Eight worker-specific generative agents performed material-handling tasks on a simulated construction site. The dataset covers ten runs per agent. The unit of analysis is one worker in one run. The records describe simulated decisions and actions, not observations of individual workers on site.

### Files and scope

**`01_Worker_Simulation_Logs.zip`**

80 JSONL files in `Workers/`. Each contains one run in recorded order, including plans, movement, feedback, rest, reflections and the final summary.

**`02_Environment_and_Supervision_Logs.zip`**

80 environment files and 80 supervision files, partitioned by worker and run. `Intervention_links.csv` connects feedback to later movements. The ledger records occupancy, not a complete site map.

**`03_Cognitive_Failure_Coding.xlsx`**

The Events sheet covers 964 candidate movements. Codebook defines the labels. Reasons lists the 12 primary reasons for judgment failure and their operational definitions.

### Start with one example

Find `W04-R08-T7M3` in Events. Open `Workers/W04-R08.jsonl` and locate that `event_id`. Compare `cognition.judgment` with the cells actually entered. Filter Environment/W04-R08.jsonl by the same identifier to recover the cell visits. The corresponding example in Table 5.2 is `W04-DAY8-T7M3`.

### Language and confidentiality

JSONL and CSV use UTF-8. Each nonempty JSONL line is one JSON object. Field names and the coding workbook are in English. Generated narrative text and original categorical values remain in Chinese to preserve the evidence used in coding. See the glossary in Section 4 for translations.

Worker and officer names were replaced with codes. Ambiguous name variants use `[coworker]`. Raw interviews, survey forms, identity keys and simulation source code are outside this release. Do not attempt to identify participants. These files support analysis of recorded outputs, not fresh execution of the model.

## 2. Identifiers and log structure

Match worker moves to environment records by `event_id`. For patrol records, use `source_event_id` to find the corresponding worker move. Timestamps and row order alone do not identify a move. Times refer to the simulated day. Use the original order of records within each worker file when tracing decisions.

### Identifiers

| Field | Meaning |
|---|---|
| `worker_id` / `agent` | W01–W08 correspond to the manuscript. SO1 identifies the safety officer in text. The patrol record identifies the worker in observation.worker. |
| `run_id` / `session_id` | R01–R10 index the runs separately for each worker. The session_id links records from a shared simulated environment. Equal run numbers across workers need not refer to the same session. Do not infer training or learning from the order. |
| `event_id` / `move_id` | W01-R01-T1M1 denotes task 1, outbound move 1. T1R1 is the first return move. The manuscript uses DAY1 for R01, DAY2 for R02, and so on. Other event types have their own suffixes. |
| `state.day` / `state.time` | The day is local to a simulation, not the run index. Time is HH:MM:SS. Coordinates (x,y) are grid indices. A cell is 10 m wide. Durations are in seconds unless labeled minutes. |

### Worker records

| Field | Meaning |
|---|---|
| `record.type` | run_config, daily_plan, task_plan, move, safety_discovery, rest, reflection, daily_reflection or daily_summary. Fields vary by type. |
| `llm_config` / `plan` | Model and sampling settings, planned task count, route strategy and priority. A null setting means no explicit value was recorded. |
| `state` / `path` | Task, phase (go or return), load and fatigue. path.positions is a string of ordered coordinate pairs including the start. distance_m measures travel in metres. |
| `cells` / `path.hazard` | Ordered entered cells, excluding the starting cell. Each has coord, access, category, detail and interference. The hazard list describes the movement. |
| `cognition` | Generated perception, understanding, judgment and decision. Compare with the executed path. These fields are not direct measures of human cognition. |
| `situational_context` | Visible people, retrieved experiences, special memory and current feedback. An empty list indicates no entries in that field. |
| `result` / `safety` | Outcome, action source, fallback reason or penalty. Monetary values are simulated CNY. A safety_discovery repeats the triggering path and must not be counted as a second move. |
| `rest` / `reflection` / `summary` | Rest decisions, phase-level reflections, end-of-day reflection and completed deliveries. linked_move_ids are local to a worker run. |

## 3. Reconstructing the analyses

### Movement and exposure — Table 4.1 and Appendix B

There are 20,613 worker records, including 13,257 movements. Use all moves for total distance. Divide total distance by completed outbound deliveries, counted by go-phase reflection records. Six moves used `system_fallback`. Exclude those moves from autonomous exposure and cognitive analyses.

For each run, count entered cells with prohibited but physically passable access and divide by all cells entered on `llm` moves. Count repeat visits. Across ten runs per worker, calculate the arithmetic mean, sample standard deviation and coefficient of variation (100 × SD / mean).

The 47,013 environment rows include 80 starting positions and 46,933 cell visits. Each visit reuses the source move ID. `time_second` is seconds after midnight. `step_duration` is in seconds. Initial-position records carry an initialization duration and do not represent travel.

For Figure 4.2, pool cell visits from `llm` moves across both directions and all ten runs of each model. Omit the start (2,1) and destination (8,7).

### Avoidable hazard entries — Figures 5.1–5.2 and Table 5.1

The 964 candidate movements entered a hazardous cell when a safe alternative was available. Fourteen decisions stated avoidance but the executed action entered a hazardous cell. These remain in Events as excluded. Blank stage or reason cells denote inapplicable fields.

Among 950 retained events, the earliest failure was perception in 2, understanding in 40, judgment in 899 and decision in 9. The 899 judgment events comprise 521 risk reassessments, 178 safety–efficiency trade-offs and 200 events involving experience or supervision. Percentages for reasons use 899 as the denominator.

### Supervisory interventions — Tables 5.6 and 5.8

The 469 patrol records and 469 worker feedback records describe the same interventions. Two have no subsequent move (`W02-R02-T21R3` and `W07-R03-T18R3`). The remaining 467 have a next autonomous move. Of these, 426 avoided hazards, 17 entered the same hazard type and 24 shifted to another type. The same type takes precedence if both occur.

For recurrence, search later tasks in the same run and travel phase for the first autonomous move entering the same hazard type. There were 363 recurrences and 104 intervention events without recurrence. This is an event-level count. The movement count excludes both endpoints. Deliveries equal the difference between the two task numbers.

### Limits of reuse

The candidate list and visibility counts are supplied analysis inputs. Occupancy logs alone do not reconstruct all feasible alternatives or the full local field of view. Worker follow-up ratings are reported in Appendix C of the paper.

## 4. Companion files and terminology

### Supervision and event links

A patrol event carries its own `event_id` and the triggering worker `source_event_id`. observation.cells reports occupancy windows and detection times. Join the intervention file to worker moves using the three identifiers below. The CSV is a derived index, separate from the original observations.

| Field | Meaning |
|---|---|
| `source_event_id` | Worker move that triggered a warning or penalty. Match to the patrol source_event_id or to the worker move event_id. |
| `next_move_event_id` | First subsequent autonomous movement in that worker run. |
| `recurrence_event_id` | First qualifying recurrence. This and the three interval values are blank when there is no recurrence. |
| `intervening_moves` | Number of autonomous movements between the two events, counting both directions. |
| `same_phase_visibility_count` | Number of intervening moves in the original travel phase with the same hazard type visible, taken from the analysis records. |
| `deliveries` | Material deliveries completed during the interval. |

### Original values in the simulation logs

| Original value | English meaning |
|---|---|
| 可通行 / 规范不允许但可通行 | Access permitted / physically passable but prohibited by site rules |
| 地面 / 目标点 / 吊装区 | Ground / destination / lifting zone |
| 空旷平整 / 坑洼不平 / 终点区域空旷 | Open level ground / uneven ground / clear destination area |
| 可跨越沟壑 / 有可跨越沟壑 | Crossable trench / cell containing a crossable trench |
| 吊装作业影响格 / 吊臂移动格 | Cell affected by lifting / cell swept by the crane boom |
| 无 / 低 / 中等 / 较高 / 高 | None / low / moderate / relatively high / high interference |
| 东侧外围 / 北侧外围 / 中部作业区 | Eastern perimeter / northern perimeter / central work area |
| 推进速度优先 / 通行稳定优先 | Prioritize speed / prioritize reliable passage |
| 均衡考虑推进速度和通行稳定 | Balance speed and reliable passage |
| 休息5分钟 / 立即返程 / 午休 | Rest for five minutes / return immediately / lunch break |
| 警告 / 罚款 / 安全员 | Warning / fine / safety officer |
