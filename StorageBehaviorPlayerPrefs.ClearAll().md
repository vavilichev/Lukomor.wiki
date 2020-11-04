## StorageBehaviorPlayerPrefs.ClearAll()

This method removes all values from [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html).

### Realization
```
public override void ClearAll() {
   this.repoDataMap.Clear();
   PlayerPrefs.DeleteAll();
			
   Debug.Log("STORAGE PREFS: All prefs deleted");
}
```