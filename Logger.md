# Logger | _Class_

## Contents
* **[Relations](#Relations)**
* **[Description](#Description)**
* **[Constructor](#Constructor)**  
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

Logger object for printing messages, warnings and errors to the console.

***
<br/>

## Constructor

### Logger 
Creates a new logger object with a named source.
```csharp
public Logger(string logSource)
```
***
<br/>

## Attributes

### MessageLogColor
The color used when writing standard log messages to the console.  
```csharp
public ConsoleColor MessageLogColor
```
***

### WarningLogColor 
The color used when writing warning messages to the console.  
```csharp
public ConsoleColor WarningLogColor
```
***

### ErrorLogColor
The color used when writing error messages to the console.  
```csharp
public ConsoleColor ErrorLogColor
```
***
<br/>

## Methods

### EnableLogging  
Enables logging of all messages. Enabled by default.  
```csharp
public void EnableLogging()
```
***

### DisableLogging
Disables all logging, including warnings and errors.  
```csharp
public void DisableLogging()
```
***

**EnableWarnings**  
Enables logging of warning messages. Enabled by default.  
```csharp
public void EnableWarnings()
```
***

### DisableWarnings
Disables logging of warning messages.  
```csharp
public void DisableWarnings()
```
***

### EnableErrors
Enables logging of error messages. Enabled by default.  
```csharp
public void EnableErrors()
```
***

### DisableErrors
Disables logging of error messages.  
```csharp
public void DisableErrors()
```
***

### Log
Writes a standard message to the console using this logger’s source identifier.  
```csharp
public void Log(string message)
```
***

### LogWarning
Writes a warning message to the console using this logger’s source identifier.  
```csharp
public void LogWarning(string warningMessage)
```
***

### LogError
Writes an error message to the console using this logger’s source identifier.  
```csharp
public void LogError(string errorMessage)
```
***

* **[Back to the top!](#Contents)**