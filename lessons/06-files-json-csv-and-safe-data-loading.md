# Lesson 6: Files, JSON, CSV and safe data loading

> Module 1 - Python and Backend | Unwrapping AI
> Beginner promise: no prior clue is assumed. Read slowly, type the code, break it, fix it.

## 1. A story first

A spreadsheet exported from one system has missing columns and a date written three ways. Safe loading means checking shape before trusting rows.

## 2. The idea in plain English

JSON suits nested records. CSV suits flat tables. Always open files with encoding='utf-8', validate required fields, count rejected rows, and never silently drop data. Path objects make file locations explicit.

## 3. Real-world case

A school import rejects rows without a student ID and reports them, instead of creating duplicate children or losing records quietly.

## 4. Build along

Type this yourself. Do not copy-paste the first time; typing builds memory.

```python
import json
record = {'name': 'Asha', 'score': 92}
text = json.dumps(record)
loaded = json.loads(text)
assert loaded['score'] == 92
```

Run it. Then change one value and predict the result before running again. Prediction is where learning happens.

## 5. How professionals use this

- Name things by meaning, not by type: `total_paise`, not `x2`.
- Keep the happy path readable and push validation to the boundary.
- Write one small test for the normal case and one for the failure case.
- Record what you measured. A claim without a number is only an opinion.

## 6. Common beginner mistakes

Hard-coded absolute paths; loading untrusted pickle files; ignoring malformed rows.

## 7. Mini exercise (15 minutes)

1. Recreate the build-along example from memory.
2. Add one invalid input and make the failure message clear and safe.
3. Write a three-line note: what broke, why it broke, and what fixed it.

## 8. Interview angle

**Question:** Explain this lesson to a non-technical manager in 60 seconds, then name one production risk.

**Strong answer shape:** start with the business problem, give the smallest example, state the trade-off, and end with how you would test it. Interviewers reward clarity and evidence more than memorised definitions.

## 9. Checkpoint

- [ ] I can explain the idea without reading.
- [ ] I typed and ran the code.
- [ ] I broke it once and fixed it.
- [ ] I can name one real system that needs this.

Next lesson builds on this one. Small daily progress beats one heroic weekend.

## 10. Deep dive: think like a builder

Every professional system can be read as four questions. What goes in? What rule transforms it? What comes out? What happens when the input is wrong? Write those four answers before coding. Beginners often start with syntax; builders start with the contract. The contract tells you which tests to write, which errors to return, and when the work is finished.

Use this debugging ladder when stuck: read the last line of the error first, print the smallest failing input, check types, isolate the function, then change one thing at a time. Random changes create new bugs and destroy evidence. Keep a failure notebook with date, symptom, cause, and fix. That notebook becomes interview stories and, later, product quality.

| Habit | Weak version | Strong version |
|---|---|---|
| Naming | `data2` | `pending_tasks` |
| Errors | "failed" | "title is required" |
| Testing | "it worked once" | normal, boundary, and failure cases |
| Claims | "fast" | measured time, workload, and limits |

## 11. Teach it back

Explain this lesson aloud in two minutes as if teaching a younger student. Use one story, one code example, and one warning. If you cannot teach it simply, you have found the exact gap to revise. Teaching is not the reward after learning; teaching is the method of learning.
