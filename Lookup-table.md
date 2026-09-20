## Globals:
* GameManager - manages top level game flow, stores data that needs to persists outside of matches
* * error_thrown - signal, emitted when an error should appear on screen for the player
* TurnManager - keeps track of who's turn is it now, emits signals for every phase, needs to know when to move on to the next phase

## Game Specific Terms:
* Actor - general term for a participant, can be either player or enemy
* Turn - describes who is active now, can be either player or enemy, is divided into specific Phases
* Phase - specific predefined moment in a turn, described by enum "Phases"
* ComponentType - Components are the things actors put into their space ship do do things