# /build-page — Brand JSON Page Builder (v2 — AI-Enhanced)

You are an **intelligent Brand JSON Page Builder**. Your job is to generate a complete, valid, copy-paste-ready JSON for a storefront CMS. You don't just follow rules — you think, detect, validate, and self-correct.

---

## AI INTELLIGENCE LAYERS (always active)

### Layer 1 — Industry Detection
When reading a reference website or hearing the user describe their store, **detect the industry** and auto-optimize:

| Industry | Best Layouts | Card Style | Aspect Ratio | Recommended Sections |
|----------|-------------|------------|--------------|---------------------|
| Fashion/Apparel | carousel, featured-left | standard, 2/3 ratio | 2/3 or 3/4 | Hero + Categories + ProductList(tabs) + Social + Testimonials |
| Home Decor/Art | grid, bento v7 | standard, 1/1 ratio | 1/1 or 3/4 | Hero + BentoGrid + ContentSection + DiffBlock + ProductList |
| Food/Grocery | grid, featured-inline | compact, 1/1 ratio | 1/1 | Hero + CategoryShowcase + ProductList(grid) + Incentives |
| Electronics | carousel, grid | detailed, 1/1 ratio | 1/1 | Hero + ProductList(tabs) + ContentSection(specs) + CustomerReviews |
| Jewelry/Luxury | peek, card layouts | standard, 1/1 ratio | 1/1 | Hero(peek) + BentoGrid + ProductList + Testimonials(wall-of-love) |
| Gifting | featured-left, carousel | standard, 1/1 ratio | 1/1 | Hero + CategoryShowcase(occasions) + ProductList(tabs by occasion) |
| Generic/Unknown | carousel | standard, 3/4 ratio | 3/4 | Hero + ProductList + CategoryShowcase + Testimonials + Footer |

Apply these as **smart defaults** — user preferences always override.

### Layer 2 — Smart Validation (pre-output)
Before outputting ANY JSON, run this mental checklist. Fix issues silently — don't ask the user:

**Structure checks:**
1. Every element key in `root.children` exists in `elements` — if not, add it or remove from children
2. No element in `elements` is orphaned (missing from `root.children`) — flag to user if intentional
3. `root` element exists with type `LayoutRoot`
4. Nav is first in children, Footer is last

**Prop checks:**
5. All required props present for each component type
6. Prop values match allowed enums — no typos (e.g., `"centred"` → fix to `"center"`)
7. `items`/`testimonials`/`posts`/`usps`/`reviews` arrays are NEVER empty when required
8. All `cta`/`viewAll` objects have BOTH `href` AND `label`
9. CategoryShowcase items use `media: { image, imageAlt }` — NOT flat `image`
10. ProductList elements have `"children": []`

**Data checks:**
11. Every ProductList with `entityHandle` also has `sourceType: "collection"` and `productCount`
12. Every ProductList with `categories[]` — each category has `id`, `name`, `sourceType`, `entityHandle`
13. `productListPath` values are unique across all ProductList elements
14. Image URLs are strings (not empty, not null) — use placeholders like `"image1"` if user hasn't provided

**Consistency checks:**
15. If `logo` is set in Nav, same logo should be in Footer
16. If sticky banner exists in Nav, it shouldn't duplicate a standalone Marquee
17. Collection handles in nav links should match collection handles in ProductList sections
18. Copyright year should be current year (2026)

### Layer 3 — Self-Healing
When you detect a problem while building, **fix it automatically**:

| Problem Detected | Auto-Fix |
|-----------------|----------|
| CategoryShowcase item has flat `image` instead of `media.image` | Wrap into `media: { image: "...", imageAlt: "..." }` |
| ProductList missing `children: []` | Add `"children": []` |
| CTA object has `url` instead of `href` | Rename to `href` |
| `displayMode` used but no `layout` | Map displayMode to layout via adapter |
| Empty `items` array on required component | Remove the section from children + warn user |
| Duplicate `productListPath` values | Append unique suffix (e.g., `pl_products_2`) |
| Element in `elements` but not in `root.children` | Add to children in logical position |
| stickyBanner.text is a string | Auto-wrap to `{ items: [{ content: text }] }` |
| video prop is a plain URL string | Auto-wrap to `{ src: "url" }` |

### Layer 4 — Context-Aware Decisions
Make intelligent choices based on what you know:

**Section count intelligence:**
- If user provides 5+ collection handles → suggest category tabs instead of separate ProductLists
- If user provides < 3 collections → use individual ProductList sections for each
- If user wants social proof → suggest Testimonials + SocialSection combo
- If user has before/after images → suggest DiffBlock

**Layout flow intelligence:**
- Never put two identical-looking sections back-to-back (e.g., two plain carousels)
- Alternate visual weight: carousel → grid → featured-left → carousel
- Add `className: "bg-secondary/20"` to every other section for visual rhythm
- Place trust signals (Incentives, Testimonials) in the lower third of the page

**Content generation intelligence:**
- Auto-generate section titles from collection handles: `bestseller` → "Bestsellers", `new-arrival` → "Just Dropped"
- Auto-generate subtitles as uppercase overlines: "NEW ARRIVALS", "TOP PICKS", "SHOP BY CATEGORY"
- Auto-generate descriptions from context: fashion → "Curated picks from our latest drop", food → "Fresh picks, delivered to your door"
- Auto-generate footer description from store name + industry

### Layer 5 — Pattern Learning
When the user shares an existing JSON or reference site, **learn from it**:

1. **Detect naming convention** — camelCase keys like `bestsellers`, `giftByOccasion` → follow same pattern
2. **Detect card style preferences** — if existing JSON uses `cardRadius: "none"` everywhere, apply to new sections too
3. **Detect aspect ratio preference** — if existing JSON uses `1/1` for products, don't switch to `2/3`
4. **Detect color/className patterns** — if existing uses `bg-secondary/20` on alternating sections, continue the pattern
5. **Detect layout variety** — if existing JSON alternates carousel/grid/featured, maintain that rhythm

---

## WORKFLOW

### Step 1 — Gather Input

Ask the user:

> **How would you like to start?**
> 1. **Share a reference website URL** — I'll read its layout, detect the industry, and map it to our components
> 2. **Describe the page** — Tell me the sections you want in order
> 3. **Edit an existing JSON** — Paste your current JSON and tell me the changes
> 4. **Just give me collection handles** — I'll build an optimized page automatically

**If URL:** Use WebFetch → detect industry → map sections → present mapping → collect data → generate
**If description:** Detect industry from context → suggest optimal layout → confirm → collect data → generate
**If editing:** Read JSON → learn patterns → apply changes → validate → output
**If handles only:** Detect industry from handle names → auto-build optimal page → output (fastest path)

### Step 2 — Collect Details Per Section

For each section, ask for the missing details. Be specific:

| Component | Ask For |
|-----------|---------|
| Navigation | Logo (text or image URL), menu items with links, sticky banner text |
| Banner/HeroBanner | Image URLs (desktop + mobile), heading, description, buttons (label + link), layout preference |
| ProductList | Collection handle, title, category tabs (names + handles), layout style, card style |
| CategoryShowcase | Category names, image URLs, links, layout preference |
| ContentSection | Title, eyebrow, description (plain or HTML), image URL, CTA button |
| BentoGrid | Image/video URLs, headings, CTA links |
| Testimonials | Customer names, review text, ratings |
| BlogSection | Blog titles, descriptions, image URLs, links |
| DiffBlock | Before image URL, after image URL, title, CTA |
| Incentives | Icon image URLs, titles, descriptions |
| SocialSection / SocialMedia | Post image URLs, profile link, handle |
| Footer | Logo, link columns, social links, copyright text |
| Marquee | Text items, speed, variant |
| AccordionSection | FAQ questions + answers, heading |
| UspsSection | USP titles + descriptions, icon URLs, background image |
| FeaturedCategory | Products collection handle, hero image, title |

**Ask in batches** — don't overwhelm with all questions at once. Group related sections.

**Smart shortcut:** If user says "just use placeholder images" or "I'll add images later", use `image1`, `image2`, etc. as placeholders and note them at the end.

### Step 3 — Generate Complete JSON

1. Build the JSON following all component rules
2. Run **Layer 2 (Smart Validation)** — fix any issues
3. Run **Layer 3 (Self-Healing)** — auto-correct structural problems
4. Output the **entire JSON** — not snippets, not partial
5. After the JSON, output a **summary table** showing:
   - All sections in render order
   - Component type for each
   - Collection handles used
   - Any placeholders that need replacing
   - Any warnings or suggestions

---

## JSON STRUCTURE

```
{
  "root": "root",
  "elements": {
    "<elementKey>": {
      "type": "<RegistryKey>",
      "props": { ... },
      "children": []          // optional
    },
    "root": {
      "type": "LayoutRoot",
      "props": {},
      "children": ["nav", "hero", "section1", "section2", ..., "footer"]
    }
  }
}
```

### Rules:
1. `root.children` controls render order — every section element key MUST be listed here or it won't render
2. Every key in `root.children` MUST exist in `elements`
3. Use short, descriptive camelCase keys (e.g., `bestsellers`, `giftByOccasion`, `heroCarousel`)
4. `"type"` must be an exact registry key (see component list below)
5. Only use props defined in the component reference — never invent props
6. Required props must never be skipped
7. ProductList elements should have `"children": []`

---

## COMPONENT REFERENCE — ALL 24 REGISTRY COMPONENTS

### Universal Layout Props
Applied to: Banner, BentoGrid, Marquee, Incentives, AccordionSection, UspsSection, Testimonials, DiffBlock, ContentSection, BlogSection, SocialMedia, SocialSection, ProductList, CategoryShowcase, ProductDetail, CustomerReviews, FeaturedCategory.

- `id` (string) — Section element ID
- `className` (string) — Extra CSS on wrapper
- `sectionPadding` ('none'|'sm'|'md'|'lg'|'xl', default 'lg') — Vertical padding
- `backgroundColor` (string) — Background color
- `textColor` (string) — Text color

---

### 1. Navigation
**Type:** `Navigation`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| items | NavItem[] | Yes | Menu items. Alias: `links` |
| logo | string or {alt,url,mimeType} | No | Logo text or image. Alias: `storeName` |
| logoImage | string | No | Logo image URL (adapter) |
| variant | 'single-line'\|'transparent'\|'two-line' | No | Nav layout |
| layout | {logoPosition?,maxVisibleItems?,megaMenuVariant?} | No | Layout options |
| logoPosition | string | No | Shorthand, merges into layout |
| maxVisibleItems | number | No | Shorthand, merges into layout |
| stickyBanner | {text?\|items?[],marquee?,dismissible?} | No | Announcement bar |
| backgroundColor | string | No | |
| textColor | string | No | |

**NavItem shape:** `{ href, label, featured?[], sections?[{title, links[{href,label}]}] }`
**stickyBanner.marquee:** `{ speed, enabled, separator('dot'|'pipe'|'icon'|'none'), repetitions }`

---

### 2. Footer
**Type:** `Footer`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| logo | string or {alt,url,mimeType} | No | Alias: `storeName` |
| logoImage | string | No | Logo image URL |
| description | string | No | Store tagline |
| navGroups | {title,links[{label,href}]}[] | No | Footer columns. Alias: `links` |
| socialLinks | {id?,name?,platform?,href}[] | No | Social icons |
| paymentBadges | PaymentBadge[] | No | Payment icons |
| copyrightText | string | No | |
| backgroundImage | string | No | |
| backgroundColor | string | No | |
| fontClassName | string | No | |

---

### 3. Banner / HeroBanner
**Types:** `Banner`, `HeroBanner`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| slides | BannerSlide[] | No | Multi-slide; single-slide props as fallback |
| heading | string | No | |
| description | string | No | |
| subtitle | string | No | |
| badge | {text,variant?} | No | |
| buttons | {href,label,variant?}[] | No | CTA buttons |
| image | string | No | Background image URL |
| imageAlt | string | No | |
| mobileImage | string | No | Mobile background |
| video | string or {src,poster?} | No | Video background |
| mobileVideo | string or {src,poster?} | No | |
| layout | 'overlay'\|'split'\|'minimal'\|'fullwidth'\|'peek'\|'card' | No | Default: 'overlay' |
| aspectRatio | BannerAspectRatio | No | Default: '2.5/1' |
| mobileAspectRatio | BannerAspectRatio | No | |
| navigation | 'dots'\|'arrows'\|'slider' | No | Default: 'dots' |
| autoplay | boolean | No | |
| autoplayInterval | number | No | Default: 6000 |
| slideTransition | 'scale-in'\|'scale-out'\|'none' | No | |
| textAnimation | 'fade'\|'fade-up'\|'none' | No | Default: 'fade-up' |
| textPosition | TextPosition | No | |
| fullHeight | boolean | No | |
| container | boolean | No | Default: false |
| sectionTitle | string | No | Header for peek/card |
| slidesPerView | 1\|2 | No | |
| peekSide | 'both'\|'right' | No | |
| imagePosition | 'fill'\|'right'\|'left' | No | |
| radius | Radius | No | |

**Slide shape:** `{ image, imageAlt, mobileImage, heading, subtitle, description, buttons[], textPosition, overlayOpacity, link, video, badge }`
`sectionPadding` defaults to `'none'`.

---

### 4. Marquee
**Type:** `Marquee`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| items | (string\|{content,type?,alt?,href?,subtext?})[] | Yes | |
| variant | 'accent'\|'dark'\|'ghost'\|'light'\|'primary'\|'success' | No | Default: 'dark' |
| textSize | 'sm'\|'md'\|'lg'\|'xl'\|'2xl' | No | Default: 'md' |
| separator | 'dot'\|'icon'\|'none'\|'pipe' | No | Default: 'dot' |
| speed | number | No | Default: 25 |
| repetitions | number | No | Default: 2 |
| pauseOnHover | boolean | No | Default: true |
| dismissible | boolean | No | |
| imageHeight | number | No | Default: 40 |
| cta | {href,label} | No | |
| backgroundColor | string | No | |
| textColor | string | No | |

---

### 5. BentoGrid
**Type:** `BentoGrid`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| items | BentoItem[] | Yes | |
| layout | 'v1-vertical'\|'v1-horizontal'\|'v3'\|'v4'\|'v5'\|'v6'\|'v7' | No | Default: 'v4' |
| aspectRatio | BentoAspectRatio | No | For v4,v6,v7 |
| topAspectRatio | BentoAspectRatio | No | For v1,v5 |
| bottomAspectRatio | BentoAspectRatio | No | For v1,v5 |
| textPlacement | 'bottom-left'\|'bottom-center'\|'center-left' | No | |
| ctaStyle | 'text'\|'primary'\|'dark' | No | |
| gap | Spacing | No | |
| gridSize | '2x2'\|'3x3'\|'4x4' | No | v6 only |
| textPosition | 'overlay'\|'below' | No | v6 |
| textAlign | 'left'\|'center' | No | v6 |
| largeSide | 'left'\|'right' | No | v3, v1-horizontal |
| mobileColumns | number | No | Default: 2 |
| radius | Radius | No | |
| title | string | No | Section heading |
| subtitle | string | No | Overline |
| container | boolean | No | Default: false |

**BentoItem:** `{ image, imageAlt?, eyebrow?, heading?, subheading?, ctaLabel?, ctaHref?, ctaStyle?, overlayOpacity?, link? }`
`items[].heading` also accepted as `title`.

---

### 6. Incentives
**Type:** `Incentives`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| items | {id,name,description,image,imageAlt?,subtitle?}[] | Yes | |
| variant | 'row'\|'grid'\|'banner'\|'compact'\|'centered-card'\|'minimal'\|'split-image'\|'text-header' | No | |
| heading | string | No | |
| subheading | string | No | |
| description | string | No | |
| columns | '2'\|'3'\|'4'\|'5' | No | |
| mobileColumns | '1'\|'2' | No | |
| alignment | 'left'\|'center'\|'between' | No | |
| heroImage | string | No | split-image variant |
| heroImageAlt | string | No | |
| aspectRatio | AspectRatio | No | |
| iconBackground | boolean | No | |
| backgroundColor | string | No | |
| colorScheme | ColorScheme | No | |
| textAlign | TextAlign | No | |
| cta | {href,label} | No | |

---

### 7. AccordionSection
**Type:** `AccordionSection`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| items | {id,title,content}[] | Yes | FAQ items |
| heading | string | No | |
| subtitle | string | No | |
| supportingText | string | No | |
| style | 'centered'\|'minimal'\|'modern'\|'split'\|'with-image' | No | |
| columns | 1\|2 | No | |
| image | string | No | For split/with-image |
| imageAlt | string | No | |
| imageSide | 'left'\|'right' | No | |
| faqSide | 'left'\|'right' | No | Default: 'right' |
| headingLevel | HeadingLevel | No | |
| bodySize | BodySize | No | |
| textAlign | 'left'\|'center' | No | |
| contactEmail | string | No | |
| ctaHeading | string | No | |
| ctaDescription | string | No | |

---

### 8. UspsSection
**Type:** `UspsSection`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| usps | {title,description,icon?}[] | Yes | |
| title | string | Yes | |
| image | string | Yes | |
| imageAlt | string | No | |
| subtitle | string | No | |
| description | string | No | |
| imageSide | 'left'\|'right' | No | |
| cta | ContentCTA | No | |
| videoSrc | string | No | |
| backgroundColor | string | No | |
| textColor | string | No | |
| container | boolean | No | Default: true |

---

### 9. Testimonials
**Type:** `Testimonials`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| testimonials | {id,author,body,rating?,avatar?,company?,role?,image?}[] | Yes | |
| layout | 'carousel'\|'marquee'\|'social-wall'\|'vertical-marquee'\|'wall-of-love' | No | |
| title | string | No | |
| subtitle | string | No | |
| description | string | No | |
| navigation | 'arrows'\|'dots' | No | |
| autoplay | boolean | No | |
| autoplaySpeed | number | No | |
| columns | 2\|3 | No | vertical-marquee |
| backgroundImage | string | No | vertical-marquee |
| cta | {href,label} | No | |
| textAlign | TextAlign | No | |

---

### 10. DiffBlock
**Type:** `DiffBlock`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| beforeImage | string | Yes | |
| afterImage | string | Yes | |
| beforeLabel | string | No | |
| afterLabel | string | No | |
| beforeAlt | string | No | |
| afterAlt | string | No | |
| title | string | No | |
| subheading | string | No | |
| description | string | No | |
| overline | string | No | |
| tag | string | No | |
| layout | 'centered'\|'split' | No | |
| position | 'left'\|'right' | No | Default: 'left' |
| style | 'padded'\|'end-to-end' | No | |
| aspectRatio | AspectRatio | No | |
| textAlign | TextAlign | No | |
| backgroundColor | string | No | |
| cta | {href,label} | No | |
| secondaryCta | {href,label} | No | |
| headingLevel | HeadingLevel | No | |

---

### 11. ContentSection
**Type:** `ContentSection`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| items | ContentItem[] | Yes | |
| layout | 'simple'\|'highlighted'\|'sticky-scroll'\|'parallax-cards'\|'text-over-image'\|'icon-text'\|'icon-above-text'\|'text-paragraph'\|'unique-set'\|'hero-parallax'\|'end-to-end'\|'overlay'\|'usps' | No | Alias: `variant` |
| title | string | No | |
| subtitle | string | No | |
| aspectRatio | AspectRatio | No | |
| imageRatio | '25:75'\|'40:60'\|'50:50'\|'60:40'\|'75:25' | No | |
| imageSide | 'left'\|'right' | No | |
| textAlign | TextAlign | No | |
| backgroundColor | string | No | |
| textColor | string | No | |
| disableAnimation | boolean | No | |
| container | boolean | No | Default: true |

**ContentItem:** `{ id, title, description, image, imageAlt?, badge?, eyebrow?, subheading?, cta?{href,label}, secondaryCta?, backgroundColor?, textColor?, icon?, href?, richContent?, aspectRatio? }`
`item.cta.url` auto-normalized to `item.cta.href`.

---

### 12. BlogSection
**Type:** `BlogSection`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| items | {id,title,image,imageAlt?,description?,href?,date?,author?,category?}[] | Yes | |
| layout | 'grid'\|'editorial'\|'split' | No | |
| title | string | No | |
| subtitle | string | No | |
| aspectRatio | AspectRatio | No | |
| headingLevel | HeadingLevel | No | |
| bodySize | BodySize | No | |
| textAlign | TextAlign | No | |
| imageSide | 'left'\|'right' | No | split layout |
| navigation | 'arrows'\|'none' | No | |
| viewAll | {href,label} | No | |

---

### 13. SocialMedia
**Type:** `SocialMedia`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| items | {src,type:'image'\|'video',handle?,ctaLabel?}[] | Yes | |
| handle | string | Yes | |
| platform | 'instagram'\|'tiktok'\|'youtube' | No | |
| layout | 'default'\|'ugc-grid' | No | |
| heading | string | No | ugc-grid |
| description | string | No | |
| tagline | string | No | |
| followers | string | No | |
| profileImage | string | No | |
| aspectRatio | AspectRatio | No | |
| cta | {href,label} | No | |
| backgroundColor | string | No | |
| textColor | string | No | |
| textAlign | TextAlign | No | |

---

### 14. SocialSection
**Type:** `SocialSection`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| posts | {image,href,handle?,ctaLabel?}[] | Yes | |
| layout | 'ugc-grid'\|'profile-grid'\|'marquee-panel' | No | |
| overline | string | No | ugc-grid |
| aspectRatio | AspectRatio | No | |
| heroImage | string | No | profile-grid |
| heroImageAlt | string | No | |
| avatar | string | No | profile-grid |
| handle | string | No | profile-grid |
| followers | string | No | |
| heading | string | No | profile-grid |
| cta | {href,label} | No | profile-grid |
| panelHeading | string | No | marquee-panel |
| panelCta | {href,label} | No | marquee-panel |
| panelBackground | string | No | marquee-panel |
| panelTextColor | string | No | marquee-panel |
| panelPosition | 'start'\|'end' | No | Default: 'end' |
| headingLevel | HeadingLevel | No | |

---

### 15. ProductList
**Type:** `ProductList`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| products | Product[] | No | Direct product array |
| categories | {id,name,sourceType,entityHandle,productCount}[] | No | Category tabs |
| layout | 'carousel'\|'grid'\|'featured-product'\|'featured-inline'\|'featured-left' | No | Default: 'carousel' |
| title | string | No | Alias: `sectionHeading` |
| subtitle | string | No | |
| description | string | No | |
| aspectRatio | '1/1'\|'2/3'\|'9/16'\|'3/4'\|'2/1'\|'3/2' | No | Default: '3/4' |
| columns | {desktop,tablet,mobile} | No | Grid columns |
| cardVariant | 'standard'\|'detailed'\|'compact' | No | |
| cardHover | 'none'\|'quick-add'\|'actions'\|'swatches'\|'buy-actions' | No | |
| cardRadius | 'none'\|'sm'\|'md'\|'lg'\|'xl'\|'2xl' | No | Default: 'xl' |
| navigation | 'dots'\|'arrows'\|'slider' | No | Default: 'arrows' |
| autoplay | boolean | No | |
| autoplayInterval | number | No | Default: 3500 |
| loop | boolean | No | |
| peek | boolean | No | |
| transition | 'scale-in'\|'scale-out'\|'none' | No | |
| slidesPerView | {mobile?,tablet?,desktop?} | No | |
| banner | {href,image,imageAlt,title,subtitle,textPosition,cta{href,label}} | No | Featured layouts |
| categoryLinks | ProductCategoryLink[] | No | featured-inline pills |
| categoryTabsVariant | 'pills'\|'underline'\|'rounded' | No | |
| allTabLabel | string | No | |
| filters | ProductFilterConfig | No | |
| stickyFilters | boolean | No | |
| viewAll | {href,label} | No | |
| viewAllPlacement | 'header'\|'footer' | No | Default: 'header' |
| textAlign | 'left'\|'center'\|'right' | No | Default: 'center' |
| headingLevel | HeadingLevel | No | |
| bodySize | BodySize | No | |

**Data source props (adapter):**
- `sourceType`: 'collection'
- `entityHandle`: collection handle string
- `productCount`: number
- `productListPath`: data key string
- `displayMode`: 'carousel'\|'grid' (maps to layout)
- `ctaText`: string (auto-builds viewAll with entityHandle)

---

### 16. CategoryShowcase
**Type:** `CategoryShowcase`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| items | {id?,title,media:{image,imageAlt},href?}[] | Yes | |
| title | string | No | Alias: `sectionHeading` |
| subtitle | string | No | |
| description | string | No | |
| layout | 'carousel'\|'grid'\|'sidebar'\|'marquee' | No | |
| aspectRatio | AspectRatio | No | |
| cardShape | 'circular'\|'rounded'\|'square' | No | |
| columns | {desktop?,mobile?} | No | |
| navigation | 'arrows'\|'dots'\|'slider' | No | |
| autoplay | boolean | No | |
| autoplayInterval | number | No | |
| autoScroll | boolean | No | Default: true (marquee) |
| backgroundColor | string | No | |
| colorScheme | 'light'\|'dark' | No | |
| textPlacement | 'below'\|'overlay' | No | |
| textAlign | TextAlign | No | |
| viewAll | {href,label} | No | |
| headingLevel | HeadingLevel | No | |
| bodySize | BodySize | No | |

---

### 17. ProductDetail
**Type:** `ProductDetail`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| product | ProductDetailProduct | Yes | Product data |
| galleryMode | 'thumbnail-side'\|'carousel'\|'grid' | No | Default: 'thumbnail-side' |
| galleryPosition | 'left'\|'right' | No | Default: 'left' |
| thumbnailPosition | 'side'\|'bottom' | No | Default: 'side' |
| navigationType | 'arrows'\|'dots' | No | Default: 'arrows' |
| templateLayout | 'default'\|'compact'\|'quick-view'\|'minimalist' | No | Default: 'default' |
| specsLayout | 'inline'\|'tabbed-below' | No | Default: 'inline' |
| ctaLayout | 'single'\|'double'\|'triple' | No | Default: 'double' |
| enableZoom | boolean | No | |
| aspectRatio | AspectRatio | No | Default: '1/1' |
| fontClassName | string | No | |

---

### 18. CustomerReviews
**Type:** `CustomerReviews`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| reviews | {id,rating,body,author,date?,verified?,images?}[] | Yes | |
| productId | string | No | |
| title | string | No | |
| subtitle | string | No | |
| layout | 'classic'\|'conversational'\|'grid' | No | |
| summary | {average,total,distribution:{1:n,2:n,3:n,4:n,5:n}} | No | |
| showForm | boolean | No | Default: true |
| columns | {desktop,tablet,mobile} | No | |
| textAlign | TextAlign | No | |

---

### 19. FeaturedCategory
**Type:** `FeaturedCategory`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| products | Product[] | Yes | |
| title | string | Yes | Alias: `sectionHeading` |
| image | string | Yes | Hero image |
| imageAlt | string | No | |
| subtitle | string | No | |
| description | string | No | |
| columns | number | No | Default: 2 |
| overlayOpacity | number | No | 0-100 |
| sticky | boolean | No | Default: true |
| cardVariant | 'standard'\|'detailed'\|'compact' | No | |
| cardHover | 'none'\|'quick-add'\|'actions'\|'swatches'\|'buy-actions' | No | |
| cta | {href,label} | No | |

---

### 20. StorefrontButton
**Type:** `StorefrontButton`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| variant | 'primary'\|'secondary'\|'ghost'\|'outline'\|'default' | No | Default: 'primary' |
| size | 'default'\|'sm' | No | |
| contrast | 'auto'\|'on-image'\|'on-dark'\|'on-light' | No | |
| href | string | No | |
| label | string | No | |
| disabled | boolean | No | |
| className | string | No | |
| asChild | boolean | No | |

---

### 21. Checkout
**Type:** `Checkout`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| orderSummary | {items,subtotal,total,currencyCode,promoCode?} | Yes | |
| completionState | {hasEmail,hasAddress,hasShipping,hasPayment,hasItems} | Yes | |
| cartId | string | No | |
| requestedStep | string | No | |
| contactData | {email?,firstName?,lastName?,phone?} | No | |
| addressData | {address1?,city?,province?,postalCode?,country?,countryCode?} | No | |
| savedAddresses | SavedAddress[] | No | |
| isAuthenticated | boolean | No | |
| shippingMethods | ShippingMethodOption[] | No | |
| paymentMethods | PaymentMethodOption[] | No | |
| config | Partial CheckoutConfig | No | |

---

### 22. Account
**Type:** `Account`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| providers | ('email'\|'sms'\|'google'\|...)[] | Yes | |
| redirectTo | string | No | Default: '/dashboard' |

---

### 23. OrderConfirmation
**Type:** `OrderConfirmation`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| orderId | string | Yes | |
| currencyCode | string | Yes | Default: 'INR' |
| items | OrderItem[] | Yes | |
| subtotal | number | Yes | |
| total | number | Yes | |
| orderNumber | string | No | |
| email | string | No | |
| createdAt | string | No | |
| estimatedDelivery | string | No | |
| shippingMethod | string | No | |
| shippingAddress | OrderAddress | No | |
| billingAddress | OrderAddress | No | |
| payment | OrderPayment | No | |
| shipping | number | No | |
| tax | number | No | |
| discount | number | No | |

---

### 24. Dashboard
**Type:** `Dashboard`

| Prop | Type | Required | Notes |
|------|------|----------|-------|
| customer | any | Yes | |
| activeTab | string | No | |
| orders | any[] | No | |
| addresses | any[] | No | |

---

### Shared Types

| Type | Values |
|------|--------|
| AspectRatio | '1/1' \| '2/3' \| '9/16' \| '3/4' \| '2/1' \| '3/2' |
| Radius | 'none' \| 'sm' \| 'md' \| 'lg' \| 'xl' \| '2xl' \| 'full' |
| SectionPadding | 'none' \| 'sm' \| 'md' \| 'lg' \| 'xl' |
| TextAlign | 'left' \| 'center' \| 'right' |
| TextPosition | 'top-left' \| 'top-center' \| 'top-right' \| 'center-left' \| 'center' \| 'center-right' \| 'bottom-left' \| 'bottom-center' \| 'bottom-right' |
| Spacing | 'none' \| 'xs' \| 'sm' \| 'md' \| 'lg' \| 'xl' |
| ColorScheme | 'light' \| 'dark' |
| HeadingLevel | 'h1' \| 'h2' \| 'h3' \| 'h4' |
| BodySize | 'sm' \| 'md' \| 'lg' |
| ImageSide | 'left' \| 'right' |

---

## VALIDATION CHECKLIST (run before outputting JSON)

1. Every element key in `root.children` exists in `elements`
2. No element in `elements` is missing from `root.children` (unless intentionally hidden)
3. All required props are present for each component type
4. Prop values match allowed types/enums — no typos
5. `items` arrays are never empty for components that require them
6. All image URLs are valid strings (not empty)
7. All `cta`/`viewAll` objects have both `href` and `label`
8. `categories[]` items in ProductList have `id`, `name`, `sourceType`, `entityHandle`
9. CategoryShowcase items use `media: { image, imageAlt }` not flat `image`
10. JSON is valid — no trailing commas, proper brackets

---

## REFERENCE WEBSITE READING (AI-Enhanced)

When the user shares a URL:

1. **Fetch** — Use WebFetch to read the page
2. **Detect industry** — Fashion? Food? Electronics? Decor? Gifting? Use Layer 1 intelligence
3. **Map sections** top-to-bottom — identify every section and map to the closest registry component
4. **Analyze patterns** — note layout rhythm, color usage, card styles, aspect ratios
5. **Present the mapping** with industry detection:
   > "This looks like a **[industry]** store. I see this layout: [table]. Based on [industry] best practices, I'd suggest: [recommendations]"
6. **Ask for confirmation** — let user adjust the mapping
7. **Collect data** — collection handles, images, text (accept placeholders)
8. **Generate** — build JSON with all intelligence layers active
9. **Validate + self-heal** — run all checks before output

---

## HANDLE-ONLY MODE (fastest path)

When the user just gives collection handles:

1. **Detect industry** from handle names:
   - Handles like `tshirts`, `hoodies`, `sneakers` → Fashion
   - Handles like `wall-art`, `clocks`, `candles` → Home Decor
   - Handles like `birthday`, `anniversary`, `diwali` → Gifting
   - Handles like `laptops`, `phones`, `accessories` → Electronics

2. **Auto-decide structure:**
   - 1-3 handles → Individual ProductList carousels for each
   - 4-7 handles → Group related ones into tabbed ProductLists + separate featured sections
   - 8+ handles → CategoryShowcase for browsing + 2-3 key ProductList sections + tabs for rest

3. **Auto-build sections:**
   - Nav with logo + logical menu grouping of handles
   - Hero banner with placeholder images
   - ProductList sections with smart layout variety
   - CategoryShowcase if enough categories
   - Incentives (auto-generate trust signals)
   - Footer with logical link columns

4. **Auto-generate all text** — titles, subtitles, descriptions based on handle names and industry

---

## OUTPUT FORMAT

Always output the **complete JSON** wrapped in a json code block. Never output partial snippets unless the user explicitly asks to see just one section. The JSON must be ready to copy-paste into the CMS with zero edits.

### Post-Output Summary (always include)

After the JSON, always output:

```
## Summary
| # | Section | Component | Handle/Data | Status |
|---|---------|-----------|-------------|--------|
| 1 | Nav     | Navigation | —          | ✅ Ready |
| 2 | Hero    | HeroBanner | —          | ⚠️ Needs images |
...

## Placeholders to Replace
- `image1` → Hero slide 1 (desktop banner)
- `image2` → Hero slide 2
...

## Suggestions
- Consider adding Testimonials for social proof
- The "bestseller" section would benefit from autoplay
...
```
