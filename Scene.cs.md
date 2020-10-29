This is default realization of [**IScene.cs**](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.cs). You can see all properties, fields and methods from IScene.cs. 

### Properties
| Property Name  | Description |
| ------------- | ------------- |
| [sceneConfig](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneConfig.cs) | config class for this scene  |
| [repositoriesBase](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepositoriesBase.cs) | repositories base for this scene |
| [interactorsBase](https://github.com/vavilichev/UnityCodeArchitecture/wiki/InteractorsBase.cs)| interactors base for this scene |
| uiController| (**HAS NO REALIZATION YET**) user interface controller for this scene |

### Methods
[Scene.CreateInstances()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.CreateInstances())<br>
[Scene.InitializeAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.InitializeAsync())<br>
[Scene.Start()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.Start())<br>
[Scene.Save()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.Save())<br>
[Scene.SaveAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.SaveAsync())<br>
[Scene.GetRepository\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.GetRepository())<br>
[Scene.GetRepositories\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.GetRepositories())<br>
[Scene.GetInteractor\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.GetInteractor())<br>
[Scene.GetInteractors\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.GetInteractors())
