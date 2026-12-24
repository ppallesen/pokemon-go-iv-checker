# PvP IV checker with fitted weights

**Open the app: https://ppallesen.github.io/pokemon-go-iv-checker/**

An IV checker for Pokémon GO PvP, like the usual rank-1 IV tools, but with one difference. The usual ranking multiplies attack × defence × HP, so all three stats count equally. Here each Pokémon has its own weights for attack, defence and HP, taken from simulated battles. They say how much a 1% gain in each stat is worth in battle rating for that Pokémon.

The whole app is one HTML file (`index.html`) with no outside requests. Download it and open it in a browser to use it offline.

## What it shows

- Every legal IV spread for any Pokémon, ranked with fitted, standard (attack × defence × HP) or custom weights.
- Leagues: Great (CP 1500) and Ultra (CP 2500) have fitted weights. Little and Master League use the standard list.
- For the selected spread: its rank, % of #1, rating points behind #1, rank on the standard list, and what it loses to stat balance, unused CP and HP rounding.
- **Battle test** (Great and Ultra League): your spread and another one (by default #1) play exactly the same 9,600 battles in PvPoke's battle engine, in your browser: each of PvPoke's top 100 in all 48 situations, twice, with the opponent's IVs drawn from its top 100. It shows the difference in battle rating per battle with its 95% range, each spread's average battle rating in every shield scenario, and what the fitted weights predict. It takes about a second. Every spread you test is added to the list you can compare with (until you reload the page).
- **Cards** can be folded with the arrow in their corner; the browser remembers which ones are folded.
- **Save**: keeps a Pokémon and its IVs in your browser (local storage), and nothing else. Saved spreads are ranked with whatever league, weights and levels are selected. Saves stay in that browser only.

## How the weights were made

Battles were run with PvPoke's own battle engine (every spot check against PvPoke's ranker matched exactly).

- **Opponents:** PvPoke's top 100 for the league, each with IVs drawn from its own top 100 on the standard list.
- **Situations:** 0 or 1 shield on each side, even energy or a 4-turn lead for either side, baiting on or off per side.
- **Our Pokémon:** IVs drawn at random from all legal spreads, never picked by rank, which would bias the result. Spreads that can't reach the CP cap even at level 51 are left out, unless fewer than 100 spreads can reach it.
- **Matches per Pokémon:** 80,000 for each league's top 300 in PvPoke's ranking, 40,000 for the rest (1,157 Pokémon in Great League, 853 in Ultra League).
- **Fit:** each Pokémon's rating is regressed on the log of its attack, defence and HP, separately for each opponent (allowing for the situation and the opponent's own IVs), then averaged equally over the 100 opponents. Weights are scaled to add up to 3, so 1/1/1 is the standard list. The margin of error shown in the app is the 95% range.
- **Ratio rule:** attack is never weighted more than twice defence or twice HP. Where the fit went further, defence and HP are raised and attack lowered (sum kept at 3) until attack is exactly twice the smaller one. The app notes this and shows the original fit for the Pokémon it affects (17 in Great League, 5 in Ultra League).

Battle rating is PvPoke's: 500 × (share of your HP left + share of the opponent's HP removed), so it counts by how much a battle is won or lost, not just who wins.

## Credits

Base stats, movesets, rankings and the battle engine come from [PvPoke](https://github.com/pvpoke/pvpoke) (MIT licence, see `THIRD_PARTY_NOTICES.md`), from PvPoke's data as of December 2026.

Not affiliated with PvPoke, Niantic, Nintendo or The Pokémon Company. Pokémon names are trademarks of their owners.
