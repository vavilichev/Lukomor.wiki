## StorageBehaviorPlayerPrefs.HasObject(string key)

Returns bool.

This method checks does [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) has the value with key.

### Realization
```
public override bool HasObject(string key) {
   return PlayerPrefs.HasKey(key) || this.repoDataMap.ContainsKey(key);
}
```