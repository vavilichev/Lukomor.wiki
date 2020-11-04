## StorageBehaviorPlayerPrefs.SetCustom(string key, T value)

This method saves the T value with key to [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).

### WARNING!
**T must be serializable class.**

### Realization
```
public override void SetCustom<T>(string key, T value) {
   var json = JsonUtility.ToJson(value);
   var jsonEncrypted = this.Encrypt(json);

   PlayerPrefs.SetString(key, jsonEncrypted);
}
```

---

What is the [JsonUtility](https://docs.unity3d.com/ScriptReference/JsonUtility.html)?<br>
What is the [this.Encrypt(json)](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.Encrypt())?<br>