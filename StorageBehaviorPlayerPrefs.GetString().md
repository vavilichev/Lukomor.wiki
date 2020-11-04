## StorageBehaviorPlayerPrefs.GetString(string key, string defaultValue = "")

Returns string.

This method loads the string value with key from [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).

### Realization
```
public override string GetString(string key, string defaultValue = "") {
   return PlayerPrefs.GetString(key, defaultValue);
}
```