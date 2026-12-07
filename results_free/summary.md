# Kết quả bước 3 · đường tự do

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-custom-zero | custom | zero | 0.00 | 0.00 | — | 601 | — | live |
| base-custom-few | custom | few | 1.00 | 1.00 | — | 3033 | 3043 | live |
| base-sql-few | sql | few | 0.28 | 0.17 | 0.68 | 471 | 1816 | live |
| adapted-custom-zero | custom | zero | 0.40 | 0.20 | — | 601 | 1528 | live |
| adapted-sql-few | sql | few | 0.24 | 0.10 | 0.62 | 471 | 2060 | live |

```json
{
 "track": "free",
 "trained_contract": "custom",
 "bench": "data/custom/dev.jsonl",
 "data": "data/custom/train.jsonl",
 "model": "Qwen/Qwen3-0.6B",
 "best_base_prompt": "few",
 "k": 3,
 "n_items": 5,
 "shots": 4,
 "pass_k": {
  "base_best": 1.0,
  "adapted": 0.2
 },
 "mean_score": {
  "base_best": 1.0,
  "adapted": 0.4
 },
 "tokens_per_solved": {
  "base_best": 3043,
  "adapted": 1528
 },
 "regression": {
  "contract": "sql",
  "base": 0.1667,
  "adapted": 0.1,
  "delta": -0.0667
 },
 "overlap": {
  "items": 5,
  "exact": 0,
  "near": 0,
  "same_group": 0,
  "examples": []
 }
}
```
