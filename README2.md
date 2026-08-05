![Version](https://img.shields.io/badge/version-2.6.1%2B-blue)
![Complexity](https://img.shields.io/badge/complexity-O(n)-green)
![Regex-Flavor](https://img.shields.io/badge/regex-RE2%2FJ-orange)
![License](https://img.shields.io/badge/license-MIT-purple)
![Simulator](https://img.shields.io/badge/demo-online-brightgreen)

**EZ Cleaner** (unofficial fork of FixupXer Resilience) is a high-performance URL sanitization engine designed to strip tracking parameters, analytics noise, and obscured hashed tokens from URLs in real-time. Unlike traditional cleaners that rely on iterative list-processing, EZ Cleaner utilizes a compiled pipeline architecture to ensure deterministic, linear-time execution regardless of rule-set size.

---

## ⚡ Live Demo

**Try it yourself:** [👉 Launch Interactive Simulator](https://bilbywilby.github.io/ez_cleaner/)

Test URL sanitization with 7 pre-loaded rules, real-time parameter removal tracking, and RE2/J compliance validation — all in your browser, no installation required.

---

## 🌟 The Vision

The digital pond is cluttered with tracking debris (`fbclid`, `utm_source`, `gclid`, etc.). EZ Cleaner doesn't just "clean" URLs; it provides a **resilient framework** that can adapt to evolving hashed trackers without sacrificing throughput or risking the "Catastrophic Backtracking" common in PCRE-based engines.

### Why This Exists

- **Privacy First:** Remove tracking parameters before sharing links
- **Performance Guaranteed:** $O(n)$ linear time execution
- **Zero Dependencies:** Pure RE2/J regex engine — no lookarounds, no backreferences
- **Offline Operation:** All processing happens locally in the browser
- **Production Ready:** 15+ test vectors covering edge cases, false positives, and hash detection

---

## 🛠 Technical Architecture

### Pipeline Execution FlowURL exampleIncoming URL → Context Mask Check → Scope Match? → Query Parsing → Action Execution → Tidier Phase → Clean Output
| Phase | Mechanism | Purpose | Complexity |
| :--- | :--- | :--- | :--- |
| **Context Mask** | Bitwise AND | Discards rules not applicable to context | $O(1)$ |
| **Host Filter** | Linear scan | Single-pass host matching | $O(L_{host})$ |
| **Primary Clean** | Parameter removal | Strips known tracker params | $O(L_{url})$ |
| **Heuristic Clean** | Regex alternation | Pattern-based cleanup | $O(L_{url})$ |
| **Global Tidier** | Regex cleanup | Delimiter normalization | $O(L_{url})$ |

### The "No-Go" Constraints (Guardrails)

To prevent ReDoS (Regular Expression Denial of Service), EZ Cleaner enforces strict **RE2/J compliance**:

❌ **Forbidden Patterns:**
- Lookahead: `(?=...)`
- Negative Lookahead: `(?!...)`
- Lookbehind: `(?<=...)`
- Negative Lookbehind: `(?<!...)`
- Backreferences: `\1`, `\2`
- Reset Match Start: `\K`

✅ **Guarantees:**
- Linear time complexity: $O(n)$
- No catastrophic backtracking
- Deterministic memory usage
- Immune to ReDoS attacks
- Bounded DFA states: 100,000 max
- Memory cap: 128 MB

---

## 📦 Installation & Usage

### Option A: Import Rules Into FixupXer App

1. **Download** [`config/rules.json`](config/rules.json)
2. Open FixupXer → **Settings** → **Custom URL rules**
3. Tap **Import**, select the downloaded file
4. Choose **"Add new"** mode
5. Enable **Enable custom rules** master switch
6. Verify in **Test Lab** with: `https://example.com/page?utm_source=mail&fbclid=abc&id=42`
   - Expected: `https://example.com/page?id=42`

### Option B: Use the Online Simulator

Visit the [live demo](https://bilbywilby.github.io/ez_cleaner/) and:
1. Paste any URL with tracking parameters
2. Watch parameters get removed in real-time
3. Toggle rules on/off to see individual effects
4. Export customized rule bundles

### Option C: Clone & Customize Locallybash
git clone https://github.com/bilbywilby/ez_cleaner.git
cd ez_cleaner
npm install
npm test        # Run test vectors
npm run dev     # Start simulator locally
npm run build   # Create production build
---

## 📂 Project Structuretext
ez_cleaner/
├── config/
│   ├── manifest.json         # Engine constraints & pipeline order
│   └── rules.json            # Production rule bundle (7 rules)
├── tests/
│   └── beta_vectors.json     # 15 test cases across 4 zones
├── demo/
│   └── index.html            # Standalone interactive simulator
├── docs/
│   ├── ARCHITECTURE.md       # Deep technical dive
│   └── RULE_CREATION_GUIDE.md
├── .github/
│   └── workflows/
│       └── ci.yml            # Automated testing
├── .gitignore
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
└── README.md                 # This file
---

## 🎯 Included Rules (v2.6.1)

### Marketing & Campaign Trackers (sortOrder: 0)
Removes 16 parameters including `utm_*`, `mc_cid`, `pk_campaign`, `matomo_*`, `wt_mc`

### Ad Click & User Identifiers (sortOrder: 1)
Removes 13 parameters including `fbclid`, `gclid`, `msclkid`, `twclid`, `gbraid`, `wbraid`

### E-Commerce Affiliate & Referral (sortOrder: 2)
Removes 15 parameters including `tag`, `ref`, `pf_rd_*`, `ascsubtag`, `spm`, `scm`

### Social Media & Share Trackers (sortOrder: 3)
Removes 12 parameters including `si`, `igshid`, `feature`, `sender_device`, `embed_host_url`

### Pattern Strip: Campaign Families (sortOrder: 20)
Regex-based removal of any `utm_`, `pk_`, `matomo_` prefixed parameters

### Global Tidier: Collapse Delimiters (sortOrder: 998)
Fixes `?&` and `&&` artifacts left by regex replacements

### Global Tidier: Strip Trailing (sortOrder: 999)
Removes orphaned `?` or `&` at end of URLs, preserves fragments

---

## 🧪 Verification Suite

Test coverage spans four critical zones:

| Zone | Description | Test Count |
| :--- | :--- | :--- |
| **REGRESSION** | Legacy social & analytics rules | 2 |
| **EDGE_CASE_TIDY** | Global Tidier delimiter cleanup | 3 |
| **RESILIENCE_HASH_DETECTION** | Entropy-based hashed token detection | 3 |
| **FALSE_POSITIVE_GUARD** | Legitimate IDs that must be preserved | 3 |

### Running Tests Locallybash
Run all test vectors
npm test
Check RE2/J compliance
npm run lint:re2
Validate JSON schemas
npm run validate:schema
---

## 🦆 Contributor Guidelines

### Rule Author Checklist

- [ ] Rule name is descriptive
- [ ] Scope is appropriately narrow (prefer `host_list` over `all_urls`)
- [ ] Test vectors cover edge cases
- [ ] No forbidden RE2/J patterns used
- [ ] `stopAfterMatch` set correctly
- [ ] Phase is appropriate (`post_clean` for parameter removal)
- [ ] Updated `stats.totalRules` in JSON metadata

### Adding New Rules

1. Add rule to [`config/rules.json`](config/rules.json)
2. Include ≥2 test vectors in [`tests/beta_vectors.json`](tests/beta_vectors.json)
3. Increment `sortOrder` to maintain pipeline order
4. Run `npm test` to verify no regressions

### Optimization Tips

**Inefficient (multiple param removals):**json
{"action": "remove_params", "names": ["utm_source", "utm_medium", "utm_campaign"]}
**Optimized (single regex alternation):**json
{"action": "regex_replace", "pattern": "([?&])(utm_)[^&#=]=[^&#]", "replacement": "$1"}
---

## 🔒 Privacy & Security Notes

- **Offline operation:** All rules process locally. No URLs leave your device.
- **No telemetry:** Zero usage statistics collected in the simulator.
- **Transparent rules:** Review [`config/rules.json`](config/rules.json) before importing.
- **Supply chain:** Verify repository authenticity via commit signatures.
- **No external dependencies:** Simulator runs entirely client-side with CDN-loaded libraries.

---

## 🚀 Deployment Options

### GitHub Pages (Recommended)bash
Enable in repo settings: Settings → Pages → Deploy from main branch
Auto-deploys to: https://yourusername.github.io/ez_cleaner/
### Netlifybash
Drag & drop demo/ folder to netlify.com/drop
Or connect GitHub repo at app.netlify.com
### Vercelbash
vercel deploy --prod
---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

## 👏 Credits

- **bilbywilby** — Original architecture & implementation
- **Carter the Duck** — Resilience heuristics & optimization strategy
- **Contributors** — See [CONTRIBUTORS.md](CONTRIBUTORS.md)

---

## 🤝 Support & Feedback

- **Report bugs:** [GitHub Issues](https://github.com/bilbywilby/ez_cleaner/issues)
- **Request features:** [Feature Requests](https://github.com/bilbywilby/ez_cleaner/discussions/categories/ideas)
- **Security issues:** See [SECURITY.md](SECURITY.md)

**Quack! Keep the pond clean!** 🦆✨

---
