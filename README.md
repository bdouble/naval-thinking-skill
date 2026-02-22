# Naval Thinking Skill for Claude Code

A Claude Code plugin that applies Naval Ravikant's frameworks for wealth creation, leverage analysis, decision-making, and life design.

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

### Option 1: Install from Marketplace (Recommended)

Add the marketplace and install the plugin from within Claude Code:

```
/plugin marketplace add bdouble/naval-thinking-skill
/plugin install naval-thinking@naval-thinking
```

To update later:

```
/plugin marketplace update
```

### Option 2: Install from GitHub directly

You can also install the plugin directly using the GitHub repository:

```
/plugin install --source github bdouble/naval-thinking-skill
```

### Option 3: Install from local clone

Clone the repo and add it as a local plugin:

```bash
git clone https://github.com/bdouble/naval-thinking-skill.git
```

Then from within Claude Code:

```
/plugin install --source local ./naval-thinking-skill
```

### Option 4: Manual installation (Claude Desktop or zip file)

If you're using the Claude Desktop app or prefer manual installation:

1. **Download** the repository as a zip file from [GitHub](https://github.com/bdouble/naval-thinking-skill/archive/refs/heads/main.zip)
2. **Unzip** the archive
3. **Copy** the contents into your Claude skills directory:

```bash
# Create the skills directory if it doesn't exist
mkdir -p ~/.claude/skills/naval-thinking

# Copy the skill files
cp -r naval-thinking-skill-main/skills/naval-thinking/* ~/.claude/skills/naval-thinking/
```

Or for project-level installation:

```bash
mkdir -p .claude/skills/naval-thinking
cp -r naval-thinking-skill-main/skills/naval-thinking/* .claude/skills/naval-thinking/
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
naval-thinking-skill/
├── .claude-plugin/
│   ├── plugin.json                       # Plugin manifest
│   └── marketplace.json                  # Marketplace catalog
├── skills/
│   └── naval-thinking/
│       ├── SKILL.md                      # Core framework (loaded on activation)
│       └── references/
│           ├── decision-protocol.md      # 10-step decision protocol with examples
│           ├── leverage-analysis.md      # 4-tier leverage hierarchy and analysis template
│           ├── wealth-creation.md        # Wealth equation, four pillars, income ladder
│           ├── specific-knowledge.md     # Finding and monetizing your unique edge
│           ├── happiness-peace.md        # Happiness equation, peace hierarchy, life design
│           └── mental-models.md          # Reasoning models (inversion, evolution, etc.)
├── LICENSE
└── README.md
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

## Inspired By

This plugin is inspired by the thinking and writings of [Naval Ravikant](https://x.com/naval). Frameworks are distilled from *The Almanack of Naval Ravikant*, podcast appearances, and tweetstorms.

Learn more at [navalmanack.com](https://www.navalmanack.com).

## License

MIT
