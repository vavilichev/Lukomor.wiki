# Game.cs
It is static class, that presents whole game. To start work with the game you must use static method Run() like:
```
Game.Run();

```

### Properties
| Property name  | Description |
| ------------- | ------------- |
| [state](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ArchitectureComponentState)  | shows the status of game initializing process  |
| isInitialized | shows is the game initialized  |
| [sceneManager](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneManager.cs)| scene manager controlling the game scenes  |
| [gameSettings](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IGameSettings.cs)| settings of the whole game (sound, vibro, graphic etc.  |

### Events
| Event Name | Description |
| ------------- | ------------- |
| OnGameInitializedEvent | Static event that handled when game completely initialized. |

### Methods
[Game.GetInteractor\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.GetInteractor())<br>
[Game.GetInteractors\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.GetInteractors())<br>
[Game.GetRepository\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.GetRepository())<br>
[Game.GetRepositories\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.GetRepositories())<br>
[Game.SaveGame()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.SaveGame())<br>
[Game.SaveGameAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.SaveGameAsync())<br>
[Game.SaveGameWithRoutine()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.SaveGameWithRoutine())<br>