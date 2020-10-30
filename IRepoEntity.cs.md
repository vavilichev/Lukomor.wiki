When you want to save any data of [repository](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs), you should write your own serializable class inherited from this interface. This interface uses for easy and convenient saving and loading system.

---

## Example realization

```
using System;
using UnityEngine;
using VavilichevGD.Architecture.StorageSystem;

[Serializable]
public class ExampleRepoEntity : IRepoEntity {

   public bool exampleBoolField;
   public int exampleIntField;

   public ExampleRepoEntity() {
      this.exampleBoolField = true;
      this.exampleIntField = 10;
   }

   public string ToJson() {
      return JsonUtility.ToJson(this);
   }
}
```

---

What is the [JsonUtility.ToJson()](https://docs.unity3d.com/ScriptReference/JsonUtility.ToJson.html)?