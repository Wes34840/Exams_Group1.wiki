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
