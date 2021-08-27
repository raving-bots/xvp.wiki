[[_TOC_]]

# Configuring the main blueprint classes

1. Choose "Content" folder in the Content Browser
2. Press right mouse button on an empty area in the Content Browser
3. Choose "Blueprint Class"

![SCREEN 1.jpg](/.attachments/SCREEN%201-ea316ffc-511a-49a2-b631-d4f00e6d7a6a.jpg)

4. Choose "Game Mode Base"

![SCREEN 2.JPG](/.attachments/SCREEN%202-6e2f5aa7-731c-4ba2-9198-cd05772237cf.JPG)

5. Game Mode Base will be created

![SCREEN 3.JPG](/.attachments/SCREEN%203-17e3cfc6-5cd3-4e44-950f-c303b9b863ba.JPG)

6. Press right mouse button on an empty area in the Content Browser again
7. Choose "Blueprint Class"

![SCREEN 4.jpg](/.attachments/SCREEN%204-7aa8f35d-dddd-4c49-9428-f331c81c413d.jpg)

8. Choose "Player Controller"
9. Player Controller will be created

![SCREEN 5.JPG](/.attachments/SCREEN%205-af8fe91b-4643-4104-b744-c9d4fe25ff2f.JPG)

10. Open just created Player Controller

![SCREEN 32.JPG](/.attachments/SCREEN%2032-65622f9a-f1ea-4a8f-a6ff-dc998b2bde44.JPG)

11. Toggle on "Show Mouse Cursor" and "Enable Click Events"

![SCREEN 33.JPG](/.attachments/SCREEN%2033-3166277e-2194-436e-a96b-1b59f20e1323.JPG)

12. Open "Settings" -> "Project Settings"

![SCREEN 6.jpg](/.attachments/SCREEN%206-14864b38-7299-405a-aabb-398cdc263800.jpg)

13. Choose "Maps & Modes" tab
14. Set "Default GameMode" to just created GameMode
15. Set "Default Pawn Class" to "BP_XvpPawn_ExampleBlue", it will be default vehicle in game
16. Set "HUD Class" to "BP_XvpHUD_Example", it will be HUD used in game
17. Set "PlayerController Class" to just created PlayerController
18. Remember to save every time you modify any file

![SCREEN 7.JPG](/.attachments/SCREEN%207-f4bf3e48-f94c-4e8f-8f15-c58bcfff97bb.JPG)

# Configuring the default input

1. Open "Settings" -> "Project Settings" again
2. Choose "Input" tab
3. Press "Import" button

![SCREEN 8.JPG](/.attachments/SCREEN%208-d9c84fc6-9747-4b72-8819-a2bb000666d1.JPG)

4. Find project folder, then go to "Plugins" -> "XVP" -> "Config" folder
5. Select "ExampleInput.ini"
6. Press "Open" button

![SCREEN 9.JPG](/.attachments/SCREEN%209-7e1ed04e-fe88-4913-adce-55cd3b554d41.JPG)

7. List of actions and axis should be filled in

![SCREEN 10.JPG](/.attachments/SCREEN%2010-1cf99529-8c7a-45d9-834f-cde3d627b7a2.JPG)

8. Alternativly, you can add or modify every input independed, jest select "plus" icon next to actions or axis kust to create new binding, and then select "plus" icon next to add new key binding. Remember, all bindings names are coded, so don't change them

![SCREEN 11.JPG](/.attachments/SCREEN%2011-8fc3280b-d3d3-4009-b6dc-9ad666b8fe1a.JPG)

# Setting a surface type on the ground

1. Select the ground on the level
2. In Details Windows, find Collision tab, then "Phys Material Override"
3. Press list, and select pre-made surface (eg. PS_Asphalt)

![SCREEN 12.jpg](/.attachments/SCREEN%2012-26f48e87-c2b9-4946-a090-c59fe0cd05bf.jpg)

# Placing an autopilot spline

1. Choose "Content" folder in Contetn Browser
2. Press right mouse button on an empty content browser area

![SCREEN 13.jpg](/.attachments/SCREEN%2013-78f9b0cc-ec7b-4143-aa57-5b5098f80997.jpg)

3. Find and choose XvpSpline class

![SCREEN 14.JPG](/.attachments/SCREEN%2014-6cfe90b4-0567-4691-82b3-1b3e40e12192.JPG)

4. Move Spline bluepirnt on scene
5. Then choose Spline on scene

![SCREEN 15.JPG](/.attachments/SCREEN%2015-5d42f058-263f-4239-98b6-e7662c5e19ce.JPG)

6. Press "Add Component" button
7. Find and choose "Spline" component

![SCREEN 16.jpg](/.attachments/SCREEN%2016-b4344f3c-c817-4d61-adb8-abe736866dc3.jpg)

8. Click right mouse button on Spline 
9. Choose "Spline Generation Panel" to easily add new spline points. More information about Spline utility:
[Spline Editor Tool](https://docs.unrealengine.com/4.27/en-US/BuildingWorlds/BlueprintSplines/Reference/SplineEditorTool/)
[How To Edit Spline Component In Editor](https://docs.unrealengine.com/4.26/en-US/BuildingWorlds/BlueprintSplines/HowTo/EditSplineComponentInEditor/)

![SCREEN 17.jpg](/.attachments/SCREEN%2017-1f7024f0-8d8b-4557-856a-a94d5ad51447.jpg)

10. It is important for visibility issues to set all points to about 100 cm above ground

![SCREEN 18.JPG](/.attachments/SCREEN%2018-75e47d0b-d539-43c8-b09a-c9af2952ddc9.JPG)

11. Choose created XvpSpline (not spline component)
12. In details window find "Spline Static Mesh" 
13. Open a list next to "Spline Static Mesh"
14. Open "View Options" list
15. Toggle on "Show Engine Content"

![SCREEN 19.jpg](/.attachments/SCREEN%2019-a0b1d9d0-7044-4cf1-8aed-1cca696ff606.jpg)

16. Set "Cylinder" from list next to the "Spline Static Mesh"
17. Set any desired material from list next to the "Spline Mesh Material"
18. When you end modyfing Spline on scene, click "Edit Blueprint" button
19. Then press "Apply Instance Changes to Blueprint"

![SCREEN 20.jpg](/.attachments/SCREEN%2020-55c447b9-3950-434f-a417-4ccde8d937a6.jpg)

20. Open "View Options"
21. Make sure that only "Show C++ Classes" and "Show Plugin Content" is toggled on

![SCREEN 21.jpg](/.attachments/SCREEN%2021-53779ebe-1132-4a92-b9fe-584bf3ffb82a.jpg)

# Creating a new vehicle blueprint

1. Drag pawn example from "XVP Content" -> "XVP" -> "Blueprints" to "Content"
2. Choose "Copy Here" option

![SCREEN 22.jpg](/.attachments/SCREEN%2022-82cb3088-6eee-42b8-aa2c-17e4601678a4.jpg)

# Editing a new vehicle blueprint

[More information about configuring model](/XVP-Documentation/Configuring-a-new-vehicle-model)

1. Open just copied pawn blueprint
2. Remove placeholder wheel meshes and replace them with your own
3. Set appriopriate static mesh
4. Set appriopriate materials
5. Set location, rotation and scale

![SCREEN 23.JPG](/.attachments/SCREEN%2023-e1aeca30-c430-4dbe-b697-5bd472eeec62.JPG)

6. Remove placeholder steering wheel meshes and replace them with your own
7. Set appriopriate static mesh and materials
8. Set location, rotation and scale

![SCREEN 25.JPG](/.attachments/SCREEN%2025-16ce7de2-6e29-4693-9693-ec73140abc1f.JPG)

9. Remove placeholder body meshes and replace them with your own
10. Set appriopriate static mesh and materials, set location, rotation and scale

![SCREEN 26.JPG](/.attachments/SCREEN%2026-308a175b-483f-469b-ba6d-3c9ab0b26999.JPG)

11. Change collisions

![SCREEN 27.JPG](/.attachments/SCREEN%2027-866d3049-d763-466f-be5e-c2cf408991c0.JPG)

12. Change weights

![SCREEN 28.JPG](/.attachments/SCREEN%2028-f787252a-3a5a-4dad-8a61-d28b0623aeeb.JPG)

13. Set wheel coliders to appiopriate locations

![SCREEN 29.JPG](/.attachments/SCREEN%2029-23a0238a-bc16-40bd-9b30-83de7cacc32d.JPG)

14. Set on all added meshes, "Collsions Presets" to "NoCollision"

![SCREEN 30.JPG](/.attachments/SCREEN%2030-d2d5fccc-3ee9-4637-85b1-e3fb08f08101.JPG)

15. To change default vehicle to newly created vehicle, open created GameMode
16. Change Default Pawn Class to newly created vehicle

![SCREEN 31.JPG](/.attachments/SCREEN%2031-771fee71-f83b-4b1a-b331-66f7a30010bc.JPG)

