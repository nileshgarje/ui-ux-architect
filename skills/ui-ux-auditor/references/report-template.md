# UI/UX Repository Audit Report

> Fill all bracketed placeholders from inspected evidence. Remove unused examples and preserve “Not tested” when appropriate. Do not present template text as findings.

## Executive summary
- **Repository / revision:** [owner/repo @ commit SHA or branch]
- **Audit date:** [date]
- **Scope:** [directories, routes, workflows]
- **Method:** [static inspection / runtime / tests; specify]
- **Overall assessment:** [specific, evidence-supported narrative]
- **Strengths:** [2–5 grounded observations]
- **Top risks:** [top 3 issues, if identified]
- **Limitations:** [unavailable UI, routes, auth, data, browser, tools]

## Coverage and evidence
| Area / journey | Files / routes sampled | Static inspection | Runtime checked | Notes |
| --- | --- | --- | --- | --- |
| [Primary task] | [paths] | Yes/No | Yes/No/Not tested | [scope] |
| [Accessibility] | [paths] | Yes/No | Yes/No/Not tested | [scope] |

## Finding summary
| ID | Severity | Confidence | Status | Location | Problem | Priority |
| --- | --- | --- | --- | --- | --- | --- |
| UX-001 | High | Medium | Likely/code-inferred | [path] | [precise issue] | Now |

## Detailed findings

### UX-001 — [Specific factual title]
- **Severity:** [Critical / High / Medium / Low]
- **Confidence:** [High / Medium / Low]
- **Status:** [Confirmed / Likely/code-inferred / Potential risk]
- **Category:** [category]
- **Affected tasks/users:** [who, where, how often if known]
- **Evidence:** [path:lines or immutable commit link; observed behavior/short excerpt, test command if run]
- **Impact:** [concrete consequence, without exaggeration]
- **Relevant guideline:** [master standard section; specific WCAG SC only when justified]
- **Recommendation:** [minimal safe implementation approach]
- **Acceptance criteria:** [observable, testable behavior]
- **Verification:** [manual/automated test steps]
- **Dependencies / assumptions:** [if any]

[Repeat only for actual findings.]

## Priority plan
| When | Action | Rationale / dependencies |
| --- | --- | --- |
| Now | [critical/high] | [reason] |
| Next | [medium] | [reason] |
| Later | [low, opportunistic] | [reason] |

## Open questions and suspected risks
- [questions to validate; do not reframe as confirmed defects]

## Verification log
| Check | Command / method | Outcome | Evidence |
| --- | --- | --- | --- |
| [Lint] | [actual command] | Pass/Fail/Not run | [output/location] |
| [Keyboard] | [actual steps] | Pass/Fail/Not tested | [notes] |
| [Mobile] | [actual viewport/test] | Pass/Fail/Not tested | [notes] |

## Audit constraints and next steps
- **Not inspected:** [...]
- **Not tested:** [...]
- **Recommended next validation:** [...]
