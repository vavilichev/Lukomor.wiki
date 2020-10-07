## IRepository.OnCreate()

This method called by **[RepositoriesBase](https://github.com/vavilichev/UnityCodeArchitecture/wiki/RepositoriesBase.cs)** class when it created all of scene repositories. It means that you can use Game.GetRepository<T>() method in this method, because all of repositories are already created.