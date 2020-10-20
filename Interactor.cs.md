It is base realization of [IInteractor.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.cs). You should inherit your custom interactors from this class.

### Events
| Event Name | Description |
| ------------- | ------------- |
| OnInteractorInitializedEvent(Interactor interactor) | Handled when instance of interactor completely initialized |
| OnInteractorStartedEvent(Interactor interactor) | Handled when instance of interactor executed Start() method |
