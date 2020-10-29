## IScene.SaveAsync()

Returns [Coroutine](https://docs.unity3d.com/ru/2019.4/Manual/Coroutines.html).

This method saves all [repositories](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs) asynchronous. In default realization in [Scene.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Scene.cs) you can see that code:

```
public Coroutine SaveAsync(UnityAction callback = null) {
   return Storage.SaveAllRepositoriesAsync(this, callback);
}
```

---

What is [Storage.SaveAllRepositoriesAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Storage.SaveAllRepositoriesAsync())?<br>