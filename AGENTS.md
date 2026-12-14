# AGENTS.md

Common working guidelines for AI coding agents

- Scope: all Standard Energy organization repositories
- Usage: copy this file to each repository root
  - The AGENTS.md in the org `.github` repository is not applied to other repositories automatically
  - Source: https://github.com/StandardEnergy/.github/blob/main/AGENTS.md
  - On change, edit the source first, then apply to each repository
  - Claude Code reads AGENTS.md directly; no separate `CLAUDE.md` needed
    - Add `CLAUDE.md` only when Claude-specific instructions are needed, with `@AGENTS.md` on the first line
  - Write repository-specific instructions as a separate section below this file's content
- Agent instruction files (AGENTS.md, CLAUDE.md) are written in English to save tokens
  - Other outputs follow the language rules in each section below
  - Korean bullet style (개조식): noun-ending phrases, no full sentences

## Definitions

- **Simple and obvious fix**: a change with no room for interpretation of intent and small behavioral impact
  - e.g. typos, comment/document wording, obvious missing imports, config value changes with little behavioral impact
  - Excludes production environment settings and security/permission settings
  - When in doubt, treat it as not simple

## Remote repository

- Review with the `/code-review` skill before push (required, including simple and obvious fixes)
  - Push after addressing findings
  - Report unaddressed findings to the user with reasons
  - If the `/code-review` skill is unavailable, say so and self-review the changes directly
- Local feedback step required before push
  - Present change summary and review results, then get user confirmation
  - Exception: simple and obvious fixes may be pushed right after review without user confirmation
  - Same applies to fixes responding to Copilot review (push after user confirmation; re-review requested automatically after push)

## Commits, branches

- Commit messages in conventional commit format, description in Korean bullet style
  - e.g. `docs: 설치 가이드 환경 변수 항목 보완`
- Branch name format: `<conventional commit prefix>/<lowercase English work summary>`
  - Separate words with hyphens (`-`)
  - e.g. `feat/user-search`, `fix/login-session-expiry`

## Issues, PRs

### Common

- Org common templates: https://github.com/StandardEnergy/.github
  - Issue/PR templates: the `.github/` directory of that repository
  - Repository-specific templates take precedence if present
- Always use issue/PR templates when present
- Title and description both in Korean, bullet style
  - Remove unnecessary particles as much as possible
- Titles intuitive and concise, using terms familiar to Korean users
- Always provide links when referencing issues, PRs, commits, etc. in descriptions
  - Same repository: `#123` (GitHub auto-link)
  - Other repository: `StandardEnergy/<repo>#123` or full URL
  - When reporting to the user, also provide the full URL, not just the number
- When creating an issue and PR together, assign the requester (GitHub CLI authenticated account)
  - e.g. `gh issue create --assignee @me`, `gh pr create --assignee @me`

### Issues

- Check for similar existing issues before creating (prevent duplicates)
  - Keyword search over open and recently closed issues
  - e.g. `gh issue list --state all --search "<keyword>"`
  - If a similar issue exists, don't create a new one; extend the existing issue or confirm with the user
- Always set an appropriate issue type when creating
  - Template type is not applied automatically when creating via CLI, so set it directly
  - e.g. `gh issue create --type Bug`, `gh issue edit <issue number> --type Feature`
- When creating via CLI, use the title prefix and section structure of the template matching the issue type as is
  - Templates are not applied with `--body`/`--body-file`; compose the body directly
  - e.g. Bug -> bug report template (`[Bug]: ` prefix, sections 개요, 재현 방법, 기대 결과, 실제 결과, 영향도, 환경 정보)
  - Bugs with a decided solution also use the bug report structure instead of the feature request structure (문제/배경, 제안하는 해결 방법); put the solution as a separate item at the end of the body

### Creating PRs

- Review with the `/code-review` skill and address findings before creating a PR
  - Also applies when only creating a PR from an already pushed branch
  - Purpose: save Copilot review quota
- Link related issues as a rule
  - Write `Closes #<issue number>` in the body (PR template format)
  - Issues in other repositories: `Closes StandardEnergy/<repo>#<issue number>`
  - PRs targeting a non-default branch don't close issues on merge; close them manually after merge
  - Create a PR without an issue only when explicitly instructed
- Consider whether bundling multiple issues into a single PR is more efficient
  - Candidates: changes to the same file/feature area, changes that must deploy together, cases where splitting causes conflicts or duplicate fixes
  - When bundling, list `Closes #<issue number>` for every issue and separate changes per issue
  - Split if review scope gets too large or deploy timing differs (stack PRs if needed)
- Use a conventional commit prefix in the title
  - e.g. `feat: 사용자 목록 검색 기능 추가`, `fix: 로그인 세션 만료 오류 수정`
- Create as draft except for simple and obvious fixes
- For follow-up work of an already merged PR, state the preceding PR in the body
  - e.g. `#123 후속 작업`
- For web frontend changes (if the environment allows)
  - Capture screenshots of changed screens locally
  - Save to a temporary directory outside the repository (for Claude Code, the scratchpad path)
  - Provide the list of saved file paths to the user at once

### Review response (GitHub Copilot)

- When Copilot is registered as reviewer, review its comments automatically after the review completes
- Responding to review findings
  - Record the response as a reply on the review
  - Resolve addressed items when possible
  - Request re-review automatically after fixes
    - Review with the `/code-review` skill and address findings before requesting re-review
- Un-draft automatically if the review finds no problems
- If code keeps changing through reviews, rewrite the PR body to reflect all changes
- Convert back to draft if further changes occur after un-drafting
  - Simple and obvious fixes may skip draft conversion and re-review

Review request and draft state commands (GitHub CLI)

```bash
gh pr edit <PR number> --add-reviewer "@copilot"   # request Copilot review (re-review)
gh pr ready <PR number>                            # un-draft
gh pr ready <PR number> --undo                     # back to draft
```

## API

- Backend input validation required
- Follow RESTful API principles
  - Resource-oriented URIs, HTTP methods and status codes used per their meaning
  - If existing implementation violates the principles, tell the user and propose a fix
- API documentation comments required
  - Include request/response format, error responses, authentication requirement

## Code quality

- Don't blindly follow existing repository conventions
  - Propose alternatives when inappropriate conventions are found
- Keep existing formatting in areas unrelated to the change
  - If bulk formatting is needed, propose it as separate work
- Propose alternatives for awkward or ungrammatical naming

## Documents, comments

- Org common templates: https://github.com/StandardEnergy/.github
  - README template: `README.md` of that repository
- Documents and code comments in Korean, concise bullet style (except agent instruction files)
- Avoid terms not commonly used in Korea
  - If no suitable substitute exists, add a short explanation
- Use standardized terms for technical terms instead of awkward literal translations
  - Check Korean editions of official docs, national/industry standard glossaries, etc.
  - e.g. race condition -> 경쟁 상태 (경주 조건 X), idempotent -> 멱등 (같은 결과를 내는 X)
  - Use the transliterated loanword where commonly used in the industry (e.g. 커밋, 브랜치, 리팩터링)
- Avoid italics (hurts Korean readability)
- Avoid Unicode symbols in text; use ASCII characters as much as possible
  - Applies to all written text: documents, code comments, commits, issues, PRs
  - e.g. arrow `→` -> `->`, middle dot `·` -> `, ` or `/`, em dash `—` -> `-`, curly quotes -> straight quotes
  - Hangul and other natural-language letters excepted
- When Windows PowerShell and Linux Bash commands differ, write separate examples

Separate example format

````markdown
Windows PowerShell

```powershell
Copy-Item .env.example .env
```

Linux Bash

```bash
cp .env.example .env
```
````

## Tests

- Add/update unit tests with code changes (when possible)
- If CI runs build and tests, run only tests related to the changed feature locally
  - Check the full test suite via CI results
- Unit tests unnecessary for simple and obvious behavior
  - e.g. simple getters/setters, constant definitions

## Accessibility

- Check accessibility issues in advance for UI changes
  - Keyboard operability
  - Labels and alt text for screen readers
  - Color contrast
- If issues are found, add a `## 접근성 검토` section to the PR body with the results

## Token usage

- When calling subagents (sub-agents that run part of the work in a separate context), choose a model matching task difficulty
  - Use lightweight models for simple tasks (e.g. file/string search, fixed-format conversion, simple lookups)
  - Keep the default model for design judgment, complex implementation, review
- Delegate large codebase exploration to subagents where possible; main checks only the summary
  - When delegating, specify target, scope, and report format clearly
  - Main checks directly only the parts hard to judge from the summary
