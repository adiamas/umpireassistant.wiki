# Clicker Screen

The Clicker screen is the main game screen. It is the first screen you see when opening the app. The screen stays on while the app is open, so your device will not lock during a game.

## Score Row

Displays the away team, home team, and current inning. The batting team is highlighted with a border; the non-batting team is dimmed.

- **Tap** the batting team's score box to add a run
- **Long-press** either score box to assign a team from your roster
- **Long-press** the inning box to correct the game state

## Correcting the Game State

Long-press the inning box to open the **Update Game State** dialog. Use it to fix the game when it has drifted from what the clicker shows, such as a missed run or a wrong inning.

- **Inning** and **Half** - set the current inning and whether it is the top or bottom half.
- **Team scores** - adjust the away and home scores.
- **Balls**, **Strikes**, and **Fouls** - adjust the current pitch count. Each value is limited by your Pitch Count Settings, so you cannot set a count that would already be a walk or an out.

Tap **Confirm** to apply the changes or **Cancel** to discard them. A correction can be reversed with Undo.

## Pitch Count Row

Displays the current pitch count. Tap each cell to increment:

- **Balls** - increments the ball count. Automatically advances to a new at-bat on a walk.
- **Strikes** - increments the strike count. Automatically records an out on a strikeout.
- **Fouls** - behavior depends on your Foul Rules setting.
- **Outs** - increments the out count. Automatically advances the inning on the third out.

## Run Scored / New At-Bat

- **Run Scored** - adds a run for the batting team and resets the pitch count.
- **New At-Bat** - resets the pitch count without adding a run.

## Game Clock

Displays the remaining game time when a game length is configured. Tap to start or pause the clock. Long-press to reset it. When time expires an alert is shown.

## Inning Limit

When the configured number of innings has been played, an alert is shown and the game clock pauses.

- **Continue Game** - dismisses the alert and resumes the clock if it was running.
- **Share Game Score** - shares the final score via any app on your device.

## Undo / Redo

Corrects accidental taps. Undo and redo step through your action history one at a time.

## End of Game

Long-press the **Clicker** tab in the navigation bar to open the end-of-game menu, where you can share the final score or reset the clicker for a new game.

## Screenshots
### Default
<img width="360" alt="Clicker_Default" src="https://github.com/user-attachments/assets/6c5786e5-b696-48ab-a57d-4d88537994b0" />

### Strikes and Fouls Counted Together
<img width="360" alt="Clicker_SF" src="https://github.com/user-attachments/assets/a4b7c146-eec1-453e-b222-935ae397bef2" />

### Small button configuration
<img width="360" alt="Clicker_small_button" src="https://github.com/user-attachments/assets/9ef3b5db-077d-456d-ae99-58af3247f2b1" />

### Large button configuration
<img width="360" alt="Clicker_large_button" src="https://github.com/user-attachments/assets/d0f3c12b-d540-476b-800d-f5c7b89363bd" />

### Update Game State
<img width="294" height="606" alt="game_state" src="https://github.com/user-attachments/assets/2af61bd9-6dbd-4284-baac-b512b71dd8ac" />


