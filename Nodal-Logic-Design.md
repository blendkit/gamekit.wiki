# Nodal Logic design.

<!-- No auto-Table of Contents support! -->


# Introduction

Logic nodes are made up of input sockets, a node, and output sockets.
Each node receives data through it's inputs, does predefined operations, then passes any processed data to it's outputs.
Node trees may be as simple as a single node operating on it's default input values, or a complex graph in order to achieve program like operations.



----
## Sockets

Sockets form the link between nodes. They open a channel where a predefined data type may pass between nodes.
In OgreKit sockets are in template form, meaning any C/C++ data type can be passed between connected sockets.

For example, some common types that may be used are:
 - bool
 - int
 - float
 - Vector3
 - Quaternion,
 - Matrix4
 - GameObject
 - GameObject Property

OgreKit limits connecting sockets to the same data type at each start and end point.

For example:
 - float connects to float
 - GameObject connects to GameObject



----
## Nodes

A node uses it's input values as parameters to it's function. Then returns the result to its outputs.


Nodes should consist of low level operations:

 - Converting from a Quaternion to an Euler.
 - Extracting individual components to math structures (vector3.x).
 - Joining individual components to math structures (x,y,z to vector3).
 - Extracting position/rotation/velocity from a game object.
 - Extracting game object properties.


Nodes should also consist of higher level operations:
 - Camera tracking
 - State machine access
 - Rotating, translating, applying linear/angular velocity.
 - Tree grouping
 - Ray casting
 - Collision detection
 - Create and destroy objects
 - Sound playback
 - Skeletal animation



----
# Current Status

Logic trees are only supported in C++ created applications.

## Planed Support

The NodeEditor will be used to create nodal logic assets.

The C++ API is planed be bound to Lua and accessible scripts.


## Current nodes

<table>
  <tr><td>**Name**</td><td>**Gamekit Class**</td></tr>
  <tr><td>KeyNode</td><td>gkButtonNode</td></tr>
  <tr><td>MouseButtonNode</td><td>gkButtonNode</td></tr>
  <tr><td>CameraNode</td><td>gkCameraNode</td></tr>
  <tr><td>CharacterNode</td><td>gkCharacterNode</td></tr>
  <tr><td>CollisionNode</td><td>gkCollisionNode</td></tr>
  <tr><td>CursorNode</td><td>gkCursorNode</td></tr>
  <tr><td>ExitNode</td><td>gkExitNode</td></tr>
  <tr><td>FunctionNode</td><td>gkFunctionNode</td></tr>
  <tr><td>GrabNode</td><td>gkGrabNode</td></tr>
  <tr><td>GroupNode</td><td>gkGroupNode</td></tr>
  <tr><td>IfNode</td><td>gkIfNode</td></tr>
  <tr><td>MathNode</td><td>gkMathNode</td></tr>
  <tr><td>MotionNode</td><td>gkMotionNode</td></tr>
  <tr><td>MouseMotionNode</td><td>gkMouseNode</td></tr>
  <tr><td>MultiplexerNode</td><td>gkMultiplexerNode</td></tr>
  <tr><td>ObjectNode</td><td>gkObjectNode</td></tr>
  <tr><td>ParticleNode</td><td>gkParticleNode</td></tr>
  <tr><td>PickNode</td><td>gkPrintNode</td></tr>
  <tr><td>PulseNode</td><td>gkPulseNode</td></tr>
  <tr><td>RandomNode</td><td>gkRandomNode</td></tr>
  <tr><td>RayTestNode</td><td>gkRayTestNode</td></tr>
  <tr><td>ScreenRayTestNode</td><td>gkScreenRayTestNode</td></tr>
  <tr><td>ShowPhysicsNode</td><td>gkShowPhysicsNode</td></tr>
  <tr><td>StateMachineNode</td><td>gkStateMachineNode</td></tr>
  <tr><td>TimerNode</td><td>gkTimerNode</td></tr>
  <tr><td>ValueNode</td><td>gkValueNode</td></tr>
  <tr><td>VariableNode</td><td>gkVariableNode</td></tr>
  <tr><td>QuaternionToEulerNode</td><td>gkQuaternionToEulerNode</td></tr>
  <tr><td>EulerToQuaternionNode</td><td>gkEulerToQuaternionNode</td></tr>
  <tr><td>VectorComposeNode</td><td>gkVectorComposeNode</td></tr>
  <tr><td>VectorDecomposeNode</td><td>gkVectorDecomposeNode</td></tr>
</table>