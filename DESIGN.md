# hovij design notes

These design notes explain why hovij keeps its explain sort report sorted, small and free of runtime dependencies.

Goals: explain sort for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- NULL comparisons need IS NULL, not =, so the parser treats that case explicitly.
