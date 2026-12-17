# Understanding AI in Everyday Life

Author: Mike Smith, Harvard University / Axim Collaborative <br>
Version: 20261212

## Summary

What does a high school or college student need to know about AI? This project offers short slide decks covering what I view as key understandings that aren't easily explained elsewhere on the internet.

## Repo Structure

```
.
├── deterministic-and-probabilistic.html   # The slide deck (one self-contained HTML file)
├── outline.md                             # Slide-by-slide content: animations (top 80%) and caption text (bottom 20%)
├── template.md                            # Layout rules every slide follows
├── images/                                # Reference drawings for the characters
│   ├── admin.jpg                          #   Administrator
│   ├── ai.jpg                             #   AI
│   └── db.jpg                             #   Database
├── LICENSE                                # MIT License
└── README.md
```

`outline.md` and `template.md` are the source of truth for what each slide says and shows. The HTML deck implements them. The characters in the deck are redrawn as inline SVG based on the drawings in `images/`, so the deck does not load those image files.

Inside the HTML file, most text lives in the slide markup. The text inside the animations (the Admins' questions, the AI's answers, and the thought-bubble contents) is set in the `SCENES` object near the top of the `<script>` section. Colors and fonts are CSS variables in `:root` at the top of the `<style>` section.

## Setup and Run

There is nothing to install or build. Open `deterministic-and-probabilistic.html` in any modern browser (Chrome, Safari, Firefox, or Edge).

To move through the deck:

- **Keyboard:** ← / → or the space bar (Home and End jump to the first and last slides). On slides 3–12, `L` switches between the caption below the animation and the caption beside it in larger type (the layout button next to ‹ › does the same, including on touch screens)
- **Mouse or trackpad:** scroll, or use the ‹ › buttons in the bottom-right corner
- **Phone or tablet:** swipe left or right
- **Direct link:** add `#N` to the address to open slide N (for example, `#7`)

Each slide's animation loops on its own while that slide is showing.

To edit text in the browser, press `E` (or hover over the top-left corner and click the pencil), then click any text to change it. Edits save automatically in that browser. Press Ctrl+S (⌘+S on a Mac) to download an updated copy of the HTML file, and replace the copy in this repo with it.

To share the deck, host the single HTML file anywhere that serves static pages (for example, GitHub Pages).

## Known Limitations

- **Fonts need an internet connection.** The deck loads Cormorant Garamond, Source Serif 4, and Courier Prime from Google Fonts. Offline, it falls back to Georgia and Courier, which changes the look and can change how captions fit.
- **Browser edits stay in one browser.** Edits made in edit mode are stored in that browser's local storage, matched to the original text they replaced. They don't travel with the file unless you download a copy with Ctrl/⌘+S. If that original text is later changed in the HTML file itself, the browser edit for it is ignored.
- **Animation text can't be edited in the browser.** To change it, edit the `SCENES` object in the HTML file.
- **No proper print or PDF export yet.** Printing produces one page per slide, but each animated scene appears in whatever state it was in, so arrows and labels may be missing.
- **Small screens.** Slides keep a fixed 16:9 shape and scale to fit the screen, so on a phone held upright the text is very small. Turning the phone sideways helps.
- **Long captions shrink a little.** Captions that don't fit the bottom 20% at full size are set slightly smaller. On the Random Choice slide, the caption band also grows a bit taller than 20%.
- **Illustrative data.** The enrollment numbers (1000, 986, 1023) and the three-student table are made-up examples, not real enrollment figures.

## Future Plans

- Add more short decks in the *Understanding AI in Everyday Life* series.
- Add a static, print-ready version of each deck for PDF handouts.
- Publish the decks at a public URL so students can open them without downloading anything.

## Credits

The impetus for this work came from a discussion in Harvard College's Quantitative Reasoning with Data (QRD) committee. My thanks to Dean Amanda Claybaugh for asking me to write something that explains the difference between deterministic and probabilistic computation in regards to AI and when you'd use one approach or the other. I also want to acknowledge Professor Derek Miller, who worked with me to produce something sensible and helpful.

## AI Usage

I wrote the `outline.md` and `template.md` files. I used Claude Opus 5.5 Medium and the `frontend-slides` skill from [@zarazhangrui](https://github.com/zarazhangrui) to produce the HTML slide deck.
