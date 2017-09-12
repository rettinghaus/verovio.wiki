# Adding new SMuFL SVGs

_This is for the python framework, and may not be relevant to other toolkits.
This was done on MacOS._

The data folder in the root directory of the project does contain all the SVGs needed for the relevant fonts, however, Verovio does not load the SVGs from this folder when rendering. The actual path to the resources can be found in ‘/src/vrv.cpp’, and is defaulted to /usr/local/share/verovio/. In this folder, you can see all the different SMuFL fonts that verovio has loaded in separate folders.

Here are the steps for importing a new SVG into the verovio resource structure and how to call it within the program:

1. Bring the SVG file you want into the appropriate resources folder (/usr/local/share/verovio/). If it’s already part of SMuFL, follow the naming conventions at http://www.smufl.org/version/latest/

2. Open /include/vrv/smufl.h and add the correct value into the enum, as well as incrementing the SMUFL_COUNT definition.

_NOTE: This file is auto-generated from /fonts/generate-h.xsl so changing the file itself is only to avoid rebuilding and not the intended way for this to work._

3. Use the DrawSmuflCode function inside of your view classes, with the correct SMuFL code parameter, to render the SVG you want at the proper x and y coordinates.

Note: The fonts are loaded in /src/vrv.cpp in the InitFonts() function, using the LoadFont() function.

