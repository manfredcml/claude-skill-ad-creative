# Ad Creative Skill for Claude

A Claude skill that generates marketing ad images for Reddit, Facebook, Instagram, LinkedIn, and X. Claude writes ad copy, designs an HTML/CSS layout, and renders it as a PNG using Playwright screenshots.

## What It Does

Give Claude a product description and a target platform. It will:

1. **Write ad copy** — platform-appropriate headline, subheadline, and CTA
2. **Design an HTML/CSS layout** — self-contained, editable, pixel-perfect
3. **Render as PNG** — at the exact dimensions required by the ad platform
4. **Export a campaign setup guide** — field-by-field instructions for setting up the ad campaign in the platform's ad manager (Meta Ads Manager, Reddit Ads, LinkedIn Campaign Manager, X Ads)

No design tools needed. No templates. Claude generates everything from scratch based on your product and brand.

## Installation

### Claude Code

Copy the `ad-creative/` folder into your Claude Code skills directory:

```bash
cp -r ad-creative/ ~/.claude/plugins/local/ad-creative/
```

Or add it as a project-level skill by placing it in your project's `.claude/plugins/` directory.

### Claude.ai

Upload the `ad-creative/` folder as a project skill in your Claude.ai project settings.

## Usage

Trigger the skill with natural language:

```
"Create a Reddit ad for my todo app called TaskFlow"
"I need a marketing image for Facebook — it's a SaaS tool for developers"
"Generate ad creatives for LinkedIn and Instagram for our new CI/CD platform"
"Make a promotional banner for our mobile app launch"
```

Claude will ask for any missing details (brand colors, logo, etc.), present ad copy for your approval, then generate the HTML and PNG files.

## Supported Platforms

| Platform | Default Dimensions | Aspect Ratio |
|----------|-------------------|--------------|
| Facebook | 1080 x 1080 | 1:1 |
| Instagram | 1080 x 1350 | 4:5 |
| Reddit | 1200 x 628 | 1.91:1 |
| LinkedIn | 1200 x 627 | 1.91:1 |
| X (Twitter) | 1200 x 628 | 1.91:1 |

Each platform also supports additional formats (stories, carousels, etc.) — just ask for the specific format you need.

## Output Files

All files are saved to your chosen output folder. For each ad, Claude creates:

- `ad-[platform]-[product].html` — Self-contained HTML source file (editable in any browser)
- `ad-[platform]-[product].png` — Rendered PNG at the correct platform dimensions
- `campaign-setup-[platform].md` — Step-by-step guide for setting up the campaign in the platform's ad manager, with recommended values for every field (objective, budget, targeting, placements, bid strategy, ad copy fields, UTM parameters, etc.)

## Requirements

- **Claude Code** or **Claude.ai** with skill support
- **Playwright MCP** (optional) — for automatic PNG rendering. Without it, Claude still generates the HTML file and provides instructions for manual rendering.

## Customization

You can provide:
- Brand colors (hex codes)
- Logo file path
- Product screenshot
- Font preference
- Tone (professional, playful, bold, minimal, etc.)
- Specific ad dimensions or formats

The HTML files are fully editable — tweak colors, text, or layout and re-render anytime.

## File Structure

```
ad-creative/
├── .claude-plugin/
│   └── plugin.json                   # Plugin metadata
├── skills/
│   └── ad-creative/
│       ├── SKILL.md                  # Core workflow
│       └── references/
│           ├── platform-specs.md     # Ad dimensions per platform
│           ├── design-principles.md  # Visual design rules
│           ├── ad-copy-guidelines.md # Copywriting guidance
│           └── campaign-settings.md  # Platform ad manager field guides
└── README.md                         # This file
```

## License

MIT
