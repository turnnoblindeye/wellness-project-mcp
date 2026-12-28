# Wellness Project tool reference

The [hosted MCP endpoint](https://wellnessproject.ai/api/mcp) advertises **16 grouped tools**. This reference covers the general endpoint. A client-specific integration such as the ChatGPT plugin can expose a different set.

Each row gives the argument that selects what the tool does. Send one value per call, along with the fields for that choice. For example, `get_training` accepts `{"view":"workouts"}` for recent sessions. Use `{"view":"runs"}` for runs.

See [catalog/tools.json](./catalog/tools.json) for the exact input and output schemas, annotations and descriptions. A parameter description such as `[view=guide; REQUIRED]` means the field is required when you choose `guide`. Omit fields that belong to other choices.

## Read and analyze

| Tool | Access | Purpose | Argument | Accepted values |
|---|---|---|---|---|
| `get_health_metrics` | read | Read one dataset, such as sleep stages, daily vitals or lab results. | `dataset` | `wearable_daily`, `sleep`, `body_metrics`, `glucose`, `blood_pressure`, `wellbeing`, `cycle`, `injuries`, `lab_results`, `lab_marker_catalog`, `supplements` |
| `get_training` | read | Find sessions, exercise history, run totals, rest days or recovery records. | `view` | `workouts`, `workout_detail`, `exercise_history`, `exercise_catalog`, `runs`, `rest_days`, `metric_fields`, `locations`, `recovery_sessions`, `recovery_strategies` |
| `get_nutrition` | read | Look up meals, recipes, drinks or nutrient totals and trends. | `view` | `meals`, `saved_recipe`, `caffeine`, `hydration`, `nutrient_summary`, `nutrient_history`, `nutrient_contributors` |
| `get_goals_and_context` | read | Read goals or the personal context saved in the account. | `view` | `goals`, `personal_context` |
| `show_chart` | read | Display a chart or detail card. [See examples](#charts-and-cards). | `chart` | `training_trend`, `fit_score`, `macros`, `sleep_trend`, `steps`, `body_weight`, `recovery_hr_hrv`, `running`, `exercise_progression`, `workout_card`, `health_overview`, `sleep_night`, `body_composition`, `meal_diary`, `wellbeing` |
| `deep_analysis` | read | Discover tables or run a read-only SQL query over the user’s history. | `mode` | `discover`, `query` |
| `ask_coach` | read | Ask a Wellness Project AI coach for guidance. Supply a question and choose a coach, or use `auto`. | `coach` | `auto`, `coach`, `physio`, `nutritionist`, `longevity`, `biohacker`, `bodybuilder`, `runner`, `protocol` |
| `get_app_guide` | read | Look up a guide topic or search the public blog. | `view` | `guide`, `blog` |

## Log, edit and delete

| Tool | Access | Purpose | Argument | Accepted values |
|---|---|---|---|---|
| `save_meal` | write | Log or correct food and drinks, mark an empty day or edit a recipe. | `action` | `log`, `update`, `fix_caffeine`, `fix_hydration`, `mark_empty_day`, `update_recipe` |
| `save_workout` | write | Log a workout, save a routine, plan a run or edit a session. | `action` | `log`, `log_run`, `update` |
| `save_health_data` | write | Record measurements, sleep, labs, injuries, wellbeing or cycle data. | `action` | `log_body_metrics`, `log_vitals`, `log_sleep`, `log_labs`, `update_lab`, `log_injury`, `update_injury`, `log_wellbeing`, `update_wellbeing`, `log_cycle`, `update_cycle` |
| `save_recovery` | write | Mark a rest, sick or travel day, or manage recovery sessions and strategies. | `action` | `mark_day`, `log_session`, `update_session`, `add_strategy`, `update_strategy`, `end_strategy` |
| `manage_supplement` | write | Manage a supplement or medication and log doses. | `action` | `add`, `update`, `end`, `log` |
| `save_goal` | write | Create or revise goals and set nutrient targets. | `action` | `create`, `edit`, `complete`, `pause`, `reopen`, `set_nutrient_target` |
| `manage_profile` | write | Add or edit personal context and training locations. | `action` | `add_context`, `update_context`, `create_location`, `update_location` |
| `delete_record` | write | Permanently remove a record. Confirm the exact target before calling. | `type` | `meal`, `workout`, `saved_workout`, `run`, `lab_result`, `injury`, `wellbeing`, `recovery_session`, `cycle`, `day_context`, `caffeine`, `hydration`, `body_metrics`, `supplement`, `recovery_strategy`, `goal`, `nutrient_target` |

## Charts and cards

Call `show_chart` with a `chart` value from the table above. Trend views accept a `range` of `7d`, `30d`, `90d` or `1y`. For a single workout, night or day of meals, use `date` in `YYYY-MM-DD` format. A successful result includes a text summary. Clients can show that summary even if they cannot display the interactive card.

### Rendering an interactive chart

1. Check `show_chart.inputSchema.properties.chart.enum` on the connected server. It lists the available views for that client.
2. For MCP Apps, read the URI in the tool’s `_meta.ui.resourceUri` with `resources/read`. The self-contained `text/html;profile=mcp-app` page embeds the JavaScript, styles and SVG artwork. A Skybridge host can use `openai/outputTemplate` when offered. That version loads a same-origin script.
3. Pass the structured tool result to the template. The data selects the view. A range change calls `show_chart` again with the new range.

A single template supports many views. Public resource discovery exposes only the inline page and contains no user records. Reading data requires authorization. Older template URIs can still resolve for clients with cached lists. New code should use the current tool metadata.

### Chart examples

| Request | Arguments |
|---|---|
| Weekly training volume | `{"chart":"training_trend","range":"7d"}` |
| Resting heart rate and HRV | `{"chart":"recovery_hr_hrv","range":"30d"}` |
| One night's sleep | `{"chart":"sleep_night","date":"2026-12-01"}` |
| Today's meals | `{"chart":"meal_diary"}` |

## Updating a client

Refresh `tools/list` and `resources/list` after reconnecting. Cache templates by the full URI, including its version. Replace calls that used one name per operation with the grouped name and its selector. For instance, request `get_health_metrics` with `{"dataset":"sleep"}` to read sleep records, or `show_chart` with `{"chart":"sleep_trend"}` to plot them.

On a connection that offers `get_app_guide`, a guide request verifies authorization without opening health records.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "get_app_guide",
    "arguments": {"view": "guide", "topic": "wearables"}
  }
}
```

The [local inspection adapter](./GLAMA_RELEASE.md) serves the catalog only. Use the [hosted connection](./README.md#connect-your-account) for tool calls.
