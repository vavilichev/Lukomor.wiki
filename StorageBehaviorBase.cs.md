Abstract class. Base behavior of [IStorageBehavior.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.cs) interface. I recommend to use this class for inheritance when you want ro make your own IStorageBehavior.cs realization. Because this class implement Load/LoadAsync and SaveAllRepositories/SaveAllRepositoriesAsync method of IStorageBehavior. 

## Events

| Event Name | Description |
|------------|-------------|
| OnStorageLoadedEvent | Handled when storage behavior completely loaded |

## Properties

| Property Name | Description |
|------------|-------------|
| repoDataMap | Dictionary with all [RepoData](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepoData.cs) of all [repositories](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs) at the [Scene](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.cs) |
| isInitialized | Current status |
| isOnProcess | Equals true if Storage is on loading process |

## Methods
This clas has only four realized methods:<br>
[StorageBehaviorBase.Load()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.Load())<br>
[StorageBehaviorBase.LoadAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.LoadAsync())<br>
[StorageBehaviorBase.SaveAllRepositories()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.SaveAllRepositories())<br>
[StorageBehaviorBase.SaveAllRepositoriesAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.SaveAllRepositoriesAsync())<br>

And another methods are abstract and has no realization:<br>
[StorageBehavior.HasObject()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.HasObject())<br>
[StorageBehavior.ClearKey()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.ClearKey())<br>
[StorageBehavior.ClearAll()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.ClearAll())<br>
[StorageBehavior.SetFloat()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetFloat())<br>
[StorageBehavior.SetInteger()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetInteger())<br>
[StorageBehavior.SetBool()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetBool())<br>
[StorageBehavior.SetString()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetString())<br>
[StorageBehavior.SetEnum()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetEnum())<br>
[StorageBehavior.SetCustom()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehavior.SetCustom())<br>
[StorageBehavior.SetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetRepoData())<br>
[StorageBehavior.GetFloat()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetFloat())<br>
[StorageBehavior.GetInteger()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetInteger())<br>
[StorageBehavior.GetBool()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetBool())<br>
[StorageBehavior.GetString()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetString())<br>
[StorageBehavior.GetEnum()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetEnum())<br>
[StorageBehavior.GetCustom()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetCustom())<br>
[StorageBehavior.GetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetRepoData())<br>

---

### WARNING!
Also this class implements come convinient protected methods:<br>
[StorageBehaviorBase.BoolToInteger()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.BoolToInteger())<br>
[StorageBehaviorBase.IntToBool()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.IntToBool())<br>
[StorageBehaviorBase.Encrypt()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.Encrypt())<br>
[StorageBehaviorBase.Decrypt()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.Decrypt())<br>
P.S. Keys for encryption and decriprion stored at the top of StorageBehaviorBase.cs class.