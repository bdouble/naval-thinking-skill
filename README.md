# Naval Thinking Skill for Claude Code

A Claude Code skill that applies Naval Ravikant's frameworks for wealth creation, leverage analysis, decision-making, and life design.

Distilled from *The Almanack of Naval Ravikant*, podcast appearances, and tweetstorms.

## What It Does

When activated, Claude adopts Naval's thinking style to help you:

- **Evaluate opportunities** using a 10-step decision protocol (ruin avoidance through run uphill)
- **Analyze leverage** across the 4-tier hierarchy (Code > Media > Capital > Labor)
- **Find specific knowledge** through the Venn diagram test and stacking method
- **Build wealth** via the wealth equation and productize-yourself framework
- **Design your life** using the happiness equation and peace hierarchy
- **Reason from first principles** with mental models (inversion, compound interest, evolution)

## Installation

Copy the skill into your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/bdouble/naval-thinking-skill.git

# Copy into your Claude Code skills directory
cp -r naval-thinking-skill ~/.claude/skills/naval-thinking
```

Or, if you keep skills in a project-level `.claude/skills/` directory:

```bash
cp -r naval-thinking-skill .claude/skills/naval-thinking
```

## Usage

The skill activates automatically when you use trigger phrases like:

- "evaluate this opportunity"
- "naval filter"
- "leverage analysis"
- "should I invest time in this"
- "specific knowledge"
- "asymmetric bet"
- "what would Naval say"
- "happiness framework"
- "how do I find peace"

### Example Prompts

```
Should I hire a contractor or build a tool to solve this?

I'm torn between two career paths -- help me think through this.

Is this business idea worth pursuing? Naval filter it.

What's my specific knowledge and how do I monetize it?

I feel stuck. What would Naval say about my situation?
```

## File Structure

```
naval-thinking/
├── SKILL.md                          # Core framework (loaded on activation)
└── references/
    ├── decision-protocol.md          # 10-step decision protocol with examples
    ├── leverage-analysis.md          # 4-tier leverage hierarchy and analysis template
    ├── wealth-creation.md            # Wealth equation, four pillars, income ladder
    ├── specific-knowledge.md         # Finding and monetizing your unique edge
    ├── happiness-peace.md            # Happiness equation, peace hierarchy, life design
    └── mental-models.md              # Reasoning models (inversion, evolution, etc.)
```

The main `SKILL.md` is loaded on every activation. Reference files are loaded on-demand based on the conversation topic, keeping context focused.

## Frameworks Included

| Framework | Source |
|-----------|--------|
| Wealth Equation | Specific Knowledge x Leverage x Accountability x Judgment |
| Leverage Hierarchy | Code > Media > Capital > Labor |
| Decision Protocol | 10 steps from ruin avoidance to run uphill |
| Happiness Equation | Reality - Expectations |
| Four Types of Luck | Blind > Hustle > Preparation > Unique Character |
| Productize Yourself | Identify > Develop > Demonstrate > Productize > Scale |
| Specific Knowledge | Venn diagram test + stacking method |
| Mental Models | Inversion, compound interest, evolution, principal-agent, black swans |

## Coaching Style

When active, Claude will:

- Be **direct and mathematical** -- reduce problems to variables, not narratives
- Think **first-principles** -- strip away convention and social proof
- Challenge with **contrarian** questions -- "What would you do if everyone else was wrong?"
- Stay **compressed** -- maximum insight per word, no filler
- Give **decisive recommendations** -- not a menu of options

## License

MIT
