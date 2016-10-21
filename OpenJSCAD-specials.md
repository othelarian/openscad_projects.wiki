This page is about what I wrote to work smoothly with OpenJSCAD.org.

# Installation

There is a script at the root of the repository to install OpenJSCAD.org. To do the install, open a terminal, go to the root of the repository, and launch:

`./openjscad_install.sh`

See [OpenJSCAD.org documentation](https://en.wikibooks.org/wiki/OpenJSCAD_User_Guide) if there is any errors during the installation.

To launch OpenJSCAD.org locally, don't forget to install `npm i -g http-server`

# Usage

To use OpenJSCAD.org locally:

* launch the server in the root of the repository: `http-server`
* go to 'Ionesys' directory to [use ion_manager.py](https://github.com/othelarian/openscad_projects/wiki/Usage-of-ion_manager.py)
* go to [http://localhost:8080/OpenJSCAD.org/](http://localhost:8080/OpenJSCAD.org/) in a browser
* drag'n'drop files in 'Ionesys/current' directory in the drop area on the page previously opened

# Special features

I wrote several functionalities to help me working with OpenJSCAD.org.

## the main.jscad file

This file is set in the 'Ionesys/current' directory, and its main purpose is to don't rewrite the same code for each project.

It contains the main function needed by PenJSCAD.org, which call three other functions that must be set in each project file (see the template file which avoid the need of rewriting from scratch a compatible project).

* helpers: this function is used to render all the useful helpers a CSG creator need to smooth his workflow.
* bones: not really useful for the moment.
* render: this function is used to render the work of the CSG creator.

In the same time, main.jscad file contains two arrays:

* outs: this is the array where a CSG creator can push every object he don't want to scale, typically the helpers
* objs: this array must contains every CSG object the CSG creator want to pass through the utils_preproc function, to scale them by ten, before render them

To finish with the main.jscad file, there is three boolean parameters, set to true by default, with the same name of the three previous functions. This parameters are used to activate or deactivate each functions (helpers, bones and render). They are very important for the blender addon.

## the utils.jscad file

The utils.jscad file contains a lot of small functions to help working with OpenJSCAD.org. A [list of this functions](https://github.com/othelarian/openscad_projects/wiki/utils.jscad-functions) is available in this wiki.

## the template.jscad file

This file can be copy to quickly start a new project. It contains all the basic functions needed by main.jscad, and some comments to help.