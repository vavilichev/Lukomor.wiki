## Dictionary <Type, IRepository> ISceneConfig.CreateAllInteractors()

Returnes dictionary with created [interactors](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.cs).

This abstract method creates dictionary of all of interactors defined in the realization class. When you create your own [ISceneConfig](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneConfig.cs) realization, you must inherit from [SceneConfigBase.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/SceneConfigBase.cs) class. You can use simple methods for creating repositories. 

### Example

```
public override Dictionary<Type, IRepository> CreateAllInteractors() {
   var createdInteractors = new Dictionary<Type, IInteractor>();
   this.CreateInteractor<BankInteractor>(ref createdInteractors );
   this.CreateInteractor<LocalizationInteractor>(ref createdInteractors);
   // etc...
            
   return createdInteractors;
}
```

---

What is the [this.CreateInteractor\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/SceneConfigBase.CreateInteractor())?