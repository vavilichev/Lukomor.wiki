Configuerable interface for every scene. You can write your own ISceneConfig realizations but I recommend you to use [SceneConfigBase.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/SceneConfigBase.cs) class for convinient using this interface.

### Properties
| Property Name | Description |
| ------------- | ------------- |
| sceneName | string value presents scene name. Must be equal of SCENE_NAME.unity asset in the project |

### Methods
[ISceneConfig.CreateAllRepositories()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneConfig.CreateAllRepositories())<br>
[ISceneConfig.CreateAllInteractors()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneConfig.CreateAllInteractors())<br>
ISceneConfig.CreateAllUIElements() // not implemented yet.