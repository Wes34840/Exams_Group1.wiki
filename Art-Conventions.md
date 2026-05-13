## 1. Unreal assets presets

|WhatFile|Prefix|
|-|-|
|Blueprint|BP_|
|Skeleton|SK_
|Skeletal Mesh|SKM_
|Static Mesh|SM_
|Particle System|PS_|
|Physics Asset|Phys_|
|Texture|T_|
|Materials|M_|
|Physical Material|PM_|
|Material Instances|MI_
|Sound Wave|SW_
|Sprite|SP_
|Niagara System|NS_
|Animation Blueprint|ABP_
|Paper Flipbook|FB_
|Font| F_
|Font Face| FF_

## 2. NO N-GONS

Meshes should have no N-Gons ( Faces with more than 4 points of connection ( 5 verticies on one face and above)). Make sure there are no N-Gons on the mesh before export.

![N-gon-to-quad](https://github.com/user-attachments/assets/d3695fb5-a6de-4205-b0f7-ac065c9c6f3a)

## 3. Polycount

Small props should have the least amount of polygons possible no more than 200 tris especially for props that will be duplicated repeatedly
Larger props like the towers should have no more than 3500 (preferable around 1000 or less per separate sections)

## 4. Exporting

Use FBX
Make sure that origin points are placed logically, like on the bottom corner of a mesh or the at the center of the base. 
Movable objects should be exported per object and set to the world origin (Have the pivot point of the object be at the center of the world( First set cursor to world origin then do selection to cursor).
In the geometry tab while exporting, make sure smoothing is set to SMOOTHING GROUPS. 
Then export.

## 5. Texturing

Texture sizes should be 2048x2048, and for smaller props 1024x1024. 
UV-Unwrapping should be done with minimal stretching and maximum space usage in mind (use all the space on the uv!)

Textures should always be made in Substance Painter and with the provided Substance Material.
Always set these materials to Roughness: 1.
The lineart should always be done with the normal brush with the Roughness set to 1, to not have any reflections on the models.

For bigger props and assets, the UV-map should have all the smaller props on it as well, for efficiency. That way we won't have too many materials in Unreal Engine.



