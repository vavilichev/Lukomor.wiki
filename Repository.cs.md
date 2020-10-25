It is base realization of [IRepository.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs). You should inherit your custom repositories from this class.

### Events
| Event Name | Description |
| ------------- | ------------- |
| OnRepositoryInitializedEvent(Interactor interactor) | Handled when instance of repository completely initialized |
| OnRepositoryStartedEvent(Interactor interactor) | Handled when instance of repository executed Start() method |

### Properties
| Property Name | Description |
| ------------- | ------------- |
| state | [state](https://github.com/vavilichev/UnityCodeArchitecture/wiki/State) of initializing of repository |
| isInitialized | true if state is State.Initialized |
| id | identificator of repository |
| version  | integer virtual variable that equals 1 by default. If you want to support version control - use this variable please |

### Methods
[Repository.OnCreate()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.OnCreate())<br>
[Repository.InitializeAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.InitializeAsync())<br>
[Repository.Initialize()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Repository.Initialize())<br>
[Repository.InitializeRoutine()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Repository.InitializeRoutine())<br>
[Repository.OnInitialized()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Repository.OnInitialized())<br>
[Repository.Start()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.Start())<br>
[Repository.OnStart()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Repository.OnStart())<br>
[Repository.Save()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.Save())<br>
[Repository.SaveAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.SaveAsync())<br>
[Repository.GetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.GetRepoData())<br>
[Repository.GetRepoDataDefault()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.GetRepoDataDefault())<br>
[Repository.UploadRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.UploadRepoData())<br>
[Repository.GetStatusStartInitializing()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.GetStatusStartInitializing())<br>
[Repository.GetStatusCompleteInitializing()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.GetStatusCompleteInitializing())<br>
[Repository.GetStatusStart()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.GetStatusStart())<br>
[Repository.GetAdaptedVersion()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.GetAdaptedVersion())<br>
[Repository.CreateAdapter()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.CreateAdapter())<br>
[Repository.GetInteractor\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Repository.GetInteractor())<br>
[Repository.GetRepository\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Repository.GetRepository())<br>
[Repository.GetInteractors\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Repository.GetInteractors())<br>
[Repository.Repositories\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Repository.GetRepositories())<br>
