## StorageBehaviorPlayerPrefs.GetFloat(string key, float defaultValue = 0f)

Returns float.

This method loads the float value with key from [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).

### Realization
```
public override float GetFloat(string key, float defaultValue = 0f) {
   return PlayerPrefs.GetFloat(key, defaultValue);
}
```