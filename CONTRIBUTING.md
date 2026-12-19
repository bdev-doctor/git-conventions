<div align="center">

**English** | [Español](./CONTRIBUTING.es.md)

</div>

# Contributing Guide

Thank you for your interest in contributing to this project! To keep our history clean, collaborative, and easy to maintain, please follow these guidelines before submitting your changes.

## Related Guides

- [Extended Gitmoji Conventions](./docs/GITMOJI_CONVENTIONS.md)
- [Pull Requests and Co-Authorship](./docs/PR_AND_COAUTHORSHIP.md)
- [Support](./SUPPORT.md)
  
---

## 1. Getting Started

1. **Fork** the repository on GitHub.
2. Clone your fork to your local machine:

   ```bash
   git clone https://github.com/your-username/repository-name.git
   ```

3. Create a new branch from `main` (or `develop`, as applicable) following our naming convention:

   ```bash
   git checkout -b feat/your-feature-name
   ```

---

## 2. Git Conventions

### Branch Naming

Use **lowercase letters, numbers, and hyphens** (`kebab-case`), avoiding accents or special characters:

`<type>/<optional-ticket-id>-<short-description>`

| Prefix | Purpose | Example |
| :--- | :--- | :--- |
| **`feat/`** | New features. | `feat/google-login` |
| **`fix/`** | Bug fixes. | `fix/email-validation-error` |
| **`hotfix/`** | Urgent production fixes. | `hotfix/payment-gateway-outage` |
| **`refactor/`** | Code improvements without changing behavior. | `refactor/optimize-sql-queries` |
| **`docs/`** | Documentation-only changes. | `docs/update-readme` |
| **`chore/`** | Maintenance tasks, dependencies, or configuration. | `chore/update-dependencies` |

- **Main branches.** Base branches (`main`, `develop`, `staging`) do not use prefixes and are protected against direct pushes.

### Commit Messages

We follow the **Conventional Commits** specification:

```text
<type>(<optional scope>): <short description>

[optional body: explain the what and why]

[optional footer: issue references or BREAKING CHANGES]
```

- **Allowed types:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.
- **Writing rules:**
  - Use the **imperative mood** (*"add"*, *"fix"*, *"remove"*).
  - Keep the first line under **50–72 characters**, start with lowercase after the colon, and omit the **trailing period**.
  - For breaking changes, add `!` before the colon (e.g., `feat!: change API response structure`) or include `BREAKING CHANGE:` in the footer.

**Examples:**

```text
feat(auth): add two-factor authentication
fix(cart): correct tax calculation on international shipping
docs: add quickstart installation guide
```

---

## 3. Submitting Pull Requests (PR)

1. Ensure your code adheres to the project's style guidelines and all tests pass.
2. Keep **commits atomic** (one logical unit of work per commit).
3. Format the **PR title** using the same convention as commit messages (e.g., `feat(profile): allow avatar upload`).
4. Link any related issue in the description using keywords such as `Closes #45` or `Fixes #45`.
5. Open the Pull Request against the appropriate base branch and briefly describe the problem solved or improvement added.

---

## 4. License

By contributing to this project, you agree that your contributions will be licensed under the same **MIT License** that covers the repository.
