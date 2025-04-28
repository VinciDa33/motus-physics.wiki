# MotusRaycast | _Static Class_

## Contents
* **[Relations](#Relations)**
* **[Description](#Description)**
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

Static class providing raycasting utilities for detecting intersections with physics objects in the simulation.

***
<br/>

## Methods

### Cast
> [!CAUTION]
> This method is still under development and may not work as intended yet!

Casts a ray, checking for interceptions along its path. Returns only the first object hit.  
```csharp
public static bool Cast(Ray ray, out RayCastHit hit)
```
***

### CastAll  
> [!CAUTION]
> This method is still under development and may not work as intended yet!

Casts a ray, checking for interceptions along its path. Returns true if at least one intersection was found.  
```csharp
public static bool CastAll(Ray ray, out RayCastHit[] hits)
```
***

* **[Back to the top!](#Contents)**
