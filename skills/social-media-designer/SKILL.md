---
name: social-media-designer
description: "Creates platform-optimized social media graphics and visual content for Instagram, LinkedIn, Twitter/X, Facebook, Pinterest, TikTok, and YouTube. Use when designing social media posts, creating platform-specific graphics, building multi-platform campaigns, or developing branded content templates."
metadata:
  slug: social-media-designer
  category: design
  complexity: simple
  version: "1.0.0"
  author: "ID8Labs"
  triggers: "social media design, social graphics, instagram post, social content, design for social, linkedin carousel, twitter header, facebook cover, pinterest pin, tiktok thumbnail, youtube thumbnail"
  tags: "social-media, design, marketing, content"
---

# Social Media Designer

> Full platform specs, typography guidelines, deliverable templates: see [references/platform-specs.md](references/platform-specs.md).

## Core Workflows

### 1. Instagram Content Suite

1. Determine content type: feed post (1080x1080 square or 1080x1350 portrait), story (1080x1920), reel cover, highlight cover, or profile picture.
2. Design with safe zones: stories reserve top 250px (username/time) and bottom 250px (reply bar/swipe-up).
3. Apply brand colors, 2 fonts max, headline minimum 60-80pt for feed readability.
4. For content series: create a reusable template with color-coding per category and consistent logo placement.
5. **Verify**: view at actual mobile display size (feed posts render ~320px wide on phone).

### 2. LinkedIn Professional Graphics

1. Choose format: single image (1200x627), carousel (1080x1080/slide), article header (1200x627), company cover (1128x191), or personal banner (1584x396).
2. Apply professional aesthetic: data-driven content, industry imagery, clear value proposition.
3. For carousels: cover slide with hook headline + "Swipe for [benefit]" → one idea per slide → final slide with CTA and contact. Add page numbers.
4. **Constraint**: LinkedIn text-heavy is acceptable; keep to 2 fonts, minimum 48pt headlines.

### 3. Twitter/X Visual Content

1. Tweet images: 1200x675px (16:9). Use high contrast and bold, simple messaging. Must be readable at thumbnail size (~506px wide in timeline).
2. Header: 1500x500px. Account for profile picture overlap in bottom-left.
3. Thread graphics: consistent style, numbered sequentially, data visualizations where applicable.

### 4. Multi-Platform Campaign

1. Design master concept: core message, adaptable composition, flexible color system, reusable elements.
2. Resize to each platform: Instagram 1080x1080 → Facebook 1200x630 → Twitter 1200x675 → LinkedIn 1200x627 → Pinterest 1000x1500 → TikTok 1080x1920.
3. Adjust safe zones and text size per platform. Adapt tone (casual for Instagram, professional for LinkedIn).
4. **Rule**: adapt, don't duplicate. Each variant should feel platform-native while keeping the same core message and brand elements.

## Quick Reference

| Action | Example Prompt |
|--------|----------------|
| Instagram post | "Design Instagram post about [topic]" |
| Story template | "Create Instagram story template" |
| LinkedIn carousel | "Design LinkedIn carousel on [topic]" |
| Twitter graphic | "Create Twitter image for [content]" |
| Multi-platform | "Design social campaign for [message]" |
| Profile graphics | "Create social media profile graphics" |

## Platform Dimensions Summary

| Platform | Format | Dimensions | Aspect Ratio |
|----------|--------|------------|--------------|
| Instagram | Feed (square) | 1080x1080px | 1:1 |
| Instagram | Feed (portrait) | 1080x1350px | 4:5 |
| Instagram | Story / Reel | 1080x1920px | 9:16 |
| Facebook | Feed Image | 1200x630px | 1.91:1 |
| Facebook | Cover Photo | 820x312px | 2.7:1 |
| Twitter/X | In-stream Photo | 1200x675px | 16:9 |
| Twitter/X | Header Photo | 1500x500px | 3:1 |
| LinkedIn | Shared Image | 1200x627px | 1.91:1 |
| LinkedIn | Carousel | 1080x1080px | 1:1 |
| Pinterest | Standard Pin | 1000x1500px | 2:3 |
| TikTok | Video | 1080x1920px | 9:16 |
| YouTube | Thumbnail | 1280x720px | 16:9 |
| YouTube | Channel Cover | 2560x1440px | 16:9 |

## Design Principles

**Mobile-First**: Most views happen on mobile. The agent uses large text (minimum 40pt headlines), high contrast, and thumb-friendly interaction zones.

**Scroll-Stopping**: The agent aims for a strong first impression within 0.5 seconds through bold colors, faces, pattern interruption, and curiosity gaps.

**Brand Consistency**: The agent maintains a recognizable color palette, consistent fonts, recurring visual elements, a template system, and a cohesive feed aesthetic.

**Platform-Native**: The agent matches platform culture and tone, uses platform features, and avoids simply reposting identical content everywhere.

**Value-First**: Content should be educational, entertaining, or inspiring with a clear benefit to the viewer and high shareability.

## Non-Obvious Platform Constraints

- **Instagram**: Feed posts with faces get 38% higher engagement. Bright, saturated colors outperform muted palettes. Stories with interactive elements (polls, questions) increase reach.
- **LinkedIn**: Carousels get 3x higher engagement than single images. Text-heavy content is acceptable and performs well. Post Tuesday-Thursday 9am-12pm for best visibility.
- **Twitter/X**: Timeline scrolls fast — content must register in < 1 second. Thread graphics need consistent numbering. Header image: avoid text in bottom-left 200px (profile pic overlap).
- **Pinterest**: Vertical 2:3 ratio significantly outperforms square. Text overlays on pins improve click-through. How-to and tutorial content excels.
- **YouTube**: Thumbnails with faces, bold text, and high contrast get highest CTR. Test safe zones — mobile crops differently than desktop.

See [references/platform-specs.md](references/platform-specs.md) for full typography guidelines, color strategy, deliverable templates, and posting schedules.
