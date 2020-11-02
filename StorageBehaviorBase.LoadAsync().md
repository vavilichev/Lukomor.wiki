## StorageBehaviorBase.LoadAsync(Scene scene)

Virtual method. Base realization of [IStorageBehavior.Load() method](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.Load()) loads all [RepoData](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepoData.cs) from all [repositories](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs) of the [Scene](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.cs) and places it to a repoDataMap field (**Dictionary <string, RepoData>**).

### Realization
```
public virtual void Load(Scene scene) {
   this.isOnProcess = true;
   this.isInitialized = false;
   this.repoDataMap.Clear();

   var repositories = scene.GetRepositories<IRepository>();
   foreach (var repository in repositories) {
      var key = repository.id;
      var repoData = this.GetCustom(key, repository.GetRepoDataDefault());
      this.repoDataMap[key] = repoData;
                
#if DEBUG
      Debug.Log($"STORAGE: Loaded key {repoData.id} with value {repoData.json}");
#endif
   }

   this.isInitialized = true;
   this.isOnProcess = false;
   this.OnStorageLoadedEvent?.Invoke();
}
```

---

What is [scene.GetRepositories\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.GetRepositories())?<br>
What is [this.GetCustom\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetCustom())?<br>