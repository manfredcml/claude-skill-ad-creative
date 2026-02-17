# Campaign Settings Reference

Field-by-field guide for setting up ad campaigns on each platform. Use this to generate a tailored campaign setup guide for the user.

When generating the guide, replace generic values with specifics from the user's product, goal, and audience. Every recommendation should explain *why* — developers need to understand the reasoning, not just follow instructions.

---

## Meta (Facebook & Instagram)

Meta Ads Manager uses a 3-level structure: Campaign → Ad Set → Ad. Facebook and Instagram are managed from the same interface.

### Campaign Level

| Field | Description | How to Recommend |
|-------|-------------|-----------------|
| Campaign name | Internal label | Suggest: `[Product]-[Platform]-[Goal]-[Date]` e.g., "TaskFlow-FB-Traffic-2026-02" |
| Campaign objective | The primary goal Meta optimizes for | Match to user's ad goal: **Awareness** (brand exposure), **Traffic** (website visits), **Engagement** (likes/comments), **Leads** (form fills), **Sales** (purchases). For most dev-tool ads: Traffic or Leads. |
| Special ad categories | Housing, credit, employment, politics | Usually **None** for software products. Flag if the product might qualify. |
| A/B test | Split test variations | Recommend **Off** for first campaign. Suggest turning on after the first ad proves the concept. |
| Campaign budget optimization (Advantage campaign budget) | Let Meta distribute budget across ad sets | Recommend **On** for simplicity. Off only if the user wants manual control per ad set. |
| Campaign spending limit | Max total spend | Suggest setting one for first-time advertisers. E.g., "$200-500 for initial test." |

### Ad Set Level

| Field | Description | How to Recommend |
|-------|-------------|-----------------|
| Ad set name | Internal label | Suggest: `[Audience-description]-[Placement]` e.g., "Devs-US-AutoPlacements" |
| Conversion location | Where the conversion happens | **Website** for most dev tools. App for mobile apps. |
| Performance goal | What Meta optimizes for | Match to objective: "Maximize link clicks" for Traffic, "Maximize conversions" for Sales/Leads. |
| Pixel / Conversions API | Tracking setup | Recommend setting up Meta Pixel. Note: "If you don't have a Pixel, install it first — it's required for conversion tracking." |
| Budget & schedule | Daily or lifetime budget | **Daily budget** recommended for ongoing campaigns. Start with $20-50/day for testing. Lifetime budget for fixed-duration promotions. |
| Start/end date | Campaign duration | Recommend running at least 3-7 days for the algorithm to optimize. |
| Audience — Location | Geographic targeting | Based on user's target market. Default: countries where product is available. |
| Audience — Age | Age range | Default 25-54 for B2B/dev tools. 18-34 for consumer apps. |
| Audience — Detailed targeting | Interests, behaviors, job titles | Suggest specific interests based on the product. E.g., for a dev tool: "Software development", "Web development", "JavaScript", "SaaS". |
| Audience — Custom audiences | Retargeting, lookalikes | Note: "Skip for first campaign. Add later: website visitors (retargeting) or lookalike audiences based on existing users." |
| Placements | Where ads appear | **Advantage+ placements** (automatic) recommended to start. Meta optimizes across Feed, Stories, Reels, Right Column. Manual placement for experienced advertisers only. |
| Platform selection | Facebook, Instagram, or both | Based on user's chosen platform(s). If both: keep automatic. |

### Ad Level

| Field | Description | How to Recommend |
|-------|-------------|-----------------|
| Ad name | Internal label | Suggest: `[Product]-[Variant]-[Format]` e.g., "TaskFlow-v1-SingleImage" |
| Identity | Facebook Page / Instagram account | User must connect their page. Note which page to select. |
| Ad format | Single image, carousel, video, etc. | **Single image** — we're providing one image. |
| Media | The ad image | "Upload the PNG file: `ad-[platform]-[product].png`" |
| Primary text | Body text shown above the image | Use the subheadline/body copy from Step 2. 125 characters visible before "See more". Recommend 1-3 short sentences. |
| Headline | Bold text below the image | Use the headline from Step 2. Max 40 characters for full display. |
| Description | Additional text below headline | One sentence summary or value prop. Optional — not always displayed. |
| Call to action | Button text | Map from Step 2 CTA: "Learn More", "Sign Up", "Download", "Shop Now", "Get Offer", etc. Select from Meta's predefined list. |
| Website URL | Destination link | User's product URL. Remind: add UTM parameters for tracking, e.g., `?utm_source=facebook&utm_medium=paid&utm_campaign=[campaign-name]` |
| Display link | Shortened URL shown on ad | Optional. Clean version of the URL (e.g., "taskflow.app") |
| URL parameters | Tracking parameters | Suggest UTM template: `utm_source=meta&utm_medium=cpc&utm_campaign={{campaign.name}}` |

---

## Reddit

Reddit Ads Manager uses: Campaign → Ad Group → Ad.

### Campaign Level

| Field | Description | How to Recommend |
|-------|-------------|-----------------|
| Campaign name | Internal label | Suggest: `[Product]-Reddit-[Goal]-[Date]` |
| Campaign objective | What Reddit optimizes for | **Brand awareness and reach** (impressions), **Traffic** (clicks), **Conversions** (website actions), **Video views**, **App installs**. For most dev tools: Traffic or Conversions. |
| Campaign budget | Daily or lifetime | **Daily budget** recommended. Start with $20-50/day. Reddit CPCs are often lower than Meta. |
| Campaign dates | Start and end dates | Recommend at least 5-7 days for testing. |

### Ad Group Level

| Field | Description | How to Recommend |
|-------|-------------|-----------------|
| Ad group name | Internal label | Suggest: `[Targeting-description]` e.g., "Programming-Communities" |
| Community targeting | Specific subreddits | Suggest relevant subreddits based on the product. E.g., for a dev tool: r/programming, r/webdev, r/javascript, r/SaaS, r/startups. Be specific — niche subreddits often outperform broad ones. |
| Interest targeting | Reddit interest categories | E.g., "Technology", "Programming", "Business and Finance". Use as a complement to community targeting, not a replacement. |
| Location | Geographic targeting | Based on user's target market. |
| Device | Desktop, mobile, or both | **All devices** to start. Narrow later if one significantly outperforms. |
| Time of day | Scheduling | **All day** to start. Optimize later based on performance data. |
| Bid strategy | How you pay | **Automatic bidding** recommended for beginners. Manual CPC bidding for experienced advertisers who want cost control. |
| Bid amount (if manual) | Max CPC/CPM | Suggest: "$0.50-2.00 CPC for dev tools" depending on competition. Reddit will suggest a range. |
| Frequency cap | Max impressions per user | Recommend 3-5 per week to avoid fatigue. |

### Ad Level

| Field | Description | How to Recommend |
|-------|-------------|-----------------|
| Ad name | Internal label | Suggest: `[Product]-[Variant]` |
| Ad type | Image, video, carousel, conversation | **Image** — we're providing a single image. |
| Headline | Text above the ad image | Use the headline from Step 2. Max 300 characters but keep it short — Reddit users skim. |
| Body text | Optional additional text | Use the subheadline from Step 2 if needed. Keep concise. |
| Display URL | Shown on the ad | Clean product URL (e.g., "taskflow.app"). |
| Click URL | Actual destination | Full URL with UTM parameters: `?utm_source=reddit&utm_medium=paid&utm_campaign=[campaign-name]` |
| Call to action | Button text | Select from Reddit's options: "Learn More", "Sign Up", "Download", "Shop Now", "Install", "Get a Quote". |
| Media | The ad image | "Upload the PNG file: `ad-reddit-[product].png`" |
| Comments | Allow or disable | **Allow comments** — Reddit users expect to interact. Disabling looks suspicious. Prepare to monitor and respond. |

---

## LinkedIn

LinkedIn Campaign Manager uses: Campaign Group → Campaign → Ad.

### Campaign Group Level

| Field | Description | How to Recommend |
|-------|-------------|-----------------|
| Campaign group name | Organizes related campaigns | Suggest: `[Product]-LinkedIn-[Quarter/Month]` |
| Status | Active or draft | **Draft** until everything is reviewed. |
| Schedule | Start and end dates | Optional. Set at campaign level instead for more control. |
| Total budget | Max spend for the group | Optional. Good guardrail for first-time advertisers: "$500-1000 initial test." |

### Campaign Level

| Field | Description | How to Recommend |
|-------|-------------|-----------------|
| Campaign name | Internal label | Suggest: `[Product]-[Objective]-[Audience]-[Date]` |
| Objective | What LinkedIn optimizes for | **Brand awareness** (impressions), **Website visits** (clicks), **Engagement** (interactions), **Lead generation** (in-platform forms), **Website conversions** (tracked actions). For B2B dev tools: Website visits or Lead generation. |
| Ad format | Single image, carousel, video, etc. | **Single image ad** — we're providing one image. |
| Audience — Location | Geographic targeting | Required. Based on user's target market. |
| Audience — Language | Profile language | Usually "English" for global products. |
| Audience — Company industry | Target by industry | E.g., "Technology, Information and Internet", "Software Development", "Computer and Network Security". |
| Audience — Company size | Number of employees | Depends on target: 11-50 (startups), 51-200 (mid-market), 201-1000+ (enterprise). |
| Audience — Job function | Broad role category | E.g., "Engineering", "Information Technology", "Product Management". |
| Audience — Job title | Specific titles | E.g., "Software Engineer", "CTO", "VP of Engineering", "DevOps Engineer". Be specific — LinkedIn's strength is job-title targeting. |
| Audience — Skills | Member skills | E.g., "JavaScript", "Python", "Cloud Computing", "DevOps". |
| Audience — Matched audiences | Retargeting, account lists | Note: "Skip for first campaign. Later: upload company lists (ABM) or retarget website visitors." |
| Placement | LinkedIn feed, audience network | **LinkedIn feed only** recommended. Audience network extends reach but lower quality. |
| Budget & schedule | Daily or lifetime | **Daily budget** recommended. LinkedIn is expensive — start with $30-50/day minimum. CPCs typically $3-8 for B2B. |
| Bid strategy | Bidding approach | **Maximum delivery** (automatic) to start. Switch to manual bidding after you understand your cost per result. |
| Conversion tracking | Insight tag events | Recommend installing LinkedIn Insight Tag. Note: "Required for conversion-based objectives." |

### Ad Level

| Field | Description | How to Recommend |
|-------|-------------|-----------------|
| Ad name | Internal label | Suggest: `[Product]-[Variant]` |
| Intro text | Text above the image | Use the subheadline/body copy. Up to 600 characters, but first 150 visible before "see more". Professional tone. |
| Media | The ad image | "Upload the PNG file: `ad-linkedin-[product].png`" |
| Headline | Bold text below the image | Use the headline from Step 2. Max 200 characters but keep under 70 for full display. |
| Description | Text below headline | Optional. One sentence. Often truncated on mobile. |
| Destination URL | Where clicks go | Product URL with UTM: `?utm_source=linkedin&utm_medium=paid&utm_campaign=[campaign-name]` |
| Call to action | Button text | Select from LinkedIn's options: "Learn more", "Sign up", "Download", "Request demo", "Try for free", "Subscribe", "Register", "Get started". |

---

## X (Twitter)

X Ads Manager uses: Campaign → Ad Group → Ad.

### Campaign Level

| Field | Description | How to Recommend |
|-------|-------------|-----------------|
| Campaign name | Internal label | Suggest: `[Product]-X-[Goal]-[Date]` |
| Campaign objective | What X optimizes for | **Reach** (impressions), **Website traffic** (clicks), **Engagement** (likes/retweets), **App installs**, **Video views**. For most dev tools: Website traffic. |
| Campaign budget | Daily or total | **Daily budget** recommended. Start with $20-50/day. X CPCs vary widely — $0.50-3.00 typical. |
| Campaign dates | Start and end | Recommend at least 5-7 days for learning phase. |
| Pacing | Standard or accelerated | **Standard** — spreads budget evenly. Accelerated burns budget fast (only for time-sensitive launches). |

### Ad Group Level

| Field | Description | How to Recommend |
|-------|-------------|-----------------|
| Ad group name | Internal label | Suggest: `[Targeting-description]` |
| Audience — Location | Geographic targeting | Based on user's target market. |
| Audience — Age | Age range | Default 25-54 for B2B. 18-34 for consumer. |
| Audience — Gender | Gender targeting | **All** unless the product has a specific demographic. |
| Audience — Keywords | Topic keywords users tweet about | E.g., "javascript", "react", "devops", "saas", "startup". Powerful and unique to X. |
| Audience — Interests | Interest categories | E.g., "Technology", "Business", "Computer programming". |
| Audience — Follower look-alikes | Similar to followers of specific accounts | Suggest relevant accounts. E.g., for dev tools: @github, @vercel, @suaborbase, @docker, industry influencers. |
| Audience — Custom audiences | Lists, website visitors | Note: "Skip for first campaign. Later: retarget website visitors via X Pixel." |
| Placements | Where ads show | **Home timeline** is the primary placement. Also: profiles, search results, replies. Start with all placements. |
| Bid strategy | How you pay | **Auto bid** (maximum results) to start. Manual bidding for cost control. |
| Bid amount (if manual) | Max bid per action | Suggest range based on objective. X will show recommended range. |
| Budget allocation | Ad group-level budget | Optional if using campaign-level budget. |

### Ad Level

| Field | Description | How to Recommend |
|-------|-------------|-----------------|
| Ad type | Standard ad (promoted tweet) | **Single image ad** — we're providing one image. |
| Tweet text | The post copy | 1-2 sentences max. Use headline + brief context. Include product URL. 280 character limit. Concise and bold — match X's fast-paced tone. |
| Media | The ad image | "Upload the PNG file: `ad-x-[product].png`" |
| Website URL | Destination for clicks | Product URL with UTM: `?utm_source=twitter&utm_medium=paid&utm_campaign=[campaign-name]` |
| Website card headline | Card headline (if using website card) | Use the headline from Step 2. |
| Website card description | Card description | Short value prop. |
| Call to action | Optional CTA overlay | Not all ad types support this. If available: "Learn More", "Sign Up", "Download", "Shop Now". |

---

## General Recommendations (All Platforms)

Include these tips in every campaign setup guide:

### Budget Guidance
- **Start small:** $20-50/day for 5-7 days. This gives the algorithm enough data to optimize.
- **Scale what works:** After the test period, double the budget on the best-performing ad set. Pause underperformers.
- **Set a cap:** Always set a campaign spending limit for first-time campaigns to avoid surprises.

### Tracking
- **UTM parameters on every URL.** Template: `?utm_source=[platform]&utm_medium=paid&utm_campaign=[campaign-name]&utm_content=[ad-variant]`
- **Install the platform's tracking pixel** (Meta Pixel, Reddit Pixel, LinkedIn Insight Tag, X Pixel) before launching. Without it, you can't measure conversions.

### Testing
- **Run one variable at a time.** Don't change the image, headline, and audience simultaneously. Change one thing per variant so you know what worked.
- **Create 2-3 ad variants** with different headlines or visuals. Let the platform optimize delivery toward the winner.

### Audience
- **Start broad, then narrow.** Let the platform find your audience with broader targeting first. Narrow to top-performing segments after 1-2 weeks of data.
- **Exclude existing customers** if possible, to focus spend on new acquisition.
