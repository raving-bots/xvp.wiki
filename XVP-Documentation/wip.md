[[_TOC_]]

#Plugin content
1. Add the plugin to project's Plugin folder and add the plugin folder there. If there is no folder "Plugins", create a new one. 

![12.jpg](/.attachments/12-f6e3a80e-307f-48ad-948f-738e64360702.jpg)

1. Ta make the plugin enabled, go to "Settings" -> "Plugins" -> "Project" -> "Physics" and toggle on "Enabled"

![10.JPG](/.attachments/10-0f876a4e-8b50-41f4-80c7-67fe3decd2cc.JPG)

2. To make the plugin content visible press "View Options" in Content Browser, then toggle on "Show Plugin Content"

![1.jpg](/.attachments/1-65536868-ab2b-4d80-9279-176b0e77bace.jpg)

2. Don't modify original plugin content, instead duplicate it to project and then modify it

![2.JPG](/.attachments/2-1a8c4f4f-83d5-4d33-ab18-f07cbd4e82a8.JPG)

#BP_XvpWorld content
1. "Spline Manager" is responsible for the work of the splines

![3.JPG](/.attachments/3-c4a7258d-89e5-497a-a282-06129e6bf6fb.JPG)

2. "Surface Manager" contains informations about surface types (friction, rolling ressistance, bump, skid etc.)

![4.JPG](/.attachments/4-bae7d889-2b9e-46c6-9870-faa5c4aa8c98.JPG)

3. "Vehicle Manager" contains list of vehicle pawns and theirs displayed names

![5.JPG](/.attachments/5-dbd8386f-f4f3-4032-b5b9-547abc18f2d6.JPG)

4. "Entity Manager" is responsible for the work of the entity system

![6.JPG](/.attachments/6-a17a1a0f-6cfa-431d-9ff9-897d37632276.JPG)

5. "Physics Sim System", "Vehicle Controller System" and "Presentation System" are responsible for executing jobs. They have information about order of execution.

![11.JPG](/.attachments/11-063939eb-b75a-4bbb-8d10-38dbfe82bcd8.JPG)


