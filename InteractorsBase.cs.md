Base of interactors. All clear.

### Constructors
You create InteractorsBase instance with [ISceneConfig](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneConfig) parameter. Because every scene can contain different list of interactors.
```
public InteractorsBase(ISceneConfig sceneConfig)
```

### Events
| Event Name | Description |
| ------------- | ------------- |
| OnInteractorBaseStatusChangedEvent(string statusText) | This method can used for debugging. Called before each interactor starts initializing and after that |

### Methods
[InteractorsBase.CreateAllInteractors()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/InteractorsBase.CreateAllInteractors())<br>
[InteractorsBase.InitializeAllInteractors()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/InteractorsBase.InitializeAllInteractors())<br>
[InteractorsBase.StartAllInteractors()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/InteractorsBase.StartAllInteractors())<br>
[InteractorsBase.GetInteractor\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/InteractorsBase.GetInteractor())<br>
[InteractorsBase.GetInteractors\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/InteractorsBase.GetInteractors())<br>
