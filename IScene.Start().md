## IScene.Start()

This method runs OnStart() method in all [repositories](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs) and [interactors](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.cs) of the scene. In default realization in [Scene.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Scene.cs) you can see that there are two actions runned by this method:

```
public void Start() {
   this.repositoriesBase.StartAllRepositories();
   this.interactorsBase.StartAllInteractors();
}
```

---

What is [this.repositoriesBase.StartAllRepositories()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepositoriesBase.StartAllRepositories())?<br>
What is [this.interactorsBase.StartAllInteractors()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/InteractorsBase.StartAllInteractors())?