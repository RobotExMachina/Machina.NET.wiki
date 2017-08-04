## `Action`

Actions represent high-level abstract operations such as movements, rotations,  transformations or joint manipulations, both in absolute and relative terms.  They are independent from the device's properties, and their translation into  actual robotic instructions depends on the robot's properties and state.
```csharp
public class Machina.Action

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | id |  | 
| `ActionType` | type |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | currentId |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `ActionAttach` | Attach(`Tool` tool) |  | 
| `ActionComment` | Comment(`String` comment) |  | 
| `ActionCoordinates` | Coordinates(`ReferenceCS` referenceCS) |  | 
| `ActionJoints` | Joints(`Joints` jointsInc) |  | 
| `ActionJoints` | JointsTo(`Joints` joints) |  | 
| `ActionMessage` | Message(`String` msg) |  | 
| `ActionMotion` | Motion(`MotionType` motionType) |  | 
| `ActionTranslation` | Move(`Vector` pos) |  | 
| `ActionTranslation` | MoveTo(`Vector` pos) |  | 
| `ActionPushPop` | PopSettings() |  | 
| `ActionPushPop` | PushSettings() |  | 
| `ActionRotation` | Rotate(`Rotation` rot) |  | 
| `ActionRotation` | RotateTo(`Rotation` rot) |  | 
| `ActionSpeed` | Speed(`Int32` speedInc) |  | 
| `ActionSpeed` | SpeedTo(`Int32` speed) |  | 
| `ActionTransformation` | Transform(`Vector` pos, `Rotation` rot, `Boolean` translationFirst) |  | 
| `ActionTransformation` | TransformTo(`Vector` pos, `Rotation` rot) |  | 
| `ActionWait` | Wait(`Int64` millis) |  | 
| `ActionZone` | Zone(`Int32` zoneInc) |  | 
| `ActionZone` | ZoneTo(`Int32` zone) |  | 


## `ActionAttach`

Attaches a Tool to the robot flange.  If the robot already had a tool, this will be substituted.
```csharp
public class Machina.ActionAttach
    : Action

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Tool` | tool |  | 
| `Boolean` | translationFirst |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `ActionComment`

Adds a line comment to the compiled code
```csharp
public class Machina.ActionComment
    : Action

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | comment |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `ActionCoordinates`

An Action to change current Reference Coordinate System.
```csharp
public class Machina.ActionCoordinates
    : Action

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `ReferenceCS` | referenceCS |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `ActionDetach`

Detaches any tool currently attached to the robot.
```csharp
public class Machina.ActionDetach
    : Action

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `ActionJoints`

An Action representing the raw angular values of the device's joint rotations.
```csharp
public class Machina.ActionJoints
    : Action

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Joints` | joints |  | 
| `Boolean` | relative |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `ActionMessage`

An Action representing a string message sent to the device to be displayed.
```csharp
public class Machina.ActionMessage
    : Action

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | message |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `ActionMotion`

An Action to change current MotionType.
```csharp
public class Machina.ActionMotion
    : Action

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `MotionType` | motionType |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `ActionPushPop`

An Action to Push or Pop current device settings (such as speed, zone, etc.)
```csharp
public class Machina.ActionPushPop
    : Action

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | push |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `ActionRotation`

An Action representing a Rotation transformation in Quaternion represnetation.
```csharp
public class Machina.ActionRotation
    : Action

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | relative |  | 
| `Rotation` | rotation |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `ActionSpeed`

An Action to change the current speed setting.
```csharp
public class Machina.ActionSpeed
    : Action

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | relative |  | 
| `Int32` | speed |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `ActionTransformation`

An Action representing a combined Translation and Rotation Transformation.
```csharp
public class Machina.ActionTransformation
    : Action

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | relative |  | 
| `Rotation` | rotation |  | 
| `Vector` | translation |  | 
| `Boolean` | translationFirst |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `ActionTranslation`

An action representing a Translation transform in along a guiding vector.
```csharp
public class Machina.ActionTranslation
    : Action

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | relative |  | 
| `Vector` | translation |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `ActionType`

Defines an Action Type, like Translation, Rotation, Wait...  Useful to flag base Actions into children classes.
```csharp
public enum Machina.ActionType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Undefined |  | 
| `1` | Translation |  | 
| `2` | Rotation |  | 
| `3` | Transformation |  | 
| `4` | Joints |  | 
| `5` | Message |  | 
| `6` | Wait |  | 
| `7` | Speed |  | 
| `8` | Zone |  | 
| `9` | Motion |  | 
| `10` | Coordinates |  | 
| `11` | PushPop |  | 
| `12` | Comment |  | 
| `13` | Attach |  | 
| `14` | Detach |  | 


## `ActionWait`

An Action represening the device staying idle for a period of time.
```csharp
public class Machina.ActionWait
    : Action

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int64` | millis |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `ActionZone`

An Action to change current zone setting.
```csharp
public class Machina.ActionZone
    : Action

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | relative |  | 
| `Int32` | zone |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `AxisAngle`

A class representing a spatial rotation as an Axis-Angle:  an unit axis vector and the rotation angle.
```csharp
public class Machina.AxisAngle
    : Geometry

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Angle | Rotation angle in degrees. | 
| `Vector` | Axis | The rotation axis. | 
| `Double` | X | X coordinate of the rotation vector. | 
| `Double` | Y | Y coordinate of the rotation vector. | 
| `Double` | Z | Z coordinate of the rotation vector. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | AxisLength() | Returns the length of the rotation axis. | 
| `void` | Flip() | Flip this AxisAngle to represent the same rotation with inverted vector and opposite angle. | 
| `Boolean` | IsEquivalent(`AxisAngle` other) | Is this rotation equivalent to a given one?  Equivalence is defined as rotations around vectors sharing the same axis (including opposite directions)  and an angle with the same modulated equivalence. This in turn means the same spatial orientation after transformation.  For example, the following rotations are equivalent:  [0, 0, 1, 315]  [0, 0, 1, 675] (one additional turn, same angle)  [0, 0, 1, -45] (negative rotation, same angle)  [0, 0, -1, 45] (flipped axis, same angle)  [0, 0, 10, 315] (same axis and angle, longer vector. note non-unit vectors are not allowed in this AA representation)    Also, these are equivalent:  [0, 0, 0, 0]  [0, 0, 1, 720] | 
| `Boolean` | IsSimilar(`AxisAngle` other) | Test if this AxisAngle is approximately equal to another. | 
| `Boolean` | IsZero() | Returns true if this AxisAngle represents no rotation: zero rotation axis or zero (modulated) angle. | 
| `void` | Modulate() | Transforms this AxisAngle into a rotation around the same axis, but with an equivalent rotation angle  in the [0, 360]. Note the axis vector will be flipped if the original angle was negative. | 
| `Boolean` | Normalize() | Make the Axis a vector unit. | 
| `Quaternion` | ToQuaternion() | Returns a unit Quaternion representing this AxisAngle rotation. | 
| `RotationMatrix` | ToRotationMatrix() | Returns a Rotation Matrix representation of this Axis Angle.  Please note that rotation matrices represent rotations in orthonormalized coordinates,  so that additional Axis Angle information such as overturns (angles outside [0, 180])  will get lost, and rotation axis might be flipped.  If this Axis Angle represents no effective rotation, the identity matrix will be returned. | 
| `RotationVector` | ToRotationVector() | Returns a RotationVector representing this AxisAngle rotation. | 
| `RotationVector` | ToRotationVector(`Boolean` radians) | Returns a RotationVector representing this AxisAngle rotation. | 
| `String` | ToString() |  | 
| `YawPitchRoll` | ToYawPitchRoll() | Returns a YawPitchRoll representation of this rotation. | 


## `ControlMode`

Represents the type of control that will be performed over the real/virtual robot.
```csharp
public enum Machina.ControlMode
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Offline | Not connected to any controller. Useful for robot code generation and export. | 
| `1` | Execute | Online connection to a controller, the library will upload complete programs  and run them. Provides robust and fluid movement, useful on real-time  interactivity where response time is not a priority. | 
| `2` | Stream | Online connection to a controller, the library will stream individual targets  at run time as they get priority. Provides the closest approximation to real-time  interaction, useful on situations where low latency is required. | 


## `Geometry`

Base abstract class that all Geometry objects inherit from.
```csharp
public abstract class Machina.Geometry

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | EPSILON | Precision for floating-point comparisons. | 
| `Int32` | EPSILON_DECIMALS | Amount of digits for floating-point comparisons precision. | 
| `Double` | EPSILON2 | A more permissive precision factor. | 
| `Double` | EPSILON3 | A more restrictive precision factor. | 
| `Random` | rnd |  | 
| `Int32` | STRING_ROUND_DECIMALS_DEGS |  | 
| `Int32` | STRING_ROUND_DECIMALS_MM | Amount of decimals for rounding on ToString() operations. | 
| `Int32` | STRING_ROUND_DECIMALS_RADS |  | 
| `Double` | TAU |  | 
| `Double` | TO_DEGS |  | 
| `Double` | TO_RADS |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Length(`Double` x, `Double` y) |  | 
| `Double` | Length(`Double` x, `Double` y, `Double` z) |  | 
| `Double` | Length(`Double` w, `Double` x, `Double` y, `Double` z) |  | 
| `Double` | Lerp(`Double` start, `Double` end, `Double` norm) |  | 
| `Double` | Map(`Double` value, `Double` sourceStart, `Double` sourceEnd, `Double` targetStart, `Double` targetEnd) |  | 
| `void` | Normalize(`Double` x, `Double` y, `Double` z, `Double&` newX, `Double&` newY, `Double&` newZ) |  | 
| `Double` | Normalize(`Double` value, `Double` start, `Double` end) |  | 
| `Double` | Random(`Double` min, `Double` max) |  | 
| `Double` | Random() |  | 
| `Double` | Random(`Double` max) |  | 
| `Int32` | RandomInt(`Int32` min, `Int32` max) |  | 
| `Double` | SqLength(`Double` x, `Double` y) |  | 
| `Double` | SqLength(`Double` x, `Double` y, `Double` z) |  | 
| `Double` | SqLength(`Double` w, `Double` x, `Double` y, `Double` z) |  | 


## `Joints`

Represents the 6 angular rotations of the axes in a 6-axis manipulator, in degrees.
```csharp
public class Machina.Joints
    : Geometry

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | J1 |  | 
| `Double` | J2 |  | 
| `Double` | J3 |  | 
| `Double` | J4 |  | 
| `Double` | J5 |  | 
| `Double` | J6 |  | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Item |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`Joints` j) |  | 
| `Double` | Norm() | Returns the norm (euclidean length) of this joints as a vector. | 
| `Double` | NormSq() | Returns the square norm of this joints as a vector. | 
| `void` | Scale(`Double` s) |  | 
| `void` | Set(`Joints` j) |  | 
| `String` | ToString() |  | 


## `MotionType`

Defines which type of motion to use for translation actions.;
```csharp
public enum Machina.MotionType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Undefined |  | 
| `1` | Linear |  | 
| `2` | Joint |  | 


## `Orientation`

Defines an Orientation in three-dimensional space represented by a triplet of orthogonal XYZ unit vectors  following right-hand rule orientations. Useful for spatial and rotational orientation operations.
```csharp
public class Machina.Orientation
    : Geometry

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Quaternion` | Q |  | 
| `RotationMatrix` | RM |  | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Vector` | XAxis | The main X direction of this Orientation. | 
| `Vector` | YAxis | The main Y direction of this Orientation. | 
| `Vector` | ZAxis | The main Z direction of this Orientation. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `Point`

Represents a three dimensional point.  This is just a cosmetic alias for Vectors in the Public API... Users may have a better  time at first understanding position as Points and direction as Vectors...?
```csharp
public class Machina.Point
    : Geometry

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | X | X property of the Point. | 
| `Double` | Y | Y property of the Point. | 
| `Double` | Z | Z property of the Point. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `Quaternion`

A class to represent a spatial rotation as a Quaternion.
```csharp
public class Machina.Quaternion
    : Geometry

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | W | W property of the Quaternion (scalar) | 
| `Double` | X | X property of the Quaternion (i part) | 
| `Double` | Y | Y property of the Quaternion (j part) | 
| `Double` | Z | Z property of the Quaternion (k part) | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`Quaternion` q) | Add a Quaternion to this one. | 
| `void` | Conjugate() | Turns this Rotation into its conjugate. | 
| `void` | Divide(`Quaternion` q) | Divide this Quaternion by another one.  In reality, this quaternion is post-multiplied by the inverse of the provided one. | 
| `void` | Identity() | Turns into a positive identity Quaternion (1, 0, 0, 0). | 
| `void` | Identity(`Boolean` positive) | Turns into a positive identity Quaternion (1, 0, 0, 0). | 
| `void` | Invert() | Inverts this quaternion. | 
| `Boolean` | IsEquivalent(`Quaternion` other) | Is the rotation represented by this Quaternion equivalent to another?  Equivalence is defined as the rotation operation resulting in the same  orientation in three-dimensional space. | 
| `Boolean` | IsIdentity() | Is this an identity Quaternion?  The identity Quaternion (1, 0, 0, 0) or (-1, 0, 0, 0) produces no rotation. | 
| `Boolean` | IsSimilar(`Quaternion` other) | Test if this Quaternion approximately equals another. | 
| `Boolean` | IsUnit() | Is this a unit length quaternion? | 
| `Boolean` | IsZero() | Is this a zero length quaternion? | 
| `Double` | Length() | Returns the length (norm) of this Quaternion. | 
| `void` | Multiply(`Quaternion` q) | Post-Multiply this Quaternion by the specified one, a.k.a. this = this * q.  Conceptually, this means that a Rotation 'q' in Local (intrinsic) coordinates is applied  to this Rotation.  See https://en.wikipedia.org/wiki/Quaternion#Hamilton_product | 
| `Boolean` | Normalize() | Turns this Quaternion into a Versor (unit length quaternion).  If quaternion couldn't be normalized (zero-length), turns it into identity and return false. | 
| `Boolean` | NormalizeVector() | Normalizes the complex portion of this Quaternion (the rotation vector)  maintaining the scalar portion (the rotation angle) the same. This is useful when  coming from a rotation specified by non-unit vectors, to maintain angular spin.  If the scalar is outside the [-1, 1] range, the entire quaternion will be normalized instead. | 
| `void` | PreMultiply(`Quaternion` q) | Premultiplies this Quaternion by the specified one, a.k.a. this = q * this.  Conceptually, this means that a Rotation 'q' in Global (extrinsic) coordinates is applied  to this Rotation.  See https://en.wikipedia.org/wiki/Quaternion#Hamilton_product | 
| `void` | RotateGlobal(`Quaternion` rotation) | Rotate this Quaternion by specified Rotation around GLOBAL (extrinsic) reference system. | 
| `void` | RotateLocal(`Quaternion` rotation) | Rotate this Quaternion by specified Rotation around LOCAL (intrinsic) reference system. | 
| `void` | Scale(`Double` factor) | Multiply this Quaternion by a scalar. | 
| `void` | Set(`Double` w, `Double` x, `Double` y, `Double` z) | Sets the values of this Quaternion's components.  The result is Vector-Normalized. | 
| `void` | Set(`Quaternion` q) | Sets the values of this Quaternion's components.  The result is Vector-Normalized. | 
| `void` | Set(`Double` w, `Double` x, `Double` y, `Double` z, `Boolean` normalize) | Sets the values of this Quaternion's components.  The result is Vector-Normalized. | 
| `Double` | SqLength() | Returns the square length of this Quaternion. | 
| `void` | Subtract(`Quaternion` q) | Subtract a quaternion from this one. | 
| `Double` | Sum() | Return the simple sum of the scalar and vector components. | 
| `AxisAngle` | ToAxisAngle() | Returns the AxisAngle rotation represented by this Quaternion.  Note it will always return the unit vector corresponding to a positive rotation,  even if the quaternion was created from a negative one (flipped vector). | 
| `RotationMatrix` | ToRotationMatrix() | Returns a 3x3 Rotation Matrix representing this Quaternion's rotation. | 
| `RotationVector` | ToRotationVector() | Returns the Rotationvector rotation represented by this Quaternion.  Note it will always return the unit vector corresponding to a positive rotation,  even if the quaternion was created from a negative one (flipped vector). | 
| `String` | ToString() |  | 
| `String` | ToString(`Boolean` labels) |  | 
| `YawPitchRoll` | ToYawPitchRoll() | Returns the Euler Angle representation of this rotation in Tait-Bryan representation  (intrinsic ZY'X'' rotations, or Yaw-Pitch-Roll). | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Quaternion` | Addition(`Quaternion` q1, `Quaternion` q2) | Returns the addition of two quaternions. | 
| `Quaternion` | Conjugate(`Quaternion` q) | Turns this Rotation into its conjugate. | 
| `Quaternion` | Division(`Quaternion` q1, `Quaternion` q2) | Returns the division of q1 by q2.  Under the hood, q1 is post-multiplied by the inverse of q2. | 
| `Quaternion` | Inverse(`Quaternion` q) | Returns the inverse of given quaternion. | 
| `Quaternion` | Multiplication(`Quaternion` q1, `Quaternion` q2) | Returns the Hamilton product  of the first quaternion by the second.  Remember quaternion multiplication is non-commutative. | 
| `Quaternion` | Scale(`Quaternion` q, `Double` factor) | Multiply this Quaternion by a scalar. | 
| `Quaternion` | Subtraction(`Quaternion` q1, `Quaternion` q2) | Returns the subtraction of two quaternions. | 


## `ReferenceCS`

Defines which reference coordinate system to use for transform actions.
```csharp
public enum Machina.ReferenceCS
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | World |  | 
| `1` | Local |  | 


## `Robot`

The core Class in Machina. Represents a state and action-based virtual robot,  and exposes the public API for robot manipulation and control.
```csharp
public class Machina.Robot

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Name | A nickname for this Robot. | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `BufferEmptyHandler` | BufferEmpty |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | Attach(`Tool` tool) | Attach a Tool to the flange of this Robot.  From this moment, all Actions like Move or Rotate will refer  to the Tool Center Point (TCP). | 
| `Boolean` | Comment(`String` comment) | Display an internal comment in the compilation code.  Useful for internal annotations, reminders, etc. | 
| `Boolean` | Connect(`Int32` robotId) | Scans the network for robotic devices, real or virtual, and performs all necessary  operations to connect to it. This is necessary for 'online' modes such as 'execute' and 'stream.' | 
| `Boolean` | Connect() | Scans the network for robotic devices, real or virtual, and performs all necessary  operations to connect to it. This is necessary for 'online' modes such as 'execute' and 'stream.' | 
| `ReferenceCS` | Coordinates() | Gets current ReferenceCS setting. | 
| `void` | Coordinates(`ReferenceCS` refcs) | Gets current ReferenceCS setting. | 
| `void` | Coordinates(`String` type) | Gets current ReferenceCS setting. | 
| `void` | DebugBuffer() | Dumps a list of the remaining buffered actions. | 
| `void` | DebugDump() | Dumps a bunch of information to the console about the controller, the main task, etc. | 
| `void` | DebugRobotCursors() | Dumps the state of the internal RobotPointers | 
| `void` | DebugSettingsBuffer() | Dumps current Settings values | 
| `Boolean` | Detach() | Detach all Tools from the flange of this Robot.  From this moment, all Actions like Move or Rotate will refer  to the Flange Center Point (FCP). | 
| `Boolean` | Disconnect() | Performs all necessary instructions to disconnect from and dispose a robot device, real or virtual.  This is necessary before leaving current execution thread. | 
| `Boolean` | Do(`Action` action) | Applies an action to this robot. | 
| `void` | Execute() | In 'execute' mode, flushes all pending actions, creates a program,  uploads it to the controller and runs it. | 
| `List<String>` | Export() | Create a program with all the buffered actions and return it as a string List.  Note all buffered actions will be removed from the queue. | 
| `List<String>` | Export(`Boolean` inlineTargets) | Create a program with all the buffered actions and return it as a string List.  Note all buffered actions will be removed from the queue. | 
| `Boolean` | Export(`String` filepath) | Create a program with all the buffered actions and return it as a string List.  Note all buffered actions will be removed from the queue. | 
| `Boolean` | Export(`String` filepath, `Boolean` inlineTargets) | Create a program with all the buffered actions and return it as a string List.  Note all buffered actions will be removed from the queue. | 
| `Joints` | GetCurrentJoints() | Returns a Joint object representing the current angular rotations of the robot's 6 axes. | 
| `Orientation` | GetCurrentOrientation() | Returns a Rotation representation of the Robot's TCP orientation in quaternions. | 
| `Point` | GetCurrentPosition() | Returns a Point representation of the Robot's TCP position in mm and World coordinates. | 
| `String` | GetIP() | Returns a string representation of the IP of the currently connected robot device. | 
| `Joints` | GetJoints() | Returns a Joint object representing the rotations in the robot axes. | 
| `Orientation` | GetOrientation() | Return a Orientation object representing the current orientation of the Tool Center Point  (if there is a Tool attached) or the Flange Center Point (if there isn't). | 
| `Point` | GetPosition() | Returns a Point represnting the current location of the Tool Center Point  (if there is a Tool attached) or the Flange Center Point (if there isn't). | 
| `Rotation` | GetRotation() | Return a Rotation object representing the current rotation of the Tool Center Point  (if there is a Tool attached) or the Flange Center Point (if there isn't). | 
| `Tool` | GetTool() | Returns the Tool object currently attached to this Robot, null if none. | 
| `Boolean` | IsBrand(`String` brandName) |  | 
| `Boolean` | Joints(`Joints` incJoints) | Issue a request to increment the angular values of the robot joint rotations.  Values expressed in degrees. | 
| `Boolean` | Joints(`Double` incJ1, `Double` incJ2, `Double` incJ3, `Double` incJ4, `Double` incJ5, `Double` incJ6) | Issue a request to increment the angular values of the robot joint rotations.  Values expressed in degrees. | 
| `Boolean` | JointsTo(`Joints` joints) | Issue a request to set the angular values of the robot joint rotations.  Values expressed in degrees. | 
| `Boolean` | JointsTo(`Double` j1, `Double` j2, `Double` j3, `Double` j4, `Double` j5, `Double` j6) | Issue a request to set the angular values of the robot joint rotations.  Values expressed in degrees. | 
| `Boolean` | LoadProgram(`String` filepath) | Loads a program to the robot from a local file. | 
| `Boolean` | LoadProgram(`List<String>` code) | Loads a program to the robot from a local file. | 
| `Boolean` | Message(`String` message) | Send a string message to the device, to be displayed based on device's capacities. | 
| `Boolean` | Mode(`ControlMode` mode) | Sets the control mode the robot will operate under. | 
| `Boolean` | Mode(`String` mode) | Sets the control mode the robot will operate under. | 
| `MotionType` | Motion() | Gets the current MotionType setting. | 
| `void` | Motion(`MotionType` type) | Gets the current MotionType setting. | 
| `void` | Motion(`String` type) | Gets the current MotionType setting. | 
| `Boolean` | Move(`Vector` direction) | Issue a relative movement action request on current coordinate system. | 
| `Boolean` | Move(`Double` incX, `Double` incY, `Double` incZ = 0) | Issue a relative movement action request on current coordinate system. | 
| `Boolean` | MoveTo(`Point` position) | Issue an absolute movement action request. | 
| `Boolean` | MoveTo(`Double` x, `Double` y, `Double` z) | Issue an absolute movement action request. | 
| `void` | OnBufferEmpty(`EventArgs` e) |  | 
| `void` | PopSettings() | Reverts the state settings (speed, zone, motion type...) to the previously buffered  state by PushSettings(). | 
| `void` | PushSettings() | Buffers current state settings (speed, zone, motion type...), and opens up for  temporary settings changes to be reverted by PopSettings(). | 
| `Boolean` | Rotate(`Rotation` rotation) | Issue a RELATIVE rotation action request according to the current reference system. | 
| `Boolean` | Rotate(`Vector` vector, `Double` angDegs) | Issue a RELATIVE rotation action request according to the current reference system. | 
| `Boolean` | Rotate(`Double` rotVecX, `Double` rotVecY, `Double` rotVecZ, `Double` angDegs) | Issue a RELATIVE rotation action request according to the current reference system. | 
| `Boolean` | RotateTo(`Rotation` rotation) | Issue an ABSOLUTE reorientation request according to the current reference system. | 
| `Boolean` | RotateTo(`Orientation` cs) | Issue an ABSOLUTE reorientation request according to the current reference system. | 
| `Boolean` | RotateTo(`Vector` vecX, `Vector` vecY) | Issue an ABSOLUTE reorientation request according to the current reference system. | 
| `Boolean` | RotateTo(`Double` x0, `Double` x1, `Double` x2, `Double` y0, `Double` y1, `Double` y2) | Issue an ABSOLUTE reorientation request according to the current reference system. | 
| `Boolean` | RunMode(`RunMode` mode) | Sets the cycle the robot will run program in (Once or Loop). | 
| `Boolean` | RunMode(`String` mode) | Sets the cycle the robot will run program in (Once or Loop). | 
| `Int32` | Speed() | Gets the current speed setting. | 
| `void` | Speed(`Int32` speedInc) | Gets the current speed setting. | 
| `void` | SpeedTo(`Int32` speed) | Sets the default velocity new actions will be run at. | 
| `Boolean` | Start() | Starts execution of the current module/s in the controller.  @TODO: The behavior of this method will change depending based on Off/Online mode | 
| `Boolean` | Stop() | Immediately stops execution of the current program/s in the connected robot. | 
| `String` | ToString() |  | 
| `Boolean` | Transform(`Vector` direction, `Rotation` rotation) | Issue a compound RELATIVE local Translation + Rotation request  according to the current reference system.  Note that, if using local coordinates, order of actions will matter.  // TODO: wouldn't they matter too if the are in global coordinates? | 
| `Boolean` | Transform(`Rotation` rotation, `Vector` direction) | Issue a compound RELATIVE local Translation + Rotation request  according to the current reference system.  Note that, if using local coordinates, order of actions will matter.  // TODO: wouldn't they matter too if the are in global coordinates? | 
| `Boolean` | TransformTo(`Point` position, `Orientation` orientation) | Issue a compound ABSOLUTE global Translation + Rotation request  according to the current reference system. | 
| `Boolean` | TransformTo(`Orientation` orientation, `Point` position) | Issue a compound ABSOLUTE global Translation + Rotation request  according to the current reference system. | 
| `Boolean` | Wait(`Int64` timeMillis) | Issue a request to wait idle before moving to next action. | 
| `Int32` | Zone() | Gets the current zone setting. | 
| `void` | Zone(`Int32` zoneInc) | Gets the current zone setting. | 
| `void` | ZoneTo(`Int32` zone) | Sets the default zone value new actions will be given. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Int32` | Build | Build number. | 
| `String` | Version | Version number. | 


## `RobotType`

```csharp
public enum Machina.RobotType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Undefined |  | 
| `1` | ABB |  | 
| `2` | UR |  | 
| `3` | KUKA |  | 


## `Rotation`

Represents a rotation in three-dimensional space.  This rotation is usually defined by its rotation axis and angles, although other  definition inputs are possible, such as Quaternions, Rotation Matrices or  Euler Angles (Yaw-Pitch-Roll).
```csharp
public class Machina.Rotation
    : Geometry

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `AxisAngle` | AA | Internal AxisAngle representation of this rotation. Used as high-level representation. | 
| `Quaternion` | Q | Internal Quaternion representation of this rotation. Used for computations. | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Angle | The rotation angle in degrees. | 
| `Vector` | Axis | The axis vector around which this rotation revolves. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `RotationVector` | GetRotationVector() | Return a RotationVector representation of this Rotation. | 
| `RotationVector` | GetRotationVector(`Boolean` radians) | Return a RotationVector representation of this Rotation. | 
| `void` | Invert() | Invert this rotation to negative angle around the same axis. | 
| `void` | RotateGlobal(`Rotation` r) | Rotate this rotation using Global (extrinsic) coordinate system.  Internally, this rotation is pre-multiplied by the given one. | 
| `void` | RotateLocal(`Rotation` r) | Rotate this rotation using Local (intrinsic) coordinate system.  Internally, this rotation is post-multiplied by the given one. | 
| `String` | ToString() |  | 
| `void` | UpdateAxisAngle() |  | 
| `void` | UpdateQuaternion() | Update the Quaternion from the AxisAngle value. | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Rotation` | FlippedAroundX | A Rotation of 180 degs around the X axis. | 
| `Rotation` | FlippedAroundY | A Rotation of 180 degs around the Y axis.  This is the most common orientation of the coordiante system of the flange of a robot in 'home' position. | 
| `Rotation` | FlippedAroundZ | A Rotation of 180 degs around the Z axis. | 
| `Rotation` | GlobalXYZ | An empty Rotation representing the orientation of the global XYZ coordinate system. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Rotation` | Combine(`Rotation` r1, `Rotation` r2) | Combine the effect of two Rotations.  Please note that rotations will be applied in the order specified by the arguments  in intrinsic coordinates, i.e. r1, then r2 over the new LOCAL transformed coordinate system.  This means that, if you want to rotate a Rotation A with another Rotation B in GLOBAL coordinates,  you will need to pre-multiply the rotations as in: Combine(B, A). | 
| `Rotation` | FromQuaternion(`Double` w, `Double` x, `Double` y, `Double` z) | Create a Rotation from its Quaternion values.  This is a static method because it | 
| `Rotation` | Inverse(`Rotation` r) | Return a rotation around the same axis but negative angle. | 


## `RotationMatrix`

A class representing a 3x3 rotation matrix
```csharp
public class Machina.RotationMatrix
    : Geometry

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | m00 | Alias | 
| `Double` | m01 | Alias | 
| `Double` | m02 | Alias | 
| `Double` | m10 | Alias | 
| `Double` | m11 | Alias | 
| `Double` | m12 | Alias | 
| `Double` | m20 | Alias | 
| `Double` | m21 | Alias | 
| `Double` | m22 | Alias | 
| `Double[]` | R | Elements of the rotation matrix, ordered in row to column way,  i.e. r[2] is r13 (row 1 col 3), r[6] is r31, etc. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Determinant() | Returns the determinant of this Matrix. | 
| `void` | Identity() | Turn this into an indentity matrix, representing no transformation. | 
| `void` | Initialize(`Double` r00, `Double` r01, `Double` r02, `Double` r10, `Double` r11, `Double` r12, `Double` r20, `Double` r21, `Double` r22, `Boolean` orthonogonalize) | An internal initializator to start this matrix from its components.  The method allows for optional re-orthogonalization of this Matrix. | 
| `Boolean` | Invert() | Inverts this Matrix.  Returns false if the Matrix could not be inverted (singular matrix). | 
| `Boolean` | IsIdentity() | Is this an identity matrix? | 
| `Boolean` | IsOrthogonal() | Is this | 
| `Boolean` | IsSimilar(`RotationMatrix` other) | Test if this RotationMatrix is approximately equal to another. | 
| `Boolean` | Orthogonalize() | Force the orthogonalization of this matrix. | 
| `AxisAngle` | ToAxisAngle() | Returns an Axis Angle representation of this Rotation Matrix.  Note that the returned Axis Angle will always represent a positive rotation between [0, 180] | 
| `Quaternion` | ToQuaternion() | Returns a Quaternion representing the same rotation as this Matrix. | 
| `RotationVector` | ToRotationVector() | Returns a Rotation Vector representation of this Matrix. | 
| `String` | ToString() |  | 
| `YawPitchRoll` | ToYawPitchRoll() | Return the YawPitchRoll representation of this matrix.s | 
| `void` | Transpose() | Transposes this Matrix. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `RotationMatrix` | Multiply(`RotationMatrix` m1, `RotationMatrix` m2) | Multiplies two rotation matrices. | 


## `RotationVector`

A class to represent a spatial rotation as a Rotation Vector: an unit rotation  axis multiplied by the rotation angle.
```csharp
public class Machina.RotationVector
    : Geometry

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | X | X coordinate of the Rotation Vector | 
| `Double` | Y | Y coordinate of the Rotation Vector | 
| `Double` | Z | Z coordinate of the Rotation Vector | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | GetAngle() | Returns the rotation angle of this rotation (the length of the vector).  Note the rotation angle will always be positive. | 
| `Vector` | GetVector() | Returns the unit vector representing the axis of this rotation. | 
| `Boolean` | IsEquivalent(`RotationVector` rv) | Is this rotation equivalent to a given one?  Equivalence is defined as rotations around vectors sharing the same axis (including opposite directions)  and an angle with the same modulated equivalence. This in turn means the same spatial orientation after transformation.  See | 
| `Boolean` | IsSimilar(`RotationVector` other) | Test if this RotationVector is approximately equal to another. | 
| `Boolean` | IsZero() |  | 
| `Double` | Length() | Returns the length of this vector. | 
| `Double` | SqLength() | Returns the squared length of this vector. | 
| `AxisAngle` | ToAxisAngle() | Returns an Axis-Angle representation of this rotation. | 
| `Quaternion` | ToQuaternion() | Returns a Quaternion representation of this rotation. | 
| `RotationMatrix` | ToRotationMatrix() | Returns a Rotation Matrix representation of this rotation. | 
| `String` | ToString() |  | 
| `YawPitchRoll` | ToYawPitchRoll() | Return a YawPitchRoll representation of this rotation. | 


## `RunMode`

Defines the different modes a program can be ran.
```csharp
public enum Machina.RunMode
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | None |  | 
| `1` | Once |  | 
| `2` | Loop |  | 


## `Tool`

Represents a tool object that can be attached to the end effector of the robot.  This class is public and will be used directly by the user, so careful design of the API  vs. internal methods will be relevant.
```csharp
public class Machina.Tool

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | translationFirst |  | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Vector` | centerOfGravity |  | 
| `String` | name |  | 
| `Orientation` | TCPOrientation |  | 
| `Point` | TCPPosition |  | 
| `Double` | weight |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() |  | 


## `Util`

Utility static methods
```csharp
public class Machina.Util

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Remap(`Double` val, `Double` min, `Double` max, `Double` newMin, `Double` newMax) | Remaps a value from source to target numerical domains. | 


## `Vector`

Represents a three dimensional vector.
```csharp
public class Machina.Vector
    : Geometry

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | X | X property of the Vector. | 
| `Double` | Y | Y property of the Vector. | 
| `Double` | Z | Z property of the Vector. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Add(`Double` incX, `Double` incY, `Double` incZ) | Add specified values to this Vector. | 
| `void` | Add(`Vector` p) | Add specified values to this Vector. | 
| `Boolean` | Equals(`Object` obj) | Equality checks. | 
| `Boolean` | Equals(`Vector` other) | Equality checks. | 
| `void` | Flip() | An alias for Invert(). | 
| `void` | Invert() | Reverses the direction of this Vector. | 
| `Boolean` | IsSimilar(`Vector` other) | Test if this Vector is approximately equal to another. | 
| `Boolean` | IsUnit() | Is this a unit Vector? | 
| `Boolean` | IsZero() |  | 
| `Double` | Length() | Returns the length of this Vector. | 
| `Boolean` | Normalize() | Unitizes this Vector. Will return false if Vector is not unitizable  (zero length Vector). | 
| `void` | Reverse() | An alias for Invert(). | 
| `Boolean` | Rotate(`Quaternion` q) | Rotates this Vector by speficied Quaterion. | 
| `Boolean` | Rotate(`Rotation` r) | Rotates this Vector by speficied Quaterion. | 
| `Boolean` | Rotate(`AxisAngle` aa) | Rotates this Vector by speficied Quaterion. | 
| `Boolean` | Rotate(`Vector` vec, `Double` angDegs) | Rotates this Vector by speficied Quaterion. | 
| `Boolean` | Rotate(`Double` vecX, `Double` vecY, `Double` vecZ, `Double` angDegs) | Rotates this Vector by speficied Quaterion. | 
| `void` | Scale(`Double` factor) | Multiplies this Vector by a scalar. | 
| `void` | Set(`Double` newX, `Double` newY, `Double` newz) | Shallow-copies the values of specified Vector. | 
| `void` | Set(`Vector` p) | Shallow-copies the values of specified Vector. | 
| `Double` | SqLength() | Returns the squared length of this Vector. | 
| `String` | ToString() |  | 
| `String` | ToString(`Boolean` labels) |  | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Vector` | XAxis | Unit X Vector. | 
| `Vector` | YAxis | Unit Y Vector. | 
| `Vector` | ZAxis | Unit Z Vector. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | AngleBetween(`Vector` p1, `Vector` p2) | Returns the angle between two vectors in radians. | 
| `Boolean` | AreOpposite(`Vector` vec1, `Vector` vec2) | Are these vectors parallel but in opposite directions? They can have different magnitudes. | 
| `Boolean` | AreOrthogonal(`Vector` vec1, `Vector` vec2) | Are specified vectors orthogonal? | 
| `Boolean` | AreParallel(`Vector` vec1, `Vector` vec2) | Are specified vectors parallel? This includes vectors with opposite directions,  even with different magnitudes. | 
| `Int32` | CompareDirections(`Vector` vec1, `Vector` vec2) | Compares the directions of two vectors, regardless of their magnitude. | 
| `Vector` | CrossProduct(`Vector` p1, `Vector` p2) | Returns the Cross Product  of specified Vectors (Points). | 
| `Double` | Distance(`Vector` p1, `Vector` p2) | Returns the distance between two Points. | 
| `Double` | DotProduct(`Vector` p1, `Vector` p2) | Returns the Dot product  of specified Points (Vectors). | 
| `Vector` | RandomFromDoubles(`Double` min, `Double` max) | Returns a random Vector with coordinates between specified double ranges.  Useful for testing and debugging. | 
| `Vector` | RandomFromInts(`Int32` min, `Int32` max) |  | 
| `Vector` | Rotation(`Vector` p, `Rotation` r) | Returns a new Vector as the rotation of Vector 'p' by Rotation 'r' | 
| `List<Vector>` | SimplifyDouglasPeucker(`List<Vector>` points, `Double` sqTolerance) | The Ramer-Douglas-Peucker algorithm. | 
| `List<Vector>` | SimplifyPointList(`List<Vector>` points, `Double` tolerance, `Boolean` highQuality) | Simplifies the path using a combination of radial distance and  Ramer–Douglas–Peucker algorithm. | 
| `List<Vector>` | SimplifyRadialDistance(`List<Vector>` points, `Double` sqTolerance) | Simple distance-based simplification. Consecutive points under  threshold distance are removed. | 
| `Double` | SqDistance(`Vector` p1, `Vector` p2) | Returns the squarde distance between two Points. | 
| `Double` | SqSegmentDistance(`Vector` p, `Vector` p1, `Vector` p2) | Returns the squared distance from 'p' to the segment 'p1-p2'. | 


## `YawPitchRoll`

A class representing a Yaw-Pitch-Roll rotation, e.g. Euler Angles over intrinsic  ZY'X'' axes (Tait-Bryan angles). See
```csharp
public class Machina.YawPitchRoll
    : Geometry

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Double` | Attitude | Alias for rotation around Y axis. | 
| `Double` | Bank | Alias for rotation around X axis. | 
| `Double` | Heading | Alias for rotation around Z axis. | 
| `Double` | Pitch | Alias for rotation around Y axis. | 
| `Double` | Roll | Alias for rotation around X axis. | 
| `Double` | XAngle | Rotation around the X axis in degrees. | 
| `Double` | YAngle | Rotation around the Y axis in degrees. | 
| `Double` | Yaw | Alias for rotation around Z axis. | 
| `Double` | ZAngle | Rotation around the Z axis in degrees. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | IsEquivalent(`YawPitchRoll` other) | Is this rotation equivalent to another? I.e. is the resulting orientation the same? | 
| `Boolean` | IsSimilar(`YawPitchRoll` other) | Test if this YawPitchRoll is approximately equal to another. | 
| `AxisAngle` | ToAxisAngle() | Returns the Axis-Angle representation of this rotation. | 
| `Quaternion` | ToQuaternion() | Returns the Quaternion representation of this rotation. | 
| `RotationMatrix` | ToRotationMatrix() | Returns the Rotation Matrix representation os this rotation. | 
| `RotationVector` | ToRotationVector() | Returns a Rotation Vector representation of this rotation. | 
| `String` | ToString() |  | 


