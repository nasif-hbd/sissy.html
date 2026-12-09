PRISM — THE UI DIRECTION FOR VOCABX

  vocabx-prism.html   standalone. Open it in any browser. No build, no server.
  prism-body.html     the same page without the <html>/<head> wrapper, which
                      is the shape the artifact host publishes.

Edit prism-body.html and rebuild the standalone from it, or the two drift:

  python3 - <<'PY'
  body = open('prism-body.html', encoding='utf-8').read()
  cut = body.index('<!-- ── icons')        # first thing that is not head content
  open('vocabx-prism.html', 'w', encoding='utf-8').write(
      '<!doctype html>\n<html lang="en">\n<head>\n<meta charset="utf-8">\n'
      '<meta name="viewport" content="width=device-width, initial-scale=1">\n'
      + body[:cut].rstrip() + '\n</head>\n<body>\n\n'
      + body[cut:].rstrip() + '\n</body>\n</html>\n')
  PY

It replaces the two earlier directions, Frost and Voltage. Both are in git
history if you want them back: Frost at 1a3f1f6, Voltage at 6e2ce9b.


THE IDEA

  White light, split into six. The page is white, and colour appears only
  where it means something: the six CEFR bands, A1 to C2, each one hue, in
  spectrum order — green, cyan, blue, violet, magenta, orange.

  Because every colour is a level, colour turns into information. A word's
  chip, a module's range meter, the retention bars, the "your spectrum" bar
  on Home and the ring around your avatar all draw from the same six, so
  you can tell how hard something is before you read a word of it. The ring
  is a chart, not a flourish: each arc is the share of your known words in
  that band.

  Actions are ink: a black pill on white by day, a white one at night. Colour
  never has to compete with "press here".

  The rail's six study destinations are glossy colour tiles in spectrum
  order, so the rail reads top to bottom as the prism it is named for. The
  phone dock carries the same six in the same order. The logo is a beam of
  light entering a triangle and leaving as six rays.

  No 3D, by request.


TYPE

  Bricolage Grotesque   display. Headwords are set condensed (font-stretch
                        78%) and heavy, so a long word like "equanimity" still
                        fits a phone at a size you can read across a room.
  Figtree               interface text.
  Source Code Pro       IPA and figures. Of the seven monospace and sans faces
                        tried, it was the only one carrying every IPA glyph
                        the word list uses (ɪ ə ˈ ˌ ʒ θ ð ŋ æ ʌ ɑ ɔ ʊ ɜ ː ɒ ɡ ʃ).
                        Anything else drops a glyph to a fallback face
                        mid-word.
  Anek Bangla           the Bangla gloss. It is also the second face in the
                        interface stack, so Bangla typed into any field
                        renders in it rather than a system fallback.


SKINS

  Day is the bare :root. Night is declared for each way it can be asked for:
  the page's own switch (data-skin="night"), the host's theme when the switch
  is on Auto (data-theme="dark"), and the OS preference. The switch uses its
  own attribute rather than data-theme because the host stamps that one, and
  two writers on one attribute fight.

  Tints are mixed, not listed: color-mix(in oklab, var(--lv) 14%, var(--card))
  for a chip's ground, and the level mixed toward --ink for its text. --ink
  flips between skins, so the same rule stays readable in both.


WHAT IS IN IT

  Home, Learn (a working deck: reveal, grade, the graded pause with Next word
  and Undo, the end of a round; keys Space, 1–4, U), Modules (the fourteen
  real modules with their real level ranges and blurbs, filterable), Test
  (the five real modes and a live quiz question), Ask, Progress, Words,
  Profile, Settings (the skin picker works and is remembered), and the
  Assist sheet. The numbers are a sample learner; the words, definitions,
  IPA, modules and modes are the app's own.


IF IT IS ADOPTED

  The tokens become a fifth entry in the palette block at the top of
  vocab/styles.css, beside iris/paper/linen/ink, and THEMES in js/config.js
  grows one row. tests/design.test.mjs already enforces that every theme
  restates every colour token, so a half-ported theme fails before it ships.
  The six level hues are new tokens; the app's level chips would read them.

  Class names here were picked not to collide with the app's (the 3D field's
  .field once overrode every form label in the app). Check before porting.
