## Configurating model
1. Model body container should be at 0,0,0 position
2. Wheel models z-position have to be 0
3. Wheels should be symmetrical on x and y axes for easier configuration

## Setting main collider
1. Add main collider (uprimitive collider)
2. Main collider should be at 0,0,0 position, rotation
3. Main collider is not for collision, its collision box size should be 0,0,0

## Setting secondary collision colliders
1. Add body collision coliders (uprimitive collider) as children of main collider
2. Set secondary collision colliders (uprimitive collider) to cover the geometry of the vehicle

## Setting wheel colliders
1. Add wheel collider (uprimitive collider - sphere) for each wheel
2. Wheel collider has to be at exact position of wheel model
3. Radius of wheel collider should be a half of wheel width

## Setting body model
1. Add empty scene component (body wrapper) at 0,0,0 position, rotation
2. Add body models as children of body wrapper

## Setting axle hierarchy
1. For each (half) axle add empty scene component (axle wrapper) with y,z position at 0, where body wrapper is a parent
2. Add axle wrapper name to appriopriate XvpWheelPresentationState -> Axle Scene Name

## Setting wheel model
1. For each axle add empty component (wheel wrapper) with x,z position at 0, y should be at the wheel-axle connection (not wheel mesh center),  where axle wrapper is a parent, 
2. Add wheel model as child of wheel wrapper
2. Add wheel wrapper name to appriopriate XvpWheelPresentationState -> Wheel Scene Name

## Setting brake model
1. Add brakes the same way as wheels, next to them - add empty component (brake wrapper) with x,z position at 0, y should be at the wheel-axle connection (not wheel mesh center),  where axle wrapper is a parent
2. Add brakemesh as child of brake wrapper
3. Add wheel brake name to XvpChassisPresentationConfig -> Chassis Wheel Hub Names