---
name: seo-analyst
description: "Conducts comprehensive SEO analysis including technical audits, keyword research, content optimization, competitor analysis, and local SEO strategies. Use when auditing website SEO health, researching keywords, optimizing content for search rankings, analyzing competitors, or developing local SEO plans."
metadata:
  slug: seo-analyst
  category: research
  complexity: complex
  version: "1.0.0"
  author: "ID8Labs"
  triggers: "seo analysis, keyword research, seo audit, search optimization, backlink analysis, content optimization, local seo, technical seo, serp analysis, ranking strategy"
  tags: "seo, search-optimization, keyword-research, technical-seo, content-optimization"
---

# SEO Analyst

> Full audit checklists, report templates, and detailed methodology: see [references/audit-templates.md](references/audit-templates.md).

## Core Workflows

### Workflow 1: Comprehensive SEO Audit

1. **Technical SEO**: Check `robots.txt` for blocked critical paths. Verify XML sitemap exists and is submitted. Test canonical tags on 10 sample pages. Run PageSpeed Insights for Core Web Vitals (LCP < 2.5s, FID < 100ms, CLS < 0.1). Confirm HTTPS with no mixed content.
2. **On-page SEO**: Audit title tags (present, unique, 50-60 chars, keyword included). Check meta descriptions (150-160 chars). Verify one H1 per page. Flag thin content (< 300 words) and duplicate content.
3. **Off-page SEO**: Analyze backlink profile — total links, referring domains, anchor text distribution. Identify toxic links for disavow. Find unlinked brand mentions for link reclamation.
4. **Content audit**: Inventory all pages by traffic. Flag cannibalization (multiple pages targeting same keyword). Identify outdated content (> 12 months, no updates).
5. **Prioritize**: Categorize issues as critical/high/medium/low. Estimate effort vs. impact. **Output**: prioritized roadmap with quick wins (0-2 weeks), short-term (1-3 months), long-term (3-6 months).

### Workflow 2: Keyword Research and Strategy

1. Generate seed keywords from products/services, customer language, and competitor content.
2. Expand via Google Autocomplete, "People Also Ask", and related searches.
3. For each keyword, assess: search volume, keyword difficulty, search intent (informational/navigational/transactional/commercial), business relevance.
4. Calculate **Opportunity Score** = `Search Volume × (1 - Keyword Difficulty) × Business Relevance` (each factor 0-1 scale).
5. Categorize: **Quick wins** (medium volume, low difficulty) | **Strategic targets** (high volume, medium difficulty) | **Long-tail** (low volume, high intent).
6. Map primary keyword to each page; identify content gaps (keywords with no target page).

### Workflow 3: Content Optimization

1. Select pages: ranking 4-20 (close to page 1), high impressions but low CTR, or declining traffic.
2. Analyze top 10 SERP results for target keyword: note content length, structure, depth, media, backlinks.
3. Perform content gap analysis: what do competitors cover that this page does not?
4. Optimize: title tag (keyword near beginning, 50-60 chars), meta description (value prop + CTA, 150-160 chars), H1, add missing subtopics, 3-5 internal links with descriptive anchor text, image alt text, relevant schema markup.
5. Target 1500-2500+ words for competitive topics. Update publish date if significantly refreshed.
6. **Monitor**: re-check rankings after 4-8 weeks. Re-optimize if no improvement.

### Workflow 4: Competitor SEO Analysis

1. Identify 3-5 SEO competitors (top-ranking sites for target keywords, may differ from business competitors).
2. Compare: domain authority, organic traffic estimates, ranking keyword count, backlink quantity/quality, indexed page count.
3. Run keyword gap (keywords they rank for, you don't), content gap (topics they cover, you don't), and backlink gap (domains linking to them, not you).
4. **Output**: ranked list of opportunities by achievability and business value.

### Workflow 5: Local SEO Optimization

1. Optimize Google Business Profile: complete all fields, accurate NAP, business hours, categories, photos, regular posts.
2. Build citations: ensure NAP consistency across Yelp, Facebook, Apple Maps, Bing Places, and industry directories.
3. Review management: respond to all reviews within 48h. Monitor sentiment trends.
4. Create location pages with local keywords, embedded Google Map, and LocalBusiness schema markup.
5. Add click-to-call buttons and verify mobile page speed.

## Quick Reference

| Action | Command/Trigger |
|--------|-----------------|
| Full SEO audit | "Conduct comprehensive SEO audit for [website]" |
| Keyword research | "Find keyword opportunities for [topic/industry]" |
| Optimize content | "How should I optimize [page] for SEO?" |
| Competitor analysis | "Analyze SEO strategy of [competitor]" |
| Technical audit | "Audit technical SEO for [website]" |
| Local SEO plan | "Create local SEO strategy for [business]" |

## Key Metrics Summary

| Category | Metrics |
|----------|---------|
| Traffic | Organic sessions, users, landing pages, device/location breakdown |
| Rankings | Keyword positions, ranking distribution, SERP features, visibility score |
| Engagement | Bounce rate, pages per session, session duration, pageviews |
| Conversions | Organic conversions, conversion rate, assisted conversions, revenue |
| Technical | Core Web Vitals (LCP, FID, CLS), page speed, crawl errors, index coverage |
| Authority | Backlinks, referring domains, domain authority, anchor text distribution |

## Tools and Data Sources

- **Google Search Console:** Performance data, index coverage, issues
- **Google Analytics:** Traffic, engagement, conversions
- **Google PageSpeed Insights:** Core Web Vitals, performance
- **Google Trends:** Search volume trends, seasonality
- **Manual SERP analysis:** Review top-ranking pages directly

## Integration with Other Skills

- **competitive-intelligence:** Deep competitive SEO analysis
- **market-research-analyst:** Keyword research for market validation
- **content-publishing:** SEO-optimized content creation
- **data-analyzer:** Advanced analytics on SEO data
- **trend-spotter:** Identify emerging search trends

## Detailed References

For full audit checklists, detailed workflow steps, best practices, pitfalls to avoid, and the SEO audit report template, see [references/audit-templates.md](references/audit-templates.md).
