[[_TOC_]]

# Creating a new vehicle blueprint

As the initial step, please duplicate one of the existing car blueprints in the XVPDemo project or the XVP plugin content. That will allow you to start with a complete set of required components and links between them. In the next steps, you can focus on replacing the 3D model and aligning collision components to the vehicle body.

# Placing the 3D model
1. Add a model body wrapper as an empty scene component - it should be at [0,0,0] position

![1_1.JPG](/.attachments/1_1-21ab3368-2c79-4393-b0db-67478a2392f1.JPG)

2. Each wheel model Z-position has to be 0
3. Wheels should be symmetrical on X and Y axes for easier configuration

![1_23.jpg](/.attachments/1_23-7fd256f5-0dda-4a09-83a2-3864f22b1e81.jpg)

# Configuring the main body collision wrapper
1. Add a box collision as a body collision wrapper
2. The body collision wrapper should have [0,0,0] position and rotation
3. The body collision wrapper usually is not used for collision, so its collision box extent should be [0,0,0]

![2_1.JPG](/.attachments/2_1-4de3ec9e-6fd9-40ca-9988-3b4f1b4e8081.JPG)

# Configuring the child element collision
1. Add body collision components as children of the body collision wrapper
2. Place collision shapes to cover the geometry of the vehicle

![3_1.JPG](/.attachments/3_1-745c5569-dc7f-4006-b246-30311e4a1e3a.JPG)

3. Add collision components with mass to configure the mass distribution

![3_2.jpg](/.attachments/3_2-75e038fa-8822-4037-bf4b-79e085d4b40e.jpg)

# Configuring the wheel collision
1. For each wheel add a corresponding sphere collision component
2. The wheel collision has to be at exact position of the wheel model
3. Radius of the wheel collision should be the half of the wheel width

![4_1.JPG](/.attachments/4_1-538bba2b-99db-4e7f-adcb-1332a7dcc21e.JPG)

# Configuring the axle hierarchy
1. For each axle add an empty scene component as the axle wrapper. Set Y and Z positions to 0. The body wrapper must be the parent.

![6_1.JPG](/.attachments/6_1-1b57e7a1-1684-45f4-8e27-3a1108eb9f12.JPG)

2. Add an axle wrapper name to "Axle Scene Name" in the corresponding "XvpWheelPresentationState"

![6_2.JPG](/.attachments/6_2-2b86b4e3-f097-490c-867b-31d9f7ee4125.JPG)

# Configuring the wheel 3D model
1. For each axle add an empty component (a wheel wrapper) with X and Z position at 0, Y should be at the wheel-axle connection (not at the wheel model center),  where the axle wrapper is the parent

![7_2.JPG](/.attachments/7_2-0ac38b8e-a69d-4434-b9ca-edc312c25ad1.JPG)

2. Add the wheel model as child of the wheel wrapper

![7_1 new.JPG](/.attachments/7_1%20new-ff7f1b49-19ab-468a-b7a3-83f9f5cfd03c.JPG)

3. Add the wheel wrapper name to "Wheel Scene Name" in appriopriate "XvpWheelPresentationState"

![7_3.JPG](/.attachments/7_3-63a8238f-f35e-49d8-a6c1-0c3d45c79c0d.JPG)

# Configuring the brake pad 3D model
1. Add brake pad models the same way as the wheels, next to them in hierarchy. Add an empty scene component (a brake pad wrapper) with X and z position at 0. Y position should be at the wheel-axle connection (not at the wheel mesh center). The axle wrapper must be the parent.

![8_2.JPG](/.attachments/8_2-d3d02a58-20b7-4c36-bf0b-a9e90164535c.JPG)

2. Add a brake pad model as child of the brake wrapper

![8_1.JPG](/.attachments/8_1-3892cf26-2d02-44ea-8f99-52c2375e679a.JPG)

3. Add the brake pad name and the wheel identifier to "Chassis Wheel Hub Names" in "XvpChassisPresentationConfig"

![8_3.JPG](/.attachments/8_3-3df0d990-2c3f-4aff-bada-ea24a68b25ba.JPG)