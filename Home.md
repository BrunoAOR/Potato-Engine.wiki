## Intro
Potato Engine is a small 2D game engine that uses the SDL library and was built as part of a learning process about engines and 2D games. The project started trying to learn how to use SDL to build any game (ideas were blurry at the time). Quickly, the focus switched from building 'any game' to building a primitive game engine. The initial repository can be found at https://github.com/BrunoAOR/SDL-Game, but it is fairly disorganized and requires setting the include directories and library linking from the project settings to the place where you have the SDL library in your particular system.
In this version, the structure is better organized, SDL is included within the repository and the linking is achieved throught compiler comments within the project files.

## The Basics
The basic building block are GameObjects which may contain many different Components. Component is the base class for everything that may be attached to a GameObject, ranging from a Transform to different types of Colliders, through Renderers and finally Behaviours which you can create yourself to define the way that your GameObject works. Whenever a GameObject or Component is created or returned by the Engine, you'll get it as a Reference<GameObject> or Reference<Component> (in general: a `Reference<T>`). This is used instead of providing raw pointers to prevent accessing pointers that may have been deleting somewhere else in the program flow. Similarly to a raw pointers, the dereference(`*`) and the member access (`->`) operators may be used to access the methods or fields of the Reference content. You may also verify the validity of the Reference using an if-statement as follows:
```c++
Reference<GameObject> go = someFunctionThatReturnsAReference();
if (go)
{
// Do something with the GameObject
}
else
{
// The Reference is invalid, so we shouldn't try to access the GameObject
}
```
In any case, for direct use in the engine, the user should only be creating classes that inherit from 1 of the following classes:
* __Behaviour__
* __Scene__
* __Prefab__

## About the Engine Loop
After the initialization of the Potato Engine, the Engine will enter the following loop:
* Update the __Time__ class: This allows the user to obtain information about the elapsed time since the last frame.
* Update the __Input__ class: This allows the user to query for keys being pressed, held or let go in the current frame.
* Update the __Scenes__: This is where the current Scene may be unloaded and a new one may be loaded if prompted by the user.
* Update the __GameObjects__: This is where newly created GameObjects are added to the updateable set or where GameOcjects marked for deletion are actually destroyed (This is when the Behaviour::onDestroy method would be called).
* Update the __Components__: There are 3 parts to the Components update and they occur in the following order:
  - __Behaviours__: This is when the user-created Behaviours come into actions. The Behaviour methods `awake()`, `start()` `update()` may get called in this moment, provided that the Behaviour, its containing GameObject and any parent GameObjects are active.
  - __Colliders__: This is where collisions are calculated for any active GameObjects that contain a Collider component. A collision between 2 colliders will only be evaluated if at least on of them is NOT marked as static. If a collision is found, then it may be handled in one of the following ways:
    - A collision between two non-trigger colliders will result in moving the non-static collider's GameObject (or both, if none is static) away from the other so they don't overlap. This will result in the Behaviour method `onCollision(CollisionInfo& info)` being called on all behaviours of each GameObject involved in the collision, which will be provided with a struct containing References to both the other GameObject and its Collider.
    - A collision between a trigger and a non-trigger collider or between two trigger colliders will not result in any GameObjects' position change. However one of three Behaviour methods will be called for all behaviours in both GameObjects involved in the collision: `onTriggerEnter(Reference<Collider>& other)`, `onTriggerStay(Reference<Collider>& other)` or `onTriggerExit(Reference<Collider>& other)`. The method that gets called depends on the state of the collision (as expressed by the method names) and, in any case, a reference to the other collider is passed.
  - __Renderers__: This is where the rendering to screen happens. Any Renderer-type component contained in an active GameObject will be rendered to screen based on the position of the GameObject (as determined in the Transform component that every GameObject has) and the characteristics of the particular Renderer.

## About Components
A Component is the class of anything that may be attached to a GameObject. A Component of any type is considered _active_ if the component, its containing GameObject and any parent thereof is _active_.
The following types of components exist:
* __Transform__: Contains information about a GameObjects position, rotation and scale in the 2D world. Also contains information about the hierarchy (parent-child relation) of GameObjects.
* __Renderer__: Contains information about the way that an object will be drawn to screen. Renderers are queried during the Rendering process in the Engine loop. It may be of one of the following types:
  - __Sprite__: Used to render a single image on the screen. Note that you may set a clipping rectangle so that the drawn image may come from an asset (e.g. a png file) with many different images.
  - __SpriteSheet__: Used to handle frame-based animations. Every frame must be contained in the same image asset.
  - __TextRenderer__: Used to draw variable text on screen. The font information must be provided to the TextRenderer by using the _Font_ struct.
* __Collider__: Contains information about the physical characteristics of a GameObject (size and shape) which affect collisions and triggering of callback functions. Colliders are queried during the Collision check process in the Engine loop. It may be of one of the following types:
  - __CircleCollider__: A collider with a defined radius.
  - __RectangelCollider__: A collider with a width and heigh.
* __Behaviours__: Created by the user to define the way that a GameObject actually works. Any user- created class that inherits from Behaviour may (but doesn't need to) implement the following methods:
  ```c++
  // The first 3 methods may get called during the Behaviour update cycle in the Engine Loop
  // Gets called on the first frame after a Behaviour has been created, regardless of whether the Behaviour is active or not
  void awake();

  // Gets called on the first frame after a Behaviour's awake method has been called, but only if the Behaviour is active
  void start();

  // Gets called on every frame after a Behaviour's start method has been called, but only if the Behaviour is active
  void update();

  // The next 4 methods may get called during the Colliders update cycle in the Engine Loop according to the rules explained in that __About the Engine Loop__ section
  void onCollision(CollisionInfo& info);
  void onTriggerEnter(Reference<Collider>& other);
  void onTriggerStay(Reference<Collider>& other);
  void onTriggerExit(Reference<Collider>& other);
  ```

## About Scenes
A Scene is the base class used to determine what GameObjects exist initially in said Scene. A user-created class that inherits from Scene MUST override the following methods:
  ```c++
  // Called to create any GameObjects that should exist in the scene. Should return true if the scene is loaded successfully.
  bool load();
  // Called to do any custom destruction process. In most cases it can be left empty, since the destruction of any GameObjects is handled directly by the Potato Engine.
  void unload();
  ```

In order to use and change scenes, the user must:
- Include the Scene in the Engine gameConfig.cpp file within the scenesConfig() method, watching out for the index of the scene (position to which it was added).
- Change to a Scene using the `Scenes::loadScene(unsigned int index)` method by inputting the scene's index.

## About Prefabs
Configuration of a particular GameObject might be lenghthy if it involves adding multiple components and configuring them. To avoid having to repeat these process for re-creating similar GameObjects, Prefabs can be used.
A user-created class inheriting from Prefab MUST override the following method:
  ```c++
  void configureGameObject(Reference<GameObject>& gameObject) const;
  ```

In order to instantiate a created prefab, the user must:
- Include the Prefab in the Engine gameConfig.cpp file within the prefabsConfig() method.
- Get a reference to said prefab using the `Reference<Prefab> Prefabs::getPrefab(const std::string& id)` method
- Instantiate the Prefab by calling the `Reference<GameObject> Prefabs::instantiate(const Reference<Prefab>& prefab)` method.

## More about the gameConfig file
Besides being the place to add Scenes and Prefabs to the Potato Engine, the gameConfig file contains 2 extra configuration methods and 5 global variables to configure the Engine. The two configuration methods are as follows:
- `std::vector<std::string> renderLayersConfig()`: This method is used to return an ordered vector of the rendering Layers for the Engine. The rendering Layers are used to define different groups of Renderers (Sprite, SpriteSheet or TextRenderer) that should be rendered behind or on top of each other. All renderers have a `bool setRenderLayer(const std::string& drawLayer)` that allows the Render Layer of a Renderer to be assigned. The different layers will be rendered with the first one in the vector first and the last one on top. Any Renderer, for which a layer has not been set will reside in the "default" layer which is drawn on top of any other layer.
- `CollisionSystemSetup collisionSystemSetup()`: This method is used to return a CollisionSystemSetup struct which defines the configuration of the Collision system through the following properties:
  - `std::string layersNames`: A vector of collision layers. A Colliders layer can be set using the `bool setCollisionLayer(const std::string& newLayerName)` method
  - `std::vector<std::vector<bool>> collisionMatrix`: A bidimensional matrix used to define which collision layers collide with which other layers.
  - `bool useZIndexWithinLayer`: This property determines whether the zIndex of two Colliders of the same Layer (if said layer is set to collide with itself) are taken into account when determining if they collide with each other.
  - `bool useZIndexAmongLayers`: This property determines whether the zIndex of two Colliders of different Layers (if said layers are set to collide with itself) are taken into account when determining if they collide with each other.
  - `int zIndexCollisionRange`: This property determines the maximum difference allowed between the zIndex of two Colliders that are being considered for collision, IF the appropiate `useZIndex_____Layer_` flag is set to true AND the Colliders Layers are set to collide with each other.

The global variables available in the gameConfig file are as follows:
  - `std::string GAME_NAME`: This is used to determine the name shown on the game window.
  - `bool USE_VSYNC`: This determines whether VSYNC should be used for Rendering.
  - `int SCREEN_SIZE`: This determines the scaling factor that will be applied for rendering (determined in the next two variables).
  - `int SCREEN_WIDTH`: This determines the game screen width. This value WITHOUT applying the SCREEN_SIZE factor should be used for any in-game purposes.
  - `int SCREEN_HEIGHT`: This determines the game screen height. This value WITHOUT applying the SCREEN_SIZE factor should be used for any in-game purposes.
