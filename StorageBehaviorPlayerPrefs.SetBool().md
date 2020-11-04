## StorageBehaviorPlayerPrefs.SetBool(string key, bool value)

This method saves the int value with key to [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).

### Realization
```
public override void SetBool(string key, bool value) {
   PlayerPrefs.SetInt(key, this.BoolToInteger(value));
}
```

---

What is the [this.BoolToInteger(value)](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.BoolToInteger())?<br>