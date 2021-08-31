[[_TOC_]]

# Configuring the main blueprint classes

1. Choose the "Content" folder in the Content Browser
2. Press the right mouse button on an empty area in the Content Browser
3. Choose "Blueprint Class"

![SCREEN 1.jpg](/.attachments/SCREEN%201-ea316ffc-511a-49a2-b631-d4f00e6d7a6a.jpg)

4. Choose "Game Mode Base"

![SCREEN 2.JPG](/.attachments/SCREEN%202-6e2f5aa7-731c-4ba2-9198-cd05772237cf.JPG)

5. Game Mode Base will be created

![SCREEN 3.JPG](/.attachments/SCREEN%203-17e3cfc6-5cd3-4e44-950f-c303b9b863ba.JPG)

6. Press the right mouse button on an empty area in the Content Browser again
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
14. Set "Default GameMode" to just created Game Mode
15. Set "Default Pawn Class" to "BP_XvpPawn_ExampleBlue", it will be the default vehicle in the game
16. Set "HUD Class" to "BP_XvpHUD_Example", it will be HUD used in the game
17. Set "PlayerController Class" to just created Player Controller
18. Remember to save every time you modify any file

![SCREEN 7.JPG](/.attachments/SCREEN%207-f4bf3e48-f94c-4e8f-8f15-c58bcfff97bb.JPG)

19. Drag o "BP_XvpWorld_Example" from "XVP Content" -> "XVP" -> "Blueprints" to the level

![SCREEN 34.JPG](/.attachments/SCREEN%2034-957f062a-513a-426e-a2c4-a8ea3138379d.JPG)

# Configuring the default input

1. Open "Settings" -> "Project Settings" again
2. Choose the "Input" tab
3. Press the "Import" button

![SCREEN 8.JPG](/.attachments/SCREEN%208-d9c84fc6-9747-4b72-8819-a2bb000666d1.JPG)

4. Find project folder, then go to "Plugins" -> "XVP" -> "Config" folder
5. Select "ExampleInput.ini"
6. Press the "Open" button

![SCREEN 9.JPG](/.attachments/SCREEN%209-7e1ed04e-fe88-4913-adce-55cd3b554d41.JPG)

7. If successful, a list of actions and axes should be filled in. If not successful: close the editor, then copy the contents of Plugins/XVP/Config/ExampleInput.ini to your project's Config/DefaultInput.ini

![SCREEN 10.JPG](/.attachments/SCREEN%2010-1cf99529-8c7a-45d9-834f-cde3d627b7a2.JPG)

8. Alternatively, you can add or modify every input independently. Select the "plus" icon next to actions or axis to create a new binding, and then select the "plus" icon next to add a new key binding. Remember, all bindings' names are coded, so don't change them

![SCREEN 11.JPG](/.attachments/SCREEN%2011-8fc3280b-d3d3-4009-b6dc-9ad666b8fe1a.JPG)

# Setting a surface type on the ground

1. Select the ground actor in the World Outliner
2. In Details Window, find "Phys Material Override"
3. Open the list and select a pre-made surface type (e.g. PS_Asphalt)

![SCREEN 12.jpg](/.attachments/SCREEN%2012-26f48e87-c2b9-4946-a090-c59fe0cd05bf.jpg)

# Placing an autopilot spline

1. Choose the "Content" folder in Content Browser
2. Press the right mouse button on an empty content browser area

![SCREEN 13.jpg](/.attachments/SCREEN%2013-78f9b0cc-ec7b-4143-aa57-5b5098f80997.jpg)

3. Find and choose XvpSpline class

![SCREEN 14.JPG](/.attachments/SCREEN%2014-6cfe90b4-0567-4691-82b3-1b3e40e12192.JPG)

4. Drag Spline blueprint to the level
5. Choose the newly created Spline actor from the World Outliner

![SCREEN 15.JPG](/.attachments/SCREEN%2015-8cd9e0f9-f82a-49b2-ab19-1d7f64a4b7e1.JPG)

6. Press the "Add Component" button
7. Find and choose the "Spline" component

![SCREEN 16.jpg](/.attachments/SCREEN%2016-b4344f3c-c817-4d61-adb8-abe736866dc3.jpg)

8. Click the right mouse button on Spline
9. Choose "Spline Generation Panel" to easily add new spline points. More information about Spline utility:
[Spline Editor Tool](https://docs.unrealengine.com/4.27/en-US/BuildingWorlds/BlueprintSplines/Reference/SplineEditorTool/)
[How To Edit Spline Component In Editor](https://docs.unrealengine.com/4.26/en-US/BuildingWorlds/BlueprintSplines/HowTo/EditSplineComponentInEditor/)

![SCREEN 17.jpg](/.attachments/SCREEN%2017-1f7024f0-8d8b-4557-856a-a94d5ad51447.jpg)

10. All the spline points should be placed about 100 cm above the ground to make splines more visible and easily editable

![SCREEN 18.JPG](/.attachments/SCREEN%2018-75e47d0b-d539-43c8-b09a-c9af2952ddc9.JPG)

11. Choose created XvpSpline (not spline component)
12. In the details window, find "Spline Static Mesh"
13. Open a list next to "Spline Static Mesh"
14. Open the "View Options" list
15. Toggle on "Show Engine Content"

![SCREEN 19.jpg](/.attachments/SCREEN%2019-a0b1d9d0-7044-4cf1-8aed-1cca696ff606.jpg)

16. Set "Spline Static Mesh" to "Cylinder" from the list
17. Set "Spline Mesh Material" to any desired material from the list
18. When you finish modifying the Spline inside the level, click the "Edit Blueprint" button
19. Then press "Apply Instance Changes to Blueprint"

![SCREEN 20.jpg](/.attachments/SCREEN%2020-55c447b9-3950-434f-a417-4ccde8d937a6.jpg)

20. Open "View Options"
21. Make sure that only "Show C++ Classes" and "Show Plugin Content" are toggled on

![SCREEN 21.jpg](/.attachments/SCREEN%2021-53779ebe-1132-4a92-b9fe-584bf3ffb82a.jpg)

# Creating a new vehicle blueprint

1. Drag one of example pawns from "XVP Content" -> "XVP" -> "Blueprints" to "Content"
2. Choose "Copy Here" option

![SCREEN 22.jpg](/.attachments/SCREEN%2022-82cb3088-6eee-42b8-aa2c-17e4601678a4.jpg)

# Editing a new vehicle blueprint

The best thing, in the beginning, is to read [more information about configuring a vehicle](/XVP-Documentation/Configuring-a-new-vehicle-model)

1. Open the pawn blueprint you copied in the "Creating a new vehicle blueprint" section
2. Remove placeholder wheel meshes and replace them with your own
3. Set appropriate static mesh, materials and transform

![SCREEN 23.JPG](/.attachments/SCREEN%2023-e1aeca30-c430-4dbe-b697-5bd472eeec62.JPG)

4. Remove placeholder steering wheel meshes and replace them with your own
5. Set appropriate static mesh, materials and transform

![SCREEN 25.JPG](/.attachments/SCREEN%2025-16ce7de2-6e29-4693-9693-ec73140abc1f.JPG)

6. Remove placeholder body meshes and replace them with your own
7. Set appropriate static mesh, materials and transform

![SCREEN 26.JPG](/.attachments/SCREEN%2026-308a175b-483f-469b-ba6d-3c9ab0b26999.JPG)

8. Adjust collision primitive locations and sizes

![SCREEN 27.JPG](/.attachments/SCREEN%2027-866d3049-d763-466f-be5e-c2cf408991c0.JPG)

9. Adjust weight collision box locations and masses

![SCREEN 28.JPG](/.attachments/SCREEN%2028-f787252a-3a5a-4dad-8a61-d28b0623aeeb.JPG)

10. Set wheel colliders to appropriate locations

![SCREEN 29.JPG](/.attachments/SCREEN%2029-23a0238a-bc16-40bd-9b30-83de7cacc32d.JPG)

11. Select all added meshes, then in the Details panel inside the Collision section, change the "Collisions Presets" to "NoCollision"

![SCREEN 30.JPG](/.attachments/SCREEN%2030-d2d5fccc-3ee9-4637-85b1-e3fb08f08101.JPG)

12. To change default vehicle to created vehicle, open the Game Mode you created in previous steps
13. Change Default Pawn Class to the desired vehicle

![SCREEN 31.JPG](/.attachments/SCREEN%2031-771fee71-f83b-4b1a-b331-66f7a30010bc.JPG)

