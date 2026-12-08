# Noor

A small, calming web page that shows a Quran verse for how you feel. Pick a mood, the card flips, and a verse appears in Arabic with its meaning.

The page has two worlds you can switch between:

- **Jannah (light mode):** a garden with a river, blossoming trees, drifting clouds and floating petals.
- **Jahannam (dark mode):** a deep pit of fire under a blood-red sky, with flickering flames, rising embers and tall guardians holding maces.

It is one self-contained HTML file with no build step and no dependencies.

## Run it

1. Put `noor-mood-verses.html` anywhere on your computer.
2. Double-click it to open it in a browser.

An internet connection is only needed for the Google Fonts (Amiri for Arabic, Cormorant Garamond for English). Without it, the page falls back to system serif fonts.

## Features

- Six mood tabs: Happy, Sad, Anxious, Lonely, Angry, Hopeless
- Tab spin and card flip animation on every selection
- "Another verse" button for moods that have more than one verse
- Light/dark toggle in the top-right corner (🔥 / 🌿) with a crossfade between scenes
- Starts in your device's light or dark setting, then remembers your choice
- Animated particles: petals in Jannah, embers in Jahannam
- Responsive layout, visible keyboard focus, and reduced-motion support

## Customize

### Add or change verses

Everything lives in the `MOODS` array near the bottom of the file. Each mood has a name, an emoji and a list of verses:

```js
{n:'Grateful', e:'🤲', v:[
  { ar:'Arabic text', en:'Short meaning in English', ref:'Surah Name 0:0' }
]}
```

Add a verse to an existing mood by adding another object to its `v` list. If a mood has two or more verses, the "Another verse" button appears automatically.

### Change the scenes

- `#jannah` and `#jahannam` are inline SVG scenes. Each shape can be edited or reordered.
- `#tr` is the tree used in Jannah. `#fl` is the flame and `#an` is the guardian used in Jahannam. Each is placed several times with `<use>` and a `transform`, so changing the symbol updates every copy.

### Change the colors

Theme colors are CSS variables at the top of the `<style>` block. Light values are on `:root`. Dark values are defined twice, once for `[data-theme="dark"]` and once for the device's dark setting, so update both.

## Project files

| File | Purpose |
| --- | --- |
| `noor-mood-verses.html` | The whole app: HTML, CSS, JavaScript and SVG scenes |
| `README.md` | This file |

## Deploy

Because it is a single static file, you can host it for free:

- **GitHub Pages:** rename the file to `index.html`, push it to a repo, and enable Pages.
- **Netlify or Vercel:** drag and drop the folder containing `index.html`.

## A note on accuracy and respect

The English lines are short renderings of each verse's meaning, not a published translation. Please check every verse and its reference against a trusted mushaf and a reliable translation before sharing the project publicly. If you add verses, copy the Arabic carefully, because small mistakes in diacritics change the text.

The guardians in Jahannam are simple original silhouettes made for atmosphere. Adjust or remove them if you prefer a different depiction.

## Ideas for later

- More moods and more verses per mood
- Transliteration under the Arabic
- Audio recitation
- Saved favorites
- A different verse by default each day
