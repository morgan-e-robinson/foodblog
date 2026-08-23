# The New Italians

A food blog about immigrant kitchens and belonging in Rome.

Plain HTML, CSS, and JavaScript — no build step, no installs, no dependencies.
Double-click `index.html` and it works.

---

## Pages

| File | What it is |
|---|---|
| `index.html` | Home — the research question and the argument, nothing else |
| `method.html` | The five criteria, the three levels, and the limits of the method |
| `neighborhoods.html` | The map of everywhere we went, plus why those three neighborhoods |
| `entries.html` | Index of all the kitchens |
| `entry-*.html` | One page per restaurant |
| `analysis.html` | The spectrum chart, structural context, conclusion |
| `sources.html` | Course readings, secondary sources, interview citations |
| `entry-TEMPLATE.html` | Copy this to add a new restaurant |

---

## The three things you'll actually edit

### 1. Adding photos

Every photo slot already points at a filename. **Drop a file with that name into
`assets/img/` and the photo appears** — no code change needed. Until then, a styled
placeholder shows what the shot should be and which filename it wants.

Filenames the site is currently looking for:

```
hero-esquilino.jpg          bibliothe-interior.jpg      bibliothe-statue.jpg
esquilino-street.jpg        el-tiburon-exterior.jpg     mercato-stalls.jpg
pigneto-street.jpg          himalaya-kashmir-dish.jpg   bao-bao-room.jpg
kebab-counter.jpg
```

Resize photos to about 1600px on the long edge before adding them, or the site will
feel slow on a projector.

### 2. Moving a restaurant on the chart

Open `assets/js/site.js`. The `SPECTRUM` array at the very top is the only place chart
data lives — the chart on `analysis.html`, the teaser on `index.html`, and the table
view all read from it.

```js
{
  name: "Bibliothé",
  href: "entry-bibliothe.html",
  where: "Centro Storico",
  position: 10,          // 0 = preservation, 50 = hybrid, 100 = economic survival
  type: "preservation",  // "preservation" | "hybrid" | "economic"
  firm: true,            // true = grounded in an interview (filled dot)
                         // false = observation only (hollow dot)
  note: "Shows in the tooltip."
}
```

### 3. Moving a pin on the map

Open `assets/js/site.js`. The `PLACES` array near the top is the only place location
data lives — the map on `neighborhoods.html` and the map on every entry page read from
it.

```js
{
  num: 2,                                 // the number in the pin and the list
  name: "Bao Bao",
  slug: "bao-bao",                        // matches data-place="" on the entry page
  href: "entry-bao-bao.html",
  where: "Esquilino",
  cuisine: "Chinese",
  type: "hybrid",                         // colours the pin, same three colours as the chart
  address: "Via Paolo Emilio 9/11, 00192 Roma",
  phone: "+39 06 ...",                    // "" hides the line
  lat: 41.90936,                          // null = pin falls back to the middle of the
  lng: 12.46325                           //        neighborhood, drawn hollow
}
```

**Getting coordinates:** right-click the place in Google Maps and click the numbers at
the top of the menu, or find it on openstreetmap.org and read them out of the URL.
Until you fill them in, the pin sits in the middle of the neighborhood, is drawn as a
dashed hollow circle, and the page says the address is unconfirmed — so an unfinished
pin never looks like a confirmed one.

The maps need an internet connection, because the tiles come from OpenStreetMap. If
they fail to load, every map falls back to the addresses as text, so nothing disappears
from the page.

### 4. Adding a restaurant

1. Copy `entry-TEMPLATE.html` → `entry-yourplace.html`
2. Fill in the bracketed sections, delete the `.todo` blocks
3. Add a card to `entries.html`
4. Add a row to `SPECTRUM` in `assets/js/site.js` (the chart)
5. Add a row to `PLACES` in `assets/js/site.js` (the maps), and set `data-place`
   on the new page to match its `slug`

---

## Still to fill in

These are marked on the site itself with dashed **TODO** boxes so you can find them
by scrolling. Delete each box as you fill it.

- [ ] Verify all citations on `sources.html` against the syllabus
- [ ] Name the "Immigration section" course readings
- [ ] Find the two secondary sources
- [ ] Add real interview quotes to Bibliothé and El Tiburón
- [ ] Recover the cut-off sentence in the El Tiburón interview ("However, he did s—")
- [ ] Write observations for Bao Bao, Himalaya Kashmir, Mercato Esquilino, kebab shop
- [ ] Add visit dates to `sources.html`
- [ ] Decide: five criteria or six (see the note on `method.html`)
- [ ] Add photos
- [ ] Addresses + phone numbers for Mercato Esquilino, Himalaya Kashmir and the kebab
      shop (`PLACES` in `assets/js/site.js`) — their pins are neighborhood-level until then
- [ ] Coordinates are street-level for the three addresses we have, not door-level
- [ ] **Check the neighborhood labels.** The addresses given for El Tiburón (Via Malta,
      00198) and Bao Bao (Via Paolo Emilio, 00192) are in Trieste and Prati, not
      Esquilino, which is what every page currently says. Either the addresses are for
      different branches, or the labels on the cards, factbars, `SPECTRUM`, `PLACES` and
      the Esquilino section of `neighborhoods.html` need changing.

---

## Presenting on 26 August

- Open `index.html` in full screen. Press `Cmd +` a couple of times — the layout scales.
- The strongest five minutes is the Bibliothé entry: the assumption you had, and the
  fieldwork overturning it.
- The chart on `analysis.html` is the natural closing visual. Hovering a dot shows the
  reasoning behind its placement.
- The map on `neighborhoods.html` needs wifi. If the room has none, the page still
  lists every address, but the tiles will not draw.
- `Cmd + P` on any page prints cleanly — navigation and buttons are hidden automatically,
  so you can hand in a PDF.

## Putting it online (optional)

Any static host works, and all of these are free:

- **GitHub Pages** — push this folder to a repo, then Settings → Pages → deploy from branch
- **Netlify Drop** — drag the folder onto <https://app.netlify.com/drop>

No configuration required either way; there is nothing to build.
