MARGIN — THE UI DIRECTION FOR VOCABX

  vocabx-margin.html   standalone. Open it in any browser. No build, no server.
  margin-body.html     the same page without the <html>/<head> wrapper, which
                       is the shape the artifact host publishes.

Edit margin-body.html and rebuild the standalone from it, or the two drift:

  python3 - <<'PY'
  body = open('margin-body.html', encoding='utf-8').read()
  cut = body.index('<!-- body -->')
  open('vocabx-margin.html', 'w', encoding='utf-8').write(
      '<!doctype html>\n<html lang="en">\n<head>\n<meta charset="utf-8">\n'
      '<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">\n'
      + body[:cut].rstrip() + '\n</head>\n<body>\n\n'
      + body[cut + len('<!-- body -->'):].strip() + '\n</body>\n</html>\n')
  PY

Earlier directions are in git history: Frost at 1a3f1f6, Voltage at
6e2ce9b, Prism at b1e7a50, Folio at 575fcae, Folio with 3D at be972da and
Margin with a blue cover band behind the deck at b6c1732.


THE IDEA

  A learner's notebook that someone actually writes in: index cards and a
  blue pen. Three voices, each with one job.

    The book    Alegreya, a humanist serif with a calligraphic hand behind
                it. Page titles and every word you are learning.
    The tool    Source Sans 3, a humanist sans. Buttons, labels, figures,
                and the IPA.
    The learner Caveat, in ballpoint blue. Only for notes a person would
                write in the margin: the memory aid on each card, "start
                here" beside the deck, the tick when a round is done.

  Nothing machine-made is ever set in the hand. The Gemini suggestion, for
  example, stays in type and is signed.


COLOUR

  The page stays white paper, ink #161a22 and cool greys. The blue lives
  on the cards, not behind them. The overview hero is a quiet desk (#f5f7fb)
  with a dot grid fading in behind today's deck, and the deck itself is cut
  from blue stock: the top card a soft gradient (#3a5ad8 to #1c3598), the
  cards behind it paler each step back. The flashcard front and the word of
  the day are the same blue card; turning the flashcard over shows its pale
  reverse (#f6f8ff), where the long reading is.

  One class, .blue-card, does this. It re-maps the ink, line, tint and rule
  tokens to white inside the card, so tags, level signals, the speak button,
  rules and buttons printed on it adapt without rules of their own.

  The same ballpoint blue (#2340b5) still marks buttons, chart marks, links,
  the marker behind the current page and every handwritten note. Red only
  for Again and slipping words, green only for done, orange for words still
  being learned. There is no yellow anywhere.

  Dark is the same notebook at night: cool near-black desk and page, the
  cards a deeper blue that fades darker toward the back of the pile, and the
  reverse of the flashcard a dark navy.


THEMES

  Every colour is one light-dark() token, so light and dark are a single
  list. color-scheme decides which half applies: the OS by default, the
  host's data-theme when it sets one, and the page's own switch
  (data-skin="day"|"night") last, so the user's choice wins. The moon/sun
  button in the top bar toggles it; Settings has Light, Dark and System.


TYPE AND IPA

  The word list uses ɪ ə ˈ ˌ ʒ θ ð ŋ æ ʌ ɑ ɔ ʊ ɜ ː ɒ ɡ ʃ. Source Sans 3 has
  every one (latin-ext plus greek for θ). Alegreya lacks ten of them,
  Gentium Book Plus twelve and Literata nine, so IPA is never set in the
  serif. Caveat has none, which is fine: it never sets IPA.
  Tiro Bangla sets the Bangla gloss and sits second in the interface stack,
  so Bangla typed into any field renders in it.


WHAT IS IN IT

  Overview (a dotted desk with a 3D deck of blue index cards that leans
  toward the pointer, ephemeral on the top card; a figures row; a flat chart of reviews done and due;
  today's session; word of the day as a blue card; words by level; a
  signed Gemini suggestion), Learn (a blue card that flips over to its pale
  reverse, with the memory aid in pen, starting with ephemeral; grade keys; Next word and Undo; a pen tick and
  confetti at the end of a round; keys Space, 1 to 4, U), Modules (all
  fourteen real modules), Test (five real formats and a live quiz; keys A
  to D), Ask a tutor, Progress, My words, Profile (achievements as rubber
  stamps with the date round the edge, a little uneven where the ink
  missed), Settings, and the Assistant as a side drawer. On a phone: one
  column and five tabs, with the rest under More.

  Charts, tables and figures stay flat so they read honestly. Depth and
  handwriting go on the things you handle.

  The words, definitions, IPA, Bangla, modules and formats are the app's
  own. The learner's numbers are a sample.
