
(Design)[Design]

(Development Environment)[Development Environment]

## Development Environment
<p> The tools used for development are all available as free or free-to-use tools. 

### C++
I’m a retired embedded real-time programmer. C++ is my native language.

### Visual Studio Code

Code editing. Redefined. Free. Built on open source. Runs everywhere. Find it [here](https://code.visualstudio.com/). This is a very nice IDE. It has a lot of third party extension packages so that all editing, building, running, debugging and source control(GitHub) are included. It does have a steep learning curve

#### Extensions used:

<ul>
<li>Better C++ Syntax - Jeff Hykin -The bleeding edge of the C++ syntax
<li>C/C++ Extension Pack - Microsoft - Popular extensions for C++ development in Visual Studio Co
<li>C/C++ - Microsoft - C/C++ IntelliSense, debugging, and code browsing
<li>C/C++ Themes - Microsoft - UI Themes for C/C++ extension.
<li>CMake - twxs - CMake langage support for Visual Studio Code
<li>CMake Tools - Microsoft - Extended CMake support in Visual Studio Code
<li>Doxygen Documentation Generator - Christoph Schlosser - Let me generate Doxygen documentation from your source co
<li>Git History Diff - Hui Zhou - View git history. View diff of committed files. 
<li>Hex Editor - Microsoft - Allows viewing and editing files in a hex editor
<li>markdownlint - David Anson - Markdown linting and style checking for Visual Studio Code
</ul>

### CMake
CMake is an open-source, cross-platform family of tools designed to build, test and package software. Find it at [https://cmake.org/](https://cmake.org/).

### WxWidgets - Cross Platform GUI Library
Find it at [https://wxwidgets.org/](https://wxwidgets.org/).  wxWidgets is a C++ library that lets developers create applications for Windows, macOS, Linux and other platforms with a single code base. It is one of the original cross-platform libraries. AlbumGenerator uses version 3.2. You might get by with 3.1.5 but how to download and build the new libs is well documented.


### DialogBlocks 

Fast, easy dialog editing and code generation. Find it at [http://www.dialogblocks.com](http://www.dialogblocks.com). 
The original GUIs were generated from DialogBlocks. It is not required. It generates barebones gui code. In completing the implementation the code could not be rolled back into DialogBlocks and I found it easier and cleaner to delete the embedded tags once I had a raw gui. It is very useful for generating a new dialog.


[Home](Home.md)