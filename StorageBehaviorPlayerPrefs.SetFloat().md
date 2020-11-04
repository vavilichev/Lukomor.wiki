## StorageBehaviorPlayerPrefs.SetFloat(string key, float value)

This method saves the float value with key to [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).

### Realization
```
public override void SetFloat(string key, float value) {
   PlayerPrefs.SetFloat(key, value);
}
```