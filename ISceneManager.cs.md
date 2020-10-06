Interface that controls all scenes and all repositories and interactors of that scenes. Create inherited class for your own project.

### Events
ISceneManager.OnSceneLoadStartedEvent<br>
ISceneManager.OnSceneLoadCompletedEvent

### Properties
| Property Name | Description |
| ------------- | ------------- |
| sceneActual | current active [scene](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.cs)  |
| scenesConfigMap  | dictionary with all scene configs of the game. Contains pairs (sceneName, [sceneConfig](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneConfig.cs))  |

### Methods
ISceneManager.LoadScene()<br>
ISceneManager.InitializeCurrentScene()

Marks: [IScene](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.cs), [ISceneConfig](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneConfig.cs)