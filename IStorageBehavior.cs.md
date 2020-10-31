This interface uses for flexible structuring of Storage. Thanks to this interface you can make different behaviors of the Storage and save data to PlayerPrefs, files or servers and another places.

## Events

| Event Name | Description |
|------------|-------------|
| OnStorageLoadedEvent | Handled when storage completely loaded |

## Properties

| Property Name | Description |
|------------|-------------|
| repoDataMap | DIctionary with all repositories data |
| isInitialized | Current status |
| isOnProcess | Equals true if Storage is on loading process |

## Methods

[IStorageBehavior.Load()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.Load())<br>
[IStorageBehavior.LoadAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.LoadAsync())<br>
[IStorageBehavior.HasObject()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.HasObject())<br>
[IStorageBehavior.ClearKey()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.ClearKey())<br>
[IStorageBehavior.ClearAll()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.ClearAll())<br>
[IStorageBehavior.SaveAllRepositories()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SaveAllRepositories())<br>
[IStorageBehavior.SaveAllRepositoriesAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SaveAllRepositoriesAsync())<br>
[IStorageBehavior.SetFloat()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetFloat())<br>
[IStorageBehavior.SetInteger()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetInteger())<br>
[IStorageBehavior.SetBool()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetBool())<br>
[IStorageBehavior.SetString()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetString())<br>
[IStorageBehavior.SetEnum()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetEnum())<br>
I[StorageBehavior.SetCustom()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehavior.SetCustom())<br>
[IStorageBehavior.SetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetRepoData())<br>
IStorageBehavior.GetFloat()<br>
IStorageBehavior.GetInteger()<br>
IStorageBehavior.GetBool()<br>
IStorageBehavior.GetString()<br>
IStorageBehavior.GetEnum()<br>
IStorageBehavior.GetCustom()<br>
IStorageBehavior.GetRepoData()<br>
