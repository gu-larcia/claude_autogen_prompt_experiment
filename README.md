# Collaborative Prompting Research

**Do simplified prompts work as well as verbose ones?**

This repository contains research comparing Claude's auto-generated prompt suggestions (~160 tokens of directive instructions) against simplified collaborative prompts (~15 tokens using "Let's..." framing).

**Key Finding:** Simplified prompts achieved **91% reduction in input tokens** with equivalent or better output quality, while better aligning with Claude's constitutional principles.

---

## Quick Results

| Metric | Baseline | Simplified | Change |
|--------|----------|------------|--------|
| Avg. input tokens | 160 | 15 | **-91%** |
| Avg. output tokens | 141 | 311 | +120% |
| Output quality | Good | Good–Better | ✓ |

The simplified prompts allowed Claude to exercise independent judgment rather than comply with explicit constraints, resulting in more comprehensive and structured responses.

---

## Background

Claude.ai's front page offers auto-generated prompt suggestions like:

> "Hi Claude! Could you create a content strategy? If you need more information from me, ask me 1-2 key questions right away. If you think I should upload any documents..."

These prompts average 155–160 tokens, mostly boilerplate instructions. This research tested whether the same tasks could be accomplished with:

> "Let's create a content strategy."

---

## Repository Structure

```
collaborative-prompting-research/
├── README.md                           # This file
├── report/
│   └── behavioral_issue_report.md      # Full analysis and findings
├── data/
│   ├── ab_test_results.csv             # Raw test data (48 rows, 2 runs)
│   └── summary_statistics.csv          # Aggregated metrics by category
└── notebooks/
    └── prompt_ab_test.ipynb            # Reproducible test code
```

---

## Key Findings

### 1. Massive Token Reduction

Simplified prompts reduced input tokens by 90–92% across all categories:

| Category | Baseline Tokens | Simplified Tokens | Reduction |
|----------|-----------------|-------------------|-----------|
| Write | 158 | 13 | 92% |
| Learn | 160 | 15 | 91% |
| Code | 162 | 17 | 90% |
| Life Stuff | 159 | 14 | 91% |

### 2. Equivalent or Better Outputs

Despite receiving 10× less instruction, Claude produced more comprehensive responses:

- More structured formatting (headers, tables, frameworks)
- More thorough context-gathering questions
- Better use of domain expertise
- Professional tone without explicit instruction

### 3. Constitutional Alignment

Baseline prompts contained explicit constraints ("ask 1-2 questions," "keep responses brief"). Claude complied—but compliance isn't collaboration.

Simplified prompts let Claude exercise judgment about:
- How many questions to ask
- What structure to use
- What level of detail to provide

This aligns with Claude's Constitution, which emphasizes treating Claude as "an experienced senior professional with good judgment."

---

## Methodology

**Test Design:**
- 12 prompt pairs across 4 categories (Write, Learn, Code, Life Stuff)
- Each pair: baseline (verbose) vs. simplified ("Let's...")
- Model: Claude Opus 4.5
- Two independent test runs for reproducibility

**Transformation Process:**
```
Baseline:  "Hi Claude! Could you [task]? If you need more information..."
           ↓
Simplified: "Let's [task]."
```

**Metrics Collected:**
- Input/output token counts
- Response latency
- Stop reason
- Full response text for qualitative analysis

---

## How to Reproduce

### Prerequisites

- Python 3.8+
- Anthropic API key

### Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/collaborative-prompting-research.git
cd collaborative-prompting-research

# Install dependencies
pip install anthropic pandas

# Set your API key
export ANTHROPIC_API_KEY='your-key-here'
```

### Run the Test

```bash
cd notebooks
jupyter notebook prompt_ab_test.ipynb
```

Or run in Google Colab—see notebook for Colab-specific setup.

**Estimated Cost:** ~$0.07 per test run (24 API calls)

---

## Example Comparison

**Task:** Plan a development roadmap

**Baseline Response** (160 tokens in → 170 out):
> "Hi there! 👋 I'd love to help you create a development roadmap! Before I dive in, I have a couple quick questions: 1. What are you building? 2. What's your timeline and team size? ..."

**Simplified Response** (15 tokens in → 295 out):
> "# Development Roadmap Planning
>
> I'd be happy to help you create a development roadmap. To give you useful guidance, I need to understand your context better.
>
> ## Quick Questions
> **1. What are we building?** — Software product / App / Platform — Feature set for existing product...
>
> ## Basic Roadmap Structure I Can Help With
> | Phase | Focus |
> |-------|-------|
> | Discovery | Goals, users, success metrics |
> | Prioritization | What to build first and why |
> ..."

The simplified prompt yielded a more structured response with a diagnostic framework, specific options for each question, and a preview of what Claude could help build.

---

## Recommendations

Based on this research, auto-generated prompts could be improved by:

1. **Removing greetings and hedging** — Claude doesn't need "Hi Claude!" or "Thanks for your help!"
2. **Removing behavioral constraints** — Let Claude decide response length and structure
3. **Using collaborative framing** — "Let's [task]." instead of "Could you [task]?"

This approach treats Claude as a capable collaborator rather than an instruction-following assistant.

---

## Limitations

- Small sample size (12 prompt pairs, 2 runs)
- Single model tested (Claude Opus 4.5)
- Initial prompt/response only (no multi-turn testing)
- Single researcher qualitative assessment
- "Let's" is one framing; others may work equally well

---

## Files

| File | Description |
|------|-------------|
| `report/behavioral_issue_report.md` | Full 2,500-word analysis with examples |
| `data/ab_test_results.csv` | Raw data: 48 prompt/response pairs |
| `data/summary_statistics.csv` | Aggregated metrics by category |
| `notebooks/prompt_ab_test.ipynb` | Documented, reproducible test code |

---

## Citation

If you use this research, please cite:

```
Collaborative Prompting Research: A/B Testing Simplified vs. Directive Prompts
January 2026
https://github.com/yourusername/collaborative-prompting-research
```

---

## License

MIT License — see LICENSE file for details.

---

*Research conducted January 2026 using Claude Opus 4.5*
