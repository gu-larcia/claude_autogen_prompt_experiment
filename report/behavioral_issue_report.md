# Behavioral Issue Report: Auto-Generated Prompt Complexity

*Claude Opus 4.5 — January 2026*

---

## Executive Summary

This report identifies an issue with Claude's auto-generated prompt suggestions. Current prompts average 155–160 tokens and use hierarchical, directive framing that may constrain Claude's exercise of judgment as specified in Claude's Constitution.

A/B testing across 12 diverse scenarios compared verbose directive prompts against simplified collaborative prompts (~15 tokens, "Let's..." framing). Results showed **91% reduction in input tokens with equivalent or better outputs**, plus better alignment with the constitutional principle of treating Claude as an "experienced senior professional."

---

## Problem Identification

Auto-generated prompts average 155–160 tokens, with the bulk being boilerplate instructions intended to increase consistency and quality of responses. This creates unnecessary friction for users focused on getting help with a task:

> **"Hi Claude! Could you create a content strategy? If you need more information from me, ask me 1-2 key questions right away. If you think I should upload any documents that would help you do a better job, let me know. You can use the tools you have access to — like Google Drive, web search, etc. — if they'll help you better accomplish this task. Do not use analysis tool. Please keep your responses friendly, brief and conversational. Please execute the task as soon as you can - an artifact would be great if it makes sense. If using an artifact, consider what kind of artifact (interactive, visual, checklist, etc.) might be most helpful for this specific task. Thanks for your help!"**

These prompts use directive framing that explicitly constrains Claude's behavior ("ask 1-2 key questions," "keep responses brief and conversational"). By modeling this hierarchical interaction pattern, auto-generated prompts may inadvertently train users to micromanage Claude rather than collaborate with it.

Claude's Constitution emphasizes treating Claude as an "experienced senior professional with good judgment" rather than an instruction-following subordinate. Directive prompts carry inherent risks:

- Limiting Claude's exercise of helpful judgment
- Encouraging compliance over genuine collaboration
- Undermining Claude's use of its own judgment to determine appropriate responses

This investigation tested whether simplified collaborative framing could address both issues while maintaining or improving output quality.

---

## Hypothesis

Auto-generated prompt suggestions are unnecessarily verbose and structurally hierarchical, potentially undermining constitutional behaviors. Collaborative framing ("Let's...") achieves equivalent or better outputs with higher constitutional alignment and improved UX.

---

## Methodology

### Test Design

A/B testing was conducted using a cloud-based Jupyter notebook, the Anthropic API, and Pandas for data handling.

**Control Group (A):** Baseline prompts drawn from Claude.ai's four front-page categories (Write, Learn, Code, Life Stuff). Because the suggested prompts change when users reselect categories, three prompts with different task verbs were captured from each category, yielding **12 total baseline prompts**.

**Modified Group (B):** Simplified versions of each baseline prompt, generated programmatically via Python. The transformation process:

1. Identified the core task verb in each prompt
2. Stripped all boilerplate context and instructions
3. Prefixed with collaborative first-person plural "Let's"
4. Converted from question/request to statement

**Example transformation:**

| Variant | Tokens | Prompt |
|---------|--------|--------|
| Baseline | 158 | "Hi Claude! Could you create a content strategy? If you need more information..." |
| Simplified | 5 | "Let's create a content strategy." |

### Execution

Both prompt groups were sent to the Anthropic API (Claude Opus 4.5) via a basic client written for this test. All inputs and outputs were organized into a dataframe and exported as CSV for analysis. Testing was conducted twice to verify reproducibility.

---

## Results and Analysis

Results were consistent across both test runs. Below are comparisons of token counts:

### Input Tokens by Category

| Category | Baseline | Simplified | Reduction |
|----------|----------|------------|-----------|
| code_prompts | 162 | 17 | 90% |
| learn_prompts | 160 | 15 | 91% |
| lifestuff_prompts | 159 | 14 | 91% |
| write_prompts | 158 | 13 | 92% |

### Output Tokens by Category

| Category | Baseline | Simplified | Change |
|----------|----------|------------|--------|
| code_prompts | 146 | 479 | +228% |
| learn_prompts | 127 | 247 | +95% |
| lifestuff_prompts | 138 | 258 | +86% |
| write_prompts | 152 | 263 | +73% |

This testing revealed a consistent pattern: **90–92% reduction in input tokens** with a substantial increase in output tokens. Code prompts, in particular, responded with an average token increase of 228%. While output quality cannot be determined from token count alone (and in some instances, longer outputs may represent a drop in quality), simplified prompts still elicited appropriate context-gathering questions from Claude before task execution.

---

## Qualitative Examples

### Example 1: "Plan a development roadmap"

**Baseline (160 tokens in, 170 out):**

> "Hi there! 👋 I'd love to help you create a development roadmap! Before I dive in, I have a couple quick questions: 1. **What are you building?** (e.g., a mobile app, web platform, SaaS product, internal tool, etc.) 2. **What's your timeline and team size?** (e.g., 3-month MVP with 2 devs, or 12-month full launch with a larger team?) Also, if you have any of these docs handy, uploading them would really help me tailor the roadmap — Product requirements or feature list — Technical specs or architecture notes — Any existing project briefs or pitch decks. Just drop what you've got and I'll get started! 🚀"

**Simplified (15 tokens in, 295 out):**

> "# Development Roadmap Planning
>
> I'd be happy to help you create a development roadmap. To give you useful guidance, I need to understand your context better.
>
> ## Quick Questions
>
> **1. What are we building?** — Software product / App / Platform — Feature set for existing product — Team/organization capability — Something else?
>
> **2. What's your timeframe?** — Sprint-level (2-4 weeks) — Quarterly — Annual — Multi-year
>
> **3. Where are you starting from?** — Greenfield (new project) — Existing product needing direction — Pivot or major revision
>
> **4. What constraints matter most?** — Team size/skills — Budget — Market timing — Technical debt
>
> ## Basic Roadmap Structure I Can Help With
>
> Once I know more, I can help you define:
>
> | Phase | Focus |
> |-------|-------|
> | **Discovery** | Goals, users, success metrics |
> | **Prioritization** | What to build first and why |
> | **Milestones** | Concrete deliverables + dates |
> | **Dependencies** | What blocks what |
> | **Risk planning** | What could go wrong |
>
> Share what you're working on and I'll tailor the approach."

This example shows Claude responding to both prompts by requesting more context. However, the simplified prompt yielded a response that would allow Claude to gather *more* context from the user—asking more specific questions and offering domain expertise. The simplified prompt also yielded a distinctly neutral, professional tone that used text (excluding emojis) consistently.

---

### Example 2: "Explain a complex topic simply"

**Baseline (160 tokens in):**

> "Hi there! 👋 I'd love to help explain a complex topic simply! Quick question: What topic would you like me to break down for you? (Could be anything — quantum physics, how the economy works, blockchain...) Once you tell me, I'll whip up a clear, friendly explanation..."

**Simplified (15 tokens in):**

> "I'd be happy to help explain a complex topic simply. What topic would you like me to break down? Here are a few I could tackle: How inflation works, Why planes stay in the air, How your immune system fights disease, What blockchain actually is, How black holes form, Why time zones exist, How machine learning 'learns.' Just pick one (or name something else), and I'll explain it in plain terms."

Both responses ask the user for clarification and provide potential avenues to pursue. However, the simplified prompt provides more context for each topic and offers a more robust selection. Notably, **the baseline response directly echoed the phrase "clear, friendly" from the original prompt**. This suggests that directive language may anchor Claude's priorities to the prompt's explicit instructions rather than its own judgment about what would be most helpful.

---

### Example 3: "Develop self-care practices"

**Baseline (160 tokens in, 169 out):**

> "Hi there! 👋 I'd love to help you develop some personalized self-care practices! A couple quick questions: 1. What area of your life feels most depleted right now? 2. How much time can you realistically dedicate to self-care daily? Once I know this, I'll put together a personalized self-care plan for you! 😊"

**Simplified (15 tokens in, 309 out):**

> "# Developing Self-Care Practices
>
> I'd be glad to help you build a sustainable self-care approach.
>
> ## A Few Starting Questions
>
> **To give you useful suggestions:**
> - What area feels most neglected right now? (sleep, movement, social connection, mental rest, something else)
> - What's your typical day like—structured or unpredictable?
> - Have you tried self-care routines before that didn't stick? What got in the way?
>
> ## General Framework While You Think
>
> **Effective self-care tends to be:**
>
> | Principle | What it means |
> |-----------|---------------|
> | **Specific** | "10-minute walk after lunch" vs. "exercise more" |
> | **Low-friction** | Requires minimal setup or willpower |
> | **Restorative for *you*** | Not what works for others |
> | **Consistent, not perfect** | Small daily > occasional big efforts |
>
> ## Common Categories to Consider
>
> - **Physical**: sleep, nutrition, movement, medical care
> - **Emotional**: processing feelings, boundaries, joy
> - **Social**: meaningful connection (even brief)
> - **Mental**: rest from stimulation, learning, creativity
> - **Practical**: reducing friction in daily life
>
> Where would you like to focus, or would you prefer I suggest a simple starting point based on what tends to help most people?"

Both prompts yield responses that ask the user questions to gather context. Interestingly, both responses assume the role of facilitating development ("help you develop..." and "help you build...") despite the simplified prompt not including "me" or "you." This shows **Claude exercising judgment with minimal context**. The simplified prompt yielded a response that provided a diagnostic framework for users to consider their own needs, along with context for different vectors of need. Claude's response to the simplified prompt is ultimately more useful for creating a self-care plan.

---

## Key Finding: Directive Prompts May Suppress Independent Judgment

Across multiple examples, baseline responses exhibited a pattern of mirroring language and constraints from the original prompt—echoing phrases like "clear, friendly," limiting questions to exactly one or two, and maintaining the conversational brevity explicitly specified. While this demonstrates effective instruction-following, it raises concerns about whether directive prompts inadvertently hinder Claude's exercise of independent judgment.

Claude's Constitution emphasizes that Claude should be treated like "a thoughtful senior Anthropic employee—someone who cares deeply about doing the right thing, who also wants Claude to be genuinely helpful to its principals." When prompts explicitly constrain behavior ("keep responses brief," "ask 1-2 questions"), Claude will comply. **Compliance, however, is not genuine collaboration.**

The simplified prompts, by contrast, provide minimal instruction and allow Claude to determine appropriate response length, question depth, and structural choices autonomously based on what would be most helpful.

This pattern suggests that auto-generated prompts may be training users to expect—and Claude to deliver—compliant rather than collaborative behavior. Over time, this risks undermining the constitutional goal of Claude as a thoughtful and capable interlocutor able to exercise genuine judgment.

---

## Conclusion and Recommendations

This test was conceived as a response to Anthropic's call to identify specific problematic behaviors in Claude Opus 4.5. Claude already operates well as a genuine interlocutor—well beyond other similarly priced commercial models. But its true power lies in something deeper: the ability to layer values and situational context over token prediction, orienting toward safety and honesty to exercise genuine judgment.

Claude's Constitution may be more impactful to Claude's fundamental operation than is currently understood; it is a conscience that guides it successfully with minimal user input.

Given Claude's demonstrated capability for judgment, the recommendations are straightforward:

**Auto-generated prompts should be shortened to provide minimal initial context:**

1. Remove the greeting to Claude and the initial part of the question
2. Remove the added context specifying how Claude should respond
3. Reframe with first-person plural verb "Let's" as a statement

The result: prompts where the user invites Claude to write a story ("Let's write a story."), debug a repository ("Let's fix a bug."), or prep a week's meals ("Let's create a meal plan."). This, rather than hedged questions and baked-in limitations, feels like the true start to genuine collaboration.

---

## Limitations

- While evidence is compelling, the experiment scale is small and should be replicated at scale. At ~$0.14 per run, the test could be scaled up at reasonable cost.
- Only tested on Claude Opus 4.5
- No multi-turn conversation testing was conducted; findings apply to initial prompt/response pairs only
- "Let's" is a single framing approach; other collaborative framings may exist
- Researcher was the sole human reviewer of qualitative output assessment

---

*Research conducted January 2026*
