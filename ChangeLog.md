# CHANGE LOG

## v.1.13

- New storage system (v. 3.0). Game settings data stores in the local file. Also you may store any scene data locally now. Scene local storage loads before any repository or interactor will be created. Of course if you setup this in the scene config.
- Scene config was changed. Now you add repositories and interactors that required in the scene in this scene config in editor. Just with drop down menu. Really easy.
- Also scene config has a list of UI prefabs that required in the scene. 
- RepositoriesBase and InteractorsBase became ComponentsBase<T>. Prevent code duplicatiion.
- UI architecture refactoring. Removed all *Anim.cs elements. Animator became optional part of any UIElement.
- Now static class called UI - the main class that controls whole UI. You can build UI of the scene just using UI.Build(SceneConfig) end enjoy.
- No need to inherit your own class from Game.cs any more. Whole logic was refactored and optimized. Just run Game.Run() for starting the magic. Of course set up scene configs (watch example) before it.