Interface that describes scene. Contains all required data for working in current scene. Base realization is [**Scene.cs**](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Scene.cs).

### Properties
| Property Name  | Description |
| ------------- | ------------- |
| [sceneConfig](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneConfig.cs) | config class for this scene  |
| [repositoriesBase](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepositoriesBase.cs) | repositories base for this scene |
| [interactorsBase](https://github.com/vavilichev/UnityCodeArchitecture/wiki/InteractorsBase.cs)| interactors base for this scene |
| uiController| (**HAS NO REALIZATION YET**) user interface controller for this scene |

### Methods
[IScene.CreateInstances()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.CreateInstances())<br>
[IScene.InitializeAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.InitializeAsync())<br>
[IScene.Start()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.Start())<br>
[IScene.Save()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.Save())<br>
[IScene.SaveAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.SaveAsync())<br>
[IScene.GetRepository\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.GetRepository())<br>
[IScene.GetRepositories\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.GetRepositories())<br>
[IScene.GetInteractor\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.GetInteractor())<br>
[IScene.GetInteractors\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.GetInteractors())
