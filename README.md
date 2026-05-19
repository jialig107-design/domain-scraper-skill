# Domain Scraper Skill

A Claude Code skill for building real estate website image scrapers. Contains battle-tested anti-bot bypass strategies, image filtering patterns, gallery navigation methods, and a proven debugging workflow — all distilled from building a production scraper for domain.com.au.

## What This Is

This is a **skill** for Claude Code — a packaged set of instructions and patterns that teaches Claude how to build web scrapers for real estate listing websites. It's NOT a standalone script; it's an AI training resource.

When activated, Claude gains the knowledge to:
- Bypass Akamai/Cloudflare anti-bot protection using local Chrome
- Extract property listing URLs from search pages
- Navigate photo galleries to collect all images
- Filter out non-property images (maps, logos, agent photos, icons)
- Organize downloaded images by round and property

## Installation

```bash
# Clone to Claude Code skills directory
git clone https://github.com/YOUR_USERNAME/domain-scraper-skill.git ~/.claude/skills/domain-scraper/
```

Or manually:
```bash
mkdir -p ~/.claude/skills/domain-scraper/
cp SKILL.md ~/.claude/skills/domain-scraper/
```

## Usage

In Claude Code, simply mention building a scraper for a real estate site:

```
"Build a scraper for realestate.com.au rental listings in Melbourne"
"Create a Zillow image scraper for apartments in New York"
```

Claude will automatically activate this skill and apply the patterns.

You can also force activation:
```
/domain-scraper
```

## What's Inside

### Anti-Bot Bypass Strategies (ranked by effectiveness)

| Method | Result |
|--------|--------|
| Local Chrome + `launch_persistent_context` | ✅ Works |
| Headless Chromium | ❌ Access Denied |
| playwright-stealth | ❌ Access Denied |
| selenium-stealth | ❌ Access Denied |
| undetected-chromedriver | ❌ ARM Mac incompatible |
| Direct HTTP requests | ❌ 403 Forbidden |

### Key Patterns

- **Listing URL discovery** — Regex-based extraction from link elements
- **Image CDN identification** — How to find the actual image hosting domain
- **Gallery navigation** — Keyboard-driven photo viewer traversal
- **Image classification** — alt-text and URL-pattern based filtering
- **Incremental navigation** — Homepage → click → search page (not direct URL jump)

### Debugging Workflow

The skill includes a step-by-step debugging methodology:
1. Test connectivity (headless=False, visit homepage)
2. Analyze page structure (dump all links and images)
3. Build incrementally (verify each step before moving on)
4. Iterate on selectors (print-then-fix loop)

## Real-World Validation

This skill is based on a production scraper that successfully crawled domain.com.au, extracting:

- **622 rental apartment listings** found per search
- **10–15 images** per property (all rooms: living, bedroom, kitchen, bathroom, balcony)
- **38 images** from 3 properties in the test run

The scraper navigates past Akamai bot detection by using the user's actual Chrome browser with a persistent profile — indistinguishable from normal browsing.

## Training New Site Agents

The skill includes a 7-step process for adapting the patterns to new websites:

1. Copy `domain_scraper_chrome.py` and rename
2. Change `BASE_URL` to target site
3. Run the debugging workflow to find listing URL patterns
4. Run the debugging workflow to find image CDN and gallery behavior
5. Adjust selectors in `_get_listing_urls()` and `_get_property_images()`
6. Adjust filters in `_is_valid_property_image()`
7. Create an agent file for the new site

## File Structure

```
domain-scraper-skill/
├── README.md     # This file
└── SKILL.md      # The skill definition (Claude Code loads this)
```

## Prerequisites

The companion scraper script (not included in this skill) requires:

```bash
pip install playwright requests beautifulsoup4
python -m playwright install chromium
```

And a local installation of Google Chrome at `/Applications/Google Chrome.app/`.

## License

MIT — Use this for any real estate scraping project, commercial or personal.

## Disclaimer

This skill is for educational purposes and legitimate data collection. Always respect:
- robots.txt
- Terms of Service
- Rate limits
- Copyright of images

The anti-bot bypass techniques documented here are for understanding how modern web scraping works — use responsibly.
