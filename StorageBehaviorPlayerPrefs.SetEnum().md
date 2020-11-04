## StorageBehaviorPlayerPrefs.SetEnum(string key, Enum value)

This method saves the Enum value with key to [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).

### Realization
```
public override void SetEnum(string key, Enum value) {
   PlayerPrefs.SetString(key, value.ToString());
}
```