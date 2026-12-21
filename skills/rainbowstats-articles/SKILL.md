---
name: rainbowstats-articles
description: "Use to turn RainbowStats results into a slideshow or article (blog post, report, HTML export) with TEXT_SLIDE, HTML_SLIDE, SLIDESHOW and WIZARD."
---

# RainbowStats: slideshows and articles

Load `rainbowstats-core` first.



## Build the story
```
OPENING=TEXT_SLIDE("Title","What question does this answer?")
NOTE=HTML_SLIDE("<p>Source, units and sample dates.</p>")
STORY=SLIDESHOW(OPENING,NOTE)
WIZARD(STORY)
```
- `TEXT_SLIDE(title,text)` is for prose; `HTML_SLIDE(html)` is for trusted markup and tables.
- Use compact HTML fragments, single-quoted attributes inside the double-quoted
  string, and no scripts, iframes or event handlers.
- List panels in reading order. Keep existing panel definitions, calculations,
  source notes and narrative order if the user already has a deck.
- If the deck is already named, pass its real name to `WIZARD`.

## Export
- The user chooses Export HTML in the article widget. That is a user action; it does
  not publish anything. Give the user the complete script so they can rerun it.
- Check that the widget shows the expected panels in order before you say it works.

## Limits
- Script bounds: 64,000 request bytes, 50,000 script characters, 250 equations.
  HTML slides allow 32,000 HTML characters. Requests producing results over 500,000 characters can fail. Request a smaller extract.
- For a movie or MP4 request, build the slideshow with `SLIDE(...)` and use the
  slideshow widget's own controls.
