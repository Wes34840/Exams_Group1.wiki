# Unreal Scripts Pipeline

**1. Setup & Preparation**
- **Pull the latest develop branch**
  
  The developer checks Trello to see which task needs to be done.  
  Then they open SourceTree and check out the `develop` branch.  
  The developer ensures there are no uncommitted changes, if there are, they discard them.  
  After that, they pull the latest changes so they can start working on a new branch.
  
- **Create a new branch**
  
  The developer follows the [Naming Conventions](https://github.com/Wes34840/Exams_Group1/wiki/Gitflow) for the branch name,  
  using the corresponding user story number or name.
  
**2. Development Phase**

### Code (C++ / Blueprints) [↑](https://github.com/Wes34840/Exams_Group1/wiki/Pipeline)

The developer then follows the [Code Conventions](https://github.com/Wes34840/Exams_Group1/wiki/Code-Conventions) 
to implement the required changes in C++ or Blueprints.

**3. Testing**

The developer tests their changes locally in **Play-In-Editor (PIE)** 
and verifies that everything works as expected.

**4. Commit & Push**

The developer commits their work using the correct commit [message format](https://github.com/Wes34840/Exams_Group1/wiki/Gitflow#5-commits),
ensuring only relevant files are included.

**5. Merge Request (MR)**

The developer then creates a Merge Request with the [required information](https://github.com/Wes34840/Exams_Group1/wiki/Gitflow#4-merge-requests--code-review),
including a description of what was added or changed.

###  Conflicts [↑](https://github.com/Wes34840/Exams_Group1/wiki/Pipeline)

The developer who created the **Merge Request** is responsible for resolving any conflicts.
After resolving them, they must always test the project in Unreal to confirm everything works correctly.

# Art Pipeline [↑](https://github.com/Wes34840/Exams_Group1/wiki/Pipeline)

All assets follow a structured production route before being implemented into the game:

`Concept → Lead Artist Approval → Production (3D / UI / VFX)→ Unreal Implementation → Testing → Lead Artist Approval → Merge into develop branch`

Depending on the asset type, the production phase may include modeling, UV unwrapping, texturing, rigging and animation.

## Character Asset Pipeline [↑](https://github.com/Wes34840/Exams_Group1/wiki/Pipeline)

**Character Route**

`Concept → Lead Artist Approval → 3D Modeling → UV Unwrapping → Texturing → Rigging → Animation → Implementation in Unreal → Testing → Lead Artist Approval → Merge into develop branch`

For character assets, the process begins with concept development. The character design and visual direction are created and reviewed by the Lead Artist. Only after approval does production begin.

The 3D model is created in Blender with correct scale and clean topology. The model is then UV unwrapped and textured in Substance Painter. Texture maps (BaseColor, Normal, Roughness, and Metallic if required) are exported and stored in the correct character folder inside the Art branch.

After texturing, the character is rigged in Blender and animations are created. The animations are exported as .FBX files and placed in the character folder.

Next, the character model, skeleton and animations are imported into Unreal Engine. Materials are set up and textures assigned. An Animation Blueprint is created and connected to the Character Blueprint. Sound effects and particle effects are implemented where necessary.

The asset is tested in the Unreal Editor and in a build. The Lead Artist performs a final quality check before approval. After approval, the asset can be merged into the develop branch.

## Environment Asset Pipeline [↑](https://github.com/Wes34840/Exams_Group1/wiki/Pipeline)

**Environment Route**

`Concept → Lead Artist Approval → 3D Modeling → UV Unwrapping → Texturing → Implementation in Unreal → Testing → Lead Artist Approval → Merge into develop branch`

The environment production starts with a 2D level concept created and approved by the Lead Artist.

Based on the concept, gameplay layout is created. Environment assets are modeled in Blender, UV unwrapped and textured in Substance Painter. The models are exported as .FBX files and placed in the appropriate environment folders.

The assets are then imported into Unreal Engine. Materials are assigned, assets are placed in the level and lighting is adjusted. The snow particle system is implemented to support the winter atmosphere.

The level is tested in the Unreal Editor and in a build. After visual and technical verification by the Lead Artist, the assets are approved and merged.

## UI Pipeline [↑](https://github.com/Wes34840/Exams_Group1/wiki/Pipeline)

**UI Route**

`Concept → Lead Artist Approval → UI Design → Implementation in Unreal → Testing → Lead Artist Approval → Merge into develop branch`

The UI process starts with designing the main menu, logo, typography and interactive buttons. The visual style is approved by the Lead Artist before implementation.

UI elements are exported and imported into Unreal Engine. Widgets are created and connected through Blueprints in collaboration with the programmers.

The UI is tested in the Editor and in a build to ensure readability, usability and correct functionality. After final approval by the Lead Artist, the UI assets are merged into the develop branch.

## VFX Pipeline [↑](https://github.com/Wes34840/Exams_Group1/wiki/Pipeline)

**VFX Route**

`Concept → Lead Artist Approval → VFX Creation → Implementation in Unreal → Testing → Lead Artist Approval → Merge into develop branch`

The VFX process starts with defining the visual intention of the effect. The style, intensity and purpose of the effect (for example snow particles in a winter environment) are discussed and approved by the Lead Artist to ensure consistency with the overall visual direction.

After approval, the effect is created directly in Unreal Engine using the particle system. The visual behaviour, scale, opacity and performance are adjusted to match the game atmosphere.

If the effect interacts with animations or gameplay elements, it is connected to the appropriate Blueprints in collaboration with the programmers.

The VFX is tested in the Unreal Editor and in a build to ensure correct performance and visual quality. The Lead Artist performs a final visual review to verify that the effect fits the environment style and does not negatively affect performance.

After approval, the VFX asset is merged into the develop branch.

## SFX Pipeline

**SFX Route**

`SFX request → SFX Creation → Lead Art/Dev Approval → Implementation in Unreal → Testing → Lead Art/Dev Approval → Merge into develop branch`

The SFX process begins with the request of the needed sound for a certain action like: Footsteps for player when walking or Background music/Main theme.  Next is looking for a close enough sound in either an SFX sample library or through a DAW program(FL STUDIO), using MIDI instruments as its basis. 

Once a base sample/instrument is chosen, Effects are added and the sound is tuned to mimic the requested sfx. The Lead Artist and Lead Dev is then in charge of approving the SFX. 

(In terms of BG Music, Composition is done by starting out with a Melody pattern before any Rhythm is added, then percussions, and after that as a final pass, accents are added. Once composition is done, the track is then mastered and EQ-ed)


Once Approved, the SFX is then imported to Unreal 

`(Research needed for further steps like getting it to work along with aninations for the SFX) `

# Roles & Responsibilities [↑](https://github.com/Wes34840/Exams_Group1/wiki/Pipeline)

**Olesia – Lead Artist / Concept Artist**
* Defines overall visual direction
* Concept artist
* Writes short backstory
* Animates reference sketches
* Conducts visual research
* Performs final visual approval before merge
* 3D Modelling
* Texturing

**Wies – Concept Artist / UI & Color Designer**
* UI/UX Designer
* Concept artist
* Refines small visual details
* 3D Modelling

**Jilenko – 3D Artist / VFX Artist**
* Refines color palettes/Art styles
* 3D Modelling
* UV Unwrapping
* Texturing
* 3D VFX Artist
* 3D Environmental Animator

**Vash – Technical Artist / 3D Animator / Sound Designer** 
* Rigging of 3D characters
* 3D Modelling
* 3D Animator
* Technical Art (Shaders)
* Sound designer

**Isaac - Developer / Scrum master**
* Leads Sprint retrospective
* Starts/Leads Daily scrum
* Informs the team about the scrum principles
* Develops features into the game
* Actively gives merge request feedback 

**Wessel - Developer**
* Develops features into the game
* Actively gives merge request feedback 

**Dylan - Developer**
* Level designer
* Develops features into the game
* Actively gives merge request feedback 


# Lead Artist [↑](https://github.com/Wes34840/Exams_Group1/wiki/Pipeline)
Before any asset is merged into the develop branch, the Lead Artist verifies:

* Checks the art if it follows the [Art Conventions](https://github.com/Wes34840/Exams_Group1/wiki/Art-Conventions)
* Visual consistency with the style guide
* Correct scale and proportions
* Proper material setup
* Animation quality
* Correct implementation in Unreal Engine
* Only after approval is the asset considered production-ready.