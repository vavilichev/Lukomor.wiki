GameManager - is optional MonoBehaviour object that conveniently handles game events like Pause/Unpause, Focuse/Unfocuse and quit. To use it just place empty object to the start scene and add GameManager component. Off course you can expand it's behavior with class inherited from GameManager.

## Events
| Event Name | Description |
|------------|-------------|
| OnApplicationPausedEvent | Handled when application paused (MonoBehaviour.OnApplicationPause(true))|
| OnApplicationUnpausedEvent | Handled when application unpaused (MonoBehaviour.OnApplicationPause(false))|
| OnApplicationFocusedEvent | Handled when application focused (MonoBehaviour.OnApplicationFocuse(true))|
| OnApplicationUnfocusedEvent | Handled when application unfocused (MonoBehaviour.OnApplicationFocuse(false))|
| OnApplicationQuitEvent | Handled when application quitted (MonoBehaviour.OnApplicationQuit)|