Interface that describes scene. Contains all required data for working in current scene.

### Properties
| Property Name  | Description |
| ------------- | ------------- |
| sceneConfig  | config class for this scene  |
| repositoriesBase  | repositories base for this scene |
| interactorsBase| interactors base for this scene |
| uiController| user interface controller for this scene |

### Methods
IScene.CreateInstances()<br>
IScene.InitializeAsync()<br>
IScene.Start()<br>
IScene.Save()<br>
IScene.SaveAsync()<br>
IScene.GetRepository<T>()<br>
IScene.GetRepositories<T>()<br>
IScene.GetInteractor<T>()<br>
IScene.GetInteractors<T>()
