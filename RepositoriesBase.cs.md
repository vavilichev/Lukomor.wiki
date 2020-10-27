Base of repositories. All clear.

### Constructors
You create RepositoriesBase instance with [ISceneConfig](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneConfig.cs) parameter. Because every scene can contain different list of repositories.
```
public RepositoriesBase(ISceneConfig sceneConfig)
```

### Events
| Event Name | Description |
| ------------- | ------------- |
| OnRepositoriesBaseStatusChangedEvent(string statusText) | This method can used for debugging. Called before each repository starts initializing and after that |

### Methods
[RepositoriesBase.CreateAllRepositories()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepositoriesBase.CreateAllRepositories())<br>
[RepositoriesBase.InitializeAllRepositories()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepositoriesBase.InitializeAllRepositories())<br>
[RepositoriesBase.StartAllRepositories()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepositoriesBase.StartAllRepositories())<br>
[RepositoriesBase.SaveAllRepositories()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepositoriesBase.SaveAllRepositories())<br>
[RepositoriesBase.SaveAllRepositoriesAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepositoriesBase.SaveAllRepositoriesAsync())<br>
[RepositoriesBase.GetRepository\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepositoriesBase.GetRepository())<br>
[RepositoriesBase.GetRepositories\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepositoriesBase.GetRepositories())
