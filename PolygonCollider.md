# PolygonCollider | _Class_

## Contents
* **[Relations](#Relations)**
* **[Description](#Description)**
* **[Attributes](#Attributes)**

***
<br/>

## Relations

### Extends:
[Collider](./Collider)

### Implements:
None

***
<br/>

## Description

Polygon implementation of the collider class.

***
<br/>

## Attributes

### Vertices  
An array of vectors representing the vertices of the polygon collider.
These are relative to the rigid body on which this collider is attached. To get absolute positions, add the rigid body's position to each vertex.
```csharp
public Vector[] Vertices { get; private set; }
```

***

* **[Back to the top!](#Contents)**
