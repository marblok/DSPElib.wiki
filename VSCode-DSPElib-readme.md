Preparation for working with DSPElib using Visual Studio Code
1.	Visual Studio code – basic installation
2.	Add C++ support for VSCode (see: https://code.visualstudio.com/docs/languages/cpp)
    -	Extension: C/C++ IntelliSense, debugging, and code browsing
	-	Extension: Graphviz (dot) language suport for VSC
    -	Library is mainly developed and tested using the GCC compiler
		-	some versions have been successfully compiled with Visual Studio 2019
		-	.vscode folder in the workspace contains configurations for VSC
3.	(Windows) MSYS (v.2 is a better choice)
	- (deprecated) MSYS v.1.0: https://sourceforge.net/projects/mingw/files/MSYS/Base/msys-core/msys-1.0.11/MSYS-1.0.11.exe/download?use_mirror=kumisystems
	- MSYS2: https://www.msys2.org/
		- 	install msys2 (64bit)
		-	in MSYS2 terminal
			-	pacman -Syuu 
			-   => restart msys2
			-	pacman -Sy
			-	pacman -S make
			-	optional: update path to msys (for example: C:\msys64\usr\bin\\) in the system path or \*.bat file
	- MinGW-w64 GCC (provided with MSYS2)
		- 	pacman -S --needed base-devel mingw-w64-x86_64-toolchain
		-	optional (for 32bit applications compilation): pacman -S --needed base-devel mingw-w64-i686-toolchain
		-	optional: update path to gcc (for example C:\msys64\mingw\bin\\) in the system path or \*.bat file
4.	If msys and gcc are not in the system path
	- **(version 1)** run_VScode.bat ([run_VScode.bat](uploads/e2c8f797454db50f5252b4d7846a450d/run_VScode.bat)) 
		-	Script setups paths (MinGW gcc and MSys) and runs VS Code
		-	This allows avoiding setting global system paths and using different compiler sets but **might not work in certain configurations**
	- **(version 2)** update path in *.vscode/tasks.json*
		~~~C++
		"windows": {
			"options": {
				"cwd": "${workspaceFolder}",
				"env": {"PATH":"c:/msys64/usr/bin;c:/msys64/mingw64/bin/;${env:PATH}"}
			}, 
		},
		~~~
	- In Windows VSCode might require setting the default terminal profile to Command Prompt (Ctrl+Shift+P: select default profile).
5.  Optionally install Doxygen (https://www.doxygen.nl/) which can be used for the generation of library documentation from source code.
    - subfolder Doxydoc contains doxygen configuration files and Windows batch files for documentation generation using Doxygen.
6.	Open the main folder DSPE_lib in VSC.
7.	.vscode/c_cpp_properties.json – C++ configurations
    - 	https://code.visualstudio.com/docs/cpp/c-cpp-properties-schema-reference
    - 	The status bar in VS Code will show you which configuration is active. You can also click on the label in the status bar to change the active configuration.
        - first set C++ in the status bar 
        - next select C++ Configuration in the status bar, e.g. select "Windows64-Debug". 
			- \note: this determines compilation actions.
8.	.vscode/tasks.json
    -	compilation tasks' configurations
9.	Compilation: 
	-	in the menu choose Terminal > Run Task... to select the compilation task
	-	Ctrl+Shift+B - default compilation task
	-	Compilation actions depend on C++ language configuration (e.g. Windows64-Debug)
	-	Compilation actions:
		-	Build DSPElib - debug/release compilation based on C++ language configuration
		-	Clean DSPElib - clears both debug and release tmp compilation folders
		-	Install DSPElib - building both Debug and Release versions and copying library files to _DSPE_lib_minGW_ folder in the subfolder depending on the platform and the compiler
		- 	build examples Windows/Linux (requires (depends on last) "Install DSPElib" done beforehand)
		- 	clean examples Windows/Linux
10.	Debugging
    -	launch.json
	-	The debugger path might need updating
    -	https://code.visualstudio.com/docs/cpp/config-mingw
11.	Linux: required sound libraries (ALSA)
    -	sudo apt install libasound2
    -	sudo apt-get install libasound2-dev
12.	WSL2 (Ubuntu) sound support 
    - Based on:
      - https://www.reddit.com/r/bashonubuntuonwindows/comments/17jpeu4/getting_audio_through_wslg_from_alsaportaudio/
      - https://github.com/microsoft/wslg/issues/864
    - sudo apt install alsa-utils  # not sure if this is required
    - sudo apt install libasound2-plugins 
    - Add ~.asoundrc file:
~~~
pcm.!default {
type pulse
fallback "sysdefault"
}
ctl.!default {
type pulse
}
~~~
13.	Git configuration in Linux
    -	git config --global user.email "me@example.com"
    -	git config --global user.name "Your Name and Surname"
14. Wiki
    - https://github.com/marblok/DSPElib/wiki
    - Previous version: https://git.pg.edu.pl/dspe/DSPElib/wikis 



