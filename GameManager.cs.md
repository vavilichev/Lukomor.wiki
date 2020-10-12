GameManager - is optional MonoBehaviour object that conveniently handles game events like Pause/Unpause, Focuse/Unfocuse and Quit. To use it just place empty object to the start scene and add GameManager component. Off course you can expand it's behavior with class inherited from GameManager.

## Events
| Event Name | Description |
|------------|-------------|
| OnApplicationPausedEvent | Static event. Handled when application paused (MonoBehaviour.OnApplicationPause(true))|
| OnApplicationUnpausedEvent | Static event. Handled when application unpaused (MonoBehaviour.OnApplicationPause(false))|
| OnApplicationFocusedEvent | Static event. Handled when application focused (MonoBehaviour.OnApplicationFocuse(true))|
| OnApplicationUnfocusedEvent | Static event. Handled when application unfocused (MonoBehaviour.OnApplicationFocuse(false))|
| OnApplicationQuitEvent | Static event. Handled when application quitted (MonoBehaviour.OnApplicationQuit)|

## Methods
GameManager.OnStart()<br>
GameManager.OnApplicationPaused()<br>
GameManager.OnApplicationUnpaused()<br>
GameManager.OnApplicationFocused()<br>
GameManager.OnApplicationUnfocused()<br>
GameManager.OnApplicationQuitted()<br>

