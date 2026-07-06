**boneDynamicsNode** can be installed quickly using pre-built binaries, or you can build it from source if needed.

---

## Recommended Full Installation

Download the release zip from the [Releases page](https://github.com/akasaki1211/boneDynamicsNode/releases).

After extracting the zip file:

1. Copy the `boneDynamicsNode.mll` file for your Maya version from the `plug-ins` folder to:
   ```
   C:\Users\<USERNAME>\Documents\maya\<MAYAVERSION>\plug-ins
   ```

2. Copy the `scripts` folder to:
   ```
   C:\Users\<USERNAME>\Documents\maya
   ```
   - This installs both:
     - `bdn`: Python helper package for creating dynamics nodes, collider nodes, and visualizers.
     - `AEboneDynamicsNodeTemplate.mel`: Custom Attribute Editor template.

After installation, your Maya user folder should look like this:

```
C:\Users\<USERNAME>\Documents\maya
├─<MAYAVERSION>
│  └─plug-ins
│     └─boneDynamicsNode.mll
└─scripts
   ├─bdn
   └─AEboneDynamicsNodeTemplate.mel
```

The `bdn` helper package loads `boneDynamicsNode.mll` automatically when needed. If you are not using `bdn`, load `boneDynamicsNode.mll` manually using Maya's Plug-in Manager.


Once the installation is complete, proceed to [Quick Start](./Quick-Start).

## Minimal Runtime Installation

If you only need to open and evaluate scenes that are already set up with boneDynamicsNode, you can install only the main `.mll` plug-in file.

1. Copy the `boneDynamicsNode.mll` file for your Maya version to:
   ```
   C:\Users\<USERNAME>\Documents\maya\<MAYAVERSION>\plug-ins
   ```

2. Then load `boneDynamicsNode.mll` using Maya's Plug-in Manager.

This minimal installation is enough for existing scenes that already contain boneDynamicsNode setups.

> **Note:**
> - The `bdn` helper package is used for setup, but it is not required for animation evaluation.  
> - `AEboneDynamicsNodeTemplate.mel` customizes the Attribute Editor layout. It does not affect node behavior.  
> ![aetemplate](https://github.com/user-attachments/assets/0cd165ea-d842-40c3-9967-10867048226e)  

## Building from Source

For example, **Maya 2026** in **Windows 11** :

1. Install Visual Studio and add the MSVC build tools that match the target Maya version.  
    Example: Maya 2026 -> `MSVC v143 - VS 2022 C++ x64/x86 build tools`

2. Install CMake 3.22.1 or higher  

3. Download SDKs from [Maya API | Autodesk Platform Services (APS)](https://aps.autodesk.com/developer/overview/maya-api)  

4. Place the downloaded `Autodesk_Maya_*_DEVKIT_Windows` folder in any location.  
    Example: `D:\MayaDev\Autodesk_Maya_2026_3_Update_DEVKIT_Windows\devkitBase`  

5. Edit `build_win.bat` and adjust `GENERATOR` and `DEVKIT_ROOT` for your environment. Comment out any unnecessary `call` lines as needed.  
    ```batchfile
    :: ============================================
    :: Configuration - Set these variables according to your environment.

    :: Set the generator for CMake you want to use.
    set "GENERATOR=Visual Studio 18 2026"

    :: Set the root directory where the Maya Devkits are located.
    set "DEVKIT_ROOT=D:\MayaDev"


    :: ============================================
    :: Main build loop for different Maya versions.

    set "SOURCE_DIR=src"

    ::call :Build 2027 "Autodesk_Maya_2027*_DEVKIT_Windows" v143 20
    call :Build 2026 "Autodesk_Maya_2026*_DEVKIT_Windows" v143 17
    ::call :Build 2025 "Autodesk_Maya_2025*_DEVKIT_Windows" v143 17
    ::call :Build 2024 "Autodesk_Maya_2024*_DEVKIT_Windows" v143 17
    ::call :Build 2023 "Autodesk_Maya_2023*_DEVKIT_Windows" v142
    ::call :Build 2022 "Autodesk_Maya_2022*_DEVKIT_Windows" v142
    ```

6. Run the script:  
    ```powershell
    .\build_win.bat
    ```

## Platform Status

- **Windows:** Developed and tested on Windows. Pre-built plug-ins are provided for Windows.
- **Linux:** Build verified under WSL. Runtime testing in Maya on Linux has not been performed.
- **macOS:** Not tested.

## File / Folder Structure

```
./
│  README.md
│  LICENSE
│  build_win.bat
├─src
├─plug-ins
├─scripts
└─sample_scripts
```

- `src/`  
  Contains the source code for the Maya node, implemented in C++. The build system is based on CMake and is used to generate the plugin.

- `plug-ins/`  
  Stores pre-built plugin files (`.mll`) for each supported version of Maya.

- `scripts/`  
  Includes the following:
  - `bdn`: Python Helper Package to support setup.
  - `AEboneDynamicsNodeTemplate.mel`: Custom template for the Maya Attribute Editor.

- `sample_scripts/`  
  Provides example Python scripts for setup.
