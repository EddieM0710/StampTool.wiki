This is a command line procedure to build the StampTool. the assumption is that the installation environment is not set up for software development. If you have installed compilers, linkers, etc. then you will need to make necessary changes.
<ul>
<li>Download and install CMake for your operating system [here](https://cmake.org/).

<li> install Msys2 from 
[here](https://www.msys2.org/). Follow the installation instructions on the site. <ul>
<li>Note that the Msys2 installation will automatically start a command terminal to install additional build tools for ucrt64. Use the pacman command as provided. (If you are a developer and you know what you are doing then pick what you want.)
<li>add the Msys64 bin path (e.g., C:\msys64\usr\bin), and the UCRT bin path (e.g., C:\msys64\ucrt64\bin) path to Path environment. 
</ul>
<li>Download the StampTool code from [here](https://github.com/EddieM0710/StampTool). 
<ul><li>There are several ways to download the code including installing Git and cloning the repository. The simplest is to download a zip file.
on the "<> Code" tab click the "<> Code button, select "HTTPS" and "Download zip". 
<li>Create a working directory for the code and extract or clone the code there. E.g., %USERHOME%/Documents/StampTool. You will also need to download third party code (wxPdfDoc and wxWidgets) from GitHub so your structure might look like this:
>
<br>Documents<br>
>&nbsp;&nbsp;&nbsp;&nbsp;StampTool<br>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;src<br>
>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;build<br>
>&nbsp;&nbsp;&nbsp;&nbsp;wxPDFDocument<br>
><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;src
><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;build
><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;include
><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lib
><br>&nbsp;&nbsp;&nbsp;&nbsp;wxWidgets
><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;src
><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;build
><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;include
><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lib
</ul>
<li>Download the wxWidgets code from [here](https://www.wxwidgets.org/downloads). 
<ul><li>There are a couple of options here. You can download the source code and build it following the procedure below or download the pre-built binaries for your machine if available.