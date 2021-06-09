This is the main API to use the Kwlick engine and control its state.

## Static Fields

| **Field Name**      | **Type**     | **Description**                                                                                                                                                                                                                                        |
|:-------------------:|:------------:|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  Camera             | Camera       | The Camera Entity. This is a special entity having a transform only. This is automatically created for every scene you load.                                                                                                                           |
| BackgoundColor      | Color        | This is the default background color for every Layer rendered on screen. Note the default is Color.BLACK .                                                                                                                                             |
| Input               | InputManager | This is a instance of the Scenes Input Manager. This is used for all kinds of inputs from the user.                                                                                                                                                    |
| ANTI_ALIASING       | boolean      | This decides whether Anti Aliasing is on of off. This can be changed anywhere in the program. The default value is `false`.                                                                                                                            |
| REFRESH_EVERY_FRAME | boolean      | This tells the Kwlick Engine to clear of all contents of previous frame before rendering the new frame. The default value is `true` and **should** only be changed if certain weird effects are needed.<br> **:warning: WARNING : Even if refresh every frame is `false` the frames will get refreshed if the window is resized!** |
| FPS                 | float        | This is the Frames Per Seconds the engine is rendering.                                                                                                                                                                                                |
| DeltaTime           | double       | This is the time gap in seconds between 2 frames.                                                                                                                                                                                                      |
| Height *            | int          | Height of the Frame.                                                                                                                                                                                                                                   |
| Width *             | int          | Width of the Frame.                                                                                                                                                                                                                                    |

 :exclamation: The Height and Width are only updated once the Window is launched so it will just return `0` before the `Kwlick.LaunchApp()` is called.

## Methods

