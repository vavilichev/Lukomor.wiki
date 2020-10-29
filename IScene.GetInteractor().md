## IScene.GetInteractor\<T\>()

Return [interactor](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.cs) of type **T**.

In default realization [Scene.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Scene.cs) this method looks like code below. It just runs [InteractorsBase.GetInteractor\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/InteractorsBase.GetInteractor()) method.


```
public T GetInteractor<T>() where T : IInteractor {
   return this.interactorsBase.GetInteractor<T>();
}
```