# Document Critique Skill

A Claude Code skill that provides comprehensive document critiques using three expert perspectives: Ali Ghodsi (Databricks), David McJannet (HashiCorp), and Richard Rumelt (Good Strategy, Bad Strategy).

## Overview

This skill analyzes strategy documents, positioning documents, and business writing for:
- **Strategic quality**: Using Rumelt's Good Strategy, Bad Strategy framework
- **Category creation**: Using Ali Ghodsi's positioning approach
- **Workflow clarity**: Using David McJannet's adoption-focused framework
- **Core quality**: Logical consistency, narrative flow, data citations

## Installation

### Option 1: Clone into your project

```bash
cd your-project
git clone https://github.com/kasey-uhlenhuth_data/product_critique.git .claude/skills/product-critique
```

### Option 2: Clone to personal skills directory

```bash
git clone https://github.com/kasey-uhlenhuth_data/product_critique.git ~/.claude/skills/product-critique
```

After installation, **restart Claude Code** to load the skill.

## Usage

Once installed, simply ask Claude to critique your document:

```
Please critique docs/my-strategy.md
```

```
I need feedback on my positioning document
```

```
Review this document for strategic quality
```

Claude will automatically:
1. Read your document
2. Apply all three expert perspectives
3. Analyze for logic, narrative, and data quality
4. Generate a comprehensive critique as `critique-[filename].md` in the same directory

## What You Get

The critique includes:

### Executive Summary
Overview of strengths and priority improvements

### Three Expert Perspectives

**Ali Ghodsi (Databricks)**
- Problem romance and urgency
- Category definition clarity
- Pillar structure
- Unification story

**David McJannet (HashiCorp)**
- Workflow and job-to-be-done clarity
- Persona focus
- Adoption path
- Measurable outcomes

**Richard Rumelt (Good Strategy, Bad Strategy)**
- Strategic coherence
- Diagnosis quality
- Guiding policy clarity
- Coherent actions

### Core Quality Analysis
- Logical consistency
- Narrative flow
- Data citations and accuracy

### Prioritized Recommendations
Top 3 actionable improvements with rationale

## Examples

See the `examples/` directory for:
- Sample input document
- Sample critique output

## Framework References

This skill uses two detailed critique frameworks:
- `frameworks/ali-ghodsi.md` - Ali Ghodsi's positioning approach
- `frameworks/david-mcjannet.md` - David McJannet's workflow approach

Richard Rumelt's "Good Strategy, Bad Strategy" principles are embedded in the skill.

## Requirements

- Claude Code CLI
- Claude Sonnet 4.5 or later (recommended)

## How It Works

When you request a critique, the skill:

1. **Reads** your document and the critique frameworks
2. **Analyzes** the document to determine its type (strategy, positioning, general)
3. **Applies** all three expert perspectives systematically:
   - Ali Ghodsi: Category creation, problem romance, urgency
   - David McJannet: Workflow clarity, persona focus, adoption
   - Richard Rumelt: Strategic coherence, diagnosis, guiding policy
4. **Evaluates** core quality: logic, narrative flow, data citations
5. **Generates** a comprehensive markdown critique with:
   - Executive summary
   - Detailed analysis from each perspective
   - Checklists for each framework
   - Specific, actionable recommendations
   - Prioritized top 3 improvements
6. **Saves** the critique as `critique-[filename].md` in the same directory

## Directory Structure

```
product_critique/
├── README.md                           # This file
├── .claude/
│   └── skills/
│       └── critique-documents/
│           └── SKILL.md               # The Claude skill definition
├── frameworks/
│   ├── ali-ghodsi.md                  # Ali Ghodsi critique framework
│   └── david-mcjannet.md              # David McJannet critique framework
├── examples/
│   ├── example-strategy-doc.md        # Sample document
│   └── critique-example-strategy-doc.md  # Sample critique output
└── .gitignore
```

## Contributing

To improve the skill or frameworks:

1. Fork this repository
2. Make your changes
3. Test with real documents
4. Submit a pull request with a clear description

### Potential Improvements

- Add more expert perspectives
- Expand framework details
- Add domain-specific variations (technical docs, marketing, etc.)
- Improve output formatting
- Add critique comparison across document versions

## Maintenance

### Updating the Skill

When improvements are made:

1. Pull the latest changes:
   ```bash
   cd ~/.claude/skills/product-critique  # or your installation path
   git pull
   ```

2. Restart Claude Code to reload the skill

### Versioning

This repository uses semantic versioning. Check releases for major updates.

## Troubleshooting

### Skill Not Activating

- Ensure you've restarted Claude Code after installation
- Verify the skill is in the correct directory (`.claude/skills/` or `~/.claude/skills/`)
- Check that SKILL.md exists in `.claude/skills/critique-documents/`

### Critique Quality Issues

- Ensure you're using Claude Sonnet 4.5 or later
- Provide clear, specific requests ("critique this document" vs just "review this")
- For longer documents, the critique may take a few moments to generate

### Framework Files Not Found

- Verify `frameworks/ali-ghodsi.md` and `frameworks/david-mcjannet.md` exist
- Check file permissions (should be readable)

## License

[Your organization's license]

## Support

For questions, issues, or feature requests:
- File an issue in this repository
- Contact your internal team for organization-specific support

---

**Built with Claude Code** 🤖
