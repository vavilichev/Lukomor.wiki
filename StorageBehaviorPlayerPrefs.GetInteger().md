## StorageBehaviorPlayerPrefs.GetInteger(string key, int defaultValue = 0)

Returns int.

This method loads the int value with key from [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).

### Realization
```
public override int GetInteger(string key, int defaultValue = 0) {
   return PlayerPrefs.GetInt(key, defaultValue);
}
```