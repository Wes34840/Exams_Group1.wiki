The technical design is the description of how a feature is made, such as the systems, logic, dependencies and required components behind it, so it is clear how it is going to be implemented.

## SkillCheck Widget
For the skill check, we wanted to have a system where we can easily edit the visuals. The system for creating the material works like this:<br>
1. Create the bar donut and take out a slice.
2. Add the small donut in the middle of the bar.
3. Create another small donut and take out a slice.
4. Take a slice from the newly created donut and subtract it from the total.

<img height="250" src="https://github.com/user-attachments/assets/ff8c642d-508e-42d2-9bf1-24f0efa3c63a" />
<img width="30" height="200" alt="Transparent" src="https://github.com/user-attachments/assets/7a8f7989-f488-4e30-9868-23de510dbe7a" />
<img height="250" src="https://github.com/user-attachments/assets/45a2b8e9-af37-445e-89e2-40b94537b186" />

We also wanted to be able to quickly change the difficulty of the skill check,nso we added sliders and a test button in the editor to test the values.bThe arrow rotation works by using Unreal’s transform settings, setting the pivot and position so that the rotation happens on the left side of the images instead of the middle. When we want to start rotation, we start a timer on a loop that adds to the angle of the image to simulate rotation. When the arrow stops, we have a simple event dispatcher that sends out the result.

<img height="250" src="https://github.com/user-attachments/assets/eae22717-48e5-48dc-b8ef-94fa53a54bbb" />

# Server hosting

The ability to host servers, or sessions as they're called in Unreal Engine 5, comes with the engine itself, but we also use an external session plugin.
There were issues with hosting on the local school network due to it's network ports being closed for security reasons, making testing extremely difficult.
That's where the [AdvancedSession plugin](https://vreue4.com/advanced-sessions-binaries) comes in. 

It allows us to give parameters to the CreateSession function in blueprints instead of having to do it in C++, it also allows us to "advertise" our session on any network, even a mobile hotspot.
This allowed us to more easily playtest the game on actual phones instead of either constantly playing in-editor, which could cause us to miss bugs that are obvious on actual mobile hardware, or moving our entire setup to a place closer to a network that did have open ports but was too far away to connect to.

<img height="300" src="https://github.com/user-attachments/assets/63117609-e230-47ec-af1c-c5e9d8088306" />
<img height="300" width="30" src="https://github.com/user-attachments/assets/7a8f7989-f488-4e30-9868-23de510dbe7a" />
<img height="300" src="https://github.com/user-attachments/assets/5460c9d7-03a1-4993-9d90-c9e41fc1887d" />

1. Click the "Create Session" button.
2. Enter a session name to host a session.
3. On another device, click the "Join Session" button.
4. The application searches the network for active sessions.
5. After the search is complete, available sessions are displayed as buttons using their names.
6. Select a session by clicking its button.
7. The application attempts to join the selected session.
8. Once joined, the device is treated as a client.
9. If an error occurs (network issues or map loading failure), the session is destroyed.

# GameManager

The GameManager handles the logic for the GameLoop, players joining, players leaving, and Entity world locations

## EntitySpawning

We wanted a way to easily edit the spawn transforms of the camera, enemies, and players. That’s why we have two arrays inside the GameManager that allow us to change the position, rotation, and size.

- Blue squares are players
- Red squares are enemies
- White square is the camera

For enemies, we added a class type so we can also easily change what enemy spawns at that location.  
For the camera, we use the first index of the player array.

<img height="300" alt="Transforms" src="https://github.com/user-attachments/assets/da6639d5-ef6f-4c2b-bf09-06e829b2bad9" />
<img width="30" height="250" alt="Transparent" src="https://github.com/user-attachments/assets/7a8f7989-f488-4e30-9868-23de510dbe7a" />
<img height="300" src="https://github.com/user-attachments/assets/3422a096-71c3-432b-851a-cdd7c8150907" />


## GameLoop

The Gameloop consists of the following GameStates: Lobby, PlayerTurn, PlayerAction and EnemyAction.
And follows this loop

```mermaid
flowchart LR
lobby((Lobby)) -->|all players ready| start_game(Start Game)
start_game --> playerturn(Player Turn)

playerturn -->|players choose actions| check_inputs{All players have select move?}
check_inputs -->|no| playerturn
check_inputs -->|yes| playeraction(Player Action)

playeraction -->|execute player action| player_done{All players attacked?}
player_done -->|no| playeraction
player_done -->|yes| enemyaction(Enemy Action)

enemyaction -->|execute enemy action| enemy_done{All enemies attacked?}
enemy_done -->|no| enemyaction
enemy_done -->|yes| check_end{All players or enemies defeated?}

check_end -->|no| playerturn
check_end -->|yes| end_game((End Game))
```

### Lobby
In this state, the host waits until players have joined the game is ready to start.
The clients will be able to select their class/character. When this is done, the selected character is spawned in on the host's machine and placed on the position specified for the owning client.
When all clients have chosen their character, the host gets the ability to start the game using a button on their UI.

### PlayerTurn
This is where the Players have their AttackScreens activated and are allowed to choose their actions to perform.
The GameManager initiates a map called the PlayerInputQueue, giving a slot to all valid PlayerPawns to select an action to perform.
When a client selects an action, the server checks if all slots of the InputQueue have valid choices. When this check returns true, the GameState continues to PlayerAction.

### PlayerAction
In this action, the input queue that was filled during PlayerTurn is used to perform the players' selected actions one-by-one until the queue has been run through completely.
When all players have performed their actions, the GameState continues to EnemyAction.

### EnemyAction
In this state, the enemy chooses their action and performs it in the same state.
When all enemies have performed their action, the GameState goes back to PlayerTurn.

## SessionUpdate
Joining or leaving the game has different logic depending on the current active GameState to prevent unintended behavior from both the server and client sides.
<img height="200" alt="Image of the OnPlayerJoin event" src="https://github.com/user-attachments/assets/22b7ebf6-d8d9-4969-aa98-4969211d4a03" />
<img height="200" alt="Image of the OnPlayerLeave event" src="https://github.com/user-attachments/assets/2b7e43a6-1902-4164-b8f6-97cf93f60e53" />

### Joining 
- Lobby: 
	- Spawns the pawn and waits until a class is chosen before greenlighting the host to start the game.
- PlayerTurn:
	- Has almost the same behavior, except it skips the greenlighting dispatcher and adds the pawn to the InputQueue and waits until the joined client has chosen their class and selected their actions for the turn before moving on to the PlayerAction state.
- PlayerAction/EnemyAction:
	- Instead of being spawned in immediately, the player is put inside of a queue that will be spawned upon the start of the next PlayerTurn state.

### Leaving
- Lobby: 
	- Removes the client's pawn and/or character
- PlayerTurn:
	- Removes the client's pawn, character and InputQueue slot. Making the GameManager able to continue to PlayerAction without checking the validity of the removed client's input.
	- Nullifies the existing players' inputs, preventing the GameManager from automatically continuing to the PlayerAction state upon the player leaving. It also gives the remaining players an opportunity to rethink their strategy for the turn.
- PlayerAction:
	- Removes the player's slot from the InputQueue.
	- Skips waiting for the player's FinishedAnimation dispatcher, even when not actively listening to it. This is to prevent the GameManager waiting forever in the situation where the removed player was performing their action.
- EnemyAction:
	- Removes the player's character from the available targets for the enemies to perform their attacks on.
		
When a player joins in and selects their class/character, it is spawned in alongside a UI element on the host's machine that links to their health values, acting as a healthbar until the player either leaves or the game ends.

<img height="200" alt="GameManager event OnClientChoseClass" src="https://github.com/user-attachments/assets/0fc6ff1b-21ba-4de2-a346-a860062e4273" />
<img height="200" alt="HostUI event InitPlayerHealthDisplay" src="https://github.com/user-attachments/assets/eb9450a7-febc-4f35-a239-3f5075b69ba1" />

# Health component

The health system is a simple component that is implemented on BP_BaseEntity.
It has functions to Set, get and change the Current- and MaxHealth variables.

<img height="301" alt="image" src="https://github.com/user-attachments/assets/01aae086-ce34-4eb3-a72d-54747770d0f8" />

It also has a damage resistance variable that is taken into account when the ApplyHealthChange function is called and the Amount parameter is a negative integer.

# Health display

The healthbars in the game function off of a single base class that houses all of the logic for setting defaults, linking to entities and updating the health value, but no visual.
The healthbars shown in-game inherit from it, while having their own designs that don't get muddied up by any widgets from the base class.

Logic inside of base class

<img width="700" alt="Logic inside of base class" src="https://github.com/user-attachments/assets/224d32ca-0ed8-47ff-9c74-2764bcc0974e" />

Design in Children

<img width="700" alt="image" src="https://github.com/user-attachments/assets/b425d08d-061b-42ec-bb80-be8fc4f1f5cd" />

Children set the refs updated by the parent's logic to the desired UI elements

<img width="600" alt="image" src="https://github.com/user-attachments/assets/e0c47a6d-1912-4b56-acd5-31bcadc8ecdd" />

