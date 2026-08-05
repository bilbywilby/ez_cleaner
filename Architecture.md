📄 1. ARCHITECTURE.md
`

# 🏗️ Architecture

Deep technical documentation of the FixupXer Rule Engine internals.

## Table of Contents

- [Overview](#overview)
- [Design Principles](#design-principles)
- [Pipeline Architecture](#pipeline-architecture)
- [Phase Breakdown](#phase-breakdown)
  - [1. Pre-Filter (Context Mask)](#1-pre-filter-context-mask)
  - [2. Host Resolution (Aho-Corasick)](#2-host-resolution-aho-corasick)
  - [3. Primary Clean (DFA Flattening)](#3-primary-clean-dfa-flattening)
  - [4. Heuristic Clean (Entropy Analysis)](#4-heuristic-clean-entropy-analysis)
  - [5. Post-Clean (Global Tidier)](#5-post-clean-global-tidier)
- [RE2/J Compliance Model](#re2j-compliance-model)
- [Memory & Performance Bounds](#memory--performance-bounds)
- [Rule Bundle Lifecycle](#rule-bundle-lifecycle)
- [Future Directions](#future-directions)

---

## Overview

FixupXer processes URLs through a deterministic, linear-time pipeline. Every phase operates in `O(n)` or better relative to URL length, ensuring predictable throughput regardless of rule-set size.

Design Principles
Principle	Enforcement
Linear-time guarantee	RE2/J regex engine; DFA compilation with bounded states
Zero false positives	Heuristic rules guarded by explicit false-positive test vectors
Offline operation	All processing happens locally; no network calls
Deterministic ordering	Rules execute by sortOrder within each phase
Fail-safe	Invalid rule output preserves the previous safe URL
Pipeline Architecture
flowchart TD
    A["Incoming URL"] --> B["Phase 1: Context Mask Check\n(Bitwise AND)"]
    B -->|"context mismatch"| SKIP["Skip Rule"]
    B -->|"context match"| C["Phase 2: Host Resolution\n(Aho-Corasick)"]
    C -->|"scope miss"| SKIP
    C -->|"scope match"| D["Phase 3: Primary Clean\n(DFA Flattened Regex)"]
    D --> E["Phase 4: Heuristic Clean\n(Entropy Analysis)"]
    E --> F["Phase 5: Global Tidier\n(Delimiter Normalization)"]
    F --> G["Clean Output URL"]

    style B fill:#1e3a5f,stroke:#3b82f6,color:#bfdbfe
    style C fill:#1e3a5f,stroke:#3b82f6,color:#bfdbfe
    style D fill:#1e3a5f,stroke:#3b82f6,color:#bfdbfe
    style E fill:#1e3a5f,stroke:#3b82f6,color:#bfdbfe
    style F fill:#1e3a5f,stroke:#3b82f6,color:#bfdbfe
    style G fill:#14532d,stroke:#22c55e,color:#bbf7d0
    style SKIP fill:#451a03,stroke:#f97316,color:#fed7aa

Phase Breakdown
1. Pre-Filter (Context Mask)
Mechanism: Bitwise AND evaluation
Complexity: O(1)

Each rule declares which contexts it applies to: MAIN, SHARE, and/or BROWSER. These are represented as bit flags:

MAIN    = 0b001
SHARE   = 0b010
BROWSER = 0b100

Before any string processing occurs, the engine performs:

if ((rule.contextMask & currentContext) == 0) continue;

This instantly discards rules that don't apply to the current pipeline invocation, avoiding unnecessary regex compilation and query parsing.

2. Host Resolution (Aho-Corasick)
Mechanism: Aho-Corasick automaton lookup
Complexity: O(L_host) — linear relative to host string length

Traditional engines iterate through a list of hosts for each rule. FixupXer builds an Aho-Corasick automaton from all host_list and domain_and_subdomains entries across all rules. This allows:

Single-pass matching of the URL host against thousands of registered domains
O(L_host) regardless of how many rules or hosts exist
Early termination for SCOPE_MISS — the engine never touches the query string
URL: https://www.instagram.com/p/C123456/?igsh=XYZ123
                     ^^^^^^^^^^^^^^^
                     Aho-Corasick match → "instagram.com"
                     → Activate only rules scoped to that host

3. Primary Clean (DFA Flattening)
Mechanism: Compiled DFA regex alternation
Complexity: O(L_url) — linear relative to full URL length

Instead of executing N individual regex operations for N parameters, the engine compiles them into a single alternation pattern:

Naive approach (N scans):

url.replace("fbclid=...", "")
url.replace("utm_source=...", "")
url.replace("igshid=...", "")

FixupXer approach (1 scan):

url.replace("(?:fbclid|utm_source|igshid)=[^&]*", "")

RE2/J compiles this into a DFA. The DFA processes the input string in a single pass with a fixed number of states. The engine caps DFA states at 100,000 to bound memory usage.

Action types in this phase:

Action	Description
remove_params	Exact-match key deletion via decoded parameter lookup
regex_replace	RE2/J pattern substitution with capture group support
keep_only	Inverse removal — preserves only listed parameters
4. Heuristic Clean (Entropy Analysis)
Mechanism: Character-set fingerprinting + length constraints
Complexity: O(L_url)

This phase targets trackers that use hashed or high-entropy values instead of recognizable parameter names. Because RE2/J prohibits lookarounds, we use length and charset heuristics:

Detection Type	Pattern	Target
MD5 hex	[a-fA-F0-9]{32}	32-character hex strings
SHA-1 hex	[a-fA-F0-9]{40}	40-character hex strings
SHA-256 hex	[a-fA-F0-9]{64}	64-character hex strings
High-entropy Base64	[a-zA-Z0-9+/]{40,}	Long Base64-like strings
Short key, long value	[?&][a-zA-Z0-9]{1,3}=([a-zA-Z0-9]{20,})	Session tokens with abbreviated keys
False-positive guards:

The heuristic phase is followed by a strict guard:

Input	Preserved?	Reason
?id=12345	✅ Yes	Value too short (< 16 chars)
?name=JohnDoe_Standard	✅ Yes	Contains readable substrings
?sku=PROD-123-ABC	✅ Yes	Contains hyphens (non-hex charset)
5. Post-Clean (Global Tidier)
Mechanism: Two-stage regex cleanup
Complexity: O(L_url)

After parameter removal, the URL may contain delimiter artifacts:

https://example.com/page?utm_source=mail&utm_campaign=summer&id=99
                                           ↓ After primary clean
https://example.com/page?&&id=99
                                           ↓ After Tidier A
https://example.com/page?id=99

Tidier A (sortOrder: 998) — Collapse duplicate delimiters:

Pattern:      ([?&])&
Replacement:  $1
replaceAll:   true

Transforms ?& → ? and && → &.

Tidier B (sortOrder: 999) — Strip trailing delimiters:

Pattern:      [?&](#.*|$)
Replacement:  $1
replaceAll:   false

Consumes the fragment into a capture group (avoiding lookahead) and rewrites it back, dropping the orphaned ? or &.

