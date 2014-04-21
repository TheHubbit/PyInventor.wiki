# Examples
The examples described on this page demonstrate different use cases of the PyInventor module. The source code for all examples can be found in the examples folder of the PyInventor repository (see https://github.com/TheHubbit/PyInventor/tree/master/examples).

## Hello, Cone
The classic red cone example from the Open Inventor Mentor done with PyInventor. It shows how to create an application that displays a simple interactive scene. The example is provided in two flavors:
- [HelloCone_GLUT.py](https://github.com/TheHubbit/PyInventor/blob/master/examples/HelloCone/HelloCone_GLUT.py) uses OpenGL GLUT library to create main window.
- [HelloCone_PySide.py](https://github.com/TheHubbit/PyInventor/blob/master/examples/HelloCone/HelloCone_PySide.py) uses PySide's Qt bindings for creating application window.

GLUT is a very low level and lightweight library for creating OpenGL windows. Qt on the other hand is a rich framework for building the graphical user interface of an application, including menus and dialogs. 

The PySide example can also be started with a command line argument representing a scene graph to be loaded from file, for example: *python3 HelloCone_PySide.py ShadowScene.iv*

![ShadowScene.iv](https://raw.githubusercontent.com/TheHubbit/PyInventor/master/examples/HelloCone/ShadowScene.png)

## Random Discs
This [example](https://github.com/TheHubbit/PyInventor/blob/master/examples/RandomDiscs/RandomDiscs.py) demonstrates how to utilize 3D shapes for visualization. In particular it generates a table of random numbers and visualizes them by mapping the values to 3D coordinates and object size. Furthermore the sphere shape is scaled down in one dimension, thereby creating a disc shape, whose orientation can represent another dimension. In this example however, we simply orient the discs towards the scene origin. Additionally a circular color map is created and used to map the objects sizes to colors.

![Random Discs](https://raw.githubusercontent.com/TheHubbit/PyInventor/master/examples/RandomDiscs/RandomDiscs.png)

## Spherical Harmonics
The spherical harmonics [example](https://github.com/TheHubbit/PyInventor/blob/master/examples/SphericalHarmonics/SphericalHarmonics.py) is an adaptation of an IVuPY example (see http://ivupy.sourceforge.net/examples.html). It demonstrates how a mathematical surface is computed and visualized with Open Inventor.

![Spherical Harmonics](https://raw.githubusercontent.com/TheHubbit/PyInventor/master/examples/SphericalHarmonics/SphericalHarmonics.png)

