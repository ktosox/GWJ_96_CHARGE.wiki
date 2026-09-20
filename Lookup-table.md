## Globals:
* GameManager - manages top level game flow, stores data that needs to persists outside of matches
  * error_thrown (signal) - emitted when an error should appear on screen for the player
* TurnManager - keeps track of who's turn is it now, emits signals for every phase, needs to know when to move on to the next phase
  * phase_changed (signal) - emitted when game progresses to next phase
  * turn_changed (signal) - emitted when game progresses to next turn
  * health_changed (signal) - emitted when health changes, useful for UI updates
  * power_changed (signal) - emitted when power changes, useful for UI updates

## Custom Nodes:
* DeckData (Resource) - holds an Array of CardData and helper functions for shuffling etc.
* CardData (Resource) - holds a complete package of data to fully describe a card, as well as a link to it's in-game manifestation if it exists
* ShipData (Resource) - holds data about ship and segments that comprise the ship
* ShipStats (Resource) - a data package that holds power and health related meta data
* Segment (Node3D) - each one represents an in-game part of a Ship


## Game Specific Terms:
* Actor - general term for a participant, can be either player or enemy
* Turn - describes who is active now, can be either player or enemy, is divided into specific Phases
* Phase - specific predefined moment in a turn, described by enum "Phases"
* Slot - empty space in ship into which actors put Components to get effects, can be connected with Generator or other Slots using Cable
* Cable - connection between Generators and Slots, allows for transfer of power, does not consume power
* Component - the things actors put into slots on their space ship, types listed in enum "ComponentType"
* Power - created by Generator, used as currency by Actors and spent by Components
* Generator - creates power
* Ship - main entity manged by Actor, composed of multiple Segments
* Segment - a "slice" of the Ship, each one has a unique collection of properties (functions like "armor pieces" in an RPG)