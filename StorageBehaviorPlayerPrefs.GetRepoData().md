## StorageBehaviorPlayerPrefs.GetRepoData(string key, RepoData defaultValue)

Returns T.

This method loads the T (serializable class) value with key from repoDataMap that filled by [StorageBehaviorBase.Load()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.Load()) method at start of the [scene](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IScene.cs).

### Realization
```
public override RepoData GetRepoData(string key, RepoData defaultValue) {
   if (this.repoDataMap.ContainsKey(key))
      return this.repoDataMap[key];

   return defaultValue;
}
```