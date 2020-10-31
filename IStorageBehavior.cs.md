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

IStorageBehavior.Load()<br>
IStorageBehavior.LoadAsync()<br>
IStorageBehavior.HasObject()<br>
IStorageBehavior.ClearKey()<br>
IStorageBehavior.CLearAll()<br>
IStorageBehavior.SaveAllRepositories()<br>
IStorageBehavior.SaveAllRepositoriesAsync()<br>
IStorageBehavior.SetFloat()<br>
IStorageBehavior.SetInteger()<br>
IStorageBehavior.SetBool()<br>
IStorageBehavior.SetString()<br>
IStorageBehavior.SetEnum()<br>
IStorageBehavior.SetCustom()<br>
IStorageBehavior.SetRepoData()<br>
IStorageBehavior.GetFloat()<br>
IStorageBehavior.GetInteger()<br>
IStorageBehavior.GetBool()<br>
IStorageBehavior.GetString()<br>
IStorageBehavior.GetEnum()<br>
IStorageBehavior.GetCustom()<br>
IStorageBehavior.GetRepoData()<br>
