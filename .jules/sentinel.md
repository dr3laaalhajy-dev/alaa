## 2024-05-17 - [Bandit GitHub Action Setup]
**Vulnerability:** Lack of automated Python security scanning in CI/CD pipeline.
**Learning:** Found an issue where using Bandit with `-f custom` requires a `--msg-template` argument to avoid a failing pipeline.
**Prevention:** Always verify custom command line arguments for tools before relying on them in workflows or use defaults if unsure.
