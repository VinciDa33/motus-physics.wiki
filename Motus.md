# Motus | _Static Class_

## Contents
* **[Description](#Description)**
* **[Attributes](#Attributes)**
* **[Methods](#Methods)**

***
<br/>

## Description

The main class used to interface with Motus Physics.

***
<br/>

## Attributes

**IsInitialized**

Boolean value representing whether the Initialize method has already been called or not.
```csharp
public static bool IsInitialized { get; private set; }
```
***

**Logger**

Main logger object for the Motus system.
```csharp
public static Logger Logger { get; }
```
***

**Time**

The time object used by the Motus system, and all extensions.
```csharp
public static Time Time { get; }
```
***
<br/>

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

* **[Back to the top!](#Contents)**