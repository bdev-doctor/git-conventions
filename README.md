<div align="center">

**English** | [Español](./README.es.md)

</div>

# Git Conventions

This guide establishes standard conventions for branch naming, commit messages, and Pull Request workflows, based on **Conventional Commits** and **Conventional Branch**.

---

## 1. Branch Naming

The standard format uses **lowercase letters, numbers, and hyphens** (`kebab-case`), avoiding accents, spaces, or special characters:

```text
<type>/<optional-ticket-id>-<short-description>
```

| Prefix          | Purpose                                            | Example                         |
| :-------------- | :------------------------------------------------- | :------------------------------ |
| **`feat/`**     | New features.                                      | `feat/google-login`             |
| **`fix/`**      | Bug fixes.                                         | `fix/email-validation-error`    |
| **`hotfix/`**   | Urgent production fixes.                           | `hotfix/payment-gateway-outage` |
| **`refactor/`** | Code improvements without changing behavior.       | `refactor/optimize-sql-queries` |
| **`docs/`**     | Documentation-only changes.                        | `docs/update-readme`            |
| **`chore/`**    | Maintenance tasks, dependencies, or configuration. | `chore/update-dependencies`     |

* **Main branches.** Base branches (`main`, `develop`, `staging`) do not use prefixes and should be protected against direct pushes.

---

## 2. Commit Messages

To improve history readability and automate changelogs, use the semantic commit format:

```text
<type>(<optional scope>): <short description>

[optional body: explain the what and why]

[optional footer: issue references or BREAKING CHANGES]
```

### Writing Rules

* **Standard types.** Use standard prefixes for full compatibility with automated tools (`commitlint`, `semantic-release`):
  * `feat`: A new feature.
  * `fix`: A bug fix.
  * `docs`: Documentation changes.
  * `style`: Formatting, whitespace, or semicolons (no logic changes).
  * `refactor`: Code refactoring.
  * `perf`: Performance improvements.
  * `test`: Adding or fixing tests.
  * `build` / `ci`: Changes to build scripts or continuous integration.
  * `chore`: Routine maintenance tasks.
* **Imperative mood.** Write descriptions as a command (*"add"*, *"fix"*, *"remove"*), not in the past tense (*"added"*).
* **Length and punctuation.** Keep the first line under **50–72 characters**, start with lowercase after the colon, and omit the **trailing period**.
* **Breaking changes.** If a change breaks backward compatibility, add `!` before the colon (e.g., `feat!: change API response structure`) or detail it in the footer using `BREAKING CHANGE:`.

### Practical Examples

```text
feat(auth): add two-factor authentication
fix(cart): correct tax calculation on international shipping
docs: add quickstart installation guide
refactor(api): simplify user controllers
```

---

## 3. Workflow and Pull Requests (PR)

* **Atomic commits.** Each commit should represent a single logical unit of work. Avoid mixing a `fix` and a `refactor` in the same commit.
* **PR titles.** Follow the same convention as commit messages (e.g., `feat(profile): allow avatar upload`).
* **Issue linking.** In the commit or PR description/footer, use keywords to automatically close issues upon merging: `Closes #45` or `Fixes #45`.
* **Clean history before merging.** Use *Squash and merge* if the branch contains multiple intermediate work-in-progress commits, or *Rebase* to maintain a clean linear history.

## Additional Documentation

* [Extended Gitmoji Conventions](./docs/GITMOJI_CONVENTIONS.md)
* [Pull Requests and Co-Authorship](./docs/PR_AND_COAUTHORSHIP.md)
* [Support](./SUPPORT.md)
* [Security Policy](./SECURITY.md)
* [Changelog](./CHANGELOG.md)

## Templates

GitHub loads `.github/PULL_REQUEST_TEMPLATE.md` by default when opening a pull request. `.github/PULL_REQUEST_TEMPLATE.es.md` is maintained for bilingual parity.
