**boneDynamicsNode** can be installed quickly using pre-built binaries, or you can build it from source if needed.

## Using Pre-built Plug-ins

1. Download the appropriate `boneDynamicsNode.mll` for your Maya version from the the [Releases page](https://github.com/akasaki1211/boneDynamicsNode/releases).
2. Copy `boneDynamicsNode.mll` to:
   ```
   C:\Users\<USERNAME>\Documents\maya\<MAYAVERSION>\plug-ins
   ```
3. In Maya, open the Plug-in Manager and load `boneDynamicsNode.mll`.

### Optional: Attribute Editor Template

For a custom Attribute Editor layout, copy `AEboneDynamicsNodeTemplate.mel` to:
```
C:\Users\<USERNAME>\Documents\maya\<MAYAVERSION>\scripts
```

![aetemplate](https://github.com/user-attachments/assets/0cd165ea-d842-40c3-9967-10867048226e)

## Building from Source

For example, Maya 2024 in Windows:  
1. Install Visual Studio 2022
2. Install CMake 3.22.1 or higher
3. Donwload SDKs from [Maya API | Autodesk Platform Services (APS)](https://aps.autodesk.com/developer/overview/maya)
4. Set `devkitBase` path in the `DEVKIT_LOCATION` environment variable.  
5. Generate a project with the following command:
```
cd src
cmake . -Bbuild_2024 -G "Visual Studio 17 2022" -A x64
```
6. Build with Visual Studio or with the following command:
```
cmake --build build_2024
```