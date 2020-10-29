This is default realization of [**ISceneManager.cs**](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneManager.cs). It has all properties, events, fields and methods from ISceneManager.cs.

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

### Methods
[SceneManager.LoadScene()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneManager.LoadScene())<br>
[SceneManager.InitializeCurrentScene()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneManager.InitializeCurrentScene())<br>


