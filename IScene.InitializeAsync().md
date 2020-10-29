## IScene.InitializeAsync()

Returns [Coroutine](https://docs.unity3d.com/ScriptReference/Coroutine.html).

This method starts initializing scene asynchronous procedure. In default realization in [Scene.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Scene.cs) you can see that there are three actions runned through this procedure:

```
public Coroutine InitializeAsync() {
   return Coroutines.StartRoutine(this.InitializeAsyncRoutine());
}

private IEnumerator InitializeAsyncRoutine() {
            yield return Storage.LoadAsync(this);
            yield return this.repositoriesBase.InitializeAllRepositories();
            yield return this.interactorsBase.InitializeAllInteractors();
        }
```

---

What is [Storage.LoadAsync(this)](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Storage.LoadAsync())?<br>
What is [this.repositoriesBase.InitializeAllRepositories()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepositoriesBase.CreateAllRepositories())?<br>
What is [this.interactorsBase.InitializeAllInteractors()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/InteractorsBase.CreateAllInteractors())?