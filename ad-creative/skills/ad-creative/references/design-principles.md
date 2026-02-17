# Ad Creative Design Principles

Visual design rules for generating effective, professional ad images. These principles are specific to advertising — where the goal is to capture attention, communicate a message, and drive action in a single glance.

## Visual Hierarchy

Ads have seconds to communicate. Every element must earn its place. Order of visual dominance:

1. **Headline** — The first thing the eye hits. Largest text, strongest contrast, positioned in the upper third or center.
2. **Product image / illustration** — The visual anchor. Shows what the product is or does. Should occupy 30-50% of the canvas.
3. **CTA (Call to Action)** — A button or styled text element. High contrast against its background. Positioned in the lower third.
4. **Body text / subheadline** — Supporting information. Smaller, less prominent. Near the headline or above the CTA.
5. **Logo / brand mark** — Small, positioned in a corner or bottom edge. Brand recognition, not the hero.

**Rule:** If everything is emphasized, nothing is emphasized. Pick one hero element and let the rest support it.

## Typography

- **Headline font:** Bold, distinctive, large. Use a display font that matches the brand tone. Minimum 48px at 1080px canvas width. Sans-serif fonts (Montserrat, Poppins, Raleway, Oswald, DM Sans) are safe choices for headlines.
- **Body font:** Clean, highly readable. 18-24px minimum at 1080px canvas width. Pair with a complementary font — don't use the same font for headline and body unless it's intentional.
- **CTA text:** Bold, ALL CAPS or Title Case. 20-32px. Must be readable inside a button shape.
- **Maximum 2 fonts** per ad. One for headlines, one for body/CTA. More than 2 creates visual noise.
- **Line height:** 1.2-1.3 for headlines, 1.4-1.6 for body text.
- **Letter spacing:** Slightly increased (0.5-2px) for ALL CAPS text to improve readability.
- **Never use decorative/script fonts** for body text or CTAs. Readability is non-negotiable.

### Recommended Google Fonts for Ads

**Display / Headlines:** Montserrat, Poppins, Raleway, Oswald, Playfair Display, DM Serif Display, Space Grotesk, Sora, Plus Jakarta Sans
**Body / Supporting:** Inter, DM Sans, Source Sans 3, Nunito Sans, Work Sans, Karla, Rubik

Pick fonts that match the tone — Playfair Display for luxury/elegant, Oswald for bold/urgent, Poppins for friendly/modern.

## Color

- **Limit to 3-4 colors:** Primary brand color, secondary accent, background, text color. More colors dilute impact.
- **CTA must contrast sharply** with its surrounding area. If the background is dark, the CTA button should be bright (and vice versa). Orange, green, and bright blue are high-performing CTA colors across platforms.
- **Background options:**
  - Solid color (clean, modern)
  - Subtle gradient (adds depth without distraction)
  - Image with dark overlay (for photographic backgrounds)
  - Split or geometric shapes (creates visual interest)
- **Text contrast:** Dark text on light backgrounds, light text on dark backgrounds. Aim for WCAG AA contrast ratio (4.5:1 for body text, 3:1 for large text). Never place text on busy areas of a background image without an overlay.
- **Brand color dominance:** The brand's primary color should be immediately recognizable but not overwhelming. Use it for key elements (CTA, headline accent, border) rather than flooding the entire canvas.

## Layout and Composition

- **Center-weighted composition:** Unlike editorial design, ads benefit from centered layouts. The message should be unmissable, not discovered.
- **Rule of thirds:** Place the headline in the top third, product visual in the center, CTA in the bottom third. This creates a natural reading flow.
- **Generous padding:** Minimum 40-60px padding from canvas edges at 1080px. Content that bleeds to the edge feels cramped and unfinished.
- **Whitespace is your ally.** Ads with breathing room feel more premium and are easier to scan. Resist the urge to fill every pixel.
- **Single focal point:** The eye should have one clear place to land. Avoid competing visual elements of equal weight.
- **Alignment:** Stick to center alignment or left alignment. Mixed alignment creates chaos. Every element should snap to a visible grid.

### Vertical Spacing (Critical)

Consistent vertical spacing is the #1 layout issue to get right. Uneven gaps between elements make ads look broken and unfinished.

**The rule: gaps between content sections must be visually consistent.** If the gap between the logo and headline is 30px, the gap between the headline and the product image, and between the product image and the CTA, should be similar (within 1.5x). Never leave a massive void between two elements while cramming others together.

**How to achieve this:**
- Use flexbox on the ad container with `display: flex; flex-direction: column; justify-content: center; align-items: center; gap: [consistent-value]px;` — this distributes elements evenly with uniform spacing.
- Alternatively use `justify-content: space-between` with consistent top/bottom padding to distribute sections across the full height without dead zones.
- **Do NOT use absolute positioning for main content blocks** (headline, product image, CTA). Absolute positioning makes spacing fragile — if one element is taller than expected, gaps become uneven. Reserve `position: absolute` only for decorative elements (background shapes, corner accents, watermarks).
- Set a consistent `gap` value between major sections. At 1080px canvas height, use 30-50px gaps between major sections.

**Common anti-pattern to avoid:** Placing the headline and product image in the top 60-70% of the canvas with a huge empty void below, and the CTA crammed at the very bottom edge. This happens when the CTA is absolutely positioned to the bottom or when no vertical distribution strategy is used. The fix: wrap all content in a flex column with centered distribution so the content group sits as a cohesive unit with balanced space above and below.

## Product Images and Screenshots

- **Product screenshots** should be displayed in a device frame (laptop, phone) or with a subtle drop shadow to separate them from the background. Never paste a raw screenshot directly — it looks unfinished.
- **If the user provides a product image:** Make it the visual centerpiece. Size it at 40-60% of the canvas area.
- **If no product image is provided:** Use abstract shapes, gradients, or icons to create visual interest. Bold typography can carry the design when there's no image.
- **Image shadows:** Use `box-shadow: 0 20px 60px rgba(0,0,0,0.15)` or similar for subtle depth. Avoid hard drop shadows.
- **Border radius:** 8-16px on product screenshots and containers for a modern feel.

## CTA Design

The CTA button is the most important conversion element. Design it to be impossible to miss:

- **Shape:** Rounded rectangle (border-radius 8-30px). Pill shape (border-radius 50px) for a softer look.
- **Size:** Minimum 200px wide, 50px tall at 1080px canvas. Generous horizontal padding (40-60px).
- **Color:** High-contrast against the background. The CTA button should be the brightest or most saturated element on the canvas.
- **Text:** Bold, 20-28px, ALL CAPS or Title Case. Short: 2-4 words.
- **Hover state:** Not relevant for static images, but if generating interactive HTML, add a subtle scale or brightness shift.
- **Position:** Lower third of the canvas, centered or right-aligned. Never hidden or buried.

## Platform-Specific Design Conventions

### Reddit
- Authentic, community-native feel. Avoid "corporate ad" aesthetics.
- Informative over flashy. Show the product, explain the benefit.
- Muted color palettes work better than neon.
- Can include more text than other platforms.

### Facebook
- Keep text below 20% of the image area — Facebook historically penalizes text-heavy images.
- Bright, attention-grabbing visuals for the feed.
- Lifestyle imagery and emotional appeal perform well.
- Clean, professional but not sterile.

### Instagram
- Highly visual, aesthetically driven. The image quality bar is highest here.
- Minimal text on the image itself — let the visual do the talking.
- Aspirational, on-brand, and cohesive with the platform's visual culture.
- Pastel gradients, clean photography, and editorial-style layouts.

### LinkedIn
- Professional, data-driven, authoritative.
- Clean layouts with ample whitespace.
- Darker color palettes (navy, charcoal) with professional accent colors.
- Statistics, quotes, and credibility markers (logos, numbers) resonate.

### X (Twitter)
- Bold, high-contrast. Must communicate in under 1 second of scrolling.
- Minimal text — the tweet provides context, the image provides impact.
- Strong visual hooks: a surprising image, bold color, or provocative visual.
- Simple compositions. One message, one visual, one CTA.

## HTML/CSS Implementation Patterns

When generating the self-contained HTML file, follow these structural patterns:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    @import url('https://fonts.googleapis.com/css2?family=HEADLINE_FONT:wght@700&family=BODY_FONT:wght@400;600&display=swap');

    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { margin: 0; padding: 0; overflow: hidden; }

    .ad-container {
      width: [WIDTH]px;
      height: [HEIGHT]px;
      overflow: hidden;
      /* IMPORTANT: Use flexbox for vertical layout — NOT absolute positioning */
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center; /* or space-between with padding */
      gap: [CONSISTENT_GAP]px; /* e.g., 32px, 40px — same gap between all sections */
      padding: [TOP_BOTTOM]px [LEFT_RIGHT]px;
      /* background, font-family, etc. */
    }
  </style>
</head>
<body>
  <div class="ad-container">
    <!-- Logo -->
    <!-- Headline + subheadline -->
    <!-- Product image / mockup -->
    <!-- CTA button -->
    <!-- All as direct flex children — gaps are automatic and consistent -->
  </div>
</body>
</html>
```

**Key implementation rules:**
- Set `width` and `height` on `.ad-container` in exact pixels — never percentages.
- **Use flexbox for the main content layout.** The container must use `display: flex; flex-direction: column;` with a consistent `gap` value. This ensures even vertical spacing between all elements (logo, headline, image, CTA).
- **Do NOT use `position: absolute` for main content elements** (headline, product image, CTA). Absolute positioning causes inconsistent gaps — content bunches at the top while dead space accumulates at the bottom. Reserve absolute positioning only for decorative/background elements.
- Use `justify-content: center` with `gap` for compact layouts, or `justify-content: space-between` with top/bottom padding to spread elements across the full canvas height.
- Background gradients: `background: linear-gradient(135deg, #color1, #color2);`
- For text on image backgrounds: add a semi-transparent overlay `background: rgba(0,0,0,0.4);`
- All images must use absolute file paths (e.g., `src="/Users/.../logo.png"`).
- Use `object-fit: contain` on product images to prevent distortion.

## Common Mistakes to Avoid

1. **Too much text.** An ad is not a blog post. If you can't read it in 3 seconds, cut text.
2. **Weak CTA.** A CTA that blends into the background or uses passive language ("Learn more" on a muted button). Make it pop.
3. **No focal point.** Everything is the same size and weight. Create clear hierarchy.
4. **Poor contrast.** Light gray text on white background, or text over a busy image without overlay.
5. **Cluttered layout.** Too many elements competing for attention. Simplify ruthlessly.
6. **Generic stock photo look.** Avoid cheesy stock photography aesthetics. Product screenshots, abstract shapes, or bold typography are better than bad stock photos.
7. **Ignoring platform conventions.** A LinkedIn ad that looks like an Instagram story, or a Reddit ad that screams "corporate marketing."
8. **Wrong dimensions.** Always render at the exact platform-specified pixel dimensions. Never approximate.
9. **Inconsistent vertical spacing.** Content grouped tightly in the top half with a huge empty void before a CTA crammed at the bottom edge. Use flexbox with consistent `gap` values so spacing between all elements is uniform. Never absolutely position the CTA to the bottom of the container — it creates dead space.
