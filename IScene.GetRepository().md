## IScene.GetRepository\<T\>()

Returns [repository](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs) of type **T**.

In default realization [Scene.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Scene.cs) this method looks like code below. It just runs [RepositoriesBase.GetRepository\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepositoriesBase.GetRepository()) method.


```
public T GetRepository<T>() where T : IRepository {
   return this.repositoriesBase.GetRepository<T>();
}
```