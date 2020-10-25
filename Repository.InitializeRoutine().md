## protected virtual Coroutine Repository.InitializeRoutine()

Returns [Coroutine](https://docs.unity3d.com/ScriptReference/Coroutine.html).

This method is empty in [Repository.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Repositpry.cs) and you can override it in your own [repositories](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs). It runs after [Initialize()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/Repository.Initialize()) method in Repository's initialization procedure.