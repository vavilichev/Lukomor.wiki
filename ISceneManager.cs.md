Interface that controls all scenes and all repositories and interactors of that scenes. Create inherited class for your own project.

### Events
ISceneManager.OnSceneLoadStartedEvent<br>
ISceneManager.OnSceneLoadCompletedEvent

### Properties
| Property Name | Description |
| ------------- | ------------- |
| sceneActual | current active scene  |
| scenesConfigMap  | dictionary with all scene configs of the game. Contains pairs (sceneName, sceneConfig)  |

### Methods
ISceneManager.LoadScene()<br>
ISceneManager.InitializeCurrentScene()