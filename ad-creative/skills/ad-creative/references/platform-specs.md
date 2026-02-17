# Platform Ad Specifications

Dimensions, aspect ratios, and file requirements for each supported platform. Use these exact pixel dimensions when rendering ad images.

## Facebook

| Format | Dimensions (px) | Aspect Ratio | Max File Size | Notes |
|--------|-----------------|--------------|---------------|-------|
| Feed Image | 1080 x 1080 | 1:1 | 30 MB | **Primary format.** Square works in feed and right column. |
| Feed Image (Vertical) | 1080 x 1350 | 4:5 | 30 MB | Takes more screen real estate in mobile feed. |
| Stories / Reels | 1080 x 1920 | 9:16 | 30 MB | Full-screen vertical. Keep key content in center 1080x1420 to avoid UI overlap. |
| Carousel Card | 1080 x 1080 | 1:1 | 30 MB | Each card is square. |
| Right Column | 1200 x 628 | 1.91:1 | 30 MB | Desktop only. Smaller display size. |

**Default:** 1080 x 1080 (works everywhere).
**Text rule:** Facebook penalizes images with more than 20% text coverage. Keep text minimal and impactful.
**File type:** PNG recommended. JPG acceptable.

## Instagram

| Format | Dimensions (px) | Aspect Ratio | Max File Size | Notes |
|--------|-----------------|--------------|---------------|-------|
| Feed (Square) | 1080 x 1080 | 1:1 | 30 MB | Classic Instagram format. |
| Feed (Vertical) | 1080 x 1350 | 4:5 | 30 MB | **Recommended.** Maximum feed real estate. |
| Feed (Landscape) | 1080 x 566 | 1.91:1 | 30 MB | Less common. Loses screen space. |
| Stories / Reels | 1080 x 1920 | 9:16 | 30 MB | Full-screen. Safe zone: top/bottom 250px may be covered by UI. |
| Carousel | 1080 x 1080 | 1:1 | 30 MB | All cards must be same aspect ratio. |

**Default:** 1080 x 1350 (4:5 vertical for maximum feed impact).
**Design note:** Instagram is highly visual. Prioritize imagery over text. Clean, aspirational aesthetics perform best.
**File type:** PNG or JPG.

## Reddit

| Format | Dimensions (px) | Aspect Ratio | Max File Size | Notes |
|--------|-----------------|--------------|---------------|-------|
| Feed Image | 1200 x 628 | 1.91:1 | 20 MB | **Primary format.** Landscape, appears inline in feed. |
| Mobile-Optimized | 1080 x 1080 | 1:1 | 20 MB | Square works well on mobile Reddit. |
| Large Image | 1200 x 1200 | 1:1 | 20 MB | Square at higher resolution. |

**Default:** 1200 x 628 (landscape feed image).
**Design note:** Reddit users distrust obvious ads. Design to look native — avoid stock photo aesthetics, heavy branding, or aggressive CTAs. Authentic, informative, community-friendly visuals perform best.
**File type:** PNG or JPG.

## LinkedIn

| Format | Dimensions (px) | Aspect Ratio | Max File Size | Notes |
|--------|-----------------|--------------|---------------|-------|
| Single Image | 1200 x 627 | 1.91:1 | 5 MB | **Primary format.** Landscape, professional look. |
| Single Image (Square) | 1200 x 1200 | 1:1 | 5 MB | Takes more feed space on mobile. |
| Single Image (Vertical) | 1080 x 1350 | 4:5 | 5 MB | Maximum mobile visibility. |
| Carousel Card | 1080 x 1080 | 1:1 | 10 MB | Per card. Up to 10 cards. |
| Stories | 1080 x 1920 | 9:16 | 5 MB | Less common on LinkedIn. |

**Default:** 1200 x 627 (landscape, professional).
**Design note:** Professional, clean, authoritative. Data-driven visuals, testimonials, and thought leadership imagery work well. Avoid anything that looks "salesy."
**File type:** PNG or JPG. Note the 5 MB limit — optimize PNGs if they're large.

## X (Twitter)

| Format | Dimensions (px) | Aspect Ratio | Max File Size | Notes |
|--------|-----------------|--------------|---------------|-------|
| Single Image | 800 x 418 | 1.91:1 | 5 MB | **Primary format.** Landscape, appears in timeline. |
| Single Image (Square) | 800 x 800 | 1:1 | 5 MB | Square option. |
| Single Image (HD) | 1200 x 628 | 1.91:1 | 5 MB | Higher resolution landscape. |
| Card Image | 800 x 418 | 1.91:1 | 5 MB | For website cards. |

**Default:** 1200 x 628 (HD landscape — works well at both display sizes).
**Design note:** X is fast-scrolling. Bold visuals, high contrast, and minimal text. The image needs to communicate in under 1 second.
**File type:** PNG or JPG. Max 5 MB.

## Universal Safe Dimensions

When the user doesn't specify a platform or wants a single image that works across platforms:

| Dimensions | Aspect Ratio | Works Best On |
|------------|--------------|---------------|
| 1080 x 1080 | 1:1 (Square) | All platforms. The safest universal choice. |
| 1200 x 628 | 1.91:1 (Landscape) | Facebook, Reddit, LinkedIn, X feed images. |
| 1080 x 1350 | 4:5 (Vertical) | Instagram, Facebook, LinkedIn mobile. |
| 1080 x 1920 | 9:16 (Full vertical) | Stories/Reels on Instagram, Facebook, LinkedIn. |

**Default universal size:** 1080 x 1080 square.

## Quick Reference: Platform Defaults

Use these when the user just says "make me a [platform] ad" without specifying a format:

| Platform | Default Dimensions | Aspect Ratio |
|----------|-------------------|--------------|
| Facebook | 1080 x 1080 | 1:1 |
| Instagram | 1080 x 1350 | 4:5 |
| Reddit | 1200 x 628 | 1.91:1 |
| LinkedIn | 1200 x 627 | 1.91:1 |
| X | 1200 x 628 | 1.91:1 |
