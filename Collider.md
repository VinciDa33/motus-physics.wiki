# Collider | _Abstract Class_

## Contents
* **[Relations](#Relations)**
* **[Description](#Description)**
* **[Attributes](#Attributes)**
* **[Methods](#Methods)**
* **[Factory Methods](#Factory-Methods)**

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

Base class for all colliders. Contains factories for common colliders.

***
<br/>

## Attributes

### IsEnabled  
Indicates if the collider is enabled.  
```csharp
public bool IsEnabled { get; private set; } = true;
```
***

### IsTrigger  
Indicates if the collider is a trigger (non-colliding).  
```csharp
public bool IsTrigger { get; private set; } = false;
```
***

### IsRayCastTarget  
Indicates if the collider can be used as a raycast target.  
```csharp
public bool IsRayCastTarget { get; private set; } = true;
```
***

### Rigidbody  
The rigidbody associated with the collider, if any.  
```csharp
public RigidBody? Rigidbody { get; private set; }
```
***

### Position  
Gets the position of the collider relative to its rigidbody.  
```csharp
public Vector Position => Rigidbody == null ? Vector.Zero : Rigidbody.Position;
```
***

### AxisAlignedBoundingBox  
The axis-aligned bounding box for the collider.  
```csharp
public AABB AxisAlignedBoundingBox { get; protected set; }
```
***

### Normals  
The normals of the collider.  
```csharp
public Vector[] Normals { get; protected set; } = [];
```
***
<br/>

## Methods

### SetRigidbody  
Sets the rigidbody for the collider and recalculates the AABB and normals.  
```csharp
public void SetRigidbody(RigidBody rigidBody)
```
***

### SetEnabled  
Enables or disables the collider.  
```csharp
public void SetEnabled(bool enable)
```
***

### SetTrigger  
Sets whether the collider is a trigger or not.  
```csharp
public void SetTrigger(bool setTrigger)
```
***

### SetRayCastTarget  
Sets whether the collider can be used as a raycast target.  
```csharp
public void SetRayCastTarget(bool setRayCastTarget)
```
***

### OverlapAABB  
Checks if the axis-aligned bounding boxes of two colliders are overlapping.  
```csharp
public static bool OverlapAABB(Collider colliderA, Collider colliderB)
```
***
<br/>

## Factory Methods

#### CreateCircleCollider  
Creates a circle collider with the specified radius.  
```csharp
public static CircleCollider CreateCircleCollider(double radius)
```
***

#### CreateRectangleCollider  
Creates a rectangle collider with the specified size.  
```csharp
public static PolygonCollider CreateRectangleCollider(Vector size)
```
***

#### CreatePolygonCollider  
Creates a polygon collider with the specified points (must have at least 3 points).
> [!WARNING]
> The points used for the constructor must be in a clockwise order, otherwise the polygons normals will be incorrect!

```csharp
public static PolygonCollider CreatePolygonCollider(params Vector[] points)
```
***

* **[Back to the top!](#Contents)**
