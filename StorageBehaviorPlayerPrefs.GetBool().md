## StorageBehaviorPlayerPrefs.GetBool(string key, bool defaultValue = false)

Returns bool.

This method loads the bool value with key from [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).

### Realization
```
public override bool GetBool(string key, bool defaultValue = false) {
   return this.IntToBool(PlayerPrefs.GetInt(key, this.BoolToInteger(defaultValue)));
}
```

---

What is the [this.BoolToInteger(defaultValue)](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.IntToBool())?<br>