All information about scenes and game objects should be loaded dynamically from a folder.
The breakdown of the folder should be:

ProjectFolder
* GameObjects
  * Assets
    * textures
      * xyz.png
    * scripts
      * xyz.<havn't decided on a scripting language lol>
  * objectName.json
    * name
    * id
    * texture
    * behaviourScriptPath
* scenes
  * scene_name.json
    * <list of game objects>
    * <list of UI objects>
    * <valid scenes it can change to?>

### Json
Gameobject data is stored as json inside a file called GameObjects.json
The break down of this file is as follows:
```    
{
  objects : Gameobject[]
}

GameObject : object {
  Id : int
  Position : vec
  Rotation : vec
  Scale : vec
  Texture : string        Path to Texture file, relative to the exe location.
  Behaviour : string   Key as found in BehaviourManager.cpp, corresponds to a class defined in Client project.   
}

vec : object {
  x : float
  y : float
  z : float
}
```