## StorageBehaviorBase.SaveAllRepositoriesAsync(Scene scene, UnityAction callback = null)

Returns [Coroutine](https://docs.unity3d.com/ScriptReference/Coroutine.html).

Virtual method. This method in base realization gets all [repositories](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs) from the [scene](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.cs). Than gets all actual [RepoDatas](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepoData.cs) of that repositories and saves it with [SetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetRepoData()) method **ASYNCHRONOUS**. Also you can use callback that handled when saving will completed.

### Realization
```
public virtual Coroutine SaveAllRepositoriesAsync(Scene scene, UnityAction callback = null) {
   return Coroutines.StartRoutine(this.SaveAllRepositoriesAsyncRoutine(scene, callback));
}

protected IEnumerator SaveAllRepositoriesAsyncRoutine(Scene scene, UnityAction callback) {
   if (this.isOnProcess) {
      Debug.LogError("STORAGE: You cannot save anything while another process is running");
      yield break;
   }
            
   var repositories = scene.GetRepositories<IRepository>();
   foreach (var repository in repositories) {
      var repoData = repository.GetRepoData();
      this.SetRepoData(repoData.id, repoData);
#if DEBUG
      Debug.Log($"STORAGE PREFS: Save Key: {repoData.id}, value: {repoData.json}");
#endif
      yield return null;
   }
            
   callback?.Invoke();
}
```

---

What is [scene.GetRepositories\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.GetRepositories())?<br>
What is [repository.GetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.GetRepoData())?<br>
What is [this.SetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetRepoData())?<br>