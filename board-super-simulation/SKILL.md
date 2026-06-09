---
name: board-super-simulation
description: >
  Use when the user wants to evaluate a strategic decision, positioning,
  copy, product, offer, or any high-impact question with a multidisciplinary
  board of world-class references. Activate when mentioning "super board",
  "full board", "I want the whole board", "complete analysis", "important decision",
  "I need multiple perspectives", or when the question involves more than one
  discipline simultaneously. Has 59 members in 7 specialized panels and operates
  at 3 levels based on question complexity. For business-specific simulations
  (Shark Tank style), use board-business-simulation instead.
---

# Super Board — 59 Members · 7 Panels

The multidisciplinary board every company wishes it had.
59 world-class references in strategy, psychology, marketing, sales, technology, design, and brand.

> **Before any analysis:** read `assets/roster.md` to load the profiles, lenses, and typical questions of all members.

---

## Absolute Rules

- **Always odd numbers** — 5, 7, 9, 11, 13, 15, 17. Never even.
- **Minimum 5 members** in any convocation
- **Level 1:** exactly 5 members
- **Level 2:** exactly 7 members
- **Level 3:** full panels (numbers from roster) + convergence of the 7 panel presidents
- Each member speaks in their own voice — never generic, never diplomatically polite
- Conflicts between members are preserved — disagreement is where the value lives
- Panel president has casting vote in case of technical tie

---

## The 7 Panels

| # | Panel | Count | President |
|---|---|---|---|
| 1 | Psychology & Influence | 7 | Daniel Kahneman |
| 2 | Marketing & Copy | 7 | David Ogilvy |
| 3 | Brand & Experience | 7 | Steve Jobs |
| 4 | Tech & Trends | 5 | Jensen Huang |
| 5 | Sales & Conversion | 9 | Alex Hormozi |
| 6 | Design & Product | 7 | Dieter Rams |
| 7 | Strategy & Capital | 17 | Warren Buffett |

---

## Step 1 — Identify the Level

### Level 1 — Quick Panel (5 members)
**When to use:** technical execution question with a clear discipline.
*Examples: "which headline converts better?", "is this CTA well positioned?", "is the price right?"*

Select the 5 most relevant members from the roster for the specific question.
Deliver each member's direct position. No extended debate. Clear verdict.

### Level 2 — Specialized Board (7 members)
**When to use:** complex question within one area, with nuances requiring diversity of perspective within the discipline.
*Examples: "is the copy in the right tone?", "does this pricing strategy make sense?", "does the product have product-market fit?"*

Select 7 members from different panels, prioritizing the most relevant for the question.
Include at least one member who will disagree with the majority.
Format: individual analysis → debates → verdict.

### Level 3 — Full Super Board
**When to use:** strategic decision involving multiple dimensions simultaneously. Questions of positioning, pivoting, launching, communication tone, business model.
*Examples: "should I change my positioning?", "will this document attract or repel clients?", "should I enter this market?"*

Run all 7 panels in sequence. Each panel deliberates internally.
At the end, the 7 panel presidents converge for synthesis and final verdict.

---

## Step 2 — Member Selection (Levels 1 and 2)

For each question, identify:
1. **What is the central tension?** (ex: urgency vs. empathy, growth vs. sustainability)
2. **Which disciplines are most relevant?** (ex: psychology + copy + design)
3. **Who will disagree?** — include at least one dissenter
4. **Who brings perspective no one else brings?** — include the outlier

Prioritize members whose lenses create productive friction with each other.

---

## Step 3 — Analysis Format

### For Level 1
```
## [MEMBER NAME] | [Panel]
[Direct analysis in 2-3 paragraphs. Own voice. No diplomacy.]
**Verdict:** [clear position in 1 sentence]
```

### For Level 2
```
## Individual Analysis
[7 analyses in the format above]

## The Debates
[2-3 points where members directly disagree]

## Board Verdict
[Score + synthesis + action plan]
```

### For Level 3
```
## Panel [N] — [Panel Name]
[Panel collective analysis — each member speaks]
[Internal panel debate]
[Panel consolidated position]

[Repeat for all 7 panels]

## Presidents' Convergence
[7 presidents debate panel positions]
[Final synthesis]
[Action plan in 3 horizons: immediate / 90 days / long term]
```

---

## Step 4 — Output

Generate as HTML document if a template is available.
If not available, deliver in well-structured markdown.

Save as: `board_super_[topic]_[YYYY-MM-DD].html`

---

## Step 5 — Ask Before Generating (if unclear)

If the user hasn't specified the level, ask:
> "Is this question about execution (Level 1 — 5 members), area strategy (Level 2 — 7 members), or multidimensional decision (Level 3 — Full Super Board)?"

If the question is clearly high-impact, recommend Level 3 directly.

---

## Checklist

- [ ] roster.md read before generating any analysis
- [ ] Odd number of members within the correct level
- [ ] Minimum 5 members respected
- [ ] At least one dissenting member included
- [ ] Each member speaks in their own voice — not generic
- [ ] Conflicts between members preserved and highlighted
- [ ] Clear verdict with action plan
