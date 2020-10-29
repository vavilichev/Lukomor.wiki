## IScene.Save()

This method saves all [repositories](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs) instantly. In default realization in [Scene.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Scene.cs) you can see that code:

```
public void Save() {
   Storage.SaveAllRepositories(this);
}
```

---

What is [Storage.SaveAllRepositories()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Storage.SaveAllRepositories())?<br>