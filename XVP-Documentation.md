## Configuring model
1. Add a model body container as an empty scene component, it should be at [0,0,0] position

![1_1.JPG](/.attachments/1_1-7b3b4fc6-4e78-45fc-a45d-d36c2f9f5115.JPG)

2. Each wheel model z-position has to be 0
3. Wheels should be symmetrical on x and y axes for easier configuration

![1_23.jpg](/.attachments/1_23-99dc2748-6632-41c7-8f81-ab01d685db5d.jpg)

## Setting main collision
1. Add a box collision as a main collider
2. The main collision should has [0,0,0] position and rotation
3. The main collision isn't used for collision, so its collision box extent should be [0,0,0]

![2_1.JPG](/.attachments/2_1-8a68ab16-c227-4413-bffc-cee0f23482d9.JPG)

## Setting secondary collisions
1. Add body collisions as children of the main collider
2. Set secondary collisions to cover the geometry of the vehicle

![3_1.JPG](/.attachments/3_1-c46be764-9980-45f0-949d-a14e5594f531.JPG)

## Setting wheel collisions
1. For each wheel add sphere collision as wheel collision
2. The wheel collision has to be at exact position of the wheel model
3. Radius of the wheel collision should be the half of the wheel width

![4_1.JPG](/.attachments/4_1-eb797ed9-d211-4afd-b5d1-d7ebd068ef04.JPG)

## Setting body model
1. Add an empty scene component as a body wrapper at [0,0,0] position and rotation
2. Add body models as children of the body wrapper

![5_1.JPG](/.attachments/5_1-5d903101-c813-4096-803a-f5319fb12252.JPG)

## Setting axle hierarchy
1. For each (half-) axle add an empty scene component as axle wrapper with y and z position at 0, where body wrapper is the parent

![6_1.JPG](/.attachments/6_1-f6872c20-b0d7-4dea-8be9-793d729a9924.JPG)

2. Add an axle wrapper name to "Axle Scene Name" in appriopriate "XvpWheelPresentationState"

![6_2.JPG](/.attachments/6_2-14d18318-fe9c-492b-b900-ab0e3466072d.JPG)

## Setting wheel model
1. For each axle add an empty component (a wheel wrapper) with x,z position at 0, y should be at the wheel-axle connection (not at the wheel model center),  where the axle wrapper is the parent

![7_2.JPG](/.attachments/7_2-20f8a26d-0c14-4996-8480-ca1c58504fe8.JPG)

2. Add the wheel model as child of the wheel wrapper

![7_1.JPG](/.attachments/7_1-70cf2667-6bab-4cdd-ba71-06ceb424d120.JPG)

3. Add the wheel wrapper name to "Wheel Scene Name" in appriopriate "XvpWheelPresentationState"

![7_3.JPG](/.attachments/7_3-5d3147fe-5037-4f09-97ce-39a3b85af01f.JPG)

## Setting brake pad model
1. Add brake pads the same way as wheels, next to them in hierarchy - add an empty scene component (a brake pad wrapper) with x and z position at 0, y position should be at the wheel-axle connection (not at the wheel mesh center),  where the axle wrapper is the parent

![8_2.JPG](/.attachments/8_2-638451ed-13be-4a4d-b7c2-38ae3f121cfe.JPG)

2. Add a brake pad model as child of the brake wrapper

![8_1.JPG](/.attachments/8_1-e942a30b-9fd2-4572-b92a-64d45baea8b3.JPG)

3. Add brake pad name and position to "Chassis Wheel Hub Names" in "XvpChassisPresentationConfig"

![8_3.JPG](/.attachments/8_3-3ca3204e-d477-4874-895b-96311666786e.JPG)