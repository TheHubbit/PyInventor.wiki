The scene viewer and editor application is a tool for viewing, analyzing and creating scene graphs. It has three main views that serve different purposes. The top left tree view displays the scene graph structure. All objects in the scene graph are displayed with their relationship to each other. The table below the graph structure shows the fields of the selected scene object. Field values can also be modified in this view and connections to those fields established. The window on the right displays the rendered scene. Additionally to those three views a scripting console is displayed at the bottom of the application if started with the `--console` option.

![Scene Graph Editor Views](http://thehubbit.github.io/PyInventor/images/SceneGraphEditorLarge.png?raw=true)

## Structure View
The structure view shows all scene objects in a graph in hierarchical order, meaning in the order that the objects are traversed during rendering. For each scene object the object type and name are shown. Objects shown in italic font are not children of the node but connected to fields of the object. The order of objects in the tree can be modified with drag and drop. One can add new object to the scene using the _Scene Object_ menu or simply pressing the _Insert_ or _Return_ key. An input field with a drop down list of all known object will appear to enter or select the type of scene object to be created. To insert a reference to an existing object, type the object name in double quotes. A reference to an existing object in the scene can also be created with drag and drop while pressing the _Alt_ key.

Use the _File_ menu to load and save scenes. The application supports the following file formats:
- Inventor (*.IV)
- VRML (*.WRL)
- STL / STereoLithography (*.STL)
- Autodesk 3D Studio (*.3DS)

## Field View
To do...

## Render View
To do...

## Scripting Console
To do...
