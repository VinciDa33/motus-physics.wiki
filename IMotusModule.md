# IMotusModule | _Interface_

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

Module interface used for dynamically loading extension modules.
Implementing this interface allows the Motus Core module loader to find and initialize the implementing class.

***
<br/>

## Methods

### Initialize  
Called once to initialize the module.  
```csharp
public void Initialize()
```
***

### Update
Called every simulation step to update the module.  
```csharp
public void Update()
```
***

### Shutdown  
Called when the system is shutting down. Used for cleanup or finalization.
Can be manually called to shutdown a single module.
```csharp
public void Shutdown()
```
***

* **[Back to the top!](#Contents)**