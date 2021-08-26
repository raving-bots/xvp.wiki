# Configuring the main blueprint classes

1. Choose "Content" folder in Contetn Browser
2. Press right mouse button on an empty content browser area
3. Choose Bleuprint Class

![SCREEN 1.jpg](/.attachments/SCREEN%201-04a0e19b-b707-42b0-9899-67248ec414e7.jpg)

4. Choose Game Mode Base 

![SCREEN 2.JPG](/.attachments/SCREEN%202-db4bc56b-1263-406b-b753-ec58f6fbcdd3.JPG)

5. Game Mode Base will be created

![SCREEN 3.JPG](/.attachments/SCREEN%203-9414e333-61b0-4498-814e-edcb2041a563.JPG)

2. Press right mouse button on an empty content browser area again
3. Choose Bleuprint Class

![SCREEN 4.jpg](/.attachments/SCREEN%204-66a22dfc-60bf-4c8f-94e5-ac5738ccebea.jpg)

4. Choose Player Controller
5. Game Mode Base will be created

![SCREEN 5.JPG](/.attachments/SCREEN%205-7952c607-48b9-4b3f-9514-2905b784dd58.JPG)

6. Open "Settings" -> "Project Settings"

![SCREEN 6.jpg](/.attachments/SCREEN%206-719c4dbe-31bf-46c6-8e66-7122d3517be4.jpg)

7. Choose "Maps & Modes" tab
8. Set Default GameMode to just created GameMode
8. Set Default Pawn Class to "BP_XvpPawn_ExampleBlue", it will be default vehicle in game
9. Set HUD class to "BP_XvpHUD_Example", it will be HUD used in game
10. Set PlayerController Class to just created PlayerController
11. Remember to save every time you modify any file

![SCREEN 7.JPG](/.attachments/SCREEN%207-4424889a-2f72-4763-80a1-9bf5fd539b18.JPG)

# Configuring the default input

1. Open "Settings" -> "Project Settings" again
2. Choose "Input" tab
3. For quick start: Click "Import" button

![SCREEN 8.JPG](/.attachments/SCREEN%208-b5c626cd-8c7b-4b47-91f2-92588b97ad49.JPG)

4. Go to "Plugins" -> "XVP" -> "Config" folder
5. Select "ExampleInput.ini"
6. Press "Open" button

![SCREEN 9.JPG](/.attachments/SCREEN%209-f04951ef-5f25-45b8-aace-c5a16b69633b.JPG)

7. List of actions and axis should be filled in

![SCREEN 10.JPG](/.attachments/SCREEN%2010-4758a125-aead-4a6c-8868-cb24cf301b93.JPG)

8. Alternativly, you can add or modify every input independed, jest select "plus" icon next to actions or axis kust to create new binding, and then select "plus" icon next to add new key binding. Remember, all bindings names are coded, so don't change them

![SCREEN 11.JPG](/.attachments/SCREEN%2011-a6b40bea-ff23-4e8b-997d-d9bf01492199.JPG)

# Setting a surface type on the ground

1. Select the ground on the level
2. In Details Windows, find Collision tab, then "Phys Material Override"
3. Press list, and select pre-made surface (eg. PS_Asphalt)

![SCREEN 12.jpg](/.attachments/SCREEN%2012-adec3d6e-bbd4-4d66-9fe0-c90b2550fa2d.jpg)

# Placing an autopilot spline

1. Choose "Content" folder in Contetn Browser
2. Press right mouse button on an empty content browser area

![SCREEN 13.jpg](/.attachments/SCREEN%2013-4b2408eb-b376-43a6-8c43-4d958601df62.jpg)

3. Find and choose XvpSpline class

![SCREEN 14.JPG](/.attachments/SCREEN%2014-3f290d78-3432-41b1-b682-be5c6b82c110.JPG)

4. Move Spline bluepirnt on scene
5. Then choose Spline on scene

![SCREEN 15.JPG](/.attachments/SCREEN%2015-0494a81d-155b-4051-8ad8-c31799912517.JPG)

6. Press "Add Component" button
7. Find and choose "Spline" component

![SCREEN 16.jpg](/.attachments/SCREEN%2016-d9946fb5-03a5-4bfa-afed-eb78499f4350.jpg)

8. Click right mouse button on Spline 
9. Choose "Spline Generation Panel" to easily add new spline points. More information about Spline utility:
 https://docs.unrealengine.com/4.26/en-US/BuildingWorlds/BlueprintSplines/HowTo/EditSplineComponentInEditor/
https://docs.unrealengine.com/4.27/en-US/BuildingWorlds/BlueprintSplines/Reference/SplineEditorTool/

![SCREEN 17.jpg](/.attachments/SCREEN%2017-5b3a319c-a039-46e7-8037-568f609ecc51.jpg)

10. It is important for visibility issues to set all points to about 100 cm above ground

![SCREEN 18.JPG](/.attachments/SCREEN%2018-2febaba5-da55-4b84-8dbe-5835f1615df9.JPG)

11. Choose created XvpSpline (not spline component)
12. In details window find "Spline Static Mesh" 
13. Open a list next to "Spline Static Mesh"
14. Open "View Options" list
15. Toggle on "Show Engine Content"

![SCREEN 19.jpg](/.attachments/SCREEN%2019-63be38ef-2adb-4e7a-b4e1-6a43fb56aff9.jpg)

16. Set "Cylinder" from list next to the "Spline Static Mesh"
17. Set any desired material from list next to the "Spline Mesh Material"
18. When you end modyfing Spline on scene, click "Edit Blueprint" button
19. Then press "Apply Instance Changes to Blueprint"

![SCREEN 20.jpg](/.attachments/SCREEN%2020-4a3c0dd8-d291-4dec-811b-d7550bf4d4cf.jpg)

20. Open "View Options"
21. Make sure that only "Show C++ Classes" and "Show Plugin Content" is toggled on

![SCREEN 21.jpg](/.attachments/SCREEN%2021-a205c564-c002-4955-acbe-4d55c202b814.jpg)

# Creating a new vehicle blueprint

22. Drag pawn example from "XVP Content" -> "XVP" -> "Blueprints" to "Content"
23. Choose "Copy Here" option

![SCREEN 22.jpg](/.attachments/SCREEN%2022-60a087f3-e4db-4a97-adcf-534e63923ded.jpg)

# Editing a new vehicle blueprint

24. Open just copied pawn blueprint
25. Remove placeholder wheel meshes and replace them with your own
26. Set appriopriate static mesh
27. Set appriopriate materials
28. Set location, rotation and scale

![SCREEN 23.JPG](/.attachments/SCREEN%2023-10396a71-138a-4d11-a0b1-16160c290abe.JPG)

29. Remove placeholder steering wheel meshes and replace them with your own
30. Set appriopriate static mesh and materials
31. Set location, rotation and scale

![SCREEN 25.JPG](/.attachments/SCREEN%2025-9bc9544d-ee3b-429f-89fc-de9a47aad6b6.JPG)

32. Remove placeholder body meshes and replace them with your own
33. Set appriopriate static mesh and materials, set location, rotation and scale

![SCREEN 26.JPG](/.attachments/SCREEN%2026-abcea7ea-2591-48b9-be59-ee68fe6ca40c.JPG)

34. Change collisions

![SCREEN 27.JPG](/.attachments/SCREEN%2027-c03167cc-0b95-4835-ab10-11aeb8cd38b8.JPG)

35. Change weights

![SCREEN 28.JPG](/.attachments/SCREEN%2028-4922c9b0-daa1-4250-b282-e9f5e6a801f0.JPG)

31. Set wheel coliders to appiopriate locations

![SCREEN 29.JPG](/.attachments/SCREEN%2029-104aa34e-88c2-4698-b983-5488a798ccdb.JPG)

32. Set on all added meshes, "Collsions Presets" to "NoCollision"

![SCREEN 30.JPG](/.attachments/SCREEN%2030-680e597a-6c9d-4fd1-9b9d-62edd9aa6ddf.JPG)

33. To change default vehicle to newly created vehicle, open created GameMode
34. Change Default Pawn Class to newly created vehicle

![SCREEN 31.JPG](/.attachments/SCREEN%2031-fac7fc03-061a-44b5-8cd7-c8de92d9dd3b.JPG)

