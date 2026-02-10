# How to use aircraftlib

To make a vehicle with aircraftlib, you first need to know [how to use vehicle framework.](https://github.com/NeisesMike/VehicleFramework/wiki/Vehicle-Developer-Manual)

## Vehicle Types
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
Inherits from Submarine (from vf)

Automatically floats on the water with realistic wave height

**Properties:**

abstract List<GameObject> BuoyancyPoints (should be a list of empty gameobjects at four corners of the prefab, at the height the waterline should be)

abstract float BuoyancyDepthToFullSubmerge (how far down a buoyancy point needs to be for the boat to be fully submerged)

abstract float BuoyancyMult (how strong the buoyancy force of the boat is)

virtual float WaterForwardDrag (water drag in the horizontal movement plane)

virtual float WaterVerticalDrag (water drag vertically, ensures boat doesn't rocket upwards underwater)

## Engines
With just the vehicle types above, you do not get the rotation crosshair or throttle controlled engines. Those are implimented in special engine classes inheriting from ModVehicleEngine (from vf), which you can inherit your own engine classes from. 

### ThrottledEngine
Inherits from ModVehicleEngine

W and S keys control engine power instead of just full forwards/backwards

**Properties**

abstract float MaxForwardThrust (max thrust forwards)

abstract float MaxReverseThrust (max thrust backwards)

abstract bool HasReverse (can it go backwards?)

virtual bool CanStrafe (can it go sideways while looking stright?)

virtual bool CanStrafeOnLand (even if it can strafe, can it strafe above water?)

virtual float StrafeThrust (thrust sideways)

abstract Transform ThrustPosition (should be an empty gameobject at the position where the thrust force is, will apply torque depending on location)

virtual bool AnyThrustPosition (if true, it will prevent torque from being applied regardless of the position of the thrust force)

abstract bool PitchBack (if true, an extra unrealistic backwards torque will be applied when moving forwards, inverted when backwards)

virtual float PitchBackMult (how much the above effect happens)

virtual float BasePowerConsumptionPerSecond (how much power is used with no upgrades)

virtual float UnderWaterThrustMult (thrust is multiplied by this value when underwater, useful for when you want more thrust when underwater)

virtual int ThrottleChangeStep (how much the throttle changes when the W or S key is pressed)

virtual int throttleDeadzone (percentage the throttle must be within for it to snap to 0)

### BoatEngine
Inherits from ThrottledEngine

Rotates using cyclops style rotation and not the mouse

**Properties:**

abstract float MaxTurnForce (max torque to turn sideways)

abstract float TurnTiltForce (torque to tilt the vehicle when turning)

abstract int SpeedAtMaxTilt (the speed above which the tilt torque is at maximum)

abstract int SpeedAtMaxYaw (the speed above which the turning torque is at maximum)

abstract bool TurnDependsOnSpeed (if false, the yaw torque will be the same no matter the speed)

### RCPlaneEngine
Inherits from ThrottledEngine

Pitch and roll controlled by rotation crosshair ui

**Properties:**

virtual bool HasThrustVectoring (can it rotate with no airspeed?)

virtual float rollSensitivity

virtual float pitchSensitivity

virtual float yawSensitivity

virtual float speedDiv (when determining torque multiplier for speed, velocity is divided by this value. When velocity = this, the torque will be equal to the sensitivity at max crosshair displacement)