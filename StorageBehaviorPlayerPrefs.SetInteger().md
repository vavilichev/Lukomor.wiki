## StorageBehaviorPlayerPrefs.SetInteger(string key, int value)

This method saves the int value with key to [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).

### Realization
```
public override void SetInteger(string key, int value) {
   PlayerPrefs.SetFloat(key, value);
}
```