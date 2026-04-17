The technical design is the description of how a feature is made, such as the systems, logic, dependencies and required components behind it, so it is clear how it is going to be implemented.

## SkillCheck Widget
* For the skill check, we wanted to have a system where we can easily edit the visuals. The system for creating the material works like this:<br>
1. Create the bar donut and take out a slice.
2. Add the small donut in the middle of the bar.
3. Create another small donut and take out a slice.
4. Take a slice from the newly created donut and subtract it from the total.

<img height="250" src="https://github.com/user-attachments/assets/ff8c642d-508e-42d2-9bf1-24f0efa3c63a" />
<img width="30" height="250" alt="Transparent" src="https://github.com/user-attachments/assets/7a8f7989-f488-4e30-9868-23de510dbe7a" />
<img height="250" src="https://github.com/user-attachments/assets/45a2b8e9-af37-445e-89e2-40b94537b186" />

We also wanted to be able to quickly change the difficulty of the skill check,nso we added sliders and a test button in the editor to test the values.bThe arrow rotation works by using Unreal’s transform settings, setting the pivot and position so that the rotation happens on the left side of the images instead of the middle. When we want to start rotation, we start a timer on a loop that adds to the angle of the image to simulate rotation. When the arrow stops, we have a simple event dispatcher that sends out the result.

<img height="250" src="https://github.com/user-attachments/assets/eae22717-48e5-48dc-b8ef-94fa53a54bbb" />

# Server hosting

The ability to host servers, or sessions as they're called in Unreal Engine 5, comes with the engine itself, but we also use an external session plugin.
There were issues with hosting on the local school network due to it's network ports being closed for security reasons, making testing extremely difficult.
That's where the [AdvancedSession plugin](https://vreue4.com/advanced-sessions-binaries) comes in. 

It allows us to give parameters to the CreateSession function in blueprints instead of having to do it in C++, it also allows us to "advertise" our session on any network, even a mobile hotspot.
This allowed us to more easily playtest the game on actual phones instead of either constantly playing in-editor, which could cause us to miss bugs that are obvious on actual mobile hardware, or moving our entire setup to a place closer to a network that did have open ports but was too far away to connect to.

<img height="300" alt="Image of the difference between default CreateSession and CreateAdvancedSession" src="https://github.com/user-attachments/assets/add8859e-f529-4fde-8d06-d32e1c8151bb" />

Sessions are hosted by clicking the "Create Session" button and inputting the session name.
When a client clicks on the "Join Session" button, the application starts searching the connected network for active sessions. When finished getting these sessions, it displays them in a series of buttons using the session's name as identifier.

The host inputting their session name <br>
<img height="250" alt="Image of host on the InputSessionName screen" src="https://github.com/user-attachments/assets/7a568e16-2e4f-4421-90cc-f4b8df8741a9" />

The client sees the sessions displayed with the specified names <br>
<img height="250" alt="image" src="https://github.com/user-attachments/assets/fbadaad0-be61-437d-b314-20546434bc32" />

When clicking on this button, it attempts to join the session. When completed, the device that joined the session is always treated as a client.
When an error occurs due to either the network or traveling towards the correct map fails, the session is destroyed and every connected client is returned to the starting screen.

<img height="300" alt="Image of network handling events" src="https://github.com/user-attachments/assets/86761a8a-5d09-4805-80ab-76d43d2e98ee" />

# GameMode

The Gamemode blueprint we use is only used as a way to handle notifying the GameManager that a player has joined or left the session.

# GameManager

The GameManager handles most of the logic of the GameLoop, players joining, players leaving and players spawning their chosen characters.
The transforms for determining where the player pawns are placed are specified here as well.
The red box is the first transform of the array and is specifically for the host machine's pawn

<img height="300" alt="Displayed player spawn transform" src="https://github.com/user-attachments/assets/d32e72cd-8671-4f05-b0c5-99c1f30274be" />

<img height="300" alt="Data for the pawn spawn set in the inspector" src="https://github.com/user-attachments/assets/5a0cd032-be05-40cb-a84a-b22f26dd2558" />

## GameLoop

The Gameloop consists of the following GameStates: Lobby, PlayerTurn, PlayerAction and EnemyAction.
It starts at the Lobby state, then loops through PlayerTurn, PlayerAction and EnemyAction in that order until all players or enemies are defeated.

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

<img width="400" alt="Image of the OnPlayerJoin event" src="https://github.com/user-attachments/assets/65d217d1-ae27-43f0-b0b7-de816ff95bd3" /> 
<img width="400" alt="Image of the OnPlayerLeave event"src="https://github.com/user-attachments/assets/eb33268c-93ad-4026-abf5-c35203d9c234" />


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

<img width="400" alt="GameManager event OnClientChoseClass" src="https://github.com/user-attachments/assets/0fc6ff1b-21ba-4de2-a346-a860062e4273" />
<img width="600" alt="HostUI event InitPlayerHealthDisplay" src="https://github.com/user-attachments/assets/eb9450a7-febc-4f35-a239-3f5075b69ba1" />

# Health component

The health system is a simple component that is implemented on BP_BaseEntity.
It has functions to Set, get and change the Current- and MaxHealth variables.
<img height="301" alt="image" src="https://github.com/user-attachments/assets/01aae086-ce34-4eb3-a72d-54747770d0f8" />

It also has a damage resistance variable that is taken into account when the ApplyHealthChange function is called and the Amount parameter is a negative integer.

# Health display

The healthbars in the game function off of a single base class that houses all of the logic for setting defaults, linking to entities and updating the health value, but no visual.
The healthbars shown in-game inherit from it, while having their own designs that don't get muddied up by any widgets from the base class.

Logic inside of base class <br>
<img width="700" alt="Logic inside of base class" src="https://github.com/user-attachments/assets/224d32ca-0ed8-47ff-9c74-2764bcc0974e" />

Design in Children <br>
<img width="700" alt="image" src="https://github.com/user-attachments/assets/b425d08d-061b-42ec-bb80-be8fc4f1f5cd" />

Children set the refs updated by the parent's logic to the desired UI elements
<img width="600" alt="image" src="https://github.com/user-attachments/assets/e0c47a6d-1912-4b56-acd5-31bcadc8ecdd" />

