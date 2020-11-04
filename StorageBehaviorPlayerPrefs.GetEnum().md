## StorageBehaviorPlayerPrefs.GetEnum\<T\>(string key, T defaultValue)

Returns T.

This method loads the T (Enum) value with key from [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).

### Realization
```
public override T GetEnum<T>(string key, T defaultValue) {
   return (T) Enum.Parse(typeof(T), PlayerPrefs.GetString(key));
}
```