It is base realization of [IInteractor.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.cs). You should inherit your custom interactors from this class.

### Events
| Event Name | Description |
| ------------- | ------------- |
| OnInteractorInitializedEvent(Interactor interactor) | Handled when instance of interactor completely initialized |
| OnInteractorStartedEvent(Interactor interactor) | Handled when instance of interactor executed Start() method |

### Properties
| Property Name | Description |
| ------------- | ------------- |
| state | [state](https://github.com/vavilichev/UnityCodeArchitecture/wiki/State) of initializing of interactor |
| isInitialized | true if state is State.Initialized |

### Methods
[Interactor.OnCreate()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.OnCreate())<br>
[Interactor.InitializeAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.InitializeAsync())<br>
Interactor.Initialize()<br>
Interactor.InitializeRoutine()<br>
Interactor.OnInitialized()<br>
[Interactor.Start()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.Start())<br>
Interactor.OnStart()<br>
[Interactor.GetStatusStartInitializing()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.GetStatusStartInitializing())<br>
[Interactor.GetStatusCompleteInitializing()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.GetStatusCompleteInitializing())<br>
[Interactor.GetStatusStart()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.GetStatusStart())<br>
Interactor.GetInteractor\<T\>()<br>
Interactor.GetRepository\<T\>()<br>
Interactor.GetInteractors\<T\>()<br>
Interactor.Repositories\<T\>()<br>
