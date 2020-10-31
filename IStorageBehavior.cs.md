This interface uses for flexible structuring of [Storage](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Storage.cs). Thanks to this interface you can make different behaviors of the Storage and save data to [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html), files or servers and another places.

## Events

| Event Name | Description |
|------------|-------------|
| OnStorageLoadedEvent | Handled when storage completely loaded |

## Properties

| Property Name | Description |
|------------|-------------|
| repoDataMap | DIctionary with all RepoData of all repositories at the scene |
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
[IStorageBehavior.GetFloat()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetFloat())<br>
[IStorageBehavior.GetInteger()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetInteger())<br>
[IStorageBehavior.GetBool()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetBool())<br>
[IStorageBehavior.GetString()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetString())<br>
[IStorageBehavior.GetEnum()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetEnum())<br>
[IStorageBehavior.GetCustom()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetCustom())<br>
[IStorageBehavior.GetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetRepoData())<br>

---

What is the [RepoData](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepoData.RepoData)?<br>
What is the [Scene](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.cs)?<br>
What is the [Repository](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs)?<br>