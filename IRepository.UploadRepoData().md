## IRepository.UploadRepoData(RepoData repoData)

This method helps you upload [RepoData](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepoData.cs) to the [repository](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepository.cs). See details of [RepoData.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepoData.cs).
<br>
<br>

---

### WARNING!
You can make versions support! Every repository and repoData have version variable. And if version has been changed you can adapt old version of repoData 
 to new one with [IRepoDataAdapter.cs](https://github.com/vavilichev/UnityCodeArchitecture/wiki/IRepoDataAdapter.cs) interface.
### Example
ExampleRepository.cs:
```
public override void UploadRepoData(RepoData repoData);
   if (repoData.version < this.version) {
      var oldRepoData = repoData;
      var repoDataAdapter = new ExampleRepoDataAdapter();
      var newExampleRepoData = repoDataAdapter.Adapt(oldRepoData ); // Don't forget to change version in adapter.
      this.UploadRepoData(newRepoData);
   }
   else {
      // ApplyRepoData(repoData);
   }
}
```
