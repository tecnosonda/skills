# Stop Slop

A skill for removing AI-generated writing patterns from prose. Teaches Claude and other language models to identify and eliminate predictable AI tells, replacing them with clear, authentic human voice.

**Author:** Hardik Pandya
**GitHub:** [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop)
**License:** MIT
**Stars:** 2.8k+

---

## Overview

Stop Slop is a comprehensive guide for identifying and eliminating three categories of AI-generated writing patterns:

1. **Problematic Phrases** - Throat-clearing openers, emphasis crutches, business jargon, excessive adverbs, vague declaratives, meta-commentary
2. **Structural Patterns** - Binary contrasts, negative listings, dramatic fragmentation, rhetorical setups, passive voice
3. **Sentence-Level Issues** - Wh- starters, em dashes, staccato fragmentation, inanimate subjects performing human actions

---

## What Problem Does It Solve?

Modern AI language models (including Claude) produce text with predictable patterns. These patterns are recognizable as "AI slop" because they:

- Use filler language instead of getting to the point
- Employ false suspense through binary contrasts and rhetorical questions
- Obscure agency through passive voice and false agency
- Hedge claims unnecessarily
- Stack dramatic fragments for fake profundity
- Announce importance rather than demonstrating it

Stop Slop teaches you to recognize these patterns and rewrite them for clarity and authenticity.

---

## Files in This Skill

- **SKILL.md** - Complete editing guide with 8 core rules, evaluation framework, and examples
- **references/phrases.md** - Comprehensive list of weak phrases across 8 categories
- **references/structures.md** - Detailed guide to problematic writing structures
- **references/examples.md** - 12 before/after examples showing real improvements
- **README.md** - This file

---

## Quick Start

### The 8 Core Rules

1. **Eliminate filler language** - Remove throat-clearing, emphasis crutches, all adverbs
2. **Avoid formulaic patterns** - No binary contrasts, negative listings, dramatic fragmentation
3. **Employ active voice** - Every sentence needs a human agent
4. **Demonstrate specificity** - Replace vague statements with concrete details
5. **Ground readers in scenes** - Direct address over distant narration
6. **Create rhythmic variety** - Alternate sentence lengths, avoid stacking em-dashes
7. **Respect reader intelligence** - Present facts plainly, no excessive scaffolding
8. **Remove quotable moments** - Rewrite sentences that read like pull-quotes

### Quick Assessment Checklist

When reviewing prose, check for:

- [ ] Adverbs (cut all -ly words)
- [ ] Passive voice (name the agent)
- [ ] Inanimate subjects performing actions
- [ ] Wh- openers
- [ ] Throat-clearing phrases
- [ ] Binary contrasts
- [ ] Sentence length monotony
- [ ] Paragraph endings that set up next paragraph
- [ ] Em-dashes
- [ ] Vague declarations
- [ ] Narrative distance
- [ ] Meta-commentary

---

## Evaluation Framework

Rate prose 1-10 on each dimension:

| Dimension | Definition | Red Flag |
|-----------|-----------|----------|
| **Directness** | Gets to the point immediately | Circles around, announces rather than states |
| **Rhythm** | Sentence lengths vary naturally | All sentences same length or staccato stacking |
| **Trust** | Respects reader intelligence | Over-explains, softens, adds padding |
| **Authenticity** | Sounds human | Performative, manufactured, reads like a pull-quote |
| **Density** | Every word is necessary | Filler, scaffolding, emphasis crutches |

**Scoring:** 35+/50 = acceptable, 40+/50 = good, 45+/50 = strong

Scores below 35/50 warrant revision.

---

## Common Patterns & Quick Fixes

### Binary Contrasts
**Before:** "It's not X, it's Y"
**After:** "It's Y"

### Throat-Clearing
**Before:** "Here's the thing: [statement]"
**After:** "[Statement]"

### Rhetorical Setups
**Before:** "What if I told you that [X]?"
**After:** "[X]"

### False Agency
**Before:** "Complaints become fixes"
**After:** "We fix complaints"

### Dramatic Fragmentation
**Before:** "Speed. Quality. Cost. You can only pick two."
**After:** "Speed, quality, cost—pick two."

### Passive Voice
**Before:** "Mistakes were made"
**After:** "We made mistakes"

### Vague Declarations
**Before:** "The stakes are high"
**After:** "[Specific example showing stakes]"

### Three-Item Lists (AI Default)
**Before:** "Speed, quality, and cost"
**After:** Use 2 items (punchy) or 4+ items (substantive)

---

## How to Use This Skill

### In Claude Code
Add this folder as a skill, then reference the rules when:
- Editing or reviewing prose
- Drafting content that needs to sound human
- Catching your own AI tells
- Training yourself to recognize patterns

### In Claude Projects
Upload SKILL.md and references to your knowledge base for context-aware feedback.

### In Custom Instructions
Copy the 8 core rules into your system prompt for writing tasks.

### Via API
Include SKILL.md in system prompts for text processing pipelines.

### Personal Use
Use the Quick Assessment Checklist on your own writing to identify weak patterns before publishing.

---

## Examples

### Example 1
**Before:** "Here's the thing: building products is hard. Not because the technology is complex. Because people are complex. Let that sink in."

**After:** "Building products is hard. Technology is manageable. People aren't."

**Issues fixed:** Throat-clearing opener, binary contrast, emphasis crutch, dramatic fragmentation

### Example 2
**Before:** "What if I told you that the best teams don't optimize for productivity? Here's what I mean: they optimize for learning."

**After:** "The best teams optimize for learning, not productivity."

**Issues fixed:** Rhetorical setup, announcement scaffolding, announcement

### Example 3
**Before:** "Innovation is driven by our culture. Mistakes are seen as opportunities. This is built into how we operate."

**After:** "We innovate by experimenting. We learn from mistakes. We've built this into how we operate."

**Issues fixed:** False agency, passive voice throughout

See **references/examples.md** for 12 complete before/after examples.

---

## Pattern Recognition

Once you internalize these rules, AI slop becomes obvious:

- **AI default:** "Here's the thing:" / "Let that sink in" / Em-dash stacking / Exactly 3 items
- **AI default:** Binary contrasts / Rhetorical setups / Announcements
- **AI default:** Passive voice / False agency / Vague declarations
- **Human writing:** Direct statements / Active voice / Concrete details / No filler

---

## Why This Matters

As AI becomes ubiquitous, the ability to:
1. Recognize AI-generated writing patterns
2. Eliminate them from your own work
3. Teach others to do the same

...becomes increasingly valuable. This skill teaches all three.

---

## Integration with Other Skills

Stop Slop works well alongside:
- **Code review skills** - Many similar patterns appear in code comments and documentation
- **Content creation skills** - Eliminates marketing jargon and false emphasis
- **Technical writing** - Removes hedging from specs and documentation
- **Email writing** - Cuts unnecessary scaffolding from messages
- **Copywriting** - Improves authenticity and directness

---

## FAQ

**Q: Does this apply to all writing?**
A: Yes. The patterns are universal across marketing copy, technical writing, email, fiction, and nonfiction. The evaluation framework is always the same.

**Q: Can I use Stop Slop on code?**
A: Partially. Code comments, docstrings, and documentation benefit greatly. The structural rules (binary contrasts, false agency, passive voice) appear in technical writing. See **anti-slop-skill** for code-specific patterns.

**Q: How long does it take to internalize these rules?**
A: Reading through SKILL.md takes 20 minutes. Recognizing patterns in others' writing takes a few days of practice. Eliminating them from your own writing takes 2-3 weeks of consistent application.

**Q: Can I use this with other AI models?**
A: Yes. The patterns are consistent across GPT-4, Claude, Gemini, and other LLMs. Include SKILL.md in system prompts to help any model generate better prose.

---

## Resources

- **GitHub Repository:** https://github.com/hardikpandya/stop-slop
- **Article:** "Stop Slop: A Claude Skill for Stripping Robotic AI Writing Patterns" by Artem Daniliants
- **Related Skills:**
  - [anti-slop-skill](https://github.com/DataWhisker/anti-slop-skill) - For detecting slop in code and code reviews
  - [deslop](https://github.com/stephenturner/skill-deslop) - For scientific writing de-AI-ification
  - [desloppify](https://github.com/peteromallet/desloppify) - For making slop code well-engineered

---

## License

MIT License - Free to use, modify, and distribute.

---

## Credits

Created by Hardik Pandya. Used by 2,800+ developers and writers on GitHub.

Last updated: 2024
