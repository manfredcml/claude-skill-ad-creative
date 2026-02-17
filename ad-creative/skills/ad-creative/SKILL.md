---
name: ad-creative
description: Generates marketing ad images (HTML/CSS + Playwright screenshot) for Reddit, Facebook, Instagram, LinkedIn, and X. Use when user says "create an ad", "marketing image", "ad creative", "social media ad", or "promotional banner". Supports product screenshots, brand assets, and auto-generated ad copy.
---

This skill guides creation of marketing ad images for social media platforms. You generate ad copy, design a self-contained HTML/CSS layout, and render it as a PNG via Playwright screenshots. The output is a production-ready ad image the user can upload directly to their ad platform.

The user provides a platform and product details. You handle the rest: copywriting, visual design, and rendering.

## Step 1: Gather Requirements

Ask the user for the following. If they provide a natural language description, extract what you can and only ask for what's missing.

**Ask these first (required):**
1. **Platform(s):** Which platform(s) are the ads for? Reddit, Facebook, Instagram, LinkedIn, X. Ask this first — it determines dimensions, tone, copy style, and campaign settings.
2. **Output folder:** Where should the files be saved? Ask for a folder path. Default to the current working directory if the user doesn't specify one. Create the folder if it doesn't exist.

**Recommended:**
- **Product name** and **1-2 sentence description**
- **Ad goal:** sign up, download, visit, buy, or other desired action

**Optional (use sensible defaults if not provided):**
- **Brand colors:** hex codes (default: generate a cohesive palette)
- **Logo:** file path to logo image
- **Product screenshot:** file path to product image
- **Font preference:** font name or style like "modern sans-serif" (default: choose a distinctive Google Font)
- **Tone:** professional, playful, bold, minimal, etc. (default: infer from product)
- **Tagline:** if they have one already
- **URL:** product URL to display on the ad

Do NOT ask for everything at once. Ask only for what's missing from their initial message. One round of clarifying questions maximum.

## Step 2: Generate Ad Copy

Before designing, write the ad copy. Read `references/ad-copy-guidelines.md` for platform-specific guidance.

Generate:
- **Headline:** 5-10 words, punchy and platform-appropriate
- **Subheadline/body:** 1-2 sentences that support the headline
- **CTA:** 2-4 words (e.g., "Start Free Trial", "Learn More", "Try It Now")

Present the copy to the user and ask for approval before proceeding to design. If they want changes, revise and re-present. Do not proceed to Step 3 until copy is approved.

## Step 3: Design HTML/CSS

Generate a single self-contained HTML file. Read `references/design-principles.md` for ad-specific visual design guidance. Read `references/platform-specs.md` for target dimensions.

**HTML requirements:**
- All CSS in a `<style>` block — no external stylesheets
- Use Google Fonts via `@import` in the `<style>` block (choose distinctive, readable fonts)
- Images referenced by absolute file path (logos, screenshots the user provided)
- The `<body>` must have `margin: 0; padding: 0; overflow: hidden`
- Design inside a single container `<div>` with explicit `width` and `height` in pixels matching the target dimensions

**Design at the platform's primary dimensions:**
- Use the platform's recommended feed image size from `references/platform-specs.md`
- Default to 1080x1080 (square) if the user didn't specify a platform preference within a platform
- For multi-platform requests, create one HTML file per platform at that platform's dimensions

**Visual design principles:**
- Strong visual hierarchy: headline > product image/illustration > CTA > body text
- High contrast between text and background — text must be instantly readable
- Bold, distinctive CTA button or element with contrasting color
- Brand colors as the foundation with 1-2 accent colors maximum
- Product screenshots should be prominent if provided, displayed with subtle shadows or device frames

**Spacing (critical — the most common layout defect):**
- Use `display: flex; flex-direction: column; gap: Xpx;` on the ad container so all major elements (logo, headline, product image, CTA) have consistent vertical spacing
- Do NOT use `position: absolute` for main content elements — it causes uneven gaps and dead zones
- Gaps between sections must be visually consistent. If the logo-to-headline gap is 30px, the headline-to-image and image-to-CTA gaps should be similar
- Never leave a large empty void between the content and the CTA. The content should feel like one cohesive block with balanced space above and below

**File naming:** `ad-[platform]-[product-name-slug].html` (e.g., `ad-reddit-taskflow.html`)

Save the file to the user's chosen output folder.

## Step 4: Render as PNG

Read `references/platform-specs.md` for exact pixel dimensions per platform.

**Use the Playwright CLI** (preferred — fast, single command, no server needed):

```
npx playwright screenshot --viewport-size=[WIDTH],[HEIGHT] [HTML_FILE] [OUTPUT_PNG]
```

Example:
```
npx playwright screenshot --viewport-size=1080,1350 ad-instagram-kotoba.html ad-instagram-kotoba.png
```

- This handles `file://` URLs natively — no HTTP server needed
- Loads fonts, renders the page, and captures in one shot
- If Chromium is not installed, run `npx playwright install chromium` first (one-time setup)
- Output file naming: `ad-[platform]-[product-name-slug].png`

**After rendering**, read the PNG file to show the user the result and verify it visually.

**Fallback — if `npx playwright` is not available:**
Tell the user to open the HTML file in any browser and use DevTools to capture at the target dimensions.

**For multi-platform requests:** Run one CLI command per platform at its specific dimensions.

## Step 5: Generate Campaign Setup Guide

Read `references/campaign-settings.md` for platform-specific field guidance.

For each target platform, generate a markdown file that tells the user exactly how to fill out every field when creating their ad campaign in that platform's ad manager.

**File naming:** `campaign-setup-[platform].md` (e.g., `campaign-setup-facebook.md`)
Save to the user's chosen output folder.

**The guide must include:**
- Every field at each level (campaign, ad set/ad group, ad) with a recommended value
- Values tailored to the user's specific product, goal, and target audience — not generic defaults
- Brief explanation of why each value is recommended
- Fields grouped by level (campaign → ad set → ad) matching the platform's UI flow

**Example entries:**
- "Campaign Objective: **Traffic** — you want to drive visits to your landing page"
- "Daily Budget: **$20-50/day** — a reasonable starting point for testing. Scale after you see which audiences convert."
- "Placements: **Automatic placements** — let Meta optimize across Feed, Stories, and Reels. Narrow later based on performance data."

Use the ad copy from Step 2 and the product details from Step 1 to fill in the ad-level fields (headline, body text, CTA, destination URL).

## Step 6: Deliver

1. Show the user the rendered image(s) by reading the PNG file(s)
2. List all files created:
   - HTML source files
   - PNG outputs
   - Campaign setup guide(s)
3. Remind the user that the HTML files are editable — they can tweak colors, text, or layout and re-render
4. Ask if they want:
   - Adjustments to the current design
   - Additional platform sizes
   - Alternative design variants

## Quality Checklist

Before delivering, verify:
- [ ] All text is readable at the target dimensions (no tiny fonts, no low-contrast text)
- [ ] CTA is visually prominent and clearly actionable
- [ ] Image renders at the correct pixel dimensions for the target platform
- [ ] No clipped or overflowing content
- [ ] Vertical spacing between elements is consistent — no large dead zones or uneven gaps
- [ ] Brand colors are used consistently
- [ ] HTML file is fully self-contained (opens correctly in any browser)
- [ ] PNG file exists and matches the HTML design
- [ ] Campaign setup guide exists for each target platform with values tailored to the user's product

## Common Issues

- **Fonts not loading in screenshot:** The Playwright CLI loads fonts automatically. If fonts still don't render, use system fonts (Helvetica, Arial) as a fallback in the CSS.
- **Chromium not installed:** Run `npx playwright install chromium` once to set up the browser. This is a one-time ~250MB download.
- **Images not showing:** Ensure file paths are absolute (starting with `/`). Relative paths may break depending on the working directory.
- **Content overflow:** Set `overflow: hidden` on the container. Design for the exact pixel dimensions, not percentages.
- **Low contrast text:** Test against WCAG AA standards. Use dark text on light backgrounds or vice versa — avoid mid-tone on mid-tone.
- **Playwright CLI not available:** The HTML file itself is valuable. Always save it so the user can open it in a browser and capture manually.
