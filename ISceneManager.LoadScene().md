## ISceneManager.LoadScene(string sceneName, UnityAction<ISceneConfig> sceneLoadedCallback = null)

Returns [Coroutine](https://docs.unity3d.com/ru/2019.4/Manual/Coroutines.html).

This method loads and inititializes [scene](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Scene.cs) with sceneName. Also there are optional callback handled when scene will initialized completely. Default realization placed in [SceneManagerBase.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/SceneManagerBase.cs). Initialization of the scene through the [Scene.InitializeAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.InitializeAsync()) method.