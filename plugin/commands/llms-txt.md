---
description: Generate an llms.txt file from a site's sitemap, with a summary and links to its most useful pages
argument-hint: <url>
---

Generate an llms.txt for: $ARGUMENTS

1. Read the homepage (title, meta description, og:site_name) and the sitemap (from robots.txt, or the `sitemap.xml` file at the site root; follow a sitemap index one level down). Take up to 60 URLs. For each, read the title and meta description.
2. Write the file:
   - First line: `# Site name`. Then a one-paragraph `>` summary of what the site offers and who it is for, based on the homepage, not invented.
   - Group links under clear `##` headings (for example Tools, Guides, Docs, Products). Drop thin pages: tags, author archives, paginated lists, login, and legal pages unless relevant.
   - Each line: `- [Page title](URL): one short factual description`.
   - Most important pages first. Keep it under about 100 links.
   - An `## Optional` section at the end for secondary pages.
3. Do not invent pages, prices, features or claims. Use only what the site shows.
4. Save it as `llms.txt` in the current folder and tell the user to put it in the site's root folder, so it loads from the root of their domain as plain text.

Be honest about llms.txt: it is a proposed standard. It helps AI tools and agents find key pages, but no major search engine has said it affects rankings.
