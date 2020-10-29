## IScene.GetInteractors\<T\>()

Return IEnumerable of [interactors](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.cs) of type **T**.

In default realization [Scene.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Scene.cs) this method looks like code below. It just runs [InteractorsBase.GetInteractors\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/InteractorsBase.GetInteractors()) method.


```
public IEnumerable<T> GetInteractors<T>() where T : IInteractor {
   return this.interactorsBase.GetInteractors<T>();
}
```