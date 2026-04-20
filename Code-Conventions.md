## 1. Unreal assets presets

|What File|Prefix|
|-|-|
|Blueprint|BP_|
|Widget Blueprint|WBP_|
|Blueprint Interface|BPI_|
|Enumeration|E_|
|Structure|S_|
|Function Library|FL_|
|Macro Library|ML_|
|Components(Blueprint/Actor)|Comp_|
|Curve Float/Linear Color/Table/Vector|Curve_|
|Data Table|DT_|
|Primary Data Asset| PDA_
|Data Asset| DA_
|Physical Material|PM_|
|Particle System|PS_|
|Physics Asset|Phys_|
|Texture|T_|
|Materials|M_|
|Material Instances|MI_
|Sound Wave|SW_
|Skeleton|SK_
|Skeletal Mesh|SKM_
|Static Mesh|SM_
|Sprite|SP_
|Niagara System|NS_
|Animation Blueprint|ABP_
|Anim Notify|AN_

## 2. Variable Naming Conventions

* Use **PascalCase** for all variable names.
* Make variable names descriptive and meaningful; avoid vague names like Temp1, TestVar, etc.
* **Local Variables Prefix:** L_

### Examples:
```
L_PlayerStats
```

## 3. Magic Variables

* Create variables for values that make sense depending on the context.
* It's allowed to be a "magic variable", if you change the number, the function breaks or crashes.
* Name variables clearly to indicate their purpose.
### Examples of magic variables that should be replaced:
```
Speed of a character
Offset in a position
```
### Examples of magic variables that are fine:
```
Variables in a print string
Math that doesn’t get changed
```

## 4. Commenting Guidelines

* **All code should be in comments**.
* **Comment Colors:**
  - Red = Delete / Deprecated Code
  - Yellow = Temporary / Work in Progress
  - Grey = Default / Standard Comments
  - Black = Comment inside comment

### Example:
<img width="750" height="164" alt="image" src="https://github.com/user-attachments/assets/e55ac39d-cffc-4de0-bd81-c71e66839109" />


## 5. Lines Between Nodes
The lines between nodes should be clear for other developers and should immediately show which node they connect to. Try to avoid line crossings as much as possible and try to go through as few nodes as possible with the lines. Make sure the nodes are readable and aligned from left to right.

**Good example:**

<img width="750" height="214" alt="image" src="https://github.com/user-attachments/assets/29a3a7d6-ad30-4a5d-beb6-06e827a530d5" />

**Bad example:**

<img width="500" height="320" alt="image" src="https://github.com/user-attachments/assets/ba26b9c6-0d77-446f-9a7a-84efa0f29f4f" />

## 5. Event Dispatchers
* Event Dispatchers should always start with 'On'.
* They should have names that clearly indicate their purpose.

## 6. Categories
* Variables  
```
* If more than 3 variables aren’t in a category
* Local variables: if there are more than 5, they should be in a category
* If public or editable in the editor
```
* Functions
```
* If the functions belong together
* If the function is callable in the editor
```
Example:

<img width="165" height="162" alt="image" src="https://github.com/user-attachments/assets/511c0be8-953d-42ba-9859-847c02d47b7c" />
<img width="239" height="162" alt="image" src="https://github.com/user-attachments/assets/25537173-15aa-4fe1-8aea-1b6ed5195710" />

## 7. Print String

For the print string node we have some standard colour and Duration.
* For error we use the color ${\color{Red}Red}$ and 15 seconds for the duration.
> if this is called the game does not work

* For warnings we use the colour ${\color{Yellow}Yellow}$ and 15 seconds for the duration.
> This is used when something goes wrong but does not break the game

* For Normal mesages we use the colour ${\color{Lightblue}Blue}$ and the duration doesn't mater.
> This is mostly used to give context about what's happening

Example:

<img width="583" height="362" alt="image" src="https://github.com/user-attachments/assets/f45571a7-efd5-4efa-ace0-da8a33c9b7e2" />
<img width="561" height="327" alt="image" src="https://github.com/user-attachments/assets/0ec01b75-6d4b-47ad-88da-0453f64a2274" />


## 8. Extra's
* Collapsed nodes | Never use them.
* Macros | Only if it can't be a function.
* Sequence nodes | Try not to use them, only if necessary (Don't use them for code cleanup).

Example:

<img width="508" height="198" alt="image" src="https://github.com/user-attachments/assets/f5c704a8-0575-441b-9f72-fb3869a635b4" />
<img width="385" height="198" alt="image" src="https://github.com/user-attachments/assets/74456ad9-a96d-4d6b-b9db-29ce6c716a94" />

* Functions should always end with an return node

Example:

<img width="750" height="181" alt="Example" src="https://github.com/user-attachments/assets/d66f7c5c-a6c8-460d-b045-c79b2c399ddc" />
