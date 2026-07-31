# Learning Objective Auditor

## What this skill does

- Finds vague, overloaded, or unobservable learning objectives.
- Rewrites objectives with conditions and success criteria.
- Suggests evidence types that can demonstrate the target performance.
- Keeps standards or taxonomy claims separate from the actual supplied context.

中文：[完整中文说明](./README.zh.md)

## Install

```bash
npx skills add <github-user>/<repo> --skill learning-objective-auditor
```

## Options

| Name | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `level` | lesson · course · workplace | `lesson` |
| `strictness` | coach · audit | `coach` |

## Limits

A polished objective does not prove effective teaching. Do not claim standards or Bloom
alignment without supplied context.

## Demo

See [samples/demo.md](./samples/demo.md).

## License

MIT. See [LICENSE](./LICENSE).
