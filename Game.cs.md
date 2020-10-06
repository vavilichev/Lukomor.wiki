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
[state](https://github.com/vavilichev/UnityCodeArchitecture/wiki/State)
isInitialized
sceneManager

### Events
[Game.OnGameInitializedEvent](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Game.OnGameInitializedEvent)

### Methods

