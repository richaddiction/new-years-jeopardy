# JEOPARDY — New Year's Game Night

This is a self-contained, touch-friendly Jeopardy game. All five Meme Hall of Fame photos are embedded in `index.html`; no separate image folder or external library is needed.

## Publish to GitHub Pages
1. Download and unzip this package.
2. Create a new GitHub repository (for example, `new-years-jeopardy`).
3. Upload `index.html` to the repository's root folder.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then Save.
7. Open the published URL shown in GitHub Pages.

## Play on the TV
Open the GitHub Pages URL in Safari on an iPhone or iPad, rotate to landscape, and use Screen Mirroring or AirPlay to display it on the TV. Tap **Full screen** for the board.

## Game controls
- Tap a team score card to select a team.
- Tap a dollar amount to open a clue.
- Reveal the answer, choose the team that answered, then award or deduct the clue value.
- Daily Double lets the host select an unused clue, team, and wager.
- Final Bonus lets each team enter a wager and score the answer.
- Edit teams / clues allows names and text to be changed.
- Reset game clears scores and reopens all clues, while keeping team names, text, and photos.

## Persistence
Scores and used-clue status are saved in browser storage on the device and browser where the game is played. They do not automatically sync between devices. The game content and clue photos are embedded in the HTML file.
