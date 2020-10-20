## IInteractor.GetStatusStart()

Returns **string**.

This method returns log status of the [IInteractor.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.cs) when it starts. Default realization is in [Interactor.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Interactor.cs) class. You can override it in your own [interactors](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.cs).

### Default realization:
```
ublic string GetStatusStart() {
   return $"INTERACTOR STARTED: {this.GetType()}";
}
```