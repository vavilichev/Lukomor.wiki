Abstract class. Base behavior of [IStorageBehavior.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.cs) interface. I recommend to use this class for inheritance when you want ro make your own IStorageBehavior.cs realization. Because this class implement Load/LoadAsync and SaveAllRepositories/SaveAllRepositoriesAsync method of IStorageBehavior. 


## Methods
This clas has only four realized methods:<br>
[StorageBehaviorBase.Load()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.Load())<br>
[StorageBehaviorBase.LoadAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.LoadAsync())<br>
[StorageBehaviorBase.SaveAllRepositories()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.SaveAllRepositories())<br>
[StorageBehaviorBase.SaveAllRepositoriesAsync()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.SaveAllRepositoriesAsync())<br>

And another method are abstract and has no realization:<br>
[IStorageBehavior.HasObject()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.HasObject())<br>
[IStorageBehavior.ClearKey()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.ClearKey())<br>
[IStorageBehavior.ClearAll()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.ClearAll())<br>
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