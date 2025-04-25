# PhysicsManager | _Singleton Class_

## Contents
* **[Relations](#Relations)**
* **[Description](#Description)**
* **[Attributes](#Attributes)**  
* **[Methods](#Methods)**  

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

Manages all rigid bodies and runs the collision checks and resolutions.

***
<br/>

## Attributes

**Instance**  
Singleton instance of the `PhysicsManager`.  
```csharp
public static PhysicsManager Instance { get; }
```
***

**Manifolds**  
List of all current collision manifolds calculated during the last physics update.  
```csharp
public List<CollisionManifold> Manifolds { get; private set; }
```
***
<br/>

## Methods

**GetRigidbodies**  
Returns a copy of the current list of rigidbodies tracked by the physics system.  
```csharp
public List<RigidBody> GetRigidbodies()
```
***

**ClearSimulation**  
Schedules the physics simulation to be cleared on the next update. All rigidbodies and buffers will be reset.  
```csharp
public void ClearSimulation()
```
***

* **[Back to the top!](#Contents)**