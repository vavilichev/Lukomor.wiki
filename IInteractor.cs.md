Base realization of this interface is in [**Interactor.cs**](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Interactor.cs) class. **You should inherit your realization from [Interactor.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Interactor.cs)**.

Interactor handles data that stored in [repositories](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs). You can use interactors with separate features. For example: BankInteractor - used for handle currency data, InventoryInteractor - used for handle inventory data (e.x. decided which object is available and which one is not).

### Properties
| Property Name | Description |
| ------------- | ------------- |
| isInitialized | shows interactor initializing status |

### Methods
[IInteractor.OnCreate()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.OnCreate())<br>
[IInteractor.InitializeAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.InitializeAsync())<br>
[IInteractor.Start()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.Start())<br>
[IInteractor.GetStatusStartInitializing()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.GetStatusStartInitializing())<br>
[IInteractor.GetStatusCompleteInitializing()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.GetStatusCompleteInitializing())<br>
[IInteractor.GetStatusStart()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.GetStatusStart())<br>