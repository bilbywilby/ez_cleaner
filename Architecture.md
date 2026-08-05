📄 1. ARCHITECTURE.md (Completed)`# 🏗️ Architecture

Deep technical documentation of the FixupXer Rule Engine internals.

## Table of Contents

- [Overview](#overview)
- [Design Principles](#design-principles)
- [Pipeline Architecture](#pipeline-architecture)
- [Phase Breakdown](#phase-breakdown)
- [RE2/J Compliance Model](#re2j-compliance-model)
- [Memory & Performance Bounds](#memory--performance-bounds)
- [Rule Bundle Lifecycle](#rule-bundle-lifecycle)
- [Future Directions](#future-directions)

---

## Overview

FixupXer processes URLs through a deterministic, linear-time pipeline. Every phase operates in O(n) or better relative to URL length, ensuring predictable throughput regardless of rule-set size.

---

## Design Principles

| Principle | Enforcement |
|-----------|-------------|
| **Linear-time guarantee** | RE2/J regex engine; DFA compilation with bounded states |
| **Zero false positives** | Heuristic rules guarded by explicit test vectors |
| **Offline operation** | All processing happens locally; no network calls |
| **Deterministic ordering** | Rules execute by sortOrder within each phase |
| **Fail-safe** | Invalid output preserves previous safe URL |

---

## Pipeline Architecturemermaid
flowchart TD
A["Incoming URL"] --> B["Phase 1: Context Mask Check\n(Bitwise AND)"]
B -->|"context mismatch"| SKIP["Skip Rule"]
B -->|"context match"| C["Phase 2: Host Resolution\n(Aho-Corasick)"]
C -->|"scope miss"| SKIP
C -->|"scope match"| D["Phase 3: Primary Clean\n(DFA Flattened Regex)"]
D --> E["Phase 4: Heuristic Clean\n(Entropy Analysis)"]
E --> F["Phase 5: Global Tidier\n(Delimiter Normalization)"]
F --> G["Clean Output URL"]
style SKIP fill:#451a03,stroke:#f97316,color:#fed7aa
style G fill:#14532d,stroke:#22c55e,color:#bbf7d0

---

## Phase Breakdown

### 1. Pre-Filter (Context Mask)

**Mechanism:** Bitwise AND evaluation  
**Complexity:** O(1)

Each rule declares which contexts it applies to: MAIN, SHARE, and/or BROWSER. These are represented as bit flags:MAIN    = 0b001
SHARE   = 0b010
BROWSER = 0b100
Before any string processing occurs:if ((rule.contextMask & currentContext) == 0) continue;
This instantly discards rules that don't apply to the current pipeline invocation.

### 2. Host Resolution (Aho-Corasick)

**Mechanism:** Aho-Corasick automaton lookup  
**Complexity:** O(L_host) — linear relative to host string length

FixupXer builds an Aho-Corasick automaton from all host_list and domain_and_subdomains entries across all rules. This allows:

- **Single-pass matching** of the URL host against thousands of registered domains
- **O(L_host)** regardless of how many rules exist
- Early termination for SCOPE_MISS

### 3. Primary Clean (DFA Flattening)

**Mechanism:** Compiled DFA regex alternation  
**Complexity:** O(L_url) — linear relative to full URL length

Instead of executing N individual regex operations for N parameters, the engine compiles them into a single alternation pattern:

**Naive approach (N scans):**javascript
url.replace("fbclid=...", "")
url.replace("utm_source=...", "")
**FixupXer approach (1 scan):**javascript
url.replace("(?:fbclid|utm_source)[^&]*", "")
RE2/J compiles this into a DFA with a maximum of 100,000 states.

### 4. Heuristic Clean (Entropy Analysis)

**Mechanism:** Character-set fingerprinting + length constraints  
**Complexity:** O(L_url)

Targets trackers using hashed or high-entropy values instead of recognizable parameter names:

| Detection Type | Pattern | Target |
|---------------|---------|--------|
| MD5 hex | `[a-fA-F0-9]{32}` | 32-char hex strings |
| SHA-1 hex | `[a-fA-F0-9]{40}` | 40-char hex strings |
| High-entropy Base64 | `[a-zA-Z0-9+/]{40,}` | Long Base64-like strings |

**False-positive guards:**

| Input | Preserved? | Reason |
|-------|-----------|--------|
| `?id=12345` | ✅ Yes | Value too short (< 16 chars) |
| `?sku=PROD-123-ABC` | ✅ Yes | Contains hyphens (non-hex charset) |

### 5. Post-Clean (Global Tidier)

**Mechanism:** Two-stage regex cleanup  
**Complexity:** O(L_url)

After parameter removal, the URL may contain delimiter artifacts:

**Tidier A (sortOrder: 998) — Collapse duplicate delimiters:**Pattern:      ([?&])&
Replacement:  $1
replaceAll:   true
**Tidier B (sortOrder: 999) — Strip trailing delimiters:**Pattern:      ?&
Replacement:  $1
---

## RE2/J Compliance Modelmermaid
flowchart LR
REG["Rule JSON Bundle"] --> VAL["Static Analysis Pass"]
VAL --> CHK{"Contains forbidden\npatterns?"}
CHK -->|"Yes"| REJ["Reject Bundle\n(UnsupportedPatternException)"]
CHK -->|"No"| COM["Compile to DFA"]
COM --> EXEC["Execute on URL"]
EXEC --> OUT["Clean URL"]
style REJ fill:#7f1d1d,stroke:#ef4444,color:#fecaca
style OUT fill:#14532d,stroke:#22c55e,color:#bbf7d0

### Forbidden Patterns

| Pattern | Reason |
|---------|--------|
| `(?=...)` | Positive lookahead — requires backtracking |
| `(?!...)` | Negative lookahead — requires backtracking |
| `(?<=...)` | Positive lookbehind — requires backtracking |
| `(?<!...)` | Negative lookbehind — requires backtracking |
| `\K` | Reset match start — non-linear semantics |
| `\1`, `\2` | Backreferences — exponential blowup |

### Compliance Verificationbash
grep -E '(?=|(?!|(?<=' config/rules.json && exit 1 || exit 0
---

## Memory & Performance Bounds

| Resource | Limit | Enforcement |
|----------|-------|-------------|
| DFA states | 100,000 | Hard cap in engine config |
| Memory | 128 MB | JVM heap allocation |
| Max execution time | O(L_url) | RE2/J guarantee |
| Max rules per bundle | 200 | Configuration validation |
| Max parameters per rule | 100 | Configuration validation |

---

## Rule Bundle Lifecyclemermaid
sequenceDiagram
participant Dev as Developer
participant CI as GitHub Actions
participant App as FixupXer App
participant User as End User
Dev->>CI: Push PR
CI->>CI: Validate JSON syntax
CI->>CI: Check RE2/J compliance
CI->>CI: Run test vectors
CI-->>Dev: Merge approval / Reject

Dev->>App: Release v2.6.1+
User->>App: Import rules.json
App->>App: Static analysis pass
alt Valid
    App-->>User: Rules enabled
else Invalid
    App-->>User: Error + rollback
end

---

## Future Directions

- [ ] **Trie-based parameter lookup** for sub-millisecond key matching
- [ ] **Probabilistic filters** (Bloom filter) for rapid scope checks
- [ ] **Incremental bundle updates** via differential sync
- [ ] **Community rule marketplace** with signature verification
- [ ] **Real-time entropy scoring** with configurable sensitivity thresholds

---

*Last updated: August 5, 2026*`

📄 2. RULE_CREATION_GUIDE.md# 🔧 Rule Creation Guide

Learn how to write effective custom rules for FixupXer while maintaining O(n) performance guarantees.

## Quick Start

### Your First Rule (5 Minutes)

1. Open [`config/rules.json`](config/rules.json)
2. Copy an existing rule template
3. Modify these fields:
   - `name`: Descriptive identifier
   - `includeScope.value`: Target domain(s)
   - `action.names`: Parameters to remove
4. Add test vectors in [`tests/beta_vectors.json`](tests/beta_vectors.json)
5. Run tests: `./run-tests.js`json
{
"id": "your-unique-uuid-here",
"name": "Remove Example.com Tracking",
"enabled": true,
"sortOrder": 10,
"phase": "post_clean",
"contexts": ["MAIN", "SHARE", "BROWSER"],
"includeScope": { "type": "host_list" },
"action": {
"type": "remove_params",
"names": ["custom_tracker", "campaign_id"]
}
}
---

## Rule Structure Deep Dive

### Required Fields

| Field | Description | Example |
|-------|-------------|---------|
| `id` | UUID v4 identifier | `"e3b0c442-..."` |
| `name` | Human-readable name | `"Strip UTM Parameters"` |
| `enabled` | Whether rule runs | `true`/`false` |
| `sortOrder` | Execution order (lower first) | `0`, `20`, `998` |
| `phase` | Pipeline stage | `"post_clean"` |
| `contexts` | Where rule applies | `["MAIN","SHARE"]` |
| `includeScope` | Which URLs match | See below |
| `action` | What transformation to apply | See below |

### Scope Typesjson
// ALL URLs (no restriction)
"type": "all_urls"
// Single exact host
"type": "exact_host", "value": "example.com"
// Domain + subdomains
"type": "domain_and_subdomains", "value": "example.com"
// Multiple hosts (comma-separated)
"type": "host_list", "value": "facebook.com,twitter.com,x.com"
// Full URL regex (use sparingly)
"type": "regex", "pattern": "^https://www\\.example\\.com/download"
### Action Types

#### 1. `remove_params`

Removes specific named parameters:json
{
"type": "remove_params",
"names": ["fbclid", "utm_source", "gclid"],
"ignoreCase": true
}
#### 2. `regex_replace`

RE2/J compatible pattern substitution:json
{
"type": "regex_replace",
"pattern": "([?&])(utm_[^&#=]=[^&#])",
"replacement": "$1",
"replaceAll": true
}
⚠️ **Cannot use:** Lookarounds `(?=...)`, backreferences `\1`, reset `\K`

#### 3. `keep_only`

Preserves only listed parameters (removes everything else):json
{
"type": "keep_only",
"names": ["id", "category"],
"ignoreCase": true
}
Use carefully — verify functional parameters won't be stripped!

#### 4. `extract_redirect`

Unwraps redirect destinations from tracking pages:json
{
"type": "extract_redirect",
"paramName": "target",
"decodeMode": "PERCENT_ONCE"
}
Decode modes:
- `NONE` — raw value
- `PERCENT_ONCE` — decode `%xx` once
- `FORM_ONCE` — decode form encoding (`+` → space)
- `BASE64URL` — decode Base64URL

---

## Testing Requirements

Every rule MUST include test vectors:json
{
"zone": "YOUR_RULE_NAME",
"description": "What this rule validates",
"vectors": [
{
"input": "https://example.com/page?a=1&tracked_param=abc",
"expected": "https://example.com/page?a=1",
"target_rule": "Your Rule Name"
}
]
}
### Minimum Test Coverage

| Scenario | Test Case |
|----------|-----------|
| Parameter at start | `?utm_source=x&id=1` → `?id=1` |
| Parameter at end | `?id=1&utm_source=x` → `?id=1` |
| Only tracked param | `?utm_source=x` → `` (no query string) |
| Multiple params | `?a=1&fbclid=x&b=2` → `?a=1&b=2` |
| No change needed | `?id=1&normal=true` → same |
| Fragment preserved | `?id=1#section` → `?id=1#section` |

---

## Best Practices

### DO ✅

- Use narrow scopes (`host_list` over `all_urls`)
- Keep rules focused (one action type per rule)
- Enable `ignoreCase` for parameter names
- Test fragments (`#anchor`) are preserved
- Set appropriate `sortOrder` for execution order
- Add excludeScopes for sensitive paths

### DON'T ❌

- Don't use wildcards in parameter names (`utm_*` must list all variations)
- Don't combine unrelated actions in one rule
- Don't forget to set `stopAfterMatch: false` for pipeline rules
- Don't skip test vectors — they're required for import
- Don't use forbidden RE2/J patterns

---

## Common Patterns

### Removing Social Media Trackersjson
{
"name": "Domain-Class: Social Media",
"includeScope": { "type": "host_list", "value": "facebook.com,instagram.com,twitter.com" },
"action": {
"type": "remove_params",
"names": ["fbclid", "igshid", "twclid", "si", "feature"]
}
}
### Stripping Campaign Families (Regex)json
{
"name": "Pattern Strip: utm_, pk_, matomo_",
"includeScope": { "type": "all_urls" },
"action": {
"type": "regex_replace",
"pattern": "([?&])(?:utm_|pk_|matomo_)[^&#=]=[^&#]*",
"replacement": "$1",
"replaceAll": true
}
}
### Protecting Sensitive Pathsjson
{
"name": "Remove All Non-Essential Params",
"includeScope": { "type": "domain_and_subdomains", "value": "shop.example.com" },
"excludeScopes": [
"=accounts.shop.example.com",
"regex:^https://shop\.example\.com/checkout"
],
"action": {
"type": "keep_only",
"names": ["product_id", "variant", "currency"]
}
}
---

## Performance Optimization Tips

### Reducing Rule Count

**Multiple rules:**json
// 6 separate rules for 6 hosts
{ "host": "facebook.com", ... },
{ "host": "instagram.com", ... },
...
**Optimized:**json
// 1 rule for 6 hosts
{
"host_list": "facebook.com,instagram.com,twitter.com,x.com,tiktok.com,reddit.com",
...
}
### Combining Parameters

**Inefficient (multiple regex passes):**javascript
url.replace("utm_source=...", "")
url.replace("utm_medium=...", "")
**Efficient (single pass):**json
{
"type": "regex_replace",
"pattern": "([?&])(utm_[^&#=]=[^&#])",
"replacement": "$1",
"replaceAll": true
}
---

## Troubleshooting

### Rule Doesn't Match

**Symptom:** URL unchanged after applying rule

**Check:**
1. Is `enabled` set to `true`?
2. Does scope match the actual host? (test without protocol/subdomain)
3. Is context correct? (MAIN vs SHARE vs BROWSER)
4. Did an earlier rule already remove the parameter?

**Debug:** Use Test Lab trace — check for `SCOPE_MISS` status

### False Positive (Legitimate Param Removed)

**Symptom:** Broken URLs after applying rule

**Fix:**
1. Narrow scope (use `exact_host` instead of `all_urls`)
2. Add to `excludeScopes`: `=critical.example.com/login`
3. Switch from `remove_params` to more specific `regex_replace`
4. Verify test vectors include real-world examples

### Invalid Output Error

**Symptom:** Engine rejects rule with "invalid URL generated"

**Cause:** Rule created malformed URL (missing scheme, path, etc.)

**Fix:**
1. Preserve `{scheme}`, `{host}`, `{path}` in template rewrites
2. Ensure regex captures handle edge cases (empty query strings)
3. Never strip all parameters unless site never uses queries

---

## Contribution Checklist

Before submitting a PR:

- [ ] Rule added to `config/rules.json`
- [ ] Test vector added to `tests/beta_vectors.json`
- [ ] Added ≥2 edge case tests
- [ ] No RE2/J forbidden patterns used
- [ ] sortOrder is sequential (no gaps between rules)
- [ ] Generated UUID is unique
- [ ] Rule name describes purpose clearly
- [ ] Excludes defined for sensitive paths
- [ ] Ran `./run-tests.js` with 100% pass rate
📄 3. CHANGELOG.md# Changelog

All notable changes to FixupXer will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Interactive simulator at `/demo/index.html`
- Real-time removed parameters tracking with visual badges
- JSON rule editor with live RE2/J validation
- Export bundle functionality (download as `fixupxer-rules-export.json`)
- Before/after comparison view in simulator
- Estimated latency metrics (O(n) calculation)

### Changed
- Renamed project from "FixupXer Resilience" to "EZ Cleaner"
- Moved simulator to standalone demo folder for GitHub Pages compatibility

### Fixed
- Global Tidier regex handling for fragment-only URLs
- Edge case where trailing `?` before `#` wasn't removed

---

## [2.6.1] — 2026-08-05

### Added
- Initial production release
- 7 core rules covering 50+ tracking parameters
- Global Tidier pipeline (delimiter collapse + trailing cleanup)
- Aho-Corasick host resolution pre-filter
- Entropy-based heuristic detection for hashed tokens
- 15 comprehensive test vectors across 4 zones
- GitHub Actions CI/CD workflow
- MIT license open-source distribution

### Performance
- O(n) linear-time complexity guaranteed via RE2/J
- DFA state limit: 100,000 max states
- Memory ceiling: 128 MB
- Throughput target: 100k URLs/second

### Security
- Zero telemetry / offline-only processing
- RE2/J compliance guardrails prevent ReDoS attacks
- Static analysis rejection of forbidden regex patterns
- Bundle import validation with atomic rollback

---

## [2.6.0-beta] — 2026-07-28

### Added
- Heuristic clean phase (entropy analysis)
- Pattern-based removal for utm_*, pk_*, matomo_* families
- Domain-class bucketing for social media platforms

### Changed
- Refactored rule execution from iterative to compiled DFA
- Migrated from PCRE to RE2/J regex engine

### Deprecated
- Individual host-scoped rules in favor of host_list buckets

### Fixed
- Trailing `&` delimiter left by regex_replace
- Fragment preservation when removing final query param

---

## [2.5.0] — 2026-06-15

### Added
- Initial prototype with basic parameter removal
- Manual host-list configuration

### Changed
- Switched from Python to Java/RE2/J backend

---

[Unreleased]: https://github.com/bilbywilby/ez_cleaner/compare/v2.6.1...HEAD
[2.6.1]: https://github.com/bilbywilby/ez_cleaner/releases/tag/v2.6.1
[2.6.0-beta]: https://github.com/bilbywilby/ez_cleaner/compare/v2.5.0...v2.6.0-beta
[2.5.0]: https://github.com/bilbywilby/ez_cleaner/releases/tag/v2.5.0
📄 4. CODE_OF_CONDUCT.md# Contributor Covenant Code of Conduct

## Our Pledge

We as members, contributors, and leaders pledge to make participation in our
community a harassment-free experience for everyone, regardless of age, body
size, visible or invisible disability, ethnicity, sex characteristics, gender
identity and expression, level of experience, education, socio-economic status,
nationality, personal appearance, race, religion, or sexual identity and orientation.

## Our Standards

Examples of behavior that contributes to a positive environment:

- Using welcoming and inclusive language
- Being respectful of differing viewpoints and experiences
- Gracefully accepting constructive criticism
- Focusing on what is best for the community
- Showing empathy towards other community members

Examples of unacceptable behavior:

- The use of sexualized language or imagery and unwelcome sexual attention
- Trolling, insulting/derogatory comments, and personal or political attacks
- Public or private harassment
- Publishing others' private information without explicit permission
- Other conduct which could reasonably be considered inappropriate in a professional setting

## Our Responsibilities

Project maintainers are responsible for clarifying the standards of acceptable
behavior and are expected to take appropriate and fair corrective action in
response to any instances of unacceptable behavior.

Maintainers have the right and responsibility to remove, edit, or reject
comments, commits, code, wiki edits, issues, and other contributions that are
not aligned to this Code of Conduct.

## Scope

This Code of Conduct applies within all project spaces, and it also applies when
an individual is representing the project or its community in public spaces.

## Enforcement

Instances of abusive, harassing, or otherwise unacceptable behavior may be
reported by contacting the project team at coc@ezcleaner.example. All
complaints will be reviewed and investigated and will result in a response
that is deemed necessary and appropriate to the circumstances.

Project maintainers who do not follow or enforce the Code of Conduct in good
faith may face temporary or permanent repercussions as determined by other
members of the project's leadership.

## Attribution

This Code of Conduct is adapted from the [Contributor Covenant][homepage],
version 2.0, available at
https://www.contributor-covenant.org/version/2/0/code_of_conduct.html.

[homepage]: https://www.contributor-covenant.org
