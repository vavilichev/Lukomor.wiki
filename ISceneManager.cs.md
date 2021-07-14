Interface that controls all scenes and all repositories and interactors of that scenes. Create inherited class for your own project.

### Events
| Event Name | Description |
| ------------- | ------------- |
| OnSceneLoadStartedEvent | Handled when scene loading started |
| OnSceneLoadCompletedEvent | Handled when scene loading ended |

### Properties
| Property Name | Description |
| ------------- | ------------- |
| sceneActual | current active [scene](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.cs)  |
| scenesConfigMap  | dictionary with all scene configs of the game. Contains pairs (sceneName, [sceneConfig](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneConfig.cs))  |
| isLoading | boolean flag that shows you state of loading  |

### Methods
[ISceneManager.LoadScene()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneManager.LoadScene())<br>
[ISceneManager.InitializeCurrentScene()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneManager.InitializeCurrentScene())<br>
