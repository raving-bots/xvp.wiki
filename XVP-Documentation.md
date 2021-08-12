## Configuring model
1. Add a model body container as an empty scene component, it should be at [0,0,0] position

![1_1.JPG](/.attachments/1_1-230a749c-6376-4e0c-b356-4d14520cf080.JPG)

2. Each wheel model z-position has to be 0
3. Wheels should be symmetrical on x and y axes for easier configuration

![1_23.jpg](/.attachments/1_23-3699d391-a262-4cb8-a962-9b87157c6e0b.jpg)

## Setting main collision
1. Add a box collision as a main collider
2. The main collision should has [0,0,0] position and rotation
3. The main collision isn't used for collision, so its collision box extent should be [0,0,0]

![2_1.JPG](/.attachments/2_1-74770cdc-8149-4c6a-a9cb-f46209373946.JPG)

## Setting secondary collisions
1. Add body collisions as children of the main collider
2. Set secondary collisions to cover the geometry of the vehicle

![3_1.JPG](/.attachments/3_1-36ddb94f-e4d3-40e8-b565-776c2a84810a.JPG)

3. Set some collisions as weights and set them mass

![3_2.jpg](/.attachments/3_2-fc913b6f-e6ba-4bfa-830d-db0cf193832b.jpg)

## Setting wheel collisions
1. For each wheel add sphere collision as wheel collision
2. The wheel collision has to be at exact position of the wheel model
3. Radius of the wheel collision should be the half of the wheel width

![4_1.JPG](/.attachments/4_1-d55e7041-8020-44ed-95a1-b8ccf89dbb92.JPG)

## Setting body model
1. Add an empty scene component as a body wrapper at [0,0,0] position and rotation
2. Add body models as children of the body wrapper

![5_1.JPG](/.attachments/5_1-df89ee59-7e6e-4a75-a1e0-83827f58c9cd.JPG)

## Setting axle hierarchy
1. For each (half-) axle add an empty scene component as axle wrapper with y and z position at 0, where body wrapper is the parent

![6_1.JPG](/.attachments/6_1-d0994ecb-c862-4727-a276-59258dee69f7.JPG)

2. Add an axle wrapper name to "Axle Scene Name" in appriopriate "XvpWheelPresentationState"

![6_2.JPG](/.attachments/6_2-ce2ce7aa-4e2f-4187-977a-1294a9561390.JPG)

## Setting wheel model
1. For each axle add an empty component (a wheel wrapper) with x,z position at 0, y should be at the wheel-axle connection (not at the wheel model center),  where the axle wrapper is the parent

![7_2.JPG](/.attachments/7_2-2e2c3071-7daa-48c3-af6e-8ddfc15d80ca.JPG)

2. Add the wheel model as child of the wheel wrapper

![7_1.JPG](/.attachments/7_1-dcc3371b-925e-49c2-a0bb-8b7bc837b7ef.JPG)

3. Add the wheel wrapper name to "Wheel Scene Name" in appriopriate "XvpWheelPresentationState"

![7_3.JPG](/.attachments/7_3-483fa71a-bc6e-44c8-989c-338df04754f9.JPG)

## Setting brake pad model
1. Add brake pads the same way as wheels, next to them in hierarchy - add an empty scene component (a brake pad wrapper) with x and z position at 0, y position should be at the wheel-axle connection (not at the wheel mesh center),  where the axle wrapper is the parent

![8_2.JPG](/.attachments/8_2-932eefba-8377-4c11-90e1-d78ce07d4507.JPG)

2. Add a brake pad model as child of the brake wrapper

![8_1.JPG](/.attachments/8_1-064095b9-1d98-42ee-b2fd-457e72fcb2d4.JPG)

3. Add brake pad name and position to "Chassis Wheel Hub Names" in "XvpChassisPresentationConfig"

![8_3.JPG](/.attachments/8_3-b69f80d3-7c47-4142-97af-fba8cb81ae3b.JPG)