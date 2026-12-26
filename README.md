# Hussain video editing portfolio

A single-page portfolio for a video editor who specialises in talking head and podcast-style content. The page is built from full-screen panels that slide over each other as you scroll, and it plays the work directly in the page.

Contact: hussainmubarak.studio@gmail.com

## Sections

1. **Why video**: the opening statement.
2. **Who I am**: a short introduction with a portrait and two headline figures.
3. **Showreel**: three short-form edits, followed by a raw footage and final cut comparison.
4. **On AI**: a short statement on using AI in the editing process.
5. **Contact**: email address, delivery times and revision terms.

## Functionality

- **Click to play with sound.** Each showreel frame loads the full video only when clicked, then plays it in place with standard controls. Starting one video stops any other, and a finished video returns to its thumbnail.
- **Hover previews.** On desktop, hovering a frame plays a short silent loop of the edit.
- **Raw versus final.** The comparison section plays the original wide footage next to the finished vertical cut. Both start when the section scrolls into view and pause when it leaves.
- **Copy email.** One click copies the address, with a mail link as an alternative.
- **In-page navigation.** Menu links scroll smoothly to each panel.
- **Works on phones.** Panels stack into a single column, and a tap plays a video with sound.

## Design

- **One typeface.** Instrument Sans throughout, set large and tight for statements and small for labels.
- **Two papers.** Panels alternate between a warm off-white and a near-black, so each idea reads as its own page.
- **One signal colour.** An orange-red used only for the cursor and focus outlines.
- **No decoration.** No gradients, glows or card borders. Hierarchy comes from type size, spacing and thin rules.
- **Vertical frames.** The work is shown at 9:16, the format it was made for.

## Animation

- **Stacked panels.** Each panel pins in place while the next slides over it. The covered panel scales down slightly and dims.
- **Smooth scrolling.** Eased page scrolling through Lenis.
- **Headline reveal.** The opening words rise into place on load.
- **Word-by-word fill.** Long paragraphs brighten one word at a time as they scroll into view.
- **Counting figures.** The "100+" figure counts up from zero, and its rule line draws in.
- **Parallax.** The portrait and the showreel frames drift at slightly different speeds.
- **Cursor.** A small dot follows the pointer and grows into a "Play" label over anything playable.

All motion is driven by scroll position or pointer movement, and it switches off for visitors whose device is set to reduce motion.

## Performance

- The page itself is one HTML file with inline styles and script, plus a few small images.
- Preview loops are 300 to 400 KB each with no audio track.
- Full videos (1 to 6 MB each) download only on click.
- Scroll effects run in a single animation frame loop and only touch transforms and opacity.

## Tech

Plain HTML, CSS and JavaScript. There is no framework and no build step.

- `index.html`: markup, styles and script
- `me.jpg`: portrait
- `t1.jpg` to `t4.jpg`: thumbnails
- `l1.mp4` to `l4.mp4`: silent preview loops
- `f1.mp4` to `f4.mp4`: full videos with sound
- `r4.mp4`, `r4.jpg`: raw footage clip and its poster

Outside dependencies, both loaded from public CDNs:

- Instrument Sans from Google Fonts
- Lenis from unpkg (the page still works without it, with standard scrolling)

## Running it

Open `index.html` in a browser, or serve the folder with any static server:

```bash
npx serve .
```

## Hosting

Any static host works, including GitHub Pages, Netlify and Cloudflare Pages. Point it at the repository root.
