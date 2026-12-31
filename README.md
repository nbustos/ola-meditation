# Ola Meditation

## [**Open the meditation**](https://nbustos.github.io/ola-meditation/)

> A five-minute breathing meditation paced by waves washing onto a beach.

Press **Begin**, then breathe in as the water runs up the sand, rest while it pauses, and breathe out as it returns to the sea.

Everything is contained in `index.html`. There is no build step or installation.

## On your phone

1. Open the [live meditation](https://nbustos.github.io/ola-meditation/).
2. Turn on sound if you want ocean audio.
3. Tap **Begin** and keep the page open.
4. Use **EN / ES / FR** to switch languages, or the moon/sun control for a day or night beach.

The experience adapts to narrow screens, safe-area notches, and portrait orientation. It also keeps the screen awake during a session when the browser supports Wake Lock.

## The session

**Minutes 1–5**

- **Slow down** — A quiet start followed by breaths that gradually become longer.
- **Become one** — Even 4-second breaths at a steady pace.
- **Gain control** — A final series with a longer inhale and a stronger ocean swell.

The page lasts about 5 minutes 12 seconds. The initial clock delay is 4 seconds and is not counted.

The last 1.6 seconds are a rest. The holds after the exhale were lengthened by half a second on 2026-12-02, so the whole session runs about 5 minutes 12 seconds (the `MORE` setting in the script; the clock and the session line adjust by themselves).
Four more quiet seconds come before the clock starts and are not counted.

Under the cue word, a large breath curve scrolls past a fixed dot: the dot rises as you breathe in, rests and glows through the hold, falls as you breathe out, and rests and glows again at the bottom through the hold after the exhale, with the next few breaths visible ahead.
The small line below it is the whole session drawn as one trace, with a marker showing where you are.

## Sound

Soft ocean waves follow the breath, made on the spot from filtered noise (no audio files). The swell builds as you breathe in, breaks softly as you hold and drifts away, and draws back as you breathe out. The sound is one continuous line: the inhale's sound drifts away through the hold and exhale, the exhale's wash slowly fades through the hold at the bottom without ever going silent, and the next swell rises out of it. Sound starts when you press Begin, because browsers do not allow it earlier. The speaker button in the top corner turns it off and on and remembers your choice. Headphones help; on an iPhone the ring/silent switch can mute web audio.

The shape of the sound is the `audioAt` function in the script (what each voice does at each moment of the breath); the loudness of each voice is in `aim`.

## Controls

- **Begin** starts the session. The pause button is in the top corner.
- **Space** or **Enter** starts, pauses and resumes. **Esc** ends the session.
- **EN ES FR** in the top corner switches the language of every page between English, Spanish and French. It shows on the start and finish screens and on the other pages, remembers your choice, and follows your browser language the first time.
- The sun and moon button switches between a day beach and a night beach. It follows your device setting until you choose.
- The screen stays awake during a session on browsers that allow it, and the session pauses if you switch away.

## Put it online with GitHub Pages

1. Push these files to a public repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Change the timing

The breath plan is the first block of the script in `index.html`:

```js
// each breath is [inhale, hold, exhale, hold after the exhale] in seconds
var NATURAL    = [1.6, 0.4, 2.0, 8 / 7];  // where minute 1 starts
var STEADY     = [4, 2, 4, 2];            // where minute 2 starts
var STEADY_END = [4, 2, 4, 2 + 12 / 7];   // where minute 4 ends
var FINAL      = [4, 1, 6, 2 + 12 / 7];   // where minute 5 arrives
var SLOWING_BREATHS = 7;
var STEADY_BREATHS  = 14;
var FINAL_RAMP = [1 / 2, 1, 1, 1];
```

The stages start at 0:00, 1:00 and 4:00. If you change the breath lengths, change the breath counts so each stage still fills its minutes.

## Files

- `index.html` is the landing page and meditation: page, styles, script and the WebGL shader that draws the shore.
- `on-the-breath.html` is a short essay on why breathing sits between automatic and deliberate control, with sources. The landing page links to it.
- `styles.html` is an overview of breathing techniques grouped by what they are for (slowing down, steady focus, waking up), each with a 20-second breath curve, what the research says and care notes. Its curves come from the SVG paths in the page and are examples, not measured paces.
- `neuro.html` explains the neuroscience of mindfulness and meditation: a brain map, the attention loop, kinds of meditation, and a catalogue of measures (EEG to questionnaires) with an evidence label on each, plus 32 sources. The labels are the page's own reading of the evidence.
- `history.html` follows meditation across cultures: a timeline, then 17 entries in five stages, each saying how it was practised, what it was for and its place in the culture, plus 29 sources.
- `lang.js` holds the language switch and every Spanish and French translation. Keep it next to the pages.
- `icon.png` is the home-screen icon.

## Change or add a translation

Text on the pages stays in English in the HTML. Elements that can be translated carry a `data-t` attribute (or `data-t-attr="aria-label"` for an attribute). In `lang.js`, the `TEXT` table maps the English text to `[Spanish, French]`, for example `"Begin": ["Comenzar", "Commencer"]`. A number in braces such as `{4}` stands for a source link. If an entry is missing, the English shows. When you edit English text on a page, edit its key in `lang.js` to match. Strings set by the script, such as the cue words, use `olaLang.t("English text")` and need an entry in the same table. In the browser console, `olaLang.missing()` lists any text on the current page that has no translation. The source lists keep each paper's original title and are not translated.
