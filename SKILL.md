---
name: learning-objective-auditor
description: >
  Review learning objectives for observable verbs, appropriate scope, learner relevance,
  success criteria, and assessmentability.
  Triggers: learning objectives, objective audit, Bloom verbs, 学习目标检查, 教学目标审查.
---

# Learning Objective Auditor

## Options

| Option | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `level` | lesson · course · workplace | `lesson` |
| `strictness` | coach · audit | `coach` |

## What this skill does

- Detects vague or unobservable verbs.
- Checks whether one objective contains too many performances.
- Rewrites objectives with conditions and success criteria.
- Suggests an aligned evidence type without inventing standards.

## Install

```bash
npx skills add <github-user>/<repo> --skill learning-objective-auditor
```

## Options

| Option | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `level` | lesson · course · workplace | `lesson` |

## When to use

Use before writing activities or assessments. Do not treat a polished objective as proof that
the lesson is effective, and do not claim Bloom or standards alignment without context.

## Example

See [samples/demo.md](./samples/demo.md).

```yaml
lang: en
```

## License

MIT. See [LICENSE](./LICENSE).
