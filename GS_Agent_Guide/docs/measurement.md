# Measuring optimization

## 19. TOKEN AND COST PERFORMANCE MONITORING

Measure optimization effectiveness using actual available metrics.

Track:

- Input tokens.
- Output tokens.
- Cached input tokens.
- Uncached input tokens.
- Cache hit rate.
- RTK compression effectiveness.
- Headroom compression effectiveness.
- API request count.
- Estimated or actual API cost.
- Execution duration.
- Test and task success rate.
- Context recovery events.
- Compression-related diagnostic failures.

Where practical, establish a baseline and compare:

| Configuration | Purpose |
|---|---|
| Baseline | No optional compression |
| RTK only | Terminal optimization |
| Headroom only | API context optimization |
| RTK + Headroom | Combined compression |
| Full workflow | Complete engineering workflow |

Use equivalent representative tasks for comparisons.

Account for differences in model, provider, caching, workload, and output length.

Do not add individual compression percentages together to estimate total savings.

Do not fabricate benchmark results when telemetry is unavailable.

Optimize for total cost per successfully completed task, not simply the lowest token count.

Use synthetic, non-sensitive inputs. Keep the beacon off and learning and memory disabled. Record the model, versions, cache state and number of trials. Report missing metrics as `NOT MEASURED`. Reject any configuration that loses required evidence or changes the outcome.
