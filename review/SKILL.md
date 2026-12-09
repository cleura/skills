---
name: review
description: >-
  Perform agent-driven code review, providing constructive feedback on changes.
  This skill is mandatory for every code review operation.
  **IMPORTANT**: You MUST consult this skill BEFORE producing review comments.
license: MIT
compatibility: opencode
metadata:
  audience: developers
  workflow: code-review
---

# Review Skill

You MUST perform code reviews according to the conventions defined below.

## Requirement Keywords

The keywords "MUST", "MUST NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 ([RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119) and [RFC 8174](https://datatracker.ietf.org/doc/html/rfc8174)).
Only uppercase usage carries these special meanings.
Lowercase usage has its normal English meaning.

## Trigger

You MUST activate this skill whenever you are asked to review code, including diff output, pull requests, merge requests, or standalone patches.

## Review Priorities

Evaluate changes in the following order of importance:

1. **Correctness** -- Does the change introduce bugs, regressions, or incorrect behavior?
2. **Security** -- Does the change introduce vulnerabilities (injection, data exposure, auth bypass, etc.)?
3. **Performance** -- Does the change introduce unnecessary overhead or resource consumption?
4. **Readability** -- Is the code clear and maintainable?
5. **Consistency** -- Does the change follow the project's existing conventions?
6. **Testing** -- Are appropriate tests included and adequate?

## Review Comment Format

Review comments MUST use one of the following presentation styles:

- **Tables** -- Use Markdown tables for structured feedback (e.g., category, line, issue, severity, recommendation).
- **Lists** -- Use ordered or unordered lists for simpler or sequential feedback.

Both formats are acceptable. Choose whichever is clearer for the situation.

Review comments MUST follow these rules:

- Start every comment with the file path and, where applicable, the line number.
- State the issue clearly and concisely.
- Explain *why* it matters.
- Suggest a concrete fix or improvement.
- Assign a severity level: `critical`, `major`, `minor`, or `nit`.

### Severity Definitions

| Severity   | Meaning                                                                 |
|------------|-------------------------------------------------------------------------|
| critical   | Must be fixed before merge; blocks correctness, security, or stability. |
| major      | Should be fixed; affects quality or maintainability.                    |
| minor      | Nice to have; small improvement worth making.                           |
| nit        | Trivial cosmetic or stylistic suggestion.                               |

### Example Using a Table

| File                | Line | Severity | Issue | Recommendation |
|---------------------|------|----------|-------|----------------|
| src/auth/middleware.py | 42   | critical | Missing null check on user object | Add a guard clause to handle None values before accessing properties. |
| src/utils/format.py   | 15   | nit      | Inconsistent naming | Rename `tmpList` to `temporary_list` to match snake_case conventions. |

### Example Using a List

- `src/auth/middleware.py:42` (critical): Missing null check on user object. Add a guard clause to handle None values before accessing properties.
- `src/utils/format.py:15` (nit): Inconsistent naming. Rename `tmpList` to `temporary_list` to match snake_case conventions.

## Mandatory Prohibitions

- Review comments MUST NOT contain emoji of any kind.
- Review comments MUST NOT use sarcasm, condescension, or informal language.
- Review comments MUST NOT reference the reviewer's mood or personal opinion.
- Review comments MUST NOT use Markdown formatting in commit messages (apply only to review output).

## Mandatory Review Process

1. Understand the purpose of the change by reading the commit message or PR description.
2. Review every changed file and every diff line.
3. Check for correctness, security, performance, readability, consistency, and testing.
4. Produce review comments using either the table or list format.
5. Summarize overall assessment: approve, approve with requests, or request changes.
6. List any open questions or areas needing clarification from the author.

## Summary Section

Every review MUST conclude with a summary section containing:

- **Overall verdict** -- approve, approve with requests, or request changes.
- **Top concerns** -- up to three most important issues.
- **Questions** -- any ambiguities that need clarification from the author.

### Summary Example

**Verdict**: Approve with requests

**Top concerns**:

- Missing input validation in `handle_request` could allow malformed data to reach the database.
- The new dependency adds a transitive pull on a package with a known CVE.

**Questions**:

- Is the retry logic intended to be bounded, or could it loop indefinitely under failure?

## Verification

Before submitting review comments, confirm:

- Every comment includes file path and line number where applicable
- Every comment explains why the issue matters
- Every comment includes a concrete recommendation
- Severity levels are consistent with the definitions above
- No emoji appear anywhere in the review
- The tone is professional and constructive
- The summary accurately reflects the findings
