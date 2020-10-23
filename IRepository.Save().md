## IRepository.Save()

This is virtual method. You can override this method and make your own saving data system. For example you can save data to PlayerPrefs or SaveFile.

### Example
```
public override void Save() {
   var repoData = this.GetRepoData();
   PrefsStorage.SetCustom(PREF_KEY_CURRENCY_DATA, repoData);
}
```