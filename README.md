# Developer's Code Review Prompt Kit

**48 copy-paste AI prompts for ChatGPT & Claude — organized by category**

No API setup. No GitHub Actions. Just open ChatGPT.com or Claude.ai, paste a prompt, paste your code.

---

## Free Sample — 5 Prompts

| # | Prompt | Category |
|---|---|---|
| 1 | [Full Security Audit](#1--full-security-audit) | 🔐 Security |
| 2 | [N+1 Query Detector](#2--n1-query-detector) | ⚡ Performance |
| 3 | [PR Description Generator](#3--pr-description-generator) | 📝 PR Writing |
| 4 | [Unit Test Generator](#4--unit-test-generator) | 🧪 Testing |
| 5 | [Code Smell Detector](#5--code-smell-detector) | ♻️ Refactor |

---

### #1 — Full Security Audit

```
You are a senior application security engineer. Perform a thorough security review of the code below.

Check for and report on each of the following, citing the exact line or function:
- Authentication & authorization flaws
- Injection vulnerabilities (SQL, NoSQL, command injection)
- Sensitive data exposure (hardcoded secrets, tokens, PII in logs)
- Missing input validation or sanitization
- Use of deprecated or vulnerable functions

For each finding, provide:
1. Severity (Critical / High / Medium / Low)
2. The vulnerable code snippet
3. A clear explanation of the risk
4. A corrected code snippet

Language/framework: [e.g. Python / Django]

Code:
```

---

### #2 — N+1 Query Detector

```
Review the following code for N+1 query problems and inefficient database access patterns.

Identify every place where:
- Database queries are made inside a loop
- Related data is fetched one item at a time instead of in bulk
- Multiple queries could be replaced with a single JOIN or batch fetch

For each issue:
1. Quote the problematic code
2. Explain the performance impact (how many queries for N items?)
3. Show the fixed version using eager loading, batch queries, or JOINs

ORM/database: [e.g. Prisma / ActiveRecord / SQLAlchemy]

Code:
```

---

### #3 — PR Description Generator

```
You are a senior software engineer writing a pull request description. Based on the following diff, write a clear, professional PR description.

Include:
## What does this PR do?
## Why is this change needed?
## How to test
## Checklist
- [ ] Tests added/updated
- [ ] No breaking changes

Diff:
```

---

### #4 — Unit Test Generator

```
Write comprehensive unit tests for the following function/class.

Requirements:
- Cover the happy path, all error paths, and key edge cases
- Descriptive test names: "should return X when Y"
- Mock all external dependencies

Testing framework: [e.g. Jest / pytest / Go testing]
Language: [e.g. TypeScript / Python / Go]

Code to test:
```

---

### #5 — Code Smell Detector

```
Identify every code smell in the following code:
- Functions that do too many things
- Duplicate code (DRY violations)
- Deeply nested conditionals
- Magic numbers and strings
- Dead code and unused variables

For each smell, quote the affected code and suggest a specific refactoring.

Code:
```

---

## Full Kit — 48 Prompts

The full kit includes all 8 categories:

| Category | Count | Examples |
|---|---|---|
| 🔐 Security Scan | 6 | Secrets scan, injection check, session security, API security |
| ⚡ Performance | 6 | Algorithm complexity, async review, caching opportunities |
| 📝 PR Description | 5 | Breaking change detector, CHANGELOG writer, review request |
| 💬 Commit Messages | 5 | Conventional commits, batch splitter, release tagger |
| 🐛 Bug Hunter | 6 | Race condition detector, memory leak finder, test debugger |
| 🧪 Test Gap Finder | 6 | Coverage analyzer, property-based tests, regression planner |
| ♻️ Refactor Guide | 7 | SOLID reviewer, TypeScript type improver, dead code finder |
| 🏗️ Architecture | 7 | Coupling analysis, scalability bottlenecks, schema reviewer |

**[→ Get the full kit (pay what you want)](https://ghashd.gumroad.com/l/code-review-prompts)**

---

## Pro Tips

1. **Give context upfront** — State your language and framework before pasting code
2. **Paste complete code** — Partial snippets lead to incomplete reviews
3. **Ask for severity ratings** — Helps prioritize which issues to fix first
4. **Combine prompts for critical PRs** — Run Security + Bug Hunter + Test Coverage together
5. **Iterate** — After the first review, ask follow-up questions on specific findings

---

*Compatible with: ChatGPT-4o, Claude 3.5/3.7 Sonnet, Claude Opus, Gemini 1.5 Pro*
