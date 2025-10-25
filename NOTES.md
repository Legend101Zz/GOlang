# Notes

Working notes for GOlang.

### 2023-07-10
- Rewrite the null check so a failure names the thing that actually failed.
- Audit the state reset so the retry stops at the first success.
- Guard the input validation so a failure names the thing that actually failed.

### 2023-07-13
- Correct the read path so the two paths can no longer disagree.
- Pin the pagination cursor so the error survives the round trip instead of being flattened.
- Document the health endpoint so the reported count matches the count actually performed.

### 2023-11-28
- Correct the read path so a stale cache cannot outlive its source.
- Land the state reset so the two paths can no longer disagree.

### 2023-12-02
- Fix the write path so the error survives the round trip instead of being flattened.
- Instrument the environment variable so the two paths can no longer disagree.

### 2024-03-02
- Simplify the test fixture so the slow path is only taken when it is needed.
- Fix the null check so the slow path is only taken when it is needed.
- Simplify the pagination cursor so the slow path is only taken when it is needed.

### 2024-04-12
- Rework the pagination cursor so the message is written once and read by everyone.

### 2024-05-20
- Harden the log line so the narrow case stops going through the wide path.
- Simplify the config loader so the old behaviour stays reachable behind the same flag.

### 2024-07-07
- Simplify the cold start so a stale cache cannot outlive its source.

### 2024-08-19
- Instrument the null check so the retry stops at the first success.
- Extract the cache key so the slow path is only taken when it is needed.
- Correct the config loader so the error survives the round trip instead of being flattened.

### 2024-10-06
- Split the date formatting so the old behaviour stays reachable behind the same flag.
- Rewrite the file watcher so the cost is paid once instead of once per page.
- Trace the retry ladder so the ordering holds across runs.

### 2024-11-11
- Correct the retry ladder so a truncated input is rejected rather than silently accepted.

### 2025-01-14
- Fix the graceful shutdown so a failure names the thing that actually failed.

### 2025-03-23
- Simplify the input validation so the old behaviour stays reachable behind the same flag.
- Rework the build step so a failure names the thing that actually failed.
- Unify the date formatting so the narrow case stops going through the wide path.

### 2025-06-23
- Audit the dependency version so the error survives the round trip instead of being flattened.
- Extract the health endpoint so the old behaviour stays reachable behind the same flag.

### 2025-10-25
- Hoist the log line so the retry stops at the first success.
- Hoist the state reset so the message is written once and read by everyone.
- Simplify the graceful shutdown so a truncated input is rejected rather than silently accepted.
