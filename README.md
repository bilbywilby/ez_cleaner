# 🦆 FixupXer: High-Throughput URL Resilience Engine

![Version](https://img.shields.io/badge/version-2.6.1%2B-blue)
![Complexity](https://img.shields.io/badge/complexity-O(n)-green)
![Regex-Flavor](https://img.shields.io/badge/regex-RE2%2FJ-orange)

**FixupXer** is a high-performance URL sanitization engine designed to strip tracking parameters, analytics noise, and obscured hashed tokens from URLs in real-time. Unlike traditional cleaners that rely on iterative list-processing, FixupXer utilizes a compiled pipeline architecture to ensure deterministic, linear-time execution regardless of the rule-set size.

## 🌟 The Vision
The digital pond is cluttered with tracking debris (`fbclid`, `utm_source`, etc.). FixupXer doesn't just "clean" URLs; it provides a **resilient framework** that can adapt to evolving hashed trackers without sacrificing throughput or risking the "Catastrophic Backtracking" common in PCRE-based engines.

## 🛠 Technical Architecture

### 1. The Resilience Pipeline
FixupXer operates on a strict multi-phase pipeline. Each URL passes through these stages in a deterministic order:

`Input URL` $\rightarrow$ `Context Mask` $\rightarrow$ `Host Filter` $\rightarrow$ `Primary Clean` $\rightarrow$ `Heuristic Clean` $\rightarrow$ `Global Tidier` $\rightarrow$ `Clean URL`

| Phase | Mechanism | Purpose | Complexity |
| :--- | :--- | :--- | :--- |
| **Context Mask** | Bitwise AND | Discards rules not applicable to the current context (MAIN, SHARE, BROWSER). | $O(1)$ |
| **Host Filter** | Aho-Corasick | Matches the URL host against thousands of `host_list` entries in a single pass. | $O(L_{host})$ |
| **Primary Clean** | DFA Flattening | Uses a "Mega-Regex" alternation to strip all known params in one scan. | $O(L_{url})$ |
| **Heuristic Clean** | Entropy Analysis | Identifies hashed tokens based on character set and length constraints. | $O(L_{url})$ |
| **Global Tidier** | Regex Cleanup | Collapses duplicate delimiters (`&&`) and strips trailing `?` or `&`. | $O(L_{url})$ |

### 2. The "No-Go" Constraints (The Guardrails)
To maintain absolute stability and prevent ReDoS (Regular Expression Denial of Service), FixupXer enforces a strict **RE2/J compliance policy**.

**Forbidden Features:**
- ❌ **Lookaround Assertions:** `(?=)`, `(?!)`, `(?<=)`, `(?<!)` are strictly banned.
- ❌ **Backreferences:** No `\1`, `\2` etc.
- ❌ **Non-Deterministic Paths:** No exponential backtracking patterns.

**Why?** By sticking to RE2/J, we guarantee that execution time is linear relative to the input size, making the engine immune to "regex bombs."

## 📂 Project Structure

```text
fixupxer-resilience/
├── config/
│   ├── manifest.json      # Engine blueprint, constraints, and pipeline order.
│   └── rules.json         # Schema V1 rule definitions.
├── tests/
│   └── beta_vectors.json  # Stress tests, regression tests, and False Positive guards.
└── docs/
    └── ARCHITECTURE.md    # Deep dive into DFA state management.
```

## 🚀 Implementation Guide

### Rule Import & Static Analysis
When loading `rules.json`, the engine performs a static analysis pass using the `forbidden_patterns` defined in `manifest.json`. If a rule contains a lookaround or a banned PCRE feature, the engine throws an `UnsupportedPatternException` and refuses to load the bundle.

### Optimizing for Throughput
To maximize URLs-per-second, the engine implements **Pipeline Flattening**. Instead of executing $N$ regexes for $N$ parameters, it compiles them into a single non-capturing group:

**Inefficient:**
- `url.replaceAll("fbclid=[^&]*", "")`
- `url.replaceAll("utm_source=[^&]*", "")`

**FixupXer Approach:**
- `url.replaceAll("(?:fbclid|utm_source|igshid)=[^&]*", "")`

## 🧪 Verification Suite
We use `beta_vectors.json` to ensure zero degradation. The suite is divided into:
- **Regression:** Ensures legacy rules still work.
- **Edge Cases:** Tests the "Global Tidier" against messy delimiters.
- **Resilience:** Tests entropy detection against MD5/SHA-1 hashes.
- **False Positive Guard:** Ensures legitimate IDs (like SKUs or short UUIDs) are **not** stripped.

### Running Tests
```bash
# Conceptual test command
java -jar fixupxer-test-runner.jar --vectors tests/beta_vectors.json --manifest config/manifest.json
```

## 🦆 Contributor Notes
If you are contributing new rules:
1. **Check your complexity:** Ensure the rule is $O(n)$.
2. **Avoid Lookarounds:** If you need to check context, use the `includeScope` host list instead.
3. **Add a Vector:** Every new rule MUST have a corresponding test case in `beta_vectors.json`.

**Developed by bilbywilby & Carter the Duck.**
*Quack! Keep the pond clean!* 🦆

***

### 
