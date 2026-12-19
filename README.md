<div align="center">

**English** | [Español](./README.es.md)

# 🧭 Git Conventions

**Bilingual standards for branches, Conventional Commits, Gitmojis, and Pull Requests.**

[![License: MIT](https://img.shields.io/badge/License-MIT-22d3ee.svg?style=flat-square)](./LICENSE)
[![Lint Markdown](https://github.com/bdev-doctor/git-conventions/actions/workflows/lint-markdown.yml/badge.svg)](https://github.com/bdev-doctor/git-conventions/actions/workflows/lint-markdown.yml)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-a855f7.svg?style=flat-square)](./CONTRIBUTING.md)

</div>

---

## ✨ What's Inside

This guide establishes a clean, automated workflow for teams and open-source projects based on **Conventional Commits**, **Conventional Branch**, and **single-emoji Gitmojis**.

## 🌿 Branch Naming

Use **lowercase letters, numbers, and hyphens** (`kebab-case`), avoiding accents or special characters:

```text
<type>/<optional-ticket-id>-<short-description>
```

| Prefix | Purpose | Example |
| :--- | :--- | :--- |
| **`feat/`** | New features | `feat/google-login` |
| **`fix/`** | Bug fixes | `fix/email-validation-error` |
| **`hotfix/`** | Urgent production fixes | `hotfix/payment-gateway-outage` |
| **`refactor/`** | Code improvements without behavior changes | `refactor/optimize-sql-queries` |
| **`docs/`** | Documentation-only changes | `docs/update-readme` |
| **`ci/`** | CI/CD workflows and automation | `ci/lint-markdown` |
| **`chore/`** | Maintenance, dependencies, or config | `chore/update-dependencies` |

> **Main branches:** Base branches (`main`, `develop`, `staging`) do not use prefixes and should be protected against direct pushes.

## 💬 Commit Messages

Use a **single leading emoji** followed by the semantic commit format:

```text
<emoji> <type>(<optional scope>): <short description>

[optional body: explain the what and why]

[optional footer: issue references, BREAKING CHANGES, or Co-authored-by]
```

### Standard Types

| Emoji | Type | Description |
| :---: | :--- | :--- |
| ✨ | `feat` | A new feature |
| 🐛 | `fix` | A bug fix |
| 📚 | `docs` | Documentation changes |
| 🎨 | `style` | Formatting, whitespace, or structure |
| 🔨 | `refactor` | Code refactoring |
| 🐎 | `perf` | Performance improvements |
| ✅ | `test` | Adding or fixing tests |
| 📦 | `build` | Build system or package scripts |
| 👷 | `ci` | Continuous integration workflows |
| 🔧 | `chore` | Routine maintenance tasks |

### Writing Rules

* **Imperative mood:** Write descriptions as a command (*"add"*, *"fix"*, *"remove"*), not past tense.
* **Length & punctuation:** Keep the first line under **50–72 characters**, lowercase after the colon, and **no trailing period**.
* **Breaking changes:** Add `!` before the colon (e.g., `💥 feat!: change API response structure`) or include `BREAKING CHANGE:` in the footer.

### Practical Examples

```text
✨ feat(auth): add two-factor authentication
🐛 fix(cart): correct tax calculation on international shipping
📚 docs: add quickstart installation guide
🔨 refactor(api): simplify user controllers
```

## 🤝 Pull Requests & Templates

* **Atomic commits:** One logical unit of work per commit.
* **PR titles:** Follow the exact same convention as commit messages.
* **Issue linking:** Use keywords like `Closes #45` or `Fixes #45` in the PR body.
* **Templates:** GitHub loads `.github/PULL_REQUEST_TEMPLATE.md` by default when opening a pull request. `.github/PULL_REQUEST_TEMPLATE.es.md` is maintained for bilingual parity.
* **Clean history:** Prefer *Squash and merge* or *Rebase* before merging into `main`.

## 🧪 Local Validation

```bash
pnpm install
pnpm lint:md
```

## 📚 Documentation Hub

* [Extended Gitmoji Conventions](./docs/GITMOJI_CONVENTIONS.md)
* [Pull Requests and Co-Authorship](./docs/PR_AND_COAUTHORSHIP.md)
* [Contributing Guide](./CONTRIBUTING.md)
* [Code of Conduct](./CODE_OF_CONDUCT.md)
* [Security Policy](./SECURITY.md)
* [Support](./SUPPORT.md)
* [Changelog](./CHANGELOG.md)

## 📬 Contact

For questions, issues, or reports, reach out to **dev@braco.dev**.

## 📄 License

This project is licensed under the [MIT License](./LICENSE).
