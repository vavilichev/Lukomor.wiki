## StorageBehaviorPlayerPrefs.SetRepoData(string key, RepoData value)

This method saves the T value with key to [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) with [SetCustom()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorPlayerPrefs.SetCustom()) method and copy value to repoDataMap dictionary.

### Realization
```
public override void SetRepoData(string key, RepoData value) {
  this.repoDataMap[key] = value;
  this.SetCustom(key, value);
}
```