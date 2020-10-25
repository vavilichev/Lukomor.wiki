It is base realization of [ISceneConfig.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/ISceneConfig.cs) interface. This class has two important methods that can make work with your own ISceneConfig instances more convinient. I recommend to inherit your own instances from SceneConfigBase.cs.<br><br>

```
protected void CreateInteractor<T>(ref Dictionary<Type, IInteractor> interactorsMap)
```
\- this method create and add new [interactor](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IInteractor.cs) of type T to interactorsMap.<br><br>

```
protected void CreateRepository<T>(ref Dictionary<Type, IRepository> repositoriesMap)
```
\- this method create and add new [repository](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs) of type T to repositoriesMap.