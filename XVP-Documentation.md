## Configuring model
1. Add a model body container as an empty scene component, it should be at [0,0,0] position

![1_1.JPG](/.attachments/1_1-9322a067-bc90-4a9b-b05e-459d0a670a11.JPG)

2. Each wheel model z-position has to be 0
3. Wheels should be symmetrical on x and y axes for easier configuration

![1_23.jpg](/.attachments/1_23-7fd256f5-0dda-4a09-83a2-3864f22b1e81.jpg)

## Setting main collision
1. Add a box collision as a main collider
2. The main collision should has [0,0,0] position and rotation
3. The main collision isn't used for collision, so its collision box extent should be [0,0,0]

![2_1.JPG](/.attachments/2_1-aab606d5-3499-4a92-bb14-1bb0e938ba6c.JPG)

## Setting secondary collisions
1. Add body collisions as children of the main collider
2. Set secondary collisions to cover the geometry of the vehicle

![3_1.JPG](/.attachments/3_1-745c5569-dc7f-4006-b246-30311e4a1e3a.JPG)

3. Set some collisions as weights and set them mass

![3_2.jpg](/.attachments/3_2-75e038fa-8822-4037-bf4b-79e085d4b40e.jpg)

## Setting wheel collisions
1. For each wheel add sphere collision as wheel collision
2. The wheel collision has to be at exact position of the wheel model
3. Radius of the wheel collision should be the half of the wheel width

![4_1.JPG](/.attachments/4_1-538bba2b-99db-4e7f-adcb-1332a7dcc21e.JPG)

## Setting body model
1. Add an empty scene component as a body wrapper at [0,0,0] position and rotation
2. Add body models as children of the body wrapper

![5_1.JPG](/.attachments/5_1-cbf612b9-dcb9-43c3-b1be-06f4266fba15.JPG)

## Setting axle hierarchy
1. For each (half-) axle add an empty scene component as axle wrapper with y and z position at 0, where body wrapper is the parent

![6_1.JPG](/.attachments/6_1-60634066-95a7-45f9-a2c5-579f3212c97c.JPG)

2. Add an axle wrapper name to "Axle Scene Name" in appriopriate "XvpWheelPresentationState"

![6_2.JPG](/.attachments/6_2-2b86b4e3-f097-490c-867b-31d9f7ee4125.JPG)

## Setting wheel model
1. For each axle add an empty component (a wheel wrapper) with x,z position at 0, y should be at the wheel-axle connection (not at the wheel model center),  where the axle wrapper is the parent

![7_2.JPG](/.attachments/7_2-704f7c45-15f5-4df6-b0f8-94b1442d7a7c.JPG)

2. Add the wheel model as child of the wheel wrapper

![7_1.JPG](/.attachments/7_1-9f0deb76-51e2-4688-a991-0ad758307ec8.JPG)

3. Add the wheel wrapper name to "Wheel Scene Name" in appriopriate "XvpWheelPresentationState"

![7_3.JPG](/.attachments/7_3-63a8238f-f35e-49d8-a6c1-0c3d45c79c0d.JPG)

## Setting brake pad model
1. Add brake pads the same way as wheels, next to them in hierarchy - add an empty scene component (a brake pad wrapper) with x and z position at 0, y position should be at the wheel-axle connection (not at the wheel mesh center),  where the axle wrapper is the parent

![8_2.JPG](/.attachments/8_2-d3d02a58-20b7-4c36-bf0b-a9e90164535c.JPG)

2. Add a brake pad model as child of the brake wrapper

![8_1.JPG](/.attachments/8_1-4e4dcf92-4479-4b38-9c90-4c6dcfa4b313.JPG)

3. Add brake pad name and position to "Chassis Wheel Hub Names" in "XvpChassisPresentationConfig"

![8_3.JPG](/.attachments/8_3-d8a72d64-3be0-48a1-afb7-b189d9cf29ca.JPG)