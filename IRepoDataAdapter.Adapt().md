## IRepoDataAdapter.Adapt(RepoData oldRepoData)

Returns [RepoData](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepoData.cs).

You must create your own realization of this method.

---

## Example
In example new structure has new field called newField that must be added to old structure. Adapter helps to do this. Don't forget to use versions of [repositories](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs) to detect different structures.

```
public RepoData Adapt(RepoData oldRepoData) {
   var oldRepoEntity = oldRepoData.GetEntity<OldRepoEntity>();
   var newRepoEntity = new NewRepoEntity();
   newRepoEntity.intField = oldRepoEntity.intField;
   newRepoEntity.floatField = oldRepoEntity.floatField;
   newRepoEntity.newField = SomeClass.GetNewField();
   return new RepoData(oldRepoData.id, newRepoEntity, newVersion);
}
```

---

What is the [RepoEntity](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepoEntity.cs)?