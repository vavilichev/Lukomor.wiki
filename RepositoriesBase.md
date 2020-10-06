Base of repositories. All clear.

### Constructors
You create RepositoriesBase instance with [ISceneConfig](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneConfig) parameter. Because every scene can contain different list of repositories.
```
public RepositoriesBase(IScebeConfig sceneConfig)
```

### Events
| Event Name | Description |
| ------------- | ------------- |
| OnRepositoriesBaseStatusChangedEvent(string statusText) | This method can used for debugging. Called before each repository starts initializing and after that |

### Methods
