# Kết quả bước 3 · đường tự do

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-custom-zero | custom | zero | 0.10 | 0.03 | — | 83 | 1281 | live |
| base-custom-few | custom | few | 0.90 | 0.90 | — | 347 | 427 | live |
| base-sql-few | sql | few | 0.27 | 0.17 | 0.63 | 471 | 1891 | live |
| adapted-custom-zero | custom | zero | 0.93 | 0.93 | — | 83 | 129 | live |
| adapted-sql-few | sql | few | 0.00 | 0.00 | 0.00 | 471 | — | live |

```json
{
 "track": "free",
 "trained_contract": "custom",
 "bench": "data/custom/dev.jsonl",
 "data": "data/custom/train.jsonl",
 "model": "Qwen/Qwen3-0.6B",
 "best_base_prompt": "few",
 "k": 3,
 "n_items": 30,
 "shots": 4,
 "pass_k": {
  "base_best": 0.9,
  "adapted": 0.9333
 },
 "mean_score": {
  "base_best": 0.9,
  "adapted": 0.9333
 },
 "tokens_per_solved": {
  "base_best": 427,
  "adapted": 129
 },
 "regression": {
  "contract": "sql",
  "base": 0.1667,
  "adapted": 0.0,
  "delta": -0.1667
 },
 "overlap": {
  "items": 30,
  "exact": 0,
  "near": 0,
  "same_group": 0,
  "examples": []
 }
}
```
