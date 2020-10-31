Static class that storage any data (obviously).

## Events
| Event Name | Description |
|------------|-------------|
| OnStorageLoadedEvent | Handled when [IStorageBehavior](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.cs) loaded all data from the [scene](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.cs)

## Properties
| Property Name | Description |
|---------------|-------------|
| isInitialized | boolean value that presents does the Storage ready for using loaded data |

## Methods
Storage.cs has private field of type [IStorageBehavior.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.cs). Storage.cs is static fasade for this interface, that is why all method from this class does the same actions like IStorageBehavior.

[Storage.Load()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.Load())<br>
[Storage.LoadAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.LoadAsync())<br>
[Storage.HasObject()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.HasObject())<br>
[Storage.ClearKey()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.ClearKey())<br>
[Storage.ClearAll()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.ClearAll())<br>
[Storage.SaveAllRepositories()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SaveAllRepositories())<br>
[Storage.SaveAllRepositoriesAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SaveAllRepositoriesAsync())<br>
[Storage.SetFloat()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetFloat())<br>
[Storage.SetInteger()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetInteger())<br>
[Storage.SetBool()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetBool())<br>
[Storage.SetString()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetString())<br>
[Storage.SetEnum()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetEnum())<br>
[Storage.SetCustom\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehavior.SetCustom())<br>
[Storage.SetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.SetRepoData())<br>
[Storage.GetFloat()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetFloat())<br>
[Storage.GetInteger(](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetInteger()))<br>
[Storage.GetBool()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetBool())<br>
[Storage.GetString()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetString())<br>
[Storage.GetEnum\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetEnum())<br>
[Storage.GetCustom\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetCustom())<br>
[Storage.GetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.GetRepoData())<br>