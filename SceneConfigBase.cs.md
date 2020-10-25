It is base realization of ISceneConfig.cs interface. This class has two important methods that can make work with your own ISceneConfig instances more convinient.

```
protected void CreateInteractor\<T\>(ref Dictionary<Type, IInteractor> interactorsMap)
```
this method create and add new interactor of type T to interactorsMap.<br><br>

```
protected void CreateRepository\<T\>(ref Dictionary<Type, IRepository> repositoriesMap)
```
this method create and add new repository of type T to repositoriesMap.