## IScene. GetRepositories\<T\>()

Returns IEnumerable of [repositories](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs) of type **T**.

In default realization [Scene.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Scene.cs) this method looks like code below. It just runs [RepositoriesBase.GetRepositories\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepositoriesBase.GetRepositories()) method.


```
public IEnumerable<T> GetRepositories<T>() where T : IRepository {
   return this.repositoriesBase.GetRepositories<T>();
}
```