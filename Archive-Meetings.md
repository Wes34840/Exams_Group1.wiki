Hier staan alle meetings die we hebben gedaan.

## 16/03/2026 [↑](https://github.com/Wes34840/Exams_Group1/wiki/Archive-Meetings)

### Meeting: Opzet van het project

**Members**
> Isaac, Wessel, Vash, Olesia, Jilenko en Dylan

We hebben overlegd welke gameopdracht we wilden kiezen tussen Match & Combine, Co-op game voor Netflix en Missie Marine. Uiteindelijk hebben we gekozen voor Match & Combine, omdat we een leuk en interessant idee hadden voor mobile. Maar toen we de resultaten kregen, werden we op Co-op game voor Netflix gezet, dus hebben we ons originele idee iets aangepast zodat het multiplayer is.

We hebben gekozen om Unreal Engine 5.5.4 te gebruiken als game engine. Deze keuze is vooral gemaakt door Isaac, Wessel en Dylan. Wij hebben al veel ervaring met Unreal en wilden hier graag verder in werken. We zijn van versie 5.7.3 naar 5.5.4 gegaan omdat we bij ons proefexamen niet konden builden voor oudere mobiele telefoons. Daardoor hadden we maar één mobiel apparaat om op te testen. Omdat we een multiplayergame maken, moesten we naar een oudere versie gaan.

Ook hebben we een Discord-server aangemaakt. Hierin gaan we belangrijke zaken bijhouden, zoals stand-ups, belangrijke links, belangrijke informatie over het examen en onze voortgang.

Daarnaast hebben we besloten de codeconventies en artconventies over te nemen van het proefexamen:
https://github.com/Funadama/MonumentValley_Group1/wiki

## 20/03/2026 [↑](https://github.com/Wes34840/Exams_Group1/wiki/Archive-Meetings)

### Meeting: Codeconventies print strings

**Members**
> Isaac, Wessel en Dylan

We hebben overlegd over de codeconventies voor print strings. Bij ons stagebedrijf was er een conventie waarbij error prints rood zijn en 15 seconden zichtbaar blijven, en warnings geel en ook 15 seconden zichtbaar blijven. Dit waren we vergeten op te nemen in de codeconventies van het proefexamen, dus hebben we dit toegevoegd.

Daarnaast wilden we blauw toevoegen voor extra messages.

# 10/04/2026 [↑](https://github.com/Wes34840/Exams_Group1/wiki/Archive-Meetings)
### Meeting: Sprint 1 Debriefing

**Members**
> Isaac, Jilenko, Olesia, Vash, Wessel, Wies

Feedback from Sprint review
- Gameplay loop is good.
- Environment & setting are cool ideas.
- Too much contrast between the Server's view and Client's view.
- Enemy designs have too many sharp edges and are too scary for a "family" game.
- Players designs are too sleek and sharp to fit the Y2K style.
- Text on UI buttons are very hard to read.

What are we going to focus on
- We are going to edit the player characters to fit the Y2K style
- Try to find a way to edit the Enemy designs to make them both fit the Y2K style and remain scary
- We are going to edit the environment effects (I.E. Post-Process, Lighting, etc)

***

### Meeting: with the client after sprint review

**Members**
> Edwin, Olesia, Vash, Wessel, Wies

Edwin visited the classrooms the exams were held in and provided some much-needed feedback that was not shared during the review because of time restraints.
These are some of the bullet points of the feedback we got, with ideas of how to improve on those topics.

Changes UI
- Cluttered UI, too high risk that players keep staring at the phone/controller
        - Idea: Move bars to main screen
- Font for text on buttons
        - Idea: Font redesign
- Buttons felt like they didn't represent their function
        - Idea:  

Feedback Gameplay
- Gameplay was too slow, as you had infinite time to choose your move
        - Idea: Give the enemy the ability to pull an uno skip card
            - Timer that ticks down during PlayerTurn, when it hits zero, the gamestate skips to EnemyAction immediately
- There is no reason to co-operate in the game
        - Idea: Give people a reason to support eachother
            - Increasing player performance when supporting
            - Punish players for letting another die
            - Two-player combo move
            
Feedback development
- More player input on the game
        - Idea: more playtests, simple as.

# 13/04/2026 [↑](https://github.com/Wes34840/Exams_Group1/wiki/Archive-Meetings)

### Meeting: Playtest sprint 1

Uit de playtest werd vooral gezegd dat de teksten niet goed leesbaar zijn.

Na de eerste turn, wanneer player 2 een ability had gekozen, werd er geen signaal meer naar de server gestuurd.

Het join-menu is nu één standaard knop. daar moet meer UI voor gemaakt worden.

De vraag "Kon je de texts goed lezen?" was niet echt een goede vraag, omdat het geen open vraag is.

**Nieuwe To-Do's**
* https://trello.com/c/WlzRAIYm/82-dedesign-van-ui


## 15/04/2026 [↑](https://github.com/Wes34840/Exams_Group1/wiki/Archive-Meetings)

### Meeting: Animation Trigger Rework

**Members**
> Isaac, Dylan

Hoe nu elke entity animatie wordt geactiveerd, is door een parent state machine met (Hurt, Dead, Attack, Special1, Special2, Special3, Buff en Protect) en een animation map. Maar dat vonden we niet clean, want wat als een enemy maar twee van die states gebruikt, of juist meer? Dan moeten we allemaal dingen aanpassen.

Dus zochten we naar een betere manier. Uiteindelijk kwamen we erop dat we de animatie starten met Play Animation (Skeletal Mesh), met een Play Length node, zodat we een manier hebben om een exec te krijgen wanneer de animatie klaar is.

## 24/04/2026 [↑](https://github.com/Wes34840/Exams_Group1/wiki/Archive-Meetings)

### Meeting: Sprint 2 Debriefing
We hadden feedback gekregen over wat we gemaakt hebben in sprint 2.

Powerpoint:
* begin met demo daarna progress powerpoint
* Vond de video bij het begin confusing.
> Tip hiervoor was meer praten over wat er gebeurt implaatsvan de video zonder uitleg later afspelen

Redesigns:
* Nieuwe UI van de players ziet er heel goed uit.
* De UI om de gameplay screen moet nog een stuk beter. Het staat nu ook op de character waardoor het niet makelijk te zien is.
* Nieuwe character models zien er beter uit maar was nog moeilijk om te zien tijdens gameplay.

Scene:
* Als er nu 2 spelers spawnen zijn ze alebij aan de linker kant. Word gezegt dat we ze beter 1 links 1 rechts kunnen doen.
* In de scene is de lighting nog niet goed en alles valt beetje in elkaar weg.
* Camera moet geinproved worden is namelijk niet een leuke angle om naar te kijken.
> werd gezegt dat als we de fov van de camera aanpasen dat het er mischien al beter uit ziet

General feedback:
* Edwin zei dat hij het nog niet duidelijk is waarom deze game leuk gaat zijn voraal omdat hij de game niet kon spelen.

***

## 24/04/2026 [↑](https://github.com/Wes34840/Exams_Group1/wiki/Archive-Meetings)

### Meeting: Playtest sprint 2

Uit de playtest kwam vooral naar voren dat meer duidelijkheid nodig is in de UI. Spelers willen beter kunnen zien wat status effects doen, hoeveel turns ze duren en op wie acties worden gebruikt.

De snelle mana system die we hadden toegevoegd werd als een goede addition ervaren. Hiervoor is een issue aangemaakt.

Daarnaast kwam naar voren dat de wave count duidelijker zichtbaar moet zijn in de UI. Hiervoor is ook een issue aangemaakt.

Nieuwe To-Do's

- [UI verbeteren voor status effects en target clarity](https://trello.com/c/qpDUEERs/112-11-status-effect-turn-counter)
- [mana system](https://trello.com/c/hKKQCD3b/120-1-mana-costs)
- [wave counter](https://trello.com/c/ojJv4XKZ/108-8wave-counter)
***

## 21/05/2026 [↑](https://github.com/Wes34840/Exams_Group1/wiki/Archive-Meetings)

### Meeting: Scrap Quick Time Events

**Members**
> Isaac, Dylan, Wessel

In our opinion, the quick time events didn’t work smoothly. When Dylan made a branch that triggered them before the enemy attacks, it felt really slow and disconnected. Later when Isaac implemented it at the moment the enemy attacks, it felt a lot better, but due to syncing issues the attack was sometimes delayed significantly, causing the block animation and hit animation to go out of sync.

We discussed that this could be improved if the look at time was increased, so the enemy attack would sync up better. However, due to limited time since it was Dylan’s ToDo and him being very sick, Isaac didn’t have enough time to implement it properly. As it is one of the last days, we decided to focus on playtesting and documentation instead of adding a half baked feature.

## 22/05/2026 [↑](https://github.com/Wes34840/Exams_Group1/wiki/Archive-Meetings)

### Meeting: Playtest sprint 3

**Members**
> Isaac, Dylan

Uit de playtests kwam vooral naar voren dat er meer duidelijkheid nodig is over wat de status effects doen, en over de tekstgrootte van sommige UI-elementen.

Met de status effects zijn we van plan om extra VFX toe te voegen boven characters, zodat hun status duidelijk zichtbaar is.

Daarnaast gaan we een rework doen van het info screen.

Ook gaan we de tekst van de Mimi- en Orbit-knoppen veranderen naar wat de status daadwerkelijk doet, zoals mana buff en attack buff.

Nieuwe To-Do's

- [Text change Buttons](https://trello.com/c/aC3dD4q4/141-0-text-change-buttons)
- [InfoScreen Rework](https://trello.com/c/RorCyFXR/142-0-infoscreen-rework)
- [StatusEffect visuals](https://trello.com/c/6I7CzDSO/143-11-status-visuals)

### Meeting: Sprint 3 Debriefing

**Members**
> Isaac, Jilenko, Olesia, Vash, Wessel, Wies, Dylan

Feedback from Sprint review
- Onduidelijke effecten en wat de andere player in de turn doet
- Kon wat extra polish gebruiken, maar zag er visueel al fantastisch uit
- Onduidelijk waarom de player een andere action zou doen dan normaal attacken
- De Stun was onduidelijk
- In de presentatie een slide maken met de reflectie

What are we going to focus on:
- Een klein visueel element maken op het main scherm, zoals de naam van de ability boven de Character
- Dinge extra polish geven zoals de lighting
- De boss een two-turn ability geven, zodat players Stun moeten gebruiken
- De UI aanpassen zodat je geen ability kunt selecteren als je gestunned bent
- In de presentatie een slide maken met de reflectie van de sprint en het project, en wat ervan geleerd is
***