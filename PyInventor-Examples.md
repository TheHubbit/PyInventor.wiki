The examples described on this page demonstrate different use cases of the PyInventor module. The source code for all examples can be found in the examples folder of the PyInventor repository (see https://github.com/TheHubbit/PyInventor/tree/master/examples).

# Hello, Cone
The classic red cone example from the Open Inventor Mentor done with PyInventor. It shows how to create an application that displays a simple interactive scene. The example is provided in two flavors:
- [HelloCone_GLUT.py](https://github.com/TheHubbit/PyInventor/blob/master/examples/HelloCone/HelloCone_GLUT.py) uses OpenGL GLUT library to create main window.
- [HelloCone_PySide.py](https://github.com/TheHubbit/PyInventor/blob/master/examples/HelloCone/HelloCone_PySide.py) uses PySide's Qt bindings for creating application window.

GLUT is a very low level and lightweight library for creating OpenGL windows. Qt on the other hand is a rich framework for building the graphical user interface of an application, including menus and dialogs. 

The PySide example can also be started with a command line argument representing a scene graph to be loaded from file, for example: *python3 HelloCone_PySide.py ShadowScene.iv*

![ShadowScene.iv](https://raw.githubusercontent.com/TheHubbit/PyInventor/master/examples/HelloCone/ShadowScene.png?raw=true)

# Selection and Manipulators
The [Manipulators example](https://github.com/TheHubbit/PyInventor/blob/master/examples/Manipulators/Manipulators.py) is loosely oriented on the chapter [Draggers and Manipulators](http://developer97.openinventor.com/content/chapter-17-draggers-and-manipulators) of the Open Inventor Mentor book. It demonstrates the use of the Selection node and attaching transformation manipulators to shapes in the scene graph.

![Manipulators](https://raw.githubusercontent.com/TheHubbit/PyInventor/master/examples/Manipulators/Manipulators.png?raw=true)

# Random Discs
This [example](https://github.com/TheHubbit/PyInventor/blob/master/examples/RandomDiscs/RandomDiscs.py) demonstrates how to utilize 3D shapes for visualization. In particular it generates a table of random numbers and visualizes them by mapping the values to 3D coordinates and object size. Furthermore the sphere shape is scaled down in one dimension, thereby creating a disc shape, whose orientation can represent another dimension. In this example however, we simply orient the discs towards the scene origin. Additionally a circular color map is created and used to map the objects sizes to colors.

Another aspect covered in this example is object picking in the scene. For this QMyPickWidget overwrites the mousePressEvent() method where all objects underneath the mouse location are picked and colored white.

![Random Discs](https://raw.githubusercontent.com/TheHubbit/PyInventor/master/examples/RandomDiscs/RandomDiscs.png?raw=true)

# Spherical Harmonics
The spherical harmonics [example](https://github.com/TheHubbit/PyInventor/blob/master/examples/SphericalHarmonics/SphericalHarmonics.py) is an adaptation of an IVuPY example (see http://ivupy.sourceforge.net/examples.html). It demonstrates how a mathematical surface is computed and visualized with Open Inventor.

![Spherical Harmonics](https://raw.githubusercontent.com/TheHubbit/PyInventor/master/examples/SphericalHarmonics/SphericalHarmonics.png?raw=true)

# Render Offline
This [example](https://github.com/TheHubbit/PyInventor/blob/master/examples/RenderOffline/RenderOffline.py) demonstrates how scenes can be rendered into Qt's QImage instances using the QIVWidget class. It furthermore shows how such images can be used to load scene graph textures. In the given example the *Random Discs* scene from above is rendered into an image and that image is mapped onto the sides of a rotating cube. Note that the intention is to demonstrate the interaction with the QImage class as rendering a scene to texture can also be accomplished directly without the use of an offline image
(see [SceneTexture.py](https://github.com/TheHubbit/PyInventor/blob/master/examples/RenderOffline/SceneTexture.py)).

Another option to render a scene into an image file or buffer is the [inventor.image()](http://thehubbit.github.io/PyInventor/man/inventor.html) function. However, if you are using a GUI framework such as Qt then it is better to do the offscreen rendering with QIVWidget because the application can control the setup of the OpenGL context and enable resource sharing.

![Render Offline](https://raw.githubusercontent.com/TheHubbit/PyInventor/master/examples/RenderOffline/RenderOffline.png?raw=true)

# Volume Rendering
Coin and VSG Inventor have a VolumeViz extension for volume rendering. This [example](https://github.com/TheHubbit/PyInventor/blob/master/examples/VolumeRendering/VolumeRendering.py) shows how this extension can be loaded and used to visualize a head MRI dataset. Note that the implementations of Coin and VSG differ when it comes to supported fields and types. Also, as PyInventor uses a generic approach to accessing scene objects via fields only, at least VolumeViz from Coin would need to be extended with additional fields that are accessible from Python.

![Volume Rendering](https://raw.githubusercontent.com/TheHubbit/PyInventor/master/examples/VolumeRendering/VolumeRendering.png?raw=true)