# Vector | _Class_

## Contents
* **[Relations](#Relations)**
* **[Description](#Description)**
* **[Constructor](#Constructor)**  
* **[Attributes](#Attributes)**
* **[Operators](#Operators)**  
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

Mathematical vector class used throughout Motus.

***
<br/>

## Constructor

### Vector  
Creates a new Vector with the specified x and y values.  
```csharp
public Vector(double x, double y)
```
***
<br/>

## Attributes

### x  
Value representing the x component of the vector.  
```csharp
public double x;
```
***

### y  
Value representing the y component of the vector.  
```csharp
public double y;
```
***

### Zero  
A static property representing a Vector (0, 0).  
```csharp
public static Vector Zero => new Vector(0d, 0d)
```
***
<br/>

## Operators

### Positive Prefix
Returns the vector
```csharp
public static Vector operator +(Vector v) => v;
```
***

### Negative Prefix
Returns the negative of the vector. 
```csharp
public static Vector operator -(Vector v) => new Vector(-v.x, -v.y);
```
***

### Addition
Adds two vectors 
```csharp
public static Vector operator +(Vector v1, Vector v2) => new Vector(v1.x + v2.x, v1.y + v2.y)
```
***

### Subtraction
Subtracts one vector from another.
```csharp
public static Vector operator -(Vector v1, Vector v2) => new Vector(v1.x - v2.x, v1.y - v2.y)
```
***

### Multiplication
Multiplies two vectors 
```csharp
public static Vector operator *(Vector v1, double d) => new Vector(v1.x * d, v1.y * d)
public static Vector operator *(double d, Vector v1) => new Vector(v1.x * d, v1.y * d)
```
***

### Division
Divides a vector by a scalar
```csharp
public static Vector operator /(Vector v1, double d) => new Vector(v1.x / d, v1.y / d)
```
***
<br/>

## Methods

### Equals  
Checks if the current vector is equal to another vector.  
```csharp
public bool Equals(Vector other)
```
***

### Magnitude  
Returns the magnitude (length) of the vector.  
```csharp
public double Magnitude()
```
***

### Normalize  
Normalizes the vector, making it a unit vector.  
```csharp
public void Normalize()
```
***

### Normalized  
Returns a new normalized version of the vector.  
```csharp
public Vector Normalized()
```
***

### Normal  
Returns a unit vector perpendicular to the current vector.  
```csharp
public Vector Normal()
```
***

### Rotate  
Rotates the vector by a specified number of degrees.  
```csharp
public void Rotate(double degrees)
```
***

### Rotated  
Returns a new rotated vector by the specified number of degrees.  
```csharp
public Vector Rotated(double degrees)
```
***

### Distance  
Calculates the distance between two vectors.  
```csharp
public static double Distance(Vector v1, Vector v2)
```
***

### DistanceSquared
Calculates the squared distance between two vectors (without square root).  
```csharp
public static double DistanceSquared(Vector v1, Vector v2)
```
***

### Dot  
Calculates the dot product of two vectors.  
```csharp
public static double Dot(Vector v1, Vector v2)
```
***

### Cross
Calculates the cross product of two vectors.  
```csharp
public static double Cross(Vector v1, Vector v2)
```
***

### ToString
Returns a string representation of the vector.  
```csharp
public override string ToString()
```
***

### Clone  
Creates a new instance of the vector (clone).  
```csharp
public object Clone()
```
***

* **[Back to the top!](#Contents)**
