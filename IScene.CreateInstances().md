## IScene.CreateInstances()

This method runs when scene start initializing. In default realization [Scene.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Scene.cs) you can see that there are two actions runned by this method:

```
public void CreateInstances() {
   this.CreateAllRepositories();
   this.CreateAllInteractors();
}
```

---

What is [this.CreateAllRepositories()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Scene.CreateAllRepositories())?<br>
What is [this..CreateAllInteractors()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Scene.CreateAllInteractors())?