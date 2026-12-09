FOLIO — THE UI DIRECTION FOR VOCABX

  vocabx-folio.html   standalone. Open it in any browser. No build, no server.
  folio-body.html     the same page without the <html>/<head> wrapper, which
                      is the shape the artifact host publishes.

Edit folio-body.html and rebuild the standalone from it, or the two drift:

  python3 - <<'PY'
  body = open('folio-body.html', encoding='utf-8').read()
  cut = body.index('<!-- body -->')
  open('vocabx-folio.html', 'w', encoding='utf-8').write(
      '<!doctype html>\n<html lang="en">\n<head>\n<meta charset="utf-8">\n'
      '<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">\n'
      + body[:cut].rstrip() + '\n</head>\n<body>\n\n'
      + body[cut + len('<!-- body -->'):].strip() + '\n</body>\n</html>\n')
  PY

Earlier directions are in git history: Frost at 1a3f1f6, Voltage at
6e2ce9b, Prism at b1e7a50, flat Folio at 575fcae.


THE IDEA

  A learner's dictionary bound into a study ledger, set like a professional
  web app. White page, one sober blue, cool grey neutrals, fine borders, no
  decoration that does not carry information.

  Serif means a word you are learning. Headwords, examples, synonyms and the
  word lists are set in Source Serif 4, the way a printed dictionary sets
  them. Everything else (the interface, numbers, IPA) is Inter. So you can
  tell content from controls at a glance, in every view.

  Colour is rationed. Blue leads: actions, the current item, chart marks.
  Red only for "Again" and words that keep slipping. Green only for done.
  Amber only for words still being learned.

  CEFR levels are ordinal, so they are drawn as order: a six-step signal,
  lit up to the level (or across a module's range), in the one blue. It
  reads without colour and stays quiet in a dense table.


DEPTH AND CHARM

  3D goes on the things you handle, never on the data. Charts, tables and
  figures stay flat so they read honestly; the objects get depth.

  Overview hero     a deck of index cards in perspective with today's first
                    word on top, a gold "12 due" divider tab, a slow float
                    and a ground shadow. It leans toward the pointer and
                    catches the light. Select it to start the review.
  Learn             the flashcard is an index card with two faces and really
                    flips over (rotateY, backface hidden). The rest of the
                    deck peeks out underneath, the card leans a few degrees
                    toward the pointer, and each new card is dealt in.
  Profile           achievements are coins with a milled edge (seven stacked
                    layers), resting at an angle. Point at one, or tap it,
                    and it turns over to the date it was earned.
  Round complete    confetti cards tumble down behind the message.
  Buttons           keys: an edge underneath, and they travel down onto it
                    when pressed. Grade buttons are keycaps.
  Small things      the word of the day is an index card you can tilt, icon
                    tiles have a lit top edge, the streak flame flickers.

  Tilt only runs for a mouse or trackpad. With reduced motion on, nothing
  floats, tilts or falls, and the card and coins swap faces instantly.


TYPE

  Inter            interface, figures, IPA. With its Greek subset (θ) it
                   carries every IPA symbol the word list uses:
                   ɪ ə ˈ ˌ ʒ θ ð ŋ æ ʌ ɑ ɔ ʊ ɜ ː ɒ ɡ ʃ. Source Serif 4,
                   IBM Plex Sans, Newsreader and Geist were checked and each
                   lacks several, so the IPA is never set in the serif.
  Source Serif 4   headwords, examples, synonyms, word lists.
  Anek Bangla      the Bangla gloss, and second in the interface stack so
                   Bangla typed into any field renders in it.


THEMES

  Every colour is one light-dark() token, so light and dark are a single
  list. color-scheme decides which half applies: the OS by default, the
  host's data-theme when it sets one, and the page's own switch
  (data-skin="day"|"night") last, so the user's choice wins. The switch has
  its own attribute because the host stamps data-theme, and two writers on
  one attribute fight.


WHAT IS IN IT

  Overview (figures row; a chart of reviews done and due on one axis, with
  today's remainder hatched; today's session; word of the day as a
  dictionary entry; words by level; a signed Gemini suggestion), Learn (a
  working deck: turn the card, grade, the graded pause with Next word and Undo,
  the end of a round; keys Space, 1 to 4, U), Modules (all fourteen real
  modules as a grouped table, tabs and filter), Test (setup form with the
  five real formats and a live quiz; keys A to D), Ask a tutor, Progress
  (weekly retention line, retention by level, six months of study days,
  words that keep slipping), My words (sortable, filterable table), Profile,
  Settings, and the Assistant as a side drawer. On a phone: one column and
  five tabs, with the rest under More.

  The words, definitions, IPA, Bangla, modules and formats are the app's
  own. The learner's numbers are a sample.


IF IT IS ADOPTED

  The tokens become a fifth theme in the palette block at the top of
  vocab/styles.css, beside iris/paper/linen/ink, and THEMES in js/config.js
  grows one row. tests/design.test.mjs already enforces that every theme
  restates every colour token. The level signal replaces the level chips.
  Check class names against the app's before porting: the 3D field's .field
  once overrode every form label in the app, which is why this page's form
  rows are .form-field.
