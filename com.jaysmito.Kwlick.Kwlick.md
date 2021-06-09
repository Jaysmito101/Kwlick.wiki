This is the main API to use the Kwlick engine and control its state.

## Static Fields

| **Field Name**      | **Type**     | **Description**                                                                                                                                                                                                                                        |
|:-------------------|:------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  Camera             | Camera       | The Camera Entity. This is a special entity having a transform only. This is automatically created for every scene you load.                                                                                                                           |
| BackgoundColor      | java.awt.Color        | This is the default background color for every Layer rendered on screen. Note the default is Color.BLACK .                                                                                                                                             |
| Input               | InputManager | This is a instance of the Scenes Input Manager. This is used for all kinds of inputs from the user.                                                                                                                                                    |
| ANTI_ALIASING       | boolean      | This decides whether Anti Aliasing is on of off. This can be changed anywhere in the program. The default value is `false`.                                                                                                                            |
| REFRESH_EVERY_FRAME | boolean      | This tells the Kwlick Engine to clear of all contents of previous frame before rendering the new frame. The default value is `true` and **should** only be changed if certain weird effects are needed.<br> **:warning: WARNING : Even if refresh every frame is `false` the frames will get refreshed if the window is resized!** |
| FPS                 | float        | This is the Frames Per Seconds the engine is rendering.                                                                                                                                                                                                |
| DeltaTime           | double       | This is the time gap in seconds between 2 frames.                                                                                                                                                                                                      |
| Height:small_orange_diamond:           | int          | Height of the Frame.                                                                                                                                                                                                                                   |
| Width:small_orange_diamond:            | int          | Width of the Frame.                                                                                                                                                                                                                                    |

 :small_orange_diamond: The Height and Width are only updated once the Window is launched so it will just return `0` before the `Kwlick.LaunchApp()` is called.

## Methods

| **Method**                                                                         | **Description**                                                                                                                                                            |
|:----------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| public static void Popup(String message)                                           | Used to create minimal Popup messages with respect to the Game Window with custom message.                                                                                 |
| public static void Popup(String message, String title)                             | Used to create minimal Popup messages with respect to the Game Window with custom message and title.                                                                       |
| public static void LoadScene(Application app)                                      | Used to Load a Scene(Which is just a class extending to Application).                                                                                                      |
| public static void RefreshLayers():small_orange_diamond:                           | Used to manually refresh the frames and the special UI Layer if `REFRESH_EVERY_FRAME` is set to `false`                                                                    |
| public static void RefreshUI():small_orange_diamond:                               | Used to manually refresh the specially reserved UI Layer only if `REFRESH_EVERY_FRAME` is set to `false`                                                                   |
| public static void Log(String log):small_orange_diamond:                           | Used to log a message to the on screen logger in the control panel.                                                                                                        |
| public static void AddEntity(Entity entity):small_orange_diamond:                  | Add an entity to the renderer. Only those entities which are added will be rendered. However there are exceptions for some special entities which are mentioned with them. |
| public static void DestroyEntity(Entity entity):small_orange_diamond:              | This only removes an entity from the renderer but if you still have a reference to the entity you can add it again.                                                        |
| public static void DestroyEntity(String entity):small_orange_diamond:              | Does same thing as DestroyEntity just takes name of the entity instead of the entity itself.                                                                               |
| public static void DestroyEntity(Entity entity, float delay):small_orange_diamond: | Same as DestroyEnitity, just destroys it after a delay.                                                                                                                    |
| public static void DestroyEntity(String entity, float delay):small_orange_diamond: | Does same thing as DestroyEntity with delay, just takes name of the entity instead of the entity itself.                                                                   |
| public static Entity FindEntity(String name):small_orange_diamond:                 | Finds an entity added to the renderer with its name. Returns `null` is not found.                                                                                          |
| public static void HideControlPanel()                                              | Hides the control panel.                                                                                                                                                   |
| public static void ShowControlPanel()                                              | Shows the control panel.                                                                                                                                                   |
| public static void CenterWindow()                                                  | Places the game window in the center of the screen.                                                                                                                        |
| public static void LaunchApp()                                                     | Launches the window.                                                                                                                                                       |
| public static void Quit()                                                          | Terminate the Scene an the window.                                                                                                                                         |


 :small_orange_diamond: These methods should only be called when a proper scene is loaded and is `Kwlick.LaunchApp()` has been called else the the behavior may will be undefined.


| ⚠️ All Destroy Entity method do not destroy the entity immediately. They can be understood as asynchronous. They schedule the Entity for destruction. The destroy without any delay function schedules it to be destroyed as fast as possible but not immediately. |
|:-- |

So Keeping the above statement in mind the following piece of code will not work as expexted:

    Circle c = new Circle(100); // Creating circle of radius 100
    c.name = "MyCircle";
    Text t = new Text("Generate new circle!");
    t1.addClickListener(new ClickListener(){
	@Override
	public void OnClick(ClickEvent e){
            Kwlick.DestroyEntity(c); // this is line x
            c = new Circle(Math.random()*500);
            Kwlick.AddEntity(c); // this is line y
        }
    }

This will not work as the circle will get destroyed after it is created(Line x schedules destruction but actual destruction may be after Line y).

So the fix is change the name of the new Object :-

    Circle c = new Circle(100); // Creating circle of radius 100
    c.name = "MyCircle";
    Text t = new Text("Generate new circle!");
    t1.addClickListener(new ClickListener(){
	@Override
	public void OnClick(ClickEvent e){
            Kwlick.DestroyEntity(c); // this is line x
            c = new Circle(Math.random()*500);
            c.name = "" + Math.random();// Here you can use your own name generating algorithm
            Kwlick.AddEntity(c); // this is line y
        }
    }    

## For next see:-

* [Entity](https://github.com/Jaysmito101/Kwlick/wiki/com.jaysmito.Kwlick.Entity)
* [Camera](https://github.com/Jaysmito101/Kwlick/wiki/com.jaysmito.Kwlick.Camera)
* [InputManager](https://github.com/Jaysmito101/Kwlick/wiki/com.jaysmito.Kwlick.InputManager)
* [Application](https://github.com/Jaysmito101/Kwlick/wiki/com.jaysmito.Kwlick.Application)
* [GraphicsContext](https://github.com/Jaysmito101/Kwlick/wiki/com.jaysmito.Kwlick.GraphicsContext)
* [MainWindow](https://github.com/Jaysmito101/Kwlick/wiki/com.jaysmito.Kwlick.MainWindow)