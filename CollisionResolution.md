# CollisionResolution | _Class_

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

Represents the changes in velocity and angular velocity applied to two rigid bodies during a collision resolution process.

***
<br/>

## Constructor

### CollisionResolution
Creates a new CollisionResolution.
```csharp
public CollisionResolution(RigidBody rigidBodyA, RigidBody rigidBodyB, Vector velocityA, Vector velocityB, double angularA, double angularB)
```
***
<br/>

## Attributes

### RigidBodyA  
The first rigid body involved in the collision resolution.  
```csharp
public readonly RigidBody RigidBodyA;
```
***

### RigidBodyB  
The second rigid body involved in the collision resolution.  
```csharp
public readonly RigidBody RigidBodyB;
```
***

### VelocityChangeA  
The change in velocity of the first rigid body after the collision.  
```csharp
public readonly Vector VelocityChangeA;
```
***

### VelocityChangeB  
The change in velocity of the second rigid body after the collision.  
```csharp
public readonly Vector VelocityChangeB;
```
***

### AngularVelocityChangeA  
The change in angular velocity of the first rigid body after the collision.  
```csharp
public readonly double AngularVelocityChangeA;
```
***

### AngularVelocityChangeB  
The change in angular velocity of the second rigid body after the collision.  
```csharp
public readonly double AngularVelocityChangeB;
```
***

* **[Back to the top!](#Contents)**
