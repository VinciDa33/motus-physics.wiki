# ModuleManager | _Singleton Class_

## Contents
* **[Relations](#Relations)**
* **[Description](#Description)**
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

Responsible for loading and handling extension modules.

***
<br/>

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
