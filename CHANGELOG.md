# WOTD Scoreboard — Version history

Live site: https://dparth7.github.io/DailyGames/

Score data is refreshed separately after each nightly recap, and those updates aren't listed here. This file only tracks changes to the site's features and layout.

## v1.10 (Dec 22)
- Season records and personal bests are now worked out live from the master CSV every time the page loads, so a new record shows up as soon as its score is in the CSV. records.json is now only a baseline for older scores whose raw values aren't in the CSV.
- Fixed records the old file had missed: Chainle (Naks 4,773), Headcount (AJ and Kelley 96), Perceptle (CBear 96), Krillion (Parth 545), Zip (Parth 0:03), and several personal bests.
- Scorillion now counts higher as better.

## v1.9 — Dec 11, 2026
- **Active streaks:** a solo play now counts as a win, and a streak ends if the holder skips a day someone else played the game. Only streaks of 3+ days are shown.

## v1.8 — Dec 4, 2026
- **Fun stuff:** added the Root Beers and the Flat Mug handed out from Nov 17 to Nov 27, before bonuses carried points. They're stored in `awards_history.csv`. The boards now show counts only, with no point values.

## v1.7 — Dec 4, 2026
- **Fun stuff:** a new section ranking players by bonus trophies (🍺 Most Root Beers, 🫗 Most Flat Mugs, 🎟️ Most Lucky Draws, 🗡️ Most Streak Kills), with counts and the points each earned. 👑 marks the leader, and hovering a row shows when they last won it. It's also in the section navigation.

## v1.6 — Dec 4, 2026
- **Section navigation:** a sidebar on the left for jumping to any section (Day by day, Active streaks, Week standings, Week over week, By game, Player, How scoring works). It stays in place as you scroll and highlights the section you're in. On phones it becomes a swipeable row of buttons pinned to the top.

## v1.5 — Dec 4, 2026
- **Sortable columns:** click any table header to sort, and click again to reverse. Numbers sort high to low first and text sorts A to Z. A ▲/▼ arrow shows the current sort, and it sticks when you switch weeks, days, games or players. Headers also work with the keyboard (Tab, then Enter).
- **Version history:** this file, with a link to it at the bottom of the page.

## v1.4 — Dec 3, 2026
- **Active streaks:** a new section above Week standings showing current outright-win streaks of 3+ days, with player, game, length and start date. 🔥 marks 5+ days.

## v1.3 — Dec 3, 2026
- Replaced the week-leader headline with the tagline "Daily Games Chat Winners, Losers, and Everything Else".

## v1.2 — Dec 3, 2026
- **By game:** an all-time best panel showing the record score, who set it, when, and whether higher or lower is better.
- **Player → Wins by game:** a High score column with each player's personal best. 🏆 marks a best that holds or ties the all-time record.
- Records count clean scores only (no hints, reveals or gave-ups) and leave out week 2, which has no raw scores.

## v1.1 — Dec 3, 2026
- Moved **Day by day** to the top of the page.

## v1.0 — Dec 3, 2026
- First release on GitHub Pages, with:
  - **Week standings:** a week picker, leader / scores / wins / efficiency cards, and the full leaderboard.
  - **Week over week:** a trend chart for points, efficiency or wins.
  - **Day by day:** each day's points and every game's winner.
  - **By game:** outright wins by player and recent results.
  - **Player:** all-time points, wins, efficiency, days played and wins by game.
- Works on phones and in light or dark mode.
