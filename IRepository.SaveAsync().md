## IRepository.SaveAsync()

Returns [**Coroutine**](https://docs.unity3d.com/ru/2019.4/Manual/Coroutines.html).

[Repository.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Repository.cs) has a virtual method SaveAsyncRoutine() that implements default realization. You can override it in your own repositories.

### Default relization
```
protected virtual IEnumerator SaveAsyncRoutine() {
   this.Save();
   yield return null;
}
```
<br>

---

What is the [this.Save()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.Save()) method?