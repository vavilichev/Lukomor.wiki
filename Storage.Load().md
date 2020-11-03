## Storage.Load(Scene scene)

Static method. Creates [IStorageBehavior](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IStorageBehavior.cs) instance and delegates it loading process. The [StorageBehaviorPlayerPrefs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorPlayerPrefs.cs) created by default, but you can change it to your own realizaition of IStorageBehavior interface.

```
public static void Load(Scene scene) {
   if (behavior == null)
      behavior = new StorageBehaviorPlayerPrefs();

   void OnStorageLoaded() {
      behavior.OnStorageLoadedEvent -= OnStorageLoaded;
      OnStorageLoadedEvent?.Invoke();
   }

   behavior.OnStorageLoadedEvent += OnStorageLoaded; 
   behavior.Load(scene);
}
```