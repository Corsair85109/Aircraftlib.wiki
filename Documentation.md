# How to use aircraftlib

To make a vehicle with aircraftlib, you first need to know [how to use vehicle framework.](https://github.com/NeisesMike/VehicleFramework/wiki/Vehicle-Developer-Manual)

Aircraftlib adds new vehicle classes:

### PlaneVehicle
Inherits from submersible (from vf)
Automatically calls flight methods in FixedUpdate()
Properties:
virtual float UnderwaterDrag (drag for rigidbody to use when underwater)
virtual float AbovewaterDrag (drag for rigidbody to use when above water)
virtual float GearExtraDrag (drag that is added on when the landing gear is down)
abstract float WingArea (area of the wing, doesn't have to match the model's wing area. Will determine takeoff speed
