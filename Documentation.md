# How to use aircraftlib

To make a vehicle with aircraftlib, you first need to know [how to use vehicle framework.](https://github.com/NeisesMike/VehicleFramework/wiki/Vehicle-Developer-Manual)

Aircraftlib adds new vehicle classes:

### PlaneVehicle
Inherits from submersible (from vf)

Automatically calls flight methods in FixedUpdate()

**Properties:**

virtual float UnderwaterDrag (drag for rigidbody to use when underwater)

virtual float AbovewaterDrag (drag for rigidbody to use when above water)

virtual float GearExtraDrag (drag that is added on when the landing gear is down)

abstract float WingArea (area of the wing, doesn't have to match the model's wing area. Will determine takeoff speed

virtual float LiftSlope (how quickly the lift coefficient rises with angle of attack)

virtual float MaxLiftCoefficient (maximum value the lift coefficient can be)

virtual float CriticalAOA (angle of attack at which the wings stall)

virtual int ZeroLiftAOA (angle of attack at which the wings produce zero lift, should be a negative value for a cambered wing)

virtual float vertStabilizerFactor (how much the airplane's tail turns the nose into the wind)

virtual int maxYawFromRudder (maximum angle of the rudder)

**Methods:**

virtual float GetLiftCoefficient() (returns a lift coefficient to use in the lift equation when calculating lift)

### ShipVehicle

