This will describe my development environment. Theoretically, any C++ toolchain for your platform (Linux, Windows, Mac) should work. What I describe here is for Windows. If you have other installed compilers, linkers, etc. then you will need to make necessary changes.
[here](https://cmake.org)

Development Environment 

* Recent release of wxWidgets downloaded from [https://wxWidgets.org](https://wxWidgets.org).

* Recent release of wxPDFDocument downloaded from [https://github.com/utelle/wxpdfdoc](https://github.com/utelle/wxpdfdoc).

* Recent version of StampTool from [https://github.com/EddieM0710/StampTool](https://github.com/EddieM0710/StampTool)

* Toolchain. I use MinGW64 UCRT GCC from [https://winlibs.com/](https://winlibs.com/). (I tried hard to use msys2 UCRT64 from [https://www.msys2.org/](https://www.msys2.org/) but could never get it to work cleanly.)

* IDE - an Integrated Development Environment. I use Visual Studio Code (vsCode) from [https://code.visualstudio.com/download](https://code.visualstudio.com/download)

* Optional - Consider loading the code into a nice directory structure so everthing is easy to find.

<pre>
<p>Documents
+---StampTool
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+---src
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+---build
+---wxPDFDocument
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+---src
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+---build
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+---include
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+---lib
+---wxWidgets
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+---src
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+---build
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+---include
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+---lib<br></pre>


Build process

* I used CMake for building everthing. It comes preloaded in the WinLibs toolchain.
* wxWidgets comes with its own CMake build files. I have a windows bat file that will build it. you can also open the wxWidgets root folder in vsCode and build from there.
* wxPDFDocument uses make files to build and install. That worked for me on Linux but not on Windows.  I wrote CMake file to build it which I believe are building correctly, at least, from what I have used. I have a windows bat file for building it.
* For StampTool I normally load the StampTool root directory into vsCode and build so I can immediately debug.I have windows bat files for building both the debug and release version.