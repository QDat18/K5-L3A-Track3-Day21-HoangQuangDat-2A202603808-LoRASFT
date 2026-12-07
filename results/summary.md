# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.09 | 0.08 | 1.00 | 945 | 18230 | live |
| base-tool-few | tool | few | 0.30 | 0.27 | 1.00 | 1919 | 13172 | live |
| base-sql-few | sql | few | 0.29 | 0.17 | 0.69 | 471 | 1746 | live |
| adapted-tool-zero | tool | zero | 0.99 | 0.97 | 1.00 | 1055 | 3426 | live |
| adapted-sql-few | sql | few | 0.41 | 0.35 | 0.99 | 471 | 1239 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.9667
 },
 "tokens_per_solved": {
  "base_best": 13172,
  "adapted": 3426
 },
 "regression": {
  "contract": "sql",
  "base": 0.1667,
  "adapted": 0.35,
  "delta": 0.1833
 }
}
```
