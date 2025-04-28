# Ray | _Class_

## Contents
* **[Relations](#Relations)**
* **[Description](#Description)**
* **[Constructors](#Constructors)**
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

Represents a ray for use in raycasting operations. Defined by an origin point, a direction, and an optional maximum distance.

***
<br/>

## Constructors

### Ray  
Constructs a ray given an origin and a direction. Max distance is infinite by default.  
```csharp
public Ray(Vector origin, Vector direction)
```
***

### Ray  
Constructs a ray given an origin, direction, and a maximum distance.  
```csharp
public Ray(Vector origin, Vector direction, double maxDistance)
```
***
<br/>

## Attributes

### Origin  
The starting point of the ray.  
```csharp
public readonly Vector Origin;
```
***

### Direction  
The normalized direction in which the ray travels.  
```csharp
public readonly Vector Direction;
```
***

### MaxDistance  
The maximum distance the ray is allowed to travel.  
```csharp
public readonly double MaxDistance;
```
***
<br/>

* **[Back to the top!](#Contents)**
