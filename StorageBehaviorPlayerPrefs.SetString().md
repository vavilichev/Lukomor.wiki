## StorageBehaviorPlayerPrefs.SetString(string key, string value)

This method saves the string value with key to [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).

### Realization
```
public override void SetString(string key, string value) {
   PlayerPrefs.SetString(key, value);
}
```