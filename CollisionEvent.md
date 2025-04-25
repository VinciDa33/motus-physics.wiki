# CollisionEvent | _Class_

## Contents
* **[Relations](#Relations)**
* **[Constructor](#Constructor)**
* **[Description](#Description)**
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

Represents a collision event between two rigid bodies. It contains information about the two bodies involved, the normal of the collision, and the penetration depth at the point of contact.

***
<br/>

## Constructor

### CollisionEvent
Creates a new Collision Event. 
```csharp
public CollisionEvent(RigidBody rigidBodyA, RigidBody rigidBodyB, Vector collisionNormal, double penetrationDepth)
```
***
<br/>

## Attributes

### RigidBodyA  
The first rigid body involved in the collision.  
```csharp
public readonly RigidBody RigidBodyA = rigidBodyA;
```
***

### RigidBodyB  
The second rigid body involved in the collision.  
```csharp
public readonly RigidBody RigidBodyB = rigidBodyB;
```
***

### CollisionNormal  
The normal vector representing the direction of the collision.  
```csharp
public readonly Vector CollisionNormal = collisionNormal;
```
***

### PenetrationDepth  
The depth of penetration at the point of collision.  
```csharp
public readonly double PenetrationDepth = penetrationDepth;
```
***

* **[Back to the top!](#Contents)**
