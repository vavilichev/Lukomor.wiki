## StorageBehaviorPlayerPrefs.ClearKey(string key)

This method removes value with key from [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).

### Realization
```
public override void ClearKey(string key) {
   if (this.repoDataMap.ContainsKey(key))
      this.repoDataMap.Remove(key);
   PlayerPrefs.DeleteKey(key);
			
   Debug.Log($"STORAGE PREFS: Key deleted: {key}");
}
```