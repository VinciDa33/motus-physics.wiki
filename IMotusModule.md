# IMotusModule | _Interface_

## Contents
* **[Methods](#Methods)**

***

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