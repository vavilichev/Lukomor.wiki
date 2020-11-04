## StorageBehaviorPlayerPrefs.GetCustom\<T\>(string key, T defaultValue = default)

Returns T.

This method loads the T (serializable class) value with key from [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).

### Realization
```
public override T GetCustom<T>(string key, T defaultValue = default) {
   if (!PlayerPrefs.HasKey(key))
      return defaultValue;

   var jsonEncrypted = PlayerPrefs.GetString(key);
   var json = this.Decrypt(jsonEncrypted);
   return JsonUtility.FromJson<T>(json);
}
```

---

What is the [JsonUtility](https://docs.unity3d.com/ScriptReference/JsonUtility.html)?<br>
What is the [this.Decrypt(jsonEncrypted)](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.Decrypt())?<br>