There should be a seperation between the "program" and the "rendering engine"
This is so that in future, I can update/change the rendering engine without changing the program too much...
Essentially it is so that I can eventually switch to using vulcan instead of opengl more easily.
The Rendering API consists of the following functions:
-TODO: update this when I implement them lol.

Rendering Plugin API:
startPlugin()

creates a thread that initialises and starts the render loop.

setDirtyEntities()

tells the render plugin what entities need to be updated

addTexture()

loads a Texure into the rendering engine. each texture must be added before it can be displayed.

closePlugin()

cleans up the rendering engine so that it can safely be destroyed.

setCameraPos()

sets the camera position, in world coordinates

getCameraPos()

gets the camera position, in world coordinates.