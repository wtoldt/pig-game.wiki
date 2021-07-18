## MVP 
This tries to accomplish all the requirements with minimal code/effort.

### SCREENSHOTS
screenshots | screenshots
------------- | --------------
![image](https://user-images.githubusercontent.com/1449473/126080092-d5a47da7-e12d-4b6d-a064-cc6fefee0998.png) | ![image](https://user-images.githubusercontent.com/1449473/126080193-b899d8cf-5b03-491b-b83c-6dd9f2e6658b.png)
^ Initial state| ^ Game in progress (P2's turn)

### COMPONENT STRUCTURE
Tried to keep it simple. All logic is in app.js, the rest of the components just handle displaying their props.
```html
<div className="pg-app">
  <Board>
    <PlayerPanel />
    <GameControls>
      <Die />
    </GameControls>
    <PlayerPanel/>
  </Board>
</div>
```

### STATE
These are the properties which will be changing based on events in the game:
```javascript
const INITIAL_STATE = {
  p1: {
    name: 'P1', //displayed in PlayerPanel
    overallScore: 0, //displayed in PlayerPanel
    currentScore: 0 //displayed in PlayerPanel
  },
  p2: {
    name: 'P2', //displayed in PlayerPanel
    overallScore: 0, //displayed in PlayerPanel
    // currentScore: 0 /displayed in PlayerPanel
  },
  currentPlayerId: 'p1', //state property key for current player
  dieValue: 1, //die value rolled. displayed in GameControls>Die
  winner: undefined //if set to a player id, then the game is over, and said player is winner
};
```
#### MECHANISIM TO GET CURRENT PLAYER
Current player can be found by using the `currentPlayerId` property like so:
```javascript
const currentPlayer = gameState[gameState.currentPlayerId];
```

### LOGIC
The game logic gave me some headache. I eventually came up with a pretty good solution. The key is to see the game logic as a set of updates to the game state. The updates are called 'actions' and work by taking gameState and returning gameState. The actions are then chained together using `act(gameState, actions)`, which is a reducer. 

Here is an example implementation to handle the on hold logic:
```javascript
const onHoldActions = [
  rollCurrentIntoOverviewScore,
  toggleCurrentPlayer
];
const newState = act(this.state, onHoldActions);
```