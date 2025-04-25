# ModuleManager | _Singleton Class_

## Contents
* **[Relations](#Relations)**
* **[Description](#Description)**
* **[Attributes](#Attributes)**  
* **[Methods](#Methods)**  

***

## Relations

### Extends:
None

### Implements:
None

***

## Description

Responsible for loading and handling extension modules.

***

## Attributes

### Instance
Singleton instance of the `ModuleManager`.  
```csharp
internal static ModuleManager Instance { get; }
```
***

## Methods

### GetListOfLoadedModules 
Returns a list of the fully qualified names of all loaded modules.  
```csharp
public String[] GetListOfLoadedModules()
```
***

* **[Back to the top!](#Contents)**
