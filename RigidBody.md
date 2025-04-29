# RigidBody | _Class_

## Contents
* **[Relations](#Relations)**
* **[Description](#Description)**
* **[Attributes](#Attributes)**
* **[Methods](#Methods)**
* **[Event Subscription Methods](#Event-Subscription-Methods)**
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

Representation of a physical object. Contains all the physical information of an object.

***
<br/>

## Attributes

### Id

The unique id for this rigid body.
```csharp
public readonly int Id;
```
***

### IsActive

Boolean value determining whether this rigid body is active or not.
An inactive rigid body will not move or interact with other rigid bodies.
```csharp
public bool IsActive { get; private set; }
```
***

### IsStatic

Boolean value determining whether this rigid body is static or not.
A static body will collide with other rigid bodies, but will never move by itself. Forces applied to a static body will be ignored.
Use cases are ground, walls and other immovable surfaces.
```csharp
public bool IsStatic { get; private set; }
```
***

### Position

The current vector position of the rigid body.
Will be at the center of the collider attached to the rigid body (however there may be exceptions with polygon colliders!).
```csharp
public Vector Position { get; private set; }
```
***

### Velocity

The current velocity vector of this rigid body.
The value is in meters per second.
```csharp
public Vector Velocity { get; private set; }
```
***

### Rotation

The current rotation in degrees.
```csharp
public double Rotation { get; private set; }
```
***

### AngularVelocity

The current angular velocity in radians per second.
Angular velocity describes the rotational speed of the rigid body.
```csharp
public double AngularVelocity { get; private set; }
```
***

### AngularVelocityDegrees

The current angular velocity in degrees per second.
Angular velocity describes the rotational speed of the rigid body.
```csharp
public double AngularVelocityDegrees { get; private set; } 
```
***

### Mass

The mass of the rigid body.
Mass describes the resistance to change in velocity. This means that a heavier object needs more force applied to start moving, and to stop moving as well.
```csharp
public double Mass { get; private set; }
```
***

### InverseMass

The inverse of the mass. Used for internal calculations.
Calculated as 1/mass.
```csharp
public double InverseMass { get; private set; }
```
***

### Inertia

The moment of inertia of the rigid body.
Moment of inertia describes the resistance to change in angular velocity. This means that a higher moment of inertia needs more force applied to start rotating, and to stop spinning as well.
```csharp
public double Inertia { get; private set; }
```
***

### InverseInertia

The inverse of the moment of inertia. Used for internal calculations.
Calculated as 1/inertia.
```csharp
public double InverseInertia { get; private set; }
```
***

### Gravity

The gravity vector of this rigid body.
Describes the direction and amount of gravity applied to this body.
The magnitude of the vector is the amount of gravity in meters per second per second.
```csharp
public Vector Gravity { get; private set; }
```
***

### DragCoefficient

The amount of drag felt by this body.
Approximately the percentage of velocity lost per second. A value of 0.1 means that the body will lose around 10% of its velocity every second. 
Must be a value between 0 and 1.
```csharp
public double DragCoefficient { get; private set; }
```
***

### AngularDragCoefficient

The amount of angular drag felt by this body.
Approximately the percentage of angular velocity lost per second. A value of 0.1 means that the body will lose around 10% of its angular velocity every second. 
Must be a value between 0 and 1.
```csharp
public double AngularDragCoefficient { get; private set; } 
```
***

### Restitution

The bounciness of this rigid body, upon collision.
Must be a value between 0 and 1.
0 -> Perfect inelastic (objects will stick)
1 -> Perfect elastic (full bounce, no energy loss)
```csharp
public double Restitution { get; private set; }
```
***

### Collider

The collider object attached to this rigid body.
```csharp
public Collider Collider { get; private set; }
```
***

### CollisionDelegate

Delegate for handling collision callback events
```csharp
public delegate void CollisionDelegate(CollisionManifold manifold);
```
***
<br/>

## Methods

### Destroy

Destroy this rigid body, and remove it from the simulation.
```csharp
public void Destroy()
```
***

### SetActive

Set the value of IsActive.
```csharp
public void SetActive(bool value)
```
***

### SetPosition

Set the position of this body.
```csharp
public void SetPosition(Vector position)
```
***

### TranslatePosition

Translate the position of this body.
A translation is a change in position. The parameter vector will be added to the current position.
```csharp
public void TranslatePosition(Vector translation)
```
***

### SetRotation

Set the rotation of this body.
```csharp
public void SetRotation(double degrees)
```
***

### Rotate

Rotate the body by an amount of degrees.
```csharp
public void Rotate(double degrees)
```
***

### SetVelocity

Set the velocity of this body.
```csharp
public void SetVelocity(Vector velocity)
```
***

### AddVelocity

Add velocity to this body.
```csharp
public void AddVelocity(Vector addition)
```
***

### SetAngularVelocity

Set the angular velocity of this body.
The parameter must be a value for radians per second!
```csharp
public void SetAngularVelocity(double angularVelocity)
```
***

### AddAngularVelocity

Add angular velocity to this body.
The parameter must be a value for radians per second!
```csharp
public void AddAngularVelocity(double addition)
```
***

### SetGravity

Set the gravity vector for this body.
```csharp
public void SetGravity(Vector gravity)
```
***
<br/>

## Event Subscription Methods

### OnCollisionEnterSubscribe

Subscribe a method to be called when this body experiences a new collision.
When this body collides with another body, all subscribed methods will be called.
```csharp
public void OnCollisionEnterSubscribe(CollisionDelegate handler)
```

> [!TIP]
> Example of how to subscribe to an event using an anonymous method.
> However be cautious that using an anonymous method will make it not possible to unsubscribe the method!
> ```csharp
> myRigidBody.OnCollisionEnterSubscribe(manifold => { Console.WriteLine($"Collision between {manifold.RigidBodyA.Id} and {manifold.RigidBodyB.Id}");});
> ```

<br/>

> [!TIP]
> Example of how to subscribe to an event using a standard method.
> ```csharp
> myRigidBody.OnCollisionEnterSubscribe(SomeMethod);
>
> public static void SomeMethod(CollisionManifold manifold)
> {
>     Console.WriteLine($"Collision between {manifold.RigidBodyA.Id} and {manifold.RigidBodyB.Id}");
> }
>
> ```

***

### OnCollisionEnterUnsubscribe

Unsubscribe a method from being called when this body experiences a new collision.
```csharp
public void OnCollisionEnterUnsubscribe(CollisionDelegate handler)
```
***

### OnCollisionExitSubscribe

Subscribe a method to be called when this body stops colliding with another body.
When this body stops colliding with another body, all subscribed methods will be called.
```csharp
public void OnCollisionExitSubscribe(CollisionDelegate handler)
```
***

### OnCollisionExitUnsubscribe

Unsubscribe a method from being called when this body stops colliding with another body.
```csharp
public void OnCollisionExitUnsubscribe(CollisionDelegate handler)
```
***
<br/>

## Factory Methods

### CreateRigidBody

Static factory methods for creating a new rigid body.
```csharp
public static RigidBody CreateRigidBody(Vector position, Collider collider)
public static RigidBody CreateRigidBody(Vector position, double rotation, Collider collider)
public static RigidBody CreateRigidBody(Vector position, double rotation, Collider collider, double mass, double inertia, double restitution)
public static RigidBody CreateRigidBody(Vector position, double rotation, Collider collider, Vector initialVelocity, double initialAngularVelocity, double mass, double inertia, double restitution)
public static RigidBody CreateRigidBody(Vector position, double rotation, Collider collider, Vector initialVelocity, double initialAngularVelocity, double mass, double inertia, double drag, double angularDrag, double restitution)

//With optional parameters
public static RigidBody CreateRigidBody(Collider collider, Vector? position = null, double rotation = 0d, Vector? initialVelocity = null, double initialAngularVelocity = 0d, double mass = 1d, double inertia = 1d, double drag = 0d, double angularDrag = 0d, double restitution = 0.4d)
```

> [!TIP]
>Below is an example of how to use a factory with optional parameters. The colliders is always required, after that the position and restitution is set.
All other parameters will have their default value. See the method definitions above.
If the position or initialVelocity parameters are not set, they will be converted to a zero vector (0, 0).
> ```csharp
> RigidBody rigidBody = RigidBody.CreateRigidBody(Collider.CreateCircleCollider(5), position: new Vector(10, 10), restitution: 0.8d);
> ```
***

### CreateStaticBody

Static factory methods for creating a new static body.
```csharp
public static RigidBody CreateStaticBody(Vector position, Collider collider)
public static RigidBody CreateStaticBody(Vector position, double rotation, Collider collider)

//With optional parameters
public static RigidBody CreateStaticBody(Collider collider, Vector? position = null, double rotation = 0d, double restitution = 0.4d)
```
> [!TIP]
> Below is an example of how to use a factory with optional parameters. The colliders is always required, after that the position and restitution is set.
All other parameters will have their default value. See the method definitions above.
If the position parameter is not set, it will be converted to a zero vector (0, 0).
> ```csharp
> RigidBody staticBody = RigidBody.CreateStaticBody(Collider.CreateCircleCollider(5), rotation: 90d, restitution: 0.8d);
> ```
***

* **[Back to the top!](#Contents)**