# Game.cs
It is an abstract class, that presents whole game. To start to work with the game you must write class inherited from Game.cs and realize static method Run() like:
```
public static void Run() {
	if (instance != null)
		return false;
            
	instance = new GameExample();
	instance.Initialize();
}
```

### Properties
| Property name  | Description |
| ------------- | ------------- |
| [state](https://github.com/vavilichev/UnityCodeArchitecture/wiki/State)  | shows the status of game initializing process  |
| isInitialized | shows is the game initialized  |
| [sceneManager](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneManager.cs)| scene manager controlling the game scenes  |

### Events
| Event Name | Description |
| ------------- | ------------- |
| OnGameInitializedEvent | Static event that handled when game completely initialized. |

### Methods
[Game.Initialize()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.Initialize())<br>
[Game.GetInteractor\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.GetInteractor())<br>
[Game.GetInteractors\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.GetInteractors())<br>
[Game.GetRepository\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.GetRepository())<br>
[Game.GetRepositories\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.GetRepositories())<br>
[Game.SaveGame()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.SaveGame())<br>
[Game.SaveGameAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.SaveGameAsync())