This is a command line procedure to build the StampTool. the assumption is that the installation environment is not set up for software development. If you have installed compilers, linkers, etc. then you will need to make necessary changes.
[here](https://cmake.org)

* Download and install CMake for your operating system from [https://cmake.org](https://cmake.org).

* install Msys2 from 
[https://www.msys2.org/](https://www.msys2.org/). Follow the installation instructions on the site. 
    * Note that the Msys2 installation will automatically start a command terminal to install additional build tools for ucrt64. Use the pacman command as provided. (If you are a developer and you know what you are doing then pick what you want.)
    * add the Msys64 bin path (e.g., C:\msys64\usr\bin), and the UCRT bin path (e.g., C:\msys64\ucrt64\bin) path to Path environment. 

* Download the StampTool code from [[here](https://github.com/EddieM0710/StampTool)](https://github.com/EddieM0710/StampTool). 
    * There are several ways to download the code including installing Git and cloning the repository. The simplest is to download a zip file.
on the "<> Code" tab click the "<> Code button, select "HTTPS" and "Download zip". 
    * Create a working directory for the code and extract or clone the code there. E.g., %USERHOME%/Documents/StampTool. You will also need to download third party code (wxPdfDoc and wxWidgets) from GitHub so your structure might look like this:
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

* Download the wxWidgets code from [https://www.wxwidgets.org/downloads](https://www.wxwidgets.org/downloads). There are a couple of options here. 
    * You can download the source code and build it following the procedure below.
    * Or download the pre-built binaries for your machine if available.