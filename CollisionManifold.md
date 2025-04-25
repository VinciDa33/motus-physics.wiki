# CollisionManifold | _Class_

## Contents
* **[Relations](#Relations)**
* **[Description](#Description)**
* **[Constructor](#Constructor)**
* **[Attributes](#Attributes)**

***
<br/>

## Relations

### Extends:
None

### Implements:
None

***
<br/>

## Description

Represents the collision manifold for two rigid bodies. It stores information about the collision such as the involved bodies, collision normal, penetration depth, contact points, and the simulation step at which the collision occurred.

***
<br/>

## Constructor

### CollisionManifold 
Creates a new CollisionManifold.
```csharp
public CollisionManifold(RigidBody rigidBodyA, RigidBody rigidBodyB, Vector collisionNormal, double penetrationDepth, Vector[] contactPoints, int simStep)

public CollisionManifold(CollisionEvent collisionEvent, Vector[] contactPoints, int simStep) 
```
***
<br/>

## Attributes

### RigidBodyA  
The first rigid body involved in the collision.  
```csharp
public readonly RigidBody RigidBodyA;
```
***

### RigidBodyB  
The second rigid body involved in the collision.  
```csharp
public readonly RigidBody RigidBodyB;
```
***

### CollisionNormal  
The normal vector representing the direction of the collision.  
```csharp
public readonly Vector CollisionNormal;
```
***

### PenetrationDepth  
The depth of penetration at the point of collision.  
```csharp
public readonly double PenetrationDepth;
```
***

### ContactPoints  
The points of contact between the two colliding bodies.  
```csharp
public readonly Vector[] ContactPoints;
```
***

### SimStep  
The simulation step at which the collision occurred.  
```csharp
public readonly int SimStep;
```
***

* **[Back to the top!](#Contents)**
