# RayCastHit | _Class_

## Contents
* **[Relations](#Relations)**
* **[Description](#Description)**
* **[Constructor](#Constructor)**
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

Represents the result of a raycast intersection, including the impacted rigid body, the point of intersection, and the surface normal at the point of contact.

***
<br/>

## Constructor

### RayCastHit  
Creates a new RayCastHit with the specified rigid body, hit point, and surface normal.  
```csharp
public RayCastHit(RigidBody rigidBody, Vector point, Vector normal)
```
***
<br/>

## Attributes

### Body  
The rigid body that was hit by the ray.  
```csharp
public readonly RigidBody Body;
```
***

### Point  
The point in world space where the ray hit the rigid body.  
```csharp
public readonly Vector Point;
```
***

### Normal  
The surface normal at the point of impact.  
```csharp
public readonly Vector Normal;
```
***
<br/>

## Methods

### ToString  
Returns a string representation of the raycast hit, including body ID, point, and normal.  
```csharp
public override string ToString()
```
***
<br/>

* **[Back to the top!](#Contents)**
