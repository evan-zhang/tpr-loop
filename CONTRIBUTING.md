# Contributing to TPR Loop

Thank you for your interest in contributing to TPR Loop!

## How to Contribute

### Reporting Issues

- Open an issue at [GitHub Issues](https://github.com/evan-zhang/tpr-loop/issues)
- Include: what you expected, what happened, and how to reproduce it
- For feature requests, describe the use case and why it matters

### Making Changes

1. Fork the repository
2. Create a feature branch (`git checkout -b feat/your-feature`)
3. Make your changes
4. Ensure changes follow the existing document structure and conventions
5. Submit a Pull Request

### Development Setup

```bash
git clone https://github.com/evan-zhang/tpr-loop.git
cd tpr-loop
```

No build step required — this is a documentation + script repository.

### Conventions

- `SKILL.md` is the Agent entry point — keep it loadable in a single read
- Scripts in `ralph/scripts/` must be `bash` compatible and pass `shellcheck`
- Reference docs in `ralph/references/` are loaded on demand
- Update `VERSION` and `CHANGELOG.md` for any release

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
