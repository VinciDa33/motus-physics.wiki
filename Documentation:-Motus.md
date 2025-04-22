# Motus | _Static Class_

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

## Methods

**Initialize**

Initialization method for the Motus system. Must be called exactly once, to initialize the system.
This will also find and initialize all extensions, unless module loading has been disabled.
```csharp
public static void Initialize()
```
***