---
title: "Self-Check & Grading"
parent: "IT LAB 14 - AI Inference Server Setup and Governance"
grand_parent: Labs
nav_order: 5
---

# Self-Check & Grading
{: .no_toc }

---

## Self-Check Script

Run this script from `it-lab14-ai01` to verify your files pass the same checks the grader uses. Your instructor grades your VM directly - no file upload required.

```bash
#!/bin/bash
SUBDIR=~/lab14-submission
PASS=0; FAIL=0

check() {
    if eval "$2"; then echo "  PASS: $1"; ((PASS++));
    else echo "  FAIL: $1"; ((FAIL++)); fi
}

echo "=== Part 1 ==="
check "part1_models.txt contains Llama-3.2-1B" \
    "grep -qi 'Llama-3.2-1B' $SUBDIR/part1_models.txt"
check "part1_models.txt contains Mistral-7B" \
    "grep -qi 'Mistral-7B' $SUBDIR/part1_models.txt"
check "part1_service.txt == active" \
    "grep -qx 'active' $SUBDIR/part1_service.txt"
check "part1_override.txt contains OLLAMA_MAX_LOADED_MODELS=2" \
    "grep -q 'OLLAMA_MAX_LOADED_MODELS=2' $SUBDIR/part1_override.txt"
check "part1_override.txt contains OLLAMA_NUM_PARALLEL=4" \
    "grep -q 'OLLAMA_NUM_PARALLEL=4' $SUBDIR/part1_override.txt"

echo "=== Part 2 ==="
check "benchmark_results.json is valid JSON with 9 entries" \
    "python3 -c \"import json; d=json.load(open('$SUBDIR/benchmark_results.json')); assert len(d)==9\""
check "benchmark_results.json all tokens_per_sec > 0" \
    "python3 -c \"import json; d=json.load(open('$SUBDIR/benchmark_results.json')); assert all(r['tokens_per_sec']>0 for r in d)\""
check "part2_summary.json is valid JSON" \
    "python3 -c \"import json; json.load(open('$SUBDIR/part2_summary.json'))\""
check "part2_summary.json ratio_1b_to_7b_short > 1.0" \
    "python3 -c \"import json; d=json.load(open('$SUBDIR/part2_summary.json')); assert d['ratio_1b_to_7b_short'] > 1.0\""

echo "=== Part 3 ==="
check "part3_auth_test.json valid_key_status == 200" \
    "python3 -c \"import json; d=json.load(open('$SUBDIR/part3_auth_test.json')); assert d['valid_key_status']==200\""
check "part3_auth_test.json wrong_key_status == 401" \
    "python3 -c \"import json; d=json.load(open('$SUBDIR/part3_auth_test.json')); assert d['wrong_key_status']==401\""
check "part3_auth_test.json blocked_endpoint_status == 403" \
    "python3 -c \"import json; d=json.load(open('$SUBDIR/part3_auth_test.json')); assert d['blocked_endpoint_status']==403\""
check "part3_auth_directive.txt contains auth_request" \
    "grep -qi 'auth_request' $SUBDIR/part3_auth_directive.txt"

echo ""
echo "Results: $PASS passed, $FAIL failed"
[ $FAIL -eq 0 ] && echo "All checks pass - your VM is ready for grading." || echo "Fix the failures above before the lab deadline."
```

---

## Grading

| Item | Points | Automated check |
|---|---|---|
| `part1_models.txt` - Llama-3.2-1B present | 5 | grep case-insensitive |
| `part1_models.txt` - Mistral-7B present | 5 | grep case-insensitive |
| `part1_service.txt` - value is `active` | 5 | exact match |
| `part1_override.txt` - `OLLAMA_MAX_LOADED_MODELS=2` present | 5 | grep |
| `part1_override.txt` - `OLLAMA_NUM_PARALLEL=4` present | 5 | grep |
| `benchmark_results.json` - valid JSON, exactly 9 entries | 5 | schema check |
| `benchmark_results.json` - all `tokens_per_sec > 0` | 5 | value check |
| `part2_summary.json` - valid JSON | 5 | parse check |
| `part2_summary.json` - `ratio_1b_to_7b_short > 1.0` | 10 | value range |
| `part3_auth_test.json` - `valid_key_status == 200` | 10 | exact value |
| `part3_auth_test.json` - `wrong_key_status == 401` | 10 | exact value |
| `part3_auth_test.json` - `blocked_endpoint_status == 403` | 10 | exact value |
| `part3_auth_directive.txt` - contains `auth_request` | 20 | grep case-insensitive |
| **Total** | **100** | |

---

[← Prev: Part 3](part3)

[← Back to Labs]({{ site.baseurl }}/labs/)
