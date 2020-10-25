## Dictionary <Type, IRepository> ISceneConfig.CreateAllRepositories()

Returnes dictionary with created [repositories](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs).

This abstract method creates dictionary of all of repositories defined in the realization class. When you create your own [ISceneConfig](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneConfig.cs) realization, you must inherit from [SceneConfigBase.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/SceneConfigBase.cs) class. You can use simple methods for creating repositories. 

### Example

```
public override Dictionary<Type, IRepository> CreateAllRepositories() {
   var createdRepositories = new Dictionary<Type, IRepository>();
   this.CreateRepository<BankRepository>(ref createdRepositories);
   this.CreateRepository<LocalizationRepository>(ref createdRepositories);
   // etc...
            
   return createdRepositories;
}
```

---

What is the [SceneConfigBase.CreateRepository\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/SceneConfigBase.CreateRepository())?