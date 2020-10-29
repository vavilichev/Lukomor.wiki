## ISceneManager.InitializeCurrentScene(UnityAction<ISceneConfig> sceneLoadedCallback = null)

Returns [Coroutine](https://docs.unity3d.com/ru/2019.4/Manual/Coroutines.html).

This method initializes active [scene](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Scene.cs). Also there are optional callback handled when scene will initialized completely. Default realization placed in [SceneManagerBase.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/SceneManagerBase.cs). (It is simply runs [Scene.InitializeAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.InitializeAsync()) method)