The technical design is the description of how a feature is made, such as the systems, logic, dependencies and required components behind it, so it is clear how it is going to be implemented.

# Comp_FlipbookVFX

We wanted to add visual flair to the animations, but with the built in Niagara system you can't specify where the particles should lerp to, so we created a PlayVFX notify that communicates with a VFX component. We also wanted to use 2D particles to achieve the style of the game.

<img width="500" src="https://github.com/user-attachments/assets/a10b59b1-a454-4901-8bc5-4cbded1f631f" />

The Comp_FlipbookVFX works with object culling, so first we check if we already have VFX objects that can be used; if not, we spawn new ones.

<img width="800" src="https://github.com/user-attachments/assets/579647e6-74fb-456c-a04c-943d5e117e31" />

After we spawn them, we use our custom timeline to move and scale them to the end.

[Code](https://github.com/Wes34840/Exams_Group1/wiki/Codebase#comp_flipbookvfx)

# Status Effects

For status effects, we used this format:
```
Enum E_StatusEffect_Trigger
{
    Map (Name Statuses, Array(S_StatusEffect
    {
        PDA_StatusEffect_Base DataAsset
        int WaveCounter
        int StackCount
    }))
}
```
This allows status effects to trigger at different times and makes it quick to loop through them and find the correct ones to activate.

The `WaveCounter` counts up to determine when to remove the status effect, and `StackCount` keeps track of how many stacks of the status effect are applied.

When creating a status effect, we added these options to create more interesting effects.

<img height="300" src="https://github.com/user-attachments/assets/93b777c7-e507-4587-938b-8ee07acf790d" />
<img height="300" src="https://github.com/user-attachments/assets/7f10ee43-81d0-4239-a275-1b94d97c5960" />

[Code](https://github.com/Wes34840/Exams_Group1/wiki/Codebase#comp_statuseffects)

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

[Code](https://github.com/Wes34840/Exams_Group1/wiki/Codebase#eventgraph-15)

# EntitySpawning

We wanted a way to easily edit the spawn transforms of the camera, enemies, and players. That’s why we have two arrays inside the GameManager that allow us to change the position, rotation, and size.

- Blue squares are players
- Red squares are enemies
- White square is the camera

For enemies, we added a class type so we can also easily change what enemy spawns at that location.  
For the camera, we use the first index of the player array.

<img height="300" alt="Transforms" src="https://github.com/user-attachments/assets/da6639d5-ef6f-4c2b-bf09-06e829b2bad9" />
<img width="30" height="250" alt="Transparent" src="https://github.com/user-attachments/assets/7a8f7989-f488-4e30-9868-23de510dbe7a" />
<img height="300" src="https://github.com/user-attachments/assets/3422a096-71c3-432b-851a-cdd7c8150907" />

[Code](https://github.com/Wes34840/Exams_Group1/wiki/Codebase#debugtransforms)

# GameLoop

The Gameloop consists of the following GameStates: Lobby, PlayerTurn, PlayerAction and EnemyAction.

It follows this loop:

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

The host manages player connections and setup. Players select their class/character, after which their character is spawned on the host and positioned according to predefined spawn locations.

### PlayerTurn

The GameManager initializes a `PlayerInputQueue`, assigning each valid player a slot to submit an action. The server validates inputs as they are submitted.

### PlayerAction

The queued actions are executed sequentially using the `PlayerInputQueue`, ensuring a consistent and deterministic order of execution.

### EnemyAction

In this state, the enemy chooses their action and performs it in the same state. When all enemies have performed their action, the GameState goes back to PlayerTurn.

## SessionUpdate
Joining or leaving the game has different logic depending on the current active GameState to prevent unintended behavior from both the server and client sides.

<h2 align="center">JOINING</h2>

```mermaid
flowchart TD
A[Join Request] --> B{GameState}
B -->|Lobby| L[Await Class Selection]
B -->|PlayerTurn| T[Assign InputQueue Slot]
B -->|PlayerAction| P[Queue for Next Turn Spawn]
B -->|EnemyAction| E[Queue for Next Turn Spawn]
```

- Lobby: 
	- Spawns the pawn and waits until a class is chosen before greenlighting the host to start the game.
- PlayerTurn:
	- Has almost the same behavior, except it skips the greenlighting dispatcher and adds the pawn to the `InputQueue` and waits until the joined client has chosen their class and selected their actions for the turn before moving on to the PlayerAction state.
- PlayerAction/EnemyAction:
	- Instead of being spawned in immediately, the player is put inside of a queue that will be spawned upon the start of the next PlayerTurn state.

<h2 align="center">LEAVING</h2>

```mermaid
flowchart TD
A[Leave Request] --> B{GameState}
B -->|Lobby| L[Remove Pawn]
B -->|PlayerTurn| T[Remove InputQueue Slot]
B -->|PlayerAction| P[Remove Queue Entry]
B -->|EnemyAction| E[Update Target List]
```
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

[Code](https://github.com/Wes34840/Exams_Group1/wiki/Codebase#eventgraph_gameplayloop)

# Health Component
The health system is a simple component that is implemented on BP_BaseEntity.
It has functions to set, get, and change the CurrentHealth and MaxHealth variables.

To display the health, we used the [Entity Display](https://github.com/Wes34840/Exams_Group1/wiki/Technical-Design#entity-display).

<img height="200" alt="Healthbar" src="https://github.com/user-attachments/assets/5b9ba08d-0363-4fc2-8c7c-929ac8f562c7" />

### Reset
* ResetHealth
### Setters
* SetHealth
* SetMaxHealth
* ApplyHealthChange
* ApplyMaxHealthChange
* SetDamageResistance
### Getters
* GetCurrentHealth
* GetMaxHealth
* GetIsDead

It also has a damage resistance variable that is taken into account when the ApplyHealthChange function is called and the Amount parameter is a negative integer.

[Code](https://github.com/Wes34840/Exams_Group1/wiki/Codebase#comp_entityhealth)

# Entity Display

The EntityDisplays in the game functions off of a single base class that houses all of the logic for setting defaults, linking to entities, and updating health values, mana values, and status effects, but not the visuals.

The EntityDisplays shown in-game inherit from it while having their own designs that do not get muddied up by widgets from the base class.

<img height="100" alt="HealthbarBoss" src="https://github.com/user-attachments/assets/5ccacf7c-0a9e-4973-93dd-00b14ae321e9" />



```mermaid
classDiagram

WBP_EntityHealthBar <|-- WBP_PlayerHealthBar
WBP_EntityHealthBar <|-- WBP_BaseEnemyHealthBar

WBP_PlayerHealthBar <|-- WBP_OrbitHealthBar
WBP_PlayerHealthBar <|-- WBP_MiniHealthBar

WBP_BaseEnemyHealthBar <|-- WBP_EnemyHealthBar
WBP_BaseEnemyHealthBar <|-- WBP_BossHealthBar

class WBP_EntityHealthBar {
    +RPC_Client_OnStatusEffectAdded()
    +NewStatusEffect()
    +SetHPBar()
    +SetManaBar()
}

class WBP_PlayerHealthBar {
    +NewStatusEffect() override
    +PlayerNameText
    +WrapBox
}

class WBP_OrbitHealthBar {
    +HPBar
    +ManaBar
    +PlayerNameText
    +WrapBox
}

class WBP_MiniHealthBar {
    +HPBar
    +ManaBar
    +PlayerNameText
    +WrapBox
}

class WBP_BaseEnemyHealthBar {
    +NewStatusEffect() override
    +HorizontalBox
}

class WBP_EnemyHealthBar {
    +HPBar
    +HorizontalBox
}

class WBP_BossHealthBar {
    +HPBar
    +HorizontalBox
}
```

[Code](https://github.com/Wes34840/Exams_Group1/wiki/Codebase#wbp_entityhealthbar)

# Mana Component
The mana system is a simple component that is implemented on BP_BaseEntity. It has been bound to the GameManager, checking the GameState enum. If the GameState changes to PlayerTurn, the RegenMana function gets triggered.

To display the Mana, we used the [Entity Display](https://github.com/Wes34840/Exams_Group1/wiki/Technical-Design#entity-display).

<img height="400" alt="ManaIncicator" src="https://github.com/user-attachments/assets/8dd3297c-488f-4674-9925-d48f88556b56" />

### Regen
* RegenMana
### Setters
* SetCurrentMana
* AddMana
* RemoveMana
### Getters
* GetCurrentMana

We have the mana stored server-side, and the client caches the current mana at the beginning of a new round to update the player UI and perform fast checks to see if there is enough mana to use a certain abilities. If not, the mana indicator turns off.

[Code](https://github.com/Wes34840/Exams_Group1/wiki/Codebase#comp_mana)

# Entities

All entities use the base class BP_BaseEntity, so they can communicate easily and to keep clean code. In BP_BaseEntity is also where most of the logic is for communication between different components, and the place where animations get played, with back triggers using notifies.

<img width="800" src="https://github.com/user-attachments/assets/2199ee51-b6fc-416f-839b-c392db0bcf80" />

We also split up enemies and players, and BP_Pawn_Client communicates with BP_BaseCharacter to select which move it wants to use.

## Class Diagram of the BP_BaseEntity:
```mermaid
classDiagram

BP_BaseEntity <|-- BP_BaseCharacter
BP_BaseEntity <|-- BP_BaseEnemy

BP_BaseCharacter <|-- BP_Pawn_Client

BP_BaseCharacter <|-- BP_Mimi
BP_BaseCharacter <|-- BP_Orbit

BP_BaseEnemy <|-- BP_BasicEnemy
BP_BaseEnemy <|-- BP_Boss

class BP_BaseEntity {
    Health Component
    Mana Component
    Status Effects Component
    Handles action data
}

class BP_Pawn_Client {
    Reference to BP_BaseCharacter to control it
}

class BP_BaseCharacter {
    Base class for all playable characters
}

class BP_Mimi {
    Character-specific implementation
}

class BP_Orbit {
    Character-specific implementation
}

class BP_BaseEnemy {
    Base enemy AI attack logic
}

class BP_BasicEnemy {
    Overrides attack AI
}

class BP_Boss {
    Overrides attack AI
}
```

[Code](https://github.com/Wes34840/Exams_Group1/wiki/Codebase#bp_baseentity)

# SkillCheck Widget
For the skill check, we wanted to have a system where we can easily edit the visuals. The system for creating the material works like this:<br>
1. Create the bar donut and take out a slice.
2. Add the small donut in the middle of the bar.
3. Create another small donut and take out a slice.
4. Take a slice from the newly created donut and subtract it from the total.

<img height="250" src="https://github.com/user-attachments/assets/ff8c642d-508e-42d2-9bf1-24f0efa3c63a" />
<img width="30" height="200" alt="Transparent" src="https://github.com/user-attachments/assets/7a8f7989-f488-4e30-9868-23de510dbe7a" />
<img height="250" src="https://github.com/user-attachments/assets/45a2b8e9-af37-445e-89e2-40b94537b186" />

We also wanted to be able to quickly change the difficulty of the skill check, so we added sliders and a test button in the editor to test the values. The arrow rotation works by using Unreal’s transform settings, setting the pivot and position so that the rotation happens on the left side of the images instead of the middle. When we want to start rotating, we start a timer on a loop that adds to the angle of the image to simulate rotation. When the arrow stops, we have a simple event dispatcher that sends out the result.

<img width="450" src="https://github.com/user-attachments/assets/8e641a67-8086-461a-af09-7116d7a6b088" /><br>

<img width="450" src="https://github.com/user-attachments/assets/eae22717-48e5-48dc-b8ef-94fa53a54bbb" />

# Quick Time Event sequencer

The Quick Time Event sequence uses the Skill Check widget. In each enemy attack, you can configure how the sequence spawns the skill checks. You can add one or multiple skill checks to a single attack when the sequence is complete you will can fail, Normal completion and perfect completion.

Each skill check you can change these variables:

|Variable name| info|
|-|-|
|SpawnTime| When the Skill check spawns inside the sequence|
|LocationX| Location of the Height in the screen 0 is top of screen|
|LocationY| Location of the Widht in the screen 0 is left of screen|
|BarStartLocation| the start where the bar begins|
|BarSize| size of the bar 1 is full circle|
|NormalBarSize| the normal erea of the bar if 0.8, 0.2 is the perfect erea|
|TotalSize| size of the skill check|
|ArrowStartAngle| start of the angle|
|ArrowFailRotation| how far the arrow can move if its 360 it stops after 1 full circle|
|ArrowSpeed| speed of the arrow|

<img height="250" alt="image" src="https://github.com/user-attachments/assets/18270cf1-e631-406c-b33f-37287675aebd" />

Below is an example of a sequence containing three different skill checks.

<img height="350" alt="ezgif com-video-to-gif-converter (2)" src="https://github.com/user-attachments/assets/a3568edb-6456-4d6f-a50f-91f95282746b" />
