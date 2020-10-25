Repository storages piece of data in the game. You can use repositories with separate features. For example: BankRepository - contains game currencyes state, InventoryRepository contains player inventory state.

### Properties
| Property Name | Description |
| ------------- | ------------- |
| isInitialized  | shows repository initializing status |
| id  | is the key for saving data |
| version  | integer virtual variable that equals 1 by default. If you want to support version control - use this variable please |

### Methods
[IRepository.OnCreate()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.OnCreate())<br>
[IRepository.InitializeAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.InitializeAsync())<br>
[IRepository.Start()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.Start())<br>
[IRepository.Save()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.Save())<br>
[IRepository.SaveAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.SaveAsync())<br>
[IRepository.GetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.GetRepoData())<br>
[IRepository.GetRepoDataDefault()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.GetRepoDataDefault())<br>
[IRepository.UploadRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.UploadRepoData())<br>
[IRepository.GetStatusStartInitializing()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.GetStatusStartInitializing())<br>
[IRepository.GetStatusCompleteInitializing()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.GetStatusCompleteInitializing())<br>
[IRepository.GetStatusStart()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.GetStatusStart())<br>
