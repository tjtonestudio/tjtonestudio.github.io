# TJ Tone Studio

The home page for TJ Tone Studio's free music learning tools: https://tjtonestudio.github.io/

Each tool lives in its own repository in this organization and is published under this address, for example
[Interval Lab](https://tjtonestudio.github.io/interval-lab/).

## Files
- `index.html`: the home page. To add a new tool, copy one `<article class="tool">` block, change its text and link, and add the tool's address to `sitemap.xml`.
- `privacy.html`: the privacy policy for the whole site.
- `robots.txt` and `sitemap.xml`: help search engines find every page.
- `ads.txt`: tells ad buyers which AdSense account may sell ads on this site.

## Ads
- `ads.txt` lists TJ Tone Studio's Google AdSense publisher ID (pub-3997256464112925). It has to stay at the root of this repository so it's served at https://tjtonestudio.github.io/ads.txt.
- `index.html` loads Google's ad code in its `<head>` (this is also how AdSense checks the site), and asks for non-personalized ads only.
- Each tool, like Interval Lab, turns on its own ads separately once it has an ad slot ID.

Made by Ivan · © 2026
