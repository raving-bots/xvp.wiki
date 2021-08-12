## Configurating model
1. Add a model body container as an empty scene component, it should be at [0,0,0] position

![1_1.JPG](/.attachments/1_1-b40751f7-3543-4ce2-8300-c7ab8ee1e749.JPG)

2. Each wheel model z-position has to be 0

![1_2.JPG](/.attachments/1_2-02fa9d48-f2d0-4775-83bf-bf84069fa080.JPG)

3. Wheels should be symmetrical on x and y axes for easier configuration

![1_3.JPG](/.attachments/1_3-d4e409ee-08f8-4e38-888e-9cd0229be147.JPG)

## Setting main collision
1. Add a box collision as a main collider
2. The main collider should has [0,0,0] position and rotation
3. The main collider isn't used for collision, so its collision box extent should be [0,0,0]

![2_1.JPG](/.attachments/2_1-594d12e3-a3e8-4628-90bf-25c415d0162a.JPG)

## Setting secondary collisions
1. Add body collisions as children of the main collider
2. Set secondary collisions to cover the geometry of the vehicle

![3_1.JPG](/.attachments/3_1-00fb1e91-3cb3-4c22-aff9-c792c76859a4.JPG)

## Setting wheel collisions
1. For each wheel add sphere collision as wheel collision
2. The wheel collision has to be at exact position of the wheel model
3. Radius of the wheel collision should be the half of the wheel width

![4_1.JPG](/.attachments/4_1-ff47df26-7b9a-4509-886d-a9588eba42f1.JPG)

## Setting body model
1. Add an empty scene component as a body wrapper at [0,0,0] position and rotation
2. Add body models as children of the body wrapper

![5_1.JPG](/.attachments/5_1-0619a907-8f61-4fab-a1b7-453ba6e330a8.JPG)

## Setting axle hierarchy
1. For each (half-) axle add an empty scene component as axle wrapper with y and z position at 0, where body wrapper is the parent

![6_1.JPG](/.attachments/6_1-f9da70ed-0082-4677-9801-79422b8e9ba2.JPG)

2. Add an axle wrapper name to "Axle Scene Name" in appriopriate "XvpWheelPresentationState"

![6_2.JPG](/.attachments/6_2-4f5172b8-1b56-4e89-ab17-9316ecfadb62.JPG)

## Setting wheel model
1. For each axle add an empty component (a wheel wrapper) with x,z position at 0, y should be at the wheel-axle connection (not at the wheel model center),  where the axle wrapper is the parent

![7_2.JPG](/.attachments/7_2-deb82ab0-8787-45f9-8899-b8059c2fc818.JPG)

2. Add the wheel model as child of the wheel wrapper

![7_1.JPG](/.attachments/7_1-19950c59-18f0-46d1-8cf0-fd1fbc538816.JPG)

3. Add the wheel wrapper name to "Wheel Scene Name" in appriopriate "XvpWheelPresentationState"

![7_3.JPG](/.attachments/7_3-8bd30d72-cf0a-48fe-af70-982ba2b50ed2.JPG)

## Setting brake model
1. Add brakes the same way as wheels, next to them in hierarchy - add an empty scene component (a brake wrapper) with x and z position at 0, y position should be at the wheel-axle connection (not at the wheel mesh center),  where the axle wrapper is the parent

![8_2.JPG](/.attachments/8_2-b8e6caf8-da49-49f5-8018-b666c3ca6f09.JPG)

2. Add a brake model as child of the brake wrapper

![8_1.JPG](/.attachments/8_1-006df503-79ef-43d5-a217-178dfd5f92e8.JPG)

3. Add wheel brake name and position to "Chassis Wheel Hub Names" in "XvpChassisPresentationConfig"

![8_3.JPG](/.attachments/8_3-5c7f79d4-906b-4e5c-a8cb-f2f4d64ecb5a.JPG)