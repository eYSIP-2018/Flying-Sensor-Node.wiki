# Setting Up Cygnus

## For Windows

- Extract Cygnus-Deneb-1-0-5-win

- Patching (Change the drive and folder path accordingly):

   - delete following two files

      `E:\Drone\Drona_aviation\Cygnus\plugins\CoreApplication*.jar`
   
      `E:\Drone\Drona_aviation\Cygnus\plugins\CorePlugin*.jar`

   - From Pluto-X folder copy following two files to `E:\Drone\Drona_aviation\Cygnus\plugins` : 

      1. CorePlugin_1.0.0.201805021111.jar and 

      2. CoreApplication_1.0.0.201805021111.jar


***
 
- Launch Cygnus.exe

- Create Workspace (folder to save all projects)

- import PX-quad project (inside Pluto-X folder) into cygnus.
   - File -> Open Project from filesystem..
   - Open Makefile and change following two parameters in working directories (line 63,64)
      - TOOLCHAINDIR = E:\Drone\Drona_aviation\Cygnus\tools\toolchain\gcc-arm\bin
      - TOOLCHAINBASEDIR = E:\Drone\Drona_aviation\Cygnus\tools\toolchain\gcc-arm

- Goto Windows -> Perspective -> Open Perspective -> others --> C/C++ debug

- Open Project Properties -> C/C++ Build -> Settings -> Toolchains -> Architecture: ARM64 (AArch64)

- Click on build

You are now ready to begin

## For Linux

- Extract Cygnus-Deneb-1-0-5-linux.tar.gz

***
 
- Run Cygnus

- Create Workspace (folder to save all projects)

- import PX-quad project (inside Pluto-X folder) into cygnus.
   - File -> Open Project from filesystem..
   - Open Makefile and change following two parameters in working directories (line 63,64)
      - TOOLCHAINDIR = E:\Drone\Drona_aviation\Cygnus\tools\toolchain\gcc-arm\bin
      - TOOLCHAINBASEDIR = E:\Drone\Drona_aviation\Cygnus\tools\toolchain\gcc-arm

- Right Click on PlutoX and select Import-> C/C++ -> Existing project as Makefile Project

- Goto Windows -> Perspective -> Open Perspective -> others --> C/C++ debug

- Open Project Properties -> C/C++ Build -> Settings -> Toolchains -> Architecture: ARM64 (AArch64)

- Click on build

You are now ready to begin


