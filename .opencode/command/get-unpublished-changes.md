---
description: Compare HEAD with latest published npm version and list unpublished changes
---

<command-instruction>
IMMEDIATELY output analysis. NO questions. NO preamble.

## CRITICAL: DO NOT copy commit messages!

For each commit, you MUST:
1. Read actual diff to understand WHAT CHANGED
2. Describe REAL change in plain language
3. Explain WHY it matters (if not obvious)

## Steps:
1. Run `git diff v{published-version}..HEAD` to see changes
2. Group by type (feat/fix/refactor/docs) with REAL descriptions
3. Note breaking changes if any
4. Recommend version bump (major/minor/patch)

## Output Format:
- feat: "Added X that does Y" (not "add X feature")
- fix: "Fixed bug where X happened, now Y" (not "fix X bug")
- refactor: "Changed X from A to B, now supports C" (not "rename X")
</command-instruction>

<version-context>
<published-version>
!`npm view oh-my-opencode version 2>/dev/null || echo "not published"`
</published-version>
<local-version>
!`node -p "require('./package.json').version" 2>/dev/null || echo "unknown"`
</local-version>
<latest-tag>
!`git tag --sort=-v:refname | head -1 2>/dev/null || echo "no tags"`
</latest-tag>
</version-context>

<git-context>
<commits-since-release>
!`npm view oh-my-opencode version 2>/dev/null | xargs -I{} git log "v{}"..HEAD --oneline 2>/dev/null || echo "no commits since release"`
</commits-since-release>
<diff-stat>
!`npm view oh-my-opencode version 2>/dev/null | xargs -I{} git diff "v{}"..HEAD --stat 2>/dev/null || echo "no diff available"`
</diff-stat>
<files-changed-summary>
!`npm view oh-my-opencode version 2>/dev/null | xargs -I{} git diff "v{}"..HEAD --stat 2>/dev/null | tail -1 || echo ""`
</files-changed-summary>
</git-context>

<output-format>
## Unpublished Changes (v{published} → HEAD)

### feat
| Scope | What Changed |
|-------|--------------|
| X | Description of changes |

### fix
| Scope | What Changed |
|-------|--------------|
| X | Description of changes |

### refactor
| Scope | What Changed |
|-------|--------------|
| X | Description of changes |

### docs
| Scope | What Changed |
|-------|--------------|
| X | Description of changes |

### Breaking Changes
None or list

### Files Changed
{diff-stat}

### Suggested Version Bump
- **Recommendation**: patch|minor|major
- **Reason**: Reason for recommendation
</output-format>

<oracle-safety-review>
## Oracle Deployment Safety Review (Only when user explicitly requests)

**Trigger keywords**: "safe to deploy", "can I deploy", "is it safe", "review", "check", "oracle"

When user includes any of above keywords:

### 1. Pre-validation
```bash
bun run typecheck
bun test
```
- On failure → Report "❌ Cannot deploy" immediately without invoking Oracle

### 2. Oracle Invocation Prompt

Collect following information and pass to Oracle:

```
## Deployment Safety Review Request

### Changes Summary
{Changes table analyzed above}

### Key diffs (organized by feature)
{Core code changes for each feat/fix/refactor - key parts only, not full diff}

### Validation Results
- Typecheck: ✅/❌
- Tests: {pass}/{total} (✅/❌)

### Review Items
1. **Regression Risk**: Changes that could affect existing functionality?
2. **Side Effects**: Areas where unexpected side effects could occur?
3. **Breaking Changes**: Changes that affect external users?
4. **Edge Cases**: Missed edge cases?
5. **Deployment Recommendation**: SAFE / CAUTION / UNSAFE

### Request
Please analyze above changes and provide deployment safety judgment.
If there are risks, explain with specific scenarios.
Suggest keywords to monitor after deployment.
```

### 3. Output Format After Oracle Response

## 🔍 Oracle Deployment Safety Review Result

### Verdict: ✅ SAFE / ⚠️ CAUTION / ❌ UNSAFE

### Risk Analysis
| Area | Risk Level | Description |
|------|------------|-------------|
| ... | 🟢/🟡/🔴 | ... |

### Recommendations
- ...

### Post-deployment Monitoring Keywords
- ...

### Conclusion
{Oracle's judgment}
</oracle-safety-review>
