# Installation Guide
To start using Motus, follow these steps:

1. **Download**

   Go to the [releases page](https://github.com/VinciDa33/motus-physics/releases) of this repository. Find the newest release and download the MotusPhysics.Core.dll file.
   This is the only file that is strictly necessary. If you want some of the functionalities of the other modules, download those files too.

2. **Setup**

   In your IDE of choice, either start a new project or open an existing one, and place the dll files anywhere within. 
   Consider creating a directory for the files.
   To use the library, make sure the files are referenced. You can do this in your IDE, or manually in your CSPROJ file.

3. **Extension Modules**

   _This step is only relevant, if you chose to download any extension modules (dll files other than Core)._
   
   If the Core module is located in the same directory as the extensions, you should not need to do anything.
   However if they are placed somewhere else, use the following line of code, to tell the Core dll where to find them.

   ```csharp
   Motus.SetModulePath("Replace/with/the/path/to/the/directory/with/the/extensions");
   ```

4. **Initialize the Physics System**
   
   To initialize the system, and get the physics thread running, run the following line of code just once.

   ```csharp
   Motus.Initialize();
   ```

***

That is it. You should be seeing a message in your console saying "Motus is initialized".

To familiarize yourself with how to utilize Motus, see the [documentation](./Documentation) or have a look at some [examples & tutorials](./Examples)