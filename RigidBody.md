# RigidBody| _Class_

## Attributes

**Id**

Description!
```csharp
public readonly int Id;
```
***

**IsActive**

Description!
```csharp
public bool IsActive { get; private set; }
```
***

**IsStatic**

Description!
```csharp
public bool IsStatic { get; private set; }
```
***

**Position**

Description!
```csharp
public Vector Position { get; private set; }
```
***

**Velocity**

Description!
```csharp
public Vector Velocity { get; private set; }```
***

**Rotation**

Description!
```csharp
public double Rotation { get; private set; }
```
***

**AngularVelocity**

Description!
```csharp
public double AngularVelocity { get; private set; }
```
***

**AngularVelocityDegrees**

Description!
```csharp
public double AngularVelocityDegrees { get; private set; } 
```
***

**Mass**

Description!
```csharp
public double AngularVelocityDegrees { get; private set; } 
```
***

**InverseMass**

Description!
```csharp
public double AngularVelocityDegrees { get; private set; } 
```
***

**Inertia**

Description!
```csharp
public double AngularVelocityDegrees { get; private set; } 
```
***

**InverseInertia**

Description!
```csharp
public double AngularVelocityDegrees { get; private set; } 
```
***

**Gravity**

Description!
```csharp
public double AngularVelocityDegrees { get; private set; } 
```
***

**DragCoefficient**

Description!
```csharp
public double AngularVelocityDegrees { get; private set; } 
```
***

**AngularDragCoefficient**

Description!
```csharp
public double AngularVelocityDegrees { get; private set; } 
```
***


## Methods

**Initialize**

Initialization method for the Motus system. Must be called exactly once, to initialize the system.
This will also find and initialize all extensions, unless module loading has been disabled.
```csharp
public static void Initialize()
```
***

**SetModulePath**

Used to set the path to the directory containing all extension modules.
```csharp
public static void SetModulePath(string path)
```
***

**SetPhysicsUpdateRate**

Sets the amount of physics updates per second.
Default is 40.
```csharp
public static void SetPhysicsUpdateRate(int stepsPerSecond)
```
***

**DisableModuleLoading**

Must be called before initialization.
Disables the loading and initialization of extension modules.
```csharp
public static void DisableModuleLoading()
```
***

**Shutdown**

Shuts down the physics thread and all extension modules.
```csharp
public static void Shutdown()
```
***