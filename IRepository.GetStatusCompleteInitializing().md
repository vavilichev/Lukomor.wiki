## IRepository.GetStatusCompleteInitializing()

Returns **string**.

This method returns log status of the [IRepository.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs) when it completes initialization. Default realization is in [Repository.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Repository.cs) class. You can override it in your own [repositories](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs).

### Default realization:
```
public virtual string GetStatusCompleteInitializing() {
   return $"REPO INITIALIZING COMPLETE: {this.GetType()}";
}
```