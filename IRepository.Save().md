## IRepository.Save()

This is virtual method. You can override this method and make your own saving data system. For example you can save data to [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) or SaveFile [(example)](https://answers.unity.com/questions/1300019/how-do-you-save-write-and-load-from-a-file.html).

### Example
```
public override void Save() {
   var repoData = this.GetRepoData();
   PrefsStorage.SetCustom(PREF_KEY_CURRENCY_DATA, repoData);
}
```
<br>

---

What is the [RepoData.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepoData.cs)?<br>
What is the [this.GetRepoData()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.GetRepoData()) method?<br>
What is [PrefsStorage.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/PrefsStorage.cs)?<br>