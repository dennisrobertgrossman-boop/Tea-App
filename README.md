# Tea Stories – prototype web app

A demo of the tea storytelling app. Type the first letters of a tea's name, pick it from the suggestions, and its stories (legends and folk tales first, then culture, documented history and a few production notes) appear over an animated background that matches each story, with music that fits the tea's homeland. Hungarian by default, with an English switch at the top.

## Files

- `index.html` – the whole app: layout, styles, the animated background scenes and the logic.
- `teas.json` – the tea database the app loads: 96 teas and herbal infusions, 159 stories (58 legends, 21 culture, 53 history, 27 production or sourcing).

## Running it

The app loads `teas.json` with `fetch()`, so open it through a small web server rather than by double-clicking the file:

```
cd tea-story-app
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser. Any static web host (for example GitHub Pages or Netlify) also works: upload both files to the same folder.

## How it works

- **Finding a tea:** names that start with the typed letters come first in the current language, then matches on the other language's name or the original name. From the third letter on, any word in a name also matches, so "drag" finds Longjing (Dragon Well). Accents are ignored.
- **Opening a tea:** the address gets `#tea-id` (for example `#da-hong-pao`), so every tea has its own link.
- **Moving between stories:** swipe the card, use the arrows or dots, or press the left and right arrow keys.
- **Read more:** the short "Bővebben / Read more" link under each story opens the first page in that story's `sources`, so put the best page for further reading first. The full list stays under "Források / Sources".
- **Backgrounds:** each story names a scene in `background.scene` (for example `lake:island` or `night:moon`). The app draws these scenes in code as layered, softly animated illustrations. The full database (the spreadsheet and the database file, not this app's `teas.json`) also gives each story a short description of the ideal final picture or video, for producing real artwork later; the app does not show it.
- **Reading time:** `reading_time_seconds` gives the reading time per story (10 seconds to about 2¼ minutes). The app does not show it.
- **Paragraphs:** a blank line (`\n\n`) in a story's text starts a new paragraph.
- **Music:** real recordings for the regions picked so far (in `music/`, looped with a soft fade-in), and for the rest a tune composed live in the browser with the Web Audio API in a slow, Tai Chi-like style. It starts by itself when a tea opens; if the browser blocks sound until the first tap, the music button says so. On/off is remembered.
  - Chinese and Taiwanese teas: "All The Tea In China" by Shane Ivers – https://www.silvermansound.com – licensed under Creative Commons Attribution 4.0 (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/
  - Classical (Earl Grey, English Breakfast): J. S. Bach, Goldberg Variations, Aria – Kimiko Ishizaka, Open Goldberg Variations – Creative Commons Zero (CC0)
  - Indian-style teas (Assam, Nilgiri, Ceylon, masala chai, noon chai, tulsi): "Lonely Tree" by Salim Nair (bansuri flute, 2006) – https://archive.org/details/SalimNairLonelyTree – licensed under Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0), https://creativecommons.org/licenses/by-sa/3.0/ – the file is unmodified. Keep it that way: a changed version, or one synchronised to moving images, may only be shared under the same licence.
  - Japanese teas: "Ishikari Lore" Kevin MacLeod (incompetech.com) – Licensed under Creative Commons: By Attribution 4.0, https://creativecommons.org/licenses/by/4.0/
  - Russian Caravan: A. Glazunov, Chant du ménestrel, Op. 71 – Musopen – public domain
  - The credit line of the playing recording is shown at the bottom of each tea page.
- **Reading aloud:** the "Felolvasás / Read aloud" button on each story uses the device's own Hungarian or English voice (speech synthesis), highlights the paragraph being read and turns the music down meanwhile. If the device has no voice for the language, a short message says so.
- **Favourites and "Surprise me":** the heart in the tea header saves a tea (in this browser only) and adds a "Kedvencek / Favourites" filter to the list; "Lepj meg! / Surprise me" opens a random tea that has a legend.
- **Motion:** animations switch off when the device asks for reduced motion.

## Data structure (one tea)

```
id, category,
names { en, hu, original, romanization },
meaning { en, hu },
plant,
origin { country { en, hu }, region { en, hu } },
summary { en, hu },
stories [ { id, type, title { en, hu }, text { en, hu },
            reading_time_seconds { en, hu },
            background { scene },
            sources [ url ] } ],
sources [ url ]
```

Story types: `legend` (folk tradition, not historically verifiable), `history`, `production`, `sourcing`, `culture`.
