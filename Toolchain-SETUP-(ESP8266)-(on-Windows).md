## Prerequisites
Make sure you have installed: _optional but recommended software is italic_
* Git
* _Sourcetree_
* CMake
* Python (2 or 3, both should work, this doc has been created when python 2.7.15 was used)
* _Visual Studio Community Edition (only C/C++ components)_
* _Notepad++_

## Steps

The steps are described [on the official website](https://docs.espressif.com/projects/esp8266-rtos-sdk/en/latest/get-started/index.html). You can use that verbosely described setup manual or use the following short comprehension:

### (1) Setup [MSYS2](https://msys2.github.io/) environment:
   * Download zip file provided by espressif (https://dl.espressif.com/dl/esp32_win32_msys2_environment_and_toolchain-20181001.zip). The link might change so check the [link on the website](https://docs.espressif.com/projects/esp8266-rtos-sdk/en/latest/get-started/windows-setup.html#toolchain-setup)!
   * Unzip and copy to the recommended directory (Don't use another one!): `C:\msys32\`
      * Directory `C:\msys32\` should contain the following items when done. Extracting `53205` files may take a lot of time `~1h`:
```
PS C:\msys32> Get-ChildItem


    Verzeichnis: C:\msys32


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        02.03.2022     20:09                dev
d-----        02.03.2022     20:09                etc
d-----        02.03.2022     21:34                home
d-----        02.03.2022     20:23                mingw32
d-----        02.03.2022     20:23                mingw64
d-----        02.03.2022     20:23                opt
d-----        19.05.2022     18:21                tmp
d-----        02.03.2022     20:37                usr
d-----        02.03.2022     20:37                var
-a----        02.03.2022     20:09             82 autorebase.bat
-a----        02.03.2022     20:09            645 autorebasebase1st.bat
-a----        02.03.2022     20:09            915 components.xml
-a----        02.03.2022     20:09            541 dir
-a----        02.03.2022     20:09           7306 InstallationLog.txt
-a----        02.03.2022     20:09        2160752 maintenancetool.dat
-a----        02.03.2022     20:09       31895088 maintenancetool.exe
-a----        02.03.2022     20:09           4298 maintenancetool.ini
-a----        02.03.2022     20:09          50822 mingw32.exe
-a----        02.03.2022     20:09            154 mingw32.ini
-a----        02.03.2022     20:09          50822 mingw64.exe
-a----        02.03.2022     20:09            154 mingw64.ini
-a----        02.03.2022     20:09          50822 msys2.exe
-a----        02.03.2022     20:09          25758 msys2.ico
-a----        02.03.2022     20:09            151 msys2.ini
-a----        02.03.2022     20:09           6165 msys2_shell.cmd
-a----        02.03.2022     20:09            362 network.xml
```
### (2) Download the xtensa elf gcc compiler for target platform ESP8266:
   * Download using the [link provided by espressif](https://docs.espressif.com/projects/esp8266-rtos-sdk/en/latest/get-started/windows-setup.html#download-the-toolchain-for-the-esp8266)
      * Exract the directory `xtensa-lx106-elf` into `C:\msys32\`.
      * `C:\msys32\xtensa-lx106-elf`should look like this:
```
PS C:\msys32\xtensa-lx106-elf> Get-ChildItem


    Verzeichnis: C:\msys32\xtensa-lx106-elf


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        02.03.2022     22:12                bin
d-----        02.03.2022     22:12                include
d-----        02.03.2022     22:11                lib
d-----        02.03.2022     22:12                libexec
d-----        02.03.2022     22:12                share
d-----        02.03.2022     22:12                xtensa-lx106-elf
```
### (3) Configure your msys32 bash shell:
   * First of all start `C:\msys32\mingw32.exe`. This will create certain files under `C:\msys32\home\<your-user-name>\`.
   * Edit `C:\msys32\home\<your-user-name>\.bash_profile` and add the following line at the end of the file:
```
export PATH=$PATH:/c/msys32/xtensa-lx106-elf/bin
```
   * Congratulations! Now msys32 shell will be able to find the xtensa compiler. Close the shell you just opened. Restart `C:\msys32\mingw32.exe` when you need the shell.
### (4) Get esp8266-rtos-sdk
The following steps are also explained by espressif [here](https://docs.espressif.com/projects/esp8266-rtos-sdk/en/latest/get-started/index.html#get-esp8266-rtos-sdk). You can use this comprehension:
   * Run a msys32 bash shell again (start `C:\msys32\mingw32.exe`).
   * Create a directory using `mkdir -p ~/esp`.
   * Enter this directory using `cd ~/esp`.
   * Use `git clone --recursive https://github.com/espressif/ESP8266_RTOS_SDK.git` to finally clone **ESP8266_RTOS_SDK** and all of its submodules.
### (5) Set necessary environment variables:
   * Set system-wide environment variable using Windows' control:
```
variable:     IDF_PATH
   value:     C:\msys32\home\<your-user-name>\esp\ESP8266_RTOS_SDK
```
### (6) Install the required python packages
   * Before beginning, make sure you just started a fresh msys32 bash shell after updating environment variables.
   * Install required python packages by running command `python -m pip install --user -r $IDF_PATH/requirements.txt`.
## Verify