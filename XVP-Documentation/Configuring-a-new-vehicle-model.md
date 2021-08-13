[[_TOC_]]

# Placing the 3D model
1. Add a model body wrapper as an empty scene component, it should be at [0,0,0] position

![1_1.JPG](/.attachments/1_1-21ab3368-2c79-4393-b0db-67478a2392f1.JPG)

2. Each wheel model z-position has to be 0
3. Wheels should be symmetrical on x and y axes for easier configuration

![1_23.jpg](/.attachments/1_23-7fd256f5-0dda-4a09-83a2-3864f22b1e81.jpg)

# Configuring the main body collision wrapper
1. Add a box collision as a body collision wrapper
2. The body collision wrapper should has [0,0,0] position and rotation
3. The body collision wrapper isn't used for collision, so its collision box extent should be [0,0,0]

![2_1.JPG](/.attachments/2_1-4de3ec9e-6fd9-40ca-9988-3b4f1b4e8081.JPG)

# Configuring the child element collision
1. Add body collisions as children of the body collision wrapper
2. Set some secondary collisions to cover the geometry of the vehicle

![3_1.JPG](/.attachments/3_1-745c5569-dc7f-4006-b246-30311e4a1e3a.JPG)

3. Set some secondary collisions as weights and set them mass

![3_2.jpg](/.attachments/3_2-75e038fa-8822-4037-bf4b-79e085d4b40e.jpg)

# Configuring the wheel collision
1. For each wheel add sphere collision as wheel collision
2. The wheel collision has to be at exact position of the wheel model
3. Radius of the wheel collision should be the half of the wheel width

![4_1.JPG](/.attachments/4_1-538bba2b-99db-4e7f-adcb-1332a7dcc21e.JPG)

# Configuring the axle hierarchy
1. For each axle add an empty scene component as axle wrapper with y and z position at 0, where body wrapper is the parent

![6_1.JPG](/.attachments/6_1-1b57e7a1-1684-45f4-8e27-3a1108eb9f12.JPG)

2. Add an axle wrapper name to "Axle Scene Name" in appriopriate "XvpWheelPresentationState"

![6_2.JPG](/.attachments/6_2-2b86b4e3-f097-490c-867b-31d9f7ee4125.JPG)

# Configuring the wheel 3D model
1. For each axle add an empty component (a wheel wrapper) with x,z position at 0, y should be at the wheel-axle connection (not at the wheel model center),  where the axle wrapper is the parent

![7_2.JPG](/.attachments/7_2-0ac38b8e-a69d-4434-b9ca-edc312c25ad1.JPG)

2. Add the wheel model as child of the wheel wrapper

![7_1.JPG](/.attachments/7_1-54257a2c-a836-457a-9241-133ec34a5c54.JPG)

3. Add the wheel wrapper name to "Wheel Scene Name" in appriopriate "XvpWheelPresentationState"

![7_3.JPG](/.attachments/7_3-63a8238f-f35e-49d8-a6c1-0c3d45c79c0d.JPG)

# Configuring the brake pad 3D model
1. Add brake pads the same way as wheels, next to them in hierarchy - add an empty scene component (a brake pad wrapper) with x and z position at 0, y position should be at the wheel-axle connection (not at the wheel mesh center),  where the axle wrapper is the parent

![8_2.JPG](/.attachments/8_2-d3d02a58-20b7-4c36-bf0b-a9e90164535c.JPG)

2. Add a brake pad model as child of the brake wrapper

![8_1.JPG](/.attachments/8_1-3892cf26-2d02-44ea-8f99-52c2375e679a.JPG)

3. Add brake pad name and position to "Chassis Wheel Hub Names" in "XvpChassisPresentationConfig"

![8_3.JPG](/.attachments/8_3-3df0d990-2c3f-4aff-bada-ea24a68b25ba.JPG)
