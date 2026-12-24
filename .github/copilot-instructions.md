# Copilot instructions

This repository is a single-page site (`index.html`) for the Bhavan's Baroda Class of 2002 25th reunion. It is shared on WhatsApp and read mostly on phones.

## Last updated timestamp

Whenever a change affects content visible on the page, update the "Last updated" timestamp in the footer of `index.html` to the current time in Indian Standard Time (IST, UTC+05:30). Changes to non-visible markup, such as meta tags or styles that don't change what readers see, do not need a new timestamp.

Use this format, with the `datetime` attribute including the `+05:30` offset:

```html
<p>Last updated <time datetime="2026-12-24T00:16+05:30">24 December 2026, 12:16 am IST</time></p>
```

## Content

- Use "Vadodara" for the city. Keep "Baroda" only in the school name ("Bhavan's Baroda", "BVB Baroda").
- Keep wording plain and short. Avoid promotional or filler phrasing.
- Agenda entries and list items are short phrases with no trailing full stop. Paragraphs are full sentences ending with a full stop.
- The page must stay mobile-friendly: no horizontal scrolling at 320 px wide, and tap targets at least 44 px.
