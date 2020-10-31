**Serializable** class. Contains all information from [repository](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs) in generic view.

## Fields
| Field Name | Description |
|------------|-------------|
| id | Identificator that allows you match certain repository with this RepoData |
| version | Integer value that allows you to support version control system |
| json | Repository state in generic view ([JSON](https://en.wikipedia.org/wiki/JSON)) |

## Constructors
You can create RepoData with json value
```
public RepoData(string id, string json, int version = 1)
```
or [IRepoEntity](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepoEntity.cs) value.
```
public RepoData(string id, IRepoEntity repoEntity, int version = 1)
```

## Methods
[RepoData.GetEntity\<T\>()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepoData.GetEntity())<br>
[RepoData.ToJson()](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepoData.ToJson())