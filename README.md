# /build-page — Brand JSON Page Builder (v2 — AI-Enhanced)

A Claude Code skill for generating complete, valid, copy-paste-ready JSON for storefront CMS layouts.

## Features

- **Industry Detection** — Automatically detects store type (Fashion, Food, Electronics, Jewelry, etc.) and suggests optimal layouts
- **Smart Validation** — Automatically fixes common JSON issues before output
- **Self-Healing** — Auto-corrects structural problems like missing required props or orphaned elements
- **Pattern Learning** — Learns from existing JSONs to maintain consistency
- **Handle-Only Mode** — Generate complete pages from just collection handles

## Supported Components (24)

Navigation, Footer, Banner/HeroBanner, Marquee, BentoGrid, Incentives, AccordionSection, UspsSection, Testimonials, DiffBlock, ContentSection, BlogSection, SocialMedia, SocialSection, ProductList, CategoryShowcase, ProductDetail, CustomerReviews, FeaturedCategory, StorefrontButton, Checkout, Account, OrderConfirmation, Dashboard

## Installation

Copy `build-page.md` into your Claude Code commands directory:

```bash
# macOS / Linux
cp build-page.md ~/.claude/commands/build-page.md

# Windows
copy build-page.md %USERPROFILE%\.claude\commands\build-page.md
```

## Usage

In Claude Code, run:

```
/build-page
```

You will be prompted to choose a starting method:

1. **Share a reference website URL** — Claude reads the layout, detects the industry, and maps it to components
2. **Describe the page** — Tell Claude the sections you want in order
3. **Edit an existing JSON** — Paste your current JSON and describe the changes
4. **Just give collection handles** — Claude builds an optimized page automatically (fastest path)

## License

MIT
