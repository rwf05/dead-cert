# Dead Cert

**Beta version.** The game is still being tested, so things will change and streaks may reset.

A daily guessing game. Five questions a day, each with a number for an answer. Instead of one guess, you give a range: the tighter it is, the more you score, as long as the answer is inside.

Then a horse runs along the scale and pulls up at the real answer.

## How the scoring works

Each range gets an interval score, based on Gneiting and Raftery (2007), worked out on a log10 scale so that "twice as big" counts the same for a chess set as for the distance to the Sun:

- `IS = width of range + 30 x distance the answer falls outside it`
- `points = 100 x max(0, 1 - IS / (8 x r))`

`r` is the typical uncertainty assumed for that difficulty level. Later questions are harder and worth more, up to three times the points for the last one.

Stopping scores at zero keeps the game friendly, but it means the rule is not strictly proper: a player can sometimes gain by gambling on a tight range. The constants were chosen by simulation so that a player whose uncertainty matches `r` does best with ranges that hold the answer about 80% of the time.

## The crowd

The crowd on the results page is simulated: 4,000 made-up players with different levels of knowledge and overconfidence. On about one question in five they are much further out than they realise. "Strong" marks the top 20%. The settings are my assumptions, not real player data.

## Privacy

Scores and streaks are saved only in your own browser. The game does not collect or send your answers.

## How it was made

Concept, design direction and testing by me. Built with Claude, which wrote the code. The whole game is one HTML file with no dependencies.

Fonts: Alfa Slab One and Zilla Slab, both under the SIL Open Font License.
