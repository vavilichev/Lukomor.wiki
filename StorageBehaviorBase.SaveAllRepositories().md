## StorageBehaviorBase.SaveAllRepositories(Scene scene)

Virtual method. This method in base realization gets all [repositories](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs) from the [scene](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.cs). Than gets all actual [RepoDatas](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepoData.cs) of that repositories and saves it with [SetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetRepoData()) method.

### Realization
```
public virtual void SaveAllRepositories(Scene scene) {
   var repositories = scene.GetRepositories<IRepository>();
   foreach (var repository in repositories) {
      var repoData = repository.GetRepoData();
      this.SetRepoData(repoData.id, repoData);
#if DEBUG
      Debug.Log($"STORAGE PREFS: Save Key: {repoData.id}, value: {repoData.json}");
#endif
   }
}
```

---

What is [scene.GetRepositories\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.GetRepositories())?<br>
What is [repository.GetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.GetRepoData())?<br>
What is [this.SetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetRepoData())?<br>