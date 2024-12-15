A mod is a package that can be used to edit your Roblox client like changing your icons or add more functionality using files. One way to get started is by using the Template mod inside the Mods folder. This will include a "contents" and "ExtraContent" folder, ModScript.py and a Manifest.json. If you want, you may find mods inside the [Bloxstrap Discord server.](https://discord.gg/nKjV3mGq6R)

## Setting up Manifest.json
Manifest.json is a JSON file used for data that can be determined by the bootstrap. Using this, you can define the name, version and Mod Mode Script requirements! You may use these keys here to determine what to put in your mod!

| Key | Description | Type | Example |
| --- | --- | --- | --- |
| name | This defines the name of your Mod. | str | `"My Very Own Mod!"` |
| version | This defines the current version number of your mod. | str | `"1.0.0"` |
| mod_script | This is a boolean that defines if your mod uses a Mod Mode Script or not. | bool | `true` |
| mod_script_requirements | This is a list of requirements your mod mode script needs permission for such as functions for the EfazRobloxBootstrapAPI. Some may be automatically added. | list | `["onGameDisconnected", "sendBloxstrapRPC"]` |
| needed_python_modules | This is a list of python modules that are needed and are available to all users using pip. | list | `["requests"]` |
| mod_script_supports | This defines the Efaz's Roblox Bootstrap version that the mod script supports. [Only available in v1.4.0+] | str | `"1.3.0"` |
| mod_script_end_support | This defines the last Efaz's Roblox Bootstrap version that the mod script supports. [Only available in v1.4.1+] | str | `"1.4.1"` |
| mod_script_end_support_reasoning | This defines why that the mod script end supports that version. [Only available in v1.4.1+] | str | `"The extension is now integrated inside the bootstrap!"` |
| mod_script_does_not_support_windows | This defines that the mod script does not support Windows. [Only available in v1.4.5+] | bool | `false` |
| mod_script_does_not_support_macos | This defines that the mod script does not support macOS. [Only available in v1.4.5+] | bool | `false` |
| ignore_transfer_of_files | This is a list of file names to ignore when adding the mod to the Roblox Content/ExtraControl folder. [Only available in v1.4.5+] | list | `["Abc.png", "abd.png"]` |

## Content/ExtraContent Mods
If the user has enabled the mod through Mods Manager, the system will add/overwrite contents from inside the Mod directory (excluding ModScript.py, Manifest.json and Configuration) to /Applications/Roblox/Contents/Resources/ for macOS or C:\Users\\???\AppData\Local\Roblox\Versions\version-???\ for Windows.

```/Applications/EfazRobloxBootstrap.app/Contents/Resources/Mods/Template/contents/a.png -> /Applications/Roblox/Contents/Resources/contents/a.png```

## Mod Mode Scripts
Mod Mode Scripts allow you to run Python scripts while using events from your running Roblox game or functions from the bootstrap!

### Roblox Events
These permissions are for detecting events from the Roblox logs from the RobloxFastFlagsInstaller executable. Here's a list of permissions that could be used:
| Key | Description | Providing Data | Level |
| --- | --- | --- | --- |
| onRobloxExit | Detect when Roblox closes | `str - ..` | 0 [Normal] |
| onRobloxLog | Detect every Roblox event | `dict - {"eventName": "onRobloxAppStart", "data": "..", "isLine": True}` | 3 [Dangerous] |
| onRobloxAppStart | Detect when Roblox starts | `str - [FLog::SingleSurfaceApp] initializeWithAppStarter` | 0 [Normal] |
| onRobloxAppLoginFailed | Detect when Roblox logging in fails | `str - [FLog::Warning] WebLogin authentication is failed and App is quitting` | 0 [Normal] |
| onRobloxPassedUpdate | Detect when the Roblox client passes the update check | `str - [FLog::UpdateController] Update check thread: updateRequired FALSE` | 0 [Normal] |
| onBloxstrapSDK | Detect when BloxstrapRPC is triggered | `dict - {"command": "SetRichPresence", "data": ..} - Data is unfiltered so validate "command" and "data"` | 1 [Warning] |
| onLoadedFFlags | Detect when Roblox has loaded FFlags | `str - [FLog::Output] LoadClientSettingsFromLocal` | 0 [Normal] |
| onHttpResponse | Detect when HttpResponses are ran | `str/dict - ..}` | 2 [Caution] |
| onOtherRobloxLog | Detect when an unknown Roblox log is found | `str - ..` | 3 [Dangerous] |
| onRobloxCrash | Detect when Roblox crashes | `str - RBXCRASH:` | 1 [Warning] |
| onRobloxChannel | Detect the current Roblox channel | `dict - {"channel": "LIVE"}` | 0 [Normal] |
| onRobloxTerminateInstance | Detect when Roblox is trying to terminate all open Roblox windows | `str - Roblox::terminateWaiter` | 1 [Warning] |
| onRobloxSharedLogLaunch | Detect when Roblox was closed by the module due to a shared launch | `str - "[FLog::RobloxStarter] RobloxStarter destroyed"` | 2 [Caution] |
| onRobloxLauncherDestroyed | Detect when the Roblox Launcher is destroyed | `str - "[FLog::RobloxStarter] RobloxStarter destroyed"` | 0 [Normal] |
| onGameStart | Detect when game launching is starting including Job ID, Place ID and Roblox IP | `dict - {"jobId": "00000000-0000-0000-0000-000000000000", "placeId": 0, "ip": "123.45.67.89"}` | 2 [Normal] |
| onGameLoading | Detect when Roblox is loading any server | `str - [FLog::SingleSurfaceApp] launchUGCGameInternal` | 1 [Warning] |
| onGameLoadingNormal | Detect when Roblox is loading a public server [May bug] | `dict - {"url": "..", "data": ..}` | 1 [Warning] |
| onGameLoadingPrivate | Detect when Roblox is loading a private server | `dict - {"url": "..", "data": ..}` | 2 [Caution] |
| onGameLoadingReserved | Detect when Roblox is loading a reserved server | `dict - {"url": "..", "data": ..}` | 2 [Caution] |
| onGameLoadingParty | Detect when Roblox is loading a party [Not active] | `dict - {"url": "..", "data": ..}` | 1 [Warning] |
| onRobloxVoiceChatMute | Detect when you mute your microphone during your Roblox Voice Chat | `str - RobloxAudioDevice::SetMicrophoneMute true` | 1 [Warning] |
| onRobloxVoiceChatUnmute | Detect when you unmute your microphone during your Roblox Voice Chat | `str - RobloxAudioDevice::SetMicrophoneMute false` | 1 [Warning] |
| onRobloxVoiceChatStart | Detect when Voice Chats on the client start | `str - VoiceChatSession::publishStart - JoinProfiling` | 1 [Warning] |
| onRobloxVoiceChatLeft | Detect when Voice Chats on the client end | `str - VoiceChatSession::leave` | 1 [Warning] |
| onRobloxAudioDeviceStartRecording | Allow detecting when a game audio device starts recording. | `str - RobloxAudioDevice::StartRecording` | 1 [Warning] |
| onRobloxAudioDeviceStopRecording | Allow detecting when a game audio device stops recording. | `str - RobloxAudioDevice::StopRecording` | 1 [Warning] |
| onGameAudioDeviceAvailable | Detect when Roblox has detected a new audio device | `dict - {"device_name": "Microphone", "device_uuid": "00000000-0000-0000-0000-000000000000", "device_index": 0, "connection_divisons": "1/2/3/4"}` | 1 [Warning] |
| onGameUDMUXLoaded | Detect when Roblox Server IPs are loaded | `dict - {"connected_address": "123.45.67.89", "connected_port": 1234, "connected_rcc_address": "10.23.45.6", "connected_rcc_port": 1234}` | 2 [Caution] |
| onGameTeleport | Detect when Roblox is trying to teleport | `str - [FLog::UgcExperienceController] UgcExperienceController: doTeleport: joinScriptUrl` | 1 [Warning] |
| onGameTeleportFailed | Detect when teleporting fails | `str - raiseTeleportInitFailedEvent` | 1 [Warning] |
| onGameJoinInfo | Detect when Game Join Information is loaded | `dict - {"placeId": int, "jobId": str, "username": str, "userId": int, "displayName": str, "universeId": int, "isTeleport": bool, "followUserId": int}` | 2 [Caution] |
| onGameJoined | Detect when Roblox loads a game fully | `dict - {"ip": "127.0.0.1", "port": 443}` | 0 [Normal] |
| onGameLeaving | Detect when Roblox leaves a game fully | `str - [FLog::SingleSurfaceApp] leaveUGCGameInternal` | 0 [Normal] |
| onGameDisconnected | Detect when the user disconnects from a game | `dict - {"code": 0, "message": ".."}` | 0 [Normal] |

If it says ".." for the data providing, it means it would be too long but gives point out anyway.
In order to add an event into your script, you must create a defintion/function in your script. Make sure it's discoverable as a module!
```python 
def onGameJoined(data):
    print("The user has joined a game!")
```

### Standard Permissions
These permissions are for allowing requirements from the bootstrap while letting the user know about set permission. Here's an another list of permissions that could be used:
| Key | Description | Level |
| --- | --- | --- |
| fastFlagConfiguration | Edit or view your bootstrap configuration file [Automated] | 3 [Dangerous] |
| editMainExecutable | Edit the main bootstrap executable [Automated] | 4 [Extreme] |
| editRobloxFastFlagInstallerExecutable | Edit the RobloxFastFlagInstaller executable [Automated] | 4 [Extreme] |
| editEfazRobloxBootstrapAPIExecutable | Edit the EfazRobloxBootstrapAPI executable [Automated] | 4 [Extreme] |
| editModScript | Edit ModScript.py executable [Automated] | 4 [Extreme] |
| notifications | Configure or send notifications through Bootstrap [Automated] | 1 [Warning] |
| configureModModes | Configure your mod modes [Automated] | 2 [Caution] |
| configureRobloxBranding | Configure your Roblox client's branding [Automated] | 1 [Warning] |
| importOtherModules | Import outside modules from source [Automated] | 2 [Caution] |
| runOtherScripts | Run other scripts or commands [Automated] | 2 [Caution] |
| configureDeathSounds | Configure your death sounds [Automated] | 1 [Warning] |
| configureCursors | Configure your cursors [Automated] | 1 [Warning] |
| configureAvatarMaps | Configure your avatar maps [Automated] | 1 [Warning] |
| generateModsManifest | Get information about all your installed mods [Available in v1.3.0+] | 0 [Normal] |
| displayNotification | Send notifications through the bootstrap [Available in v1.3.0+] | 1 [Warning] |
| getRobloxLogFolderSize | Get current size of the Roblox Logs folder [Available in v1.3.0+] | 0 [Normal] |
| grantFileEditing | Grant permissions to read/edit other files [Available in v1.4.3+] | 3 [Dangerous] |
| allowAccessingPythonFiles | Allow access to other Python files [Available in v1.4.5+] | 2 [Caution] |
| sendBloxstrapRPC | Send requests through Bloxstrap RPC [Available in v1.3.0+] | 2 [Caution] |
| getLatestRobloxVersion | Get the latest Roblox version [Available in v1.3.0+] | 0 [Normal] |
| getInstalledRobloxVersion | Get the currently installed Roblox version [Available in v1.3.0+] | 1 [Warning] |
| getRobloxInstallationFolder | Get the Roblox installation folder [Available in v1.3.0+] | 2 [Caution] |
| getIfRobloxIsOpen | Get if the Roblox client is open [Available in v1.3.0+] | 1 [Warning] |
| getFastFlagConfiguration | View your bootstrap configuration file [Available in v1.3.0+] | 1 [Warning] |
| setFastFlagConfiguration | Set your bootstrap configuration within executable [Available in v1.3.0+] | 2 [Caution] |
| saveFastFlagConfiguration | Edit and save your bootstrap configuration file [Available in v1.3.0+] | 2 [Caution] |
| getLatestRobloxPid | Get the current latest Roblox window's PID [Available in v1.3.0+] | 1 [Warning] |
| getOpenedRobloxPids | Get all the currently opened Roblox PIDs [Available in v1.4.5+] | 1 [Warning] |
| changeRobloxWindowSizeAndPosition | Change the Roblox Window Size and Position [Available in v1.4.6+] | 2 [Caution] |
| focusRobloxWindow | Focus the Roblox Window to the top window [Available in v1.4.6+] | 2 [Caution] |
| setRobloxWindowTitle | Set the Roblox Window Title [Windows Only] [Available in v1.4.6+] | 1 [Warning] |
| getIfRobloxLaunched | Get if Roblox has launched from the bootstrap [Available in v1.5.0+] | 0 [Normal] |

### Auto-Detected Permissions
Some permissions may be auto-detected due to keep security and would always let the user know through the Mods Manager. This is a list of permissions that may appear here:
| Key | Detection | Level |
| --- | --- | --- |
| fastFlagConfiguration | "FastFlagConfiguration.json" | 3 [Dangerous] |
| editMainExecutable | "Main.py" | 4 [Extreme] |
| editRobloxFastFlagInstallerExecutable | "RobloxFastFlagInstaller.py" | 4 [Extreme] |
| editEfazRobloxBootstrapAPIExecutable | "EfazRobloxBootstrapAPI.py" | 4 [Extreme] |
| editModScript | "ModScript.py" | 4 [Extreme] |
| importOtherModules | "importlib" | 2 [Caution] |
| runOtherScripts | "subprocess" | 2 [Caution] |
| configureModModes | "Mods" | 2 [Caution] |
| notifications | "AppNotification" | 1 [Warning] |
| configureRobloxBranding | "RobloxBrand" | 1 [Warning] |
| configureDeathSounds | "DeathSounds" | 1 [Warning] |
| configureCursors | "Cursors" | 1 [Warning] |
| configureAvatarMaps | "AvatarEditorMaps" | 1 [Warning] |

### Removed/Controlled Python Functions
Some functions are taken controlled or removed by the bootstrap in order to ensure safety. Running these may cause errors such as unable to run NoneType
| Function | Reason | Status (1.3.0 - 1.4.0) | Status (1.4.1 - 1.4.2) | Status (1.4.3+) |
| --- | --- | --- | --- | --- |
| print() | To filter messages through colors and the system. | Adds [MOD SCRIPT]: to the message | Adds [MOD SCRIPT]: to the message | Adds [MOD SCRIPT]: to the message |
| input() | To prevent pausing on the runtime. | Removed | Voided with "" | Voided with "" |
| write() | To prevent writing to outside files that would harm the user. | Removed | Empty | Empty |
| open() | To prevent writing to outside files that would harm the user. | Removed | Yields the Full Extension Configuration | Grant fully using the "grantFileEditing" permission. Otherwise, it'll yield the Full Extension Configuration |
| exec() | To prevent running code into the bootstrap's runtime. | Removed | Removed | Removed |
| eval() | To prevent running code into the bootstrap's runtime. | Removed | Removed | Removed |
| setattr() | To prevent issues with runtime. | Removed | Empty | Empty |
| `__import__()` | To prevent use of modules needed from code import. | Removed | Empty | Empty |

### EfazRobloxBootstrapAPI
The EfazRobloxBootstrapAPI is an API that Mod Mode Scripts can use for getting or setting data from the bootstrap such as FastFlagConfiguration data, store configurations, set a Discord presence using the BloxstrapRPC and more! It is automatically added as an variable during runtime as "EfazRobloxBootstrapAPI" For Visual Studio Code users, you may use the following line of code to get a reference! [You must have it opened to the EfazRobloxBootstrap folder where it contains Main.py, RobloxFastFlagInstaller.py, etc.]

> [!IMPORTANT]
> EfazRobloxBootstrapAPI is only supported on Efaz's Roblox Bootstrap v1.3.0 or above. Any other versions like v1.2.5 and below are unable to use this API.

```python 
import EfazRobloxBootstrapAPI as ERBAPI; EfazRobloxBootstrapAPI = ERBAPI.EfazRobloxBootstrapAPI()
```

### EfazRobloxBootstrapAPI.requestedFunctions
This is a variable used for communicating with the bootstrap using getattr and setattr.

> [!IMPORTANT]
> This variable was moved to head in v1.4.1+ for security purposes and now returns an empty array that is not usable for communicating. 

```python 
communicator = EfazRobloxBootstrapAPI.requestedFunctions # -> dict[EfazRobloxBootstrapAPI.Request]
```

### EfazRobloxBootstrapAPI.launchedFromBootstrap
This is a boolean variable used to indicate if the module is launched from the bootstrap or not.

```python 
launched_from_bootstrap = EfazRobloxBootstrapAPI.launchedFromBootstrap # -> bool
```

### EfazRobloxBootstrapAPI.debugMode
This is a boolean variable that is enabled if the user is on debug mode.

> [!IMPORTANT]
> This variable is only available in EfazRobloxBootstrapAPI v1.3.6+

```python 
debug_mode = EfazRobloxBootstrapAPI.debugMode # -> bool
```

### EfazRobloxBootstrapAPI.Request
This is a class used for submitting data to the bootstrap in exchange for EfazRobloxBootstrapAPI.Response

> [!IMPORTANT]
> This class was moved to head in v1.4.1+ for security purposes and now returns an empty class that is not usable for communicating. 

### EfazRobloxBootstrapAPI.Response
This is a class used for returning data back in details such as success, code, response data, etc. 

> [!IMPORTANT]
> This class was moved to head in v1.4.1+ for security purposes and now returns an empty class that is not usable for communicating. Additionally, most functions will not return this class and will return the response value instead.

| Key | Description | Type | Example |
| --- | --- | --- | --- |
| success | If the command succeeded through the bootstrap | bool | `True` |
| response | The response data the bootstrap returned | Any | `None` |
| code | This is the response code that may indicate the error or not. | int | `1` |
| timed_out | If the command timed-out after 5 seconds | bool | `False` |
| command | The command used [This may not match with the function name] | str | `displayNotification` |

### EfazRobloxBootstrapAPI.BloxstrapRichPresence
This is a class used for generating data in a BloxstrapRPC compatible format (aka JSON string)

### EfazRobloxBootstrapAPI.getPlatform(static=False)
Get the current running platform name. It may return Windows, macOS or Linux for when static is disabled. If it enabled, it will return platform.system()
```python 
platform = EfazRobloxBootstrapAPI.getPlatform(static=False)
if platform == "macOS":
    print("User is running macOS!")
elif platform == "Windows":
    print("User is running Windows!")
else:
    print("Efaz's Roblox Bootstrap is not supported by the bootstrap. How?")
```

### EfazRobloxBootstrapAPI.getFastFlagConfiguration()
Permission: getFastFlagConfiguration<br>
Level: 1 [Warning]<br>
This gets the current user's FastFlagConfiguration data.

> [!IMPORTANT]
> The following keys below are not shown due to security:

| Keys |
| --- |
| EFlagDiscordWebhookURL |

```python 
fflag_configuration = EfazRobloxBootstrapAPI.getFastFlagConfiguration()
print(fflag_configuration) # --> {"EFlagBlahBlah": True, "FFlagBlahBlah": "something"}
```

### EfazRobloxBootstrapAPI.setFastFlagConfiguration(configuration: dict, full: bool=False)
Permission: setFastFlagConfiguration<br>
Level: 2 [Caution]<br>
This sets the current user's FastFlagConfiguration data in the CURRENT running bootstrap window. This will not affect the FastFlagConfiguration.json file. The full argument means it will overwrite the full configuration if true, it will not manually add keys one at a time

```python 
response = EfazRobloxBootstrapAPI.setFastFlagConfiguration({"EFlagDiscordWebhookRobloxAppStart": True}, False) # -> Response class
```

### EfazRobloxBootstrapAPI.saveFastFlagConfiguration(configuration: dict, full: bool=False)
Permission: saveFastFlagConfiguration<br>
Level: 2 [Caution]<br>
This sets the current user's FastFlagConfiguration data through the current window AND the FastFlagConfiguration.json file. The full argument means it will overwrite the full configuration if true, it will not manually add keys one at a time

> [!WARNING]
> Unless the user has recovery tools, data overwritten by this function is non-recoverable. Therefore, please check your code and make validation checks if needed! For security, EFlags keys are not able to be saved and are ignored when tried.

```python 
response = EfazRobloxBootstrapAPI.saveFastFlagConfiguration({"EFlagDiscordWebhookRobloxAppStart": True}, False) # -> Response class
```

### EfazRobloxBootstrapAPI.displayNotification(title="Mod Script", message="A mod script message!")
Permission: displayNotification<br>
Level: 1 [Warning]<br>
This sends a notification through the bootstrap into the current user's computer depending on the OS.

```python 
response = EfazRobloxBootstrapAPI.displayNotification("Hi!", "Hello Mod Mode User!") # -> Response class
```

### EfazRobloxBootstrapAPI.generateModsManifest()
Permission: generateModsManifest<br>
Level: 0 [Normal]<br>
Get information about all the user's installed mods!

```python 
mods = EfazRobloxBootstrapAPI.generateModsManifest() # -> 
# [
#     {
#         "name": "My Very Own Mod!",
#         "id": "Template",
#         "version": "1.0.0",
#         "mod_script": True,
#         "mod_script_path": "/Applications/EfazRobloxBootstrap.app/Contents/Resources/Mods/Template/ModScript.py",
#         "manifest_path": "/Applications/EfazRobloxBootstrap.app/Contents/Resources/Mods/Template/Manifest.py",
#         "enabled": True,
#         "permissions": ["onGameDisconnected", "sendBloxstrapRPC"],
#         "python_modules": ["requests"]
#     }
# ]
```

### EfazRobloxBootstrapAPI.sendBloxstrapRPC(command: str="SetRichPresence", data: Union[EfazRobloxBootstrapAPI.BloxstrapRichPresence, dict, str]={}, disableWebhook=True)
Permission: sendBloxstrapRPC<br>
Level: 2 [Caution]<br>
This changes the current Discord Presence if found using BloxstrapRPC. If disableWebhook is enabled, the Discord webhook notification is disabled. [Original Example from Bloxstrap in Roblox Lua](https://github.com/bloxstraplabs/bloxstrap/wiki/Integrating-Bloxstrap-functionality-into-your-game#function-setrichpresence)

```python 
response = EfazRobloxBootstrapAPI.sendBloxstrapRPC("SetRichPresence", {
    "details": "Example details value",
    "state": "Example state value",
    "largeImage": {
        "assetId": 10630555127,
        "hoverText": "Example hover text"
    },
    "smallImage": {
        "assetId": 13409122839,
        "hoverText": "Example hover text"
    }
}) # -> Response class
```

### EfazRobloxBootstrapAPI.getRobloxLogFolderSize(static=False)
Permission: getRobloxLogFolderSize<br>
Level: 0 [Normal]<br>
Get the current size of the Roblox Logs folder. If static mode is enabled, it will return the size of the Logs folder in bytes. Idk why would this be useful lol.

```python 
roblox_logs_size = EfazRobloxBootstrapAPI.getRobloxLogFolderSize() # -> "1 KB"
roblox_logs_size_static = EfazRobloxBootstrapAPI.getRobloxLogFolderSize(static=True) # -> 1000
```

### EfazRobloxBootstrapAPI.getLatestRobloxVersion(channel="LIVE")
Permission: getLatestRobloxVersion<br>
Level: 0 [Normal]<br>
This pings the Roblox servers to get what's the latest Roblox version in a channel.

```python 
latest_roblox_version = EfazRobloxBootstrapAPI.getLatestRobloxVersion() # -> 
# {
#     "success": True, 
#     "client_version": "version-56269cdb46a44048", 
#     "short_version": "6470717"
# }
```

### EfazRobloxBootstrapAPI.getInstalledRobloxVersion()
Permission: getInstalledRobloxVersion<br>
Level: 1 [Warning]<br>
This gets the current Roblox version installed including the channel the user is connected to.

```python 
current_roblox_version = EfazRobloxBootstrapAPI.getInstalledRobloxVersion() # -> 
# {
#     "success": True, 
#     "isClientVersion": True, 
#     "version": "version-56269cdb46a44048", 
#     "channel": "LIVE"
# }
```

### EfazRobloxBootstrapAPI.getRobloxInstallFolder()
Permission: getRobloxInstallationFolder<br>
Level: 2 [Caution]<br>
This gets where Roblox is installed at. This may change between versions or operating systems.

```python 
current_roblox_location = EfazRobloxBootstrapAPI.getRobloxInstallFolder() # -> "/Applications/Roblox.app/"
```

### EfazRobloxBootstrapAPI.getIfRobloxIsOpen(pid="")
Permission: getIfRobloxIsOpen<br>
Level: 1 [Warning]<br>
This gets if Roblox is currently open using the following PID provided if got or using the latest open Roblox window.

```python 
is_roblox_opened = EfazRobloxBootstrapAPI.getIfRobloxIsOpen() # -> True
```

### EfazRobloxBootstrapAPI.getLatestRobloxPid()
Permission: getLatestRobloxPid<br>
Level: 1 [Warning]<br>
Get the latest Roblox window PID opened

```python 
roblox_pid = EfazRobloxBootstrapAPI.getLatestRobloxPid() # -> "6969"
```

### EfazRobloxBootstrapAPI.getOpenedRobloxPids()
Permission: getOpenedRobloxPids<br>
Level: 1 [Warning]<br>
Get all the currently opened Roblox PIDs

> [!IMPORTANT]
> This function is only available in EfazRobloxBootstrapAPI v1.4.5+

```python 
roblox_pids = EfazRobloxBootstrapAPI.getOpenedRobloxPids() # -> ["6969", "1234"]
```

### EfazRobloxBootstrapAPI.changeRobloxWindowSizeAndPosition(size_x: int, size_y: int, position_x: int, position_y: int)
Permission: changeRobloxWindowSizeAndPosition<br>
Level: 2 [Caution]<br>
Change the Roblox Window Size and Position

> [!IMPORTANT]
> This function is only available in EfazRobloxBootstrapAPI v1.4.6+

```python 
response = EfazRobloxBootstrapAPI.changeRobloxWindowSizeAndPosition(400, 300, 0, 0) # -> Response
```

### EfazRobloxBootstrapAPI.setRobloxWindowTitle(title: str)
Permission: setRobloxWindowTitle<br>
Level: 1 [Warning]<br>
Set the Roblox Window Title [Windows Only]

> [!IMPORTANT]
> This function is only available in EfazRobloxBootstrapAPI v1.4.6+

```python 
response = EfazRobloxBootstrapAPI.setRobloxWindowTitle("Roblox - Playing GUESTY") # -> Response
```

### EfazRobloxBootstrapAPI.focusRobloxWindow()
Permission: focusRobloxWindow<br>
Level: 2 [Caution]<br>
Focus the Roblox Window to the top window

> [!IMPORTANT]
> This function is only available in EfazRobloxBootstrapAPI v1.4.6+

```python 
response = EfazRobloxBootstrapAPI.focusRobloxWindow() # -> Response
```

### EfazRobloxBootstrapAPI.getIfRobloxLaunched()
Get if Roblox was launched by the bootstrap yet. [Useful for determining if Roblox is launched before interrupting the main loop]

> [!IMPORTANT]
> This function is only available in EfazRobloxBootstrapAPI v1.5.0+

```python 
is_roblox_launched = EfazRobloxBootstrapAPI.getIfRobloxLaunched() # -> False
```

### EfazRobloxBootstrapAPI.requestInput(question, prompt: str="> ")
Request an input from the user with a question [Takes effect if Roblox is not launched.]

> [!IMPORTANT]
> This function is only available in EfazRobloxBootstrapAPI v1.5.0+

```python 
response = EfazRobloxBootstrapAPI.requestInput("What's your favorite ice cream?", "> ") # -> str | None
```

### EfazRobloxBootstrapAPI.getDebugMode()
Get if the bootstrap is in Debug Mode

```python 
debug_mode = EfazRobloxBootstrapAPI.getDebugMode() # -> True
```

### EfazRobloxBootstrapAPI.getConfiguration(name="*")
Get all configurations from name "*" or one configuration from name if existing.

```python 
all_configurations = EfazRobloxBootstrapAPI.getConfiguration("*") # -> {"existing": "Woah"}
existing_configuration = EfazRobloxBootstrapAPI.getConfiguration("existing") # -> "Woah"
non_existing_configuration = EfazRobloxBootstrapAPI.getConfiguration("non_existing") # -> None
```

### EfazRobloxBootstrapAPI.setConfiguration(name="*", data=None)
Set a configuration in a name. Values must be usable in a JSON format. If the name is a "*", the data provided must be in a dictionary like `{"existing": "Woah"}` for example.

> [!IMPORTANT]
> This function is only available in EfazRobloxBootstrapAPI v1.3.6+

```python 
response = EfazRobloxBootstrapAPI.setConfiguration("existing", "Woah") # -> Response
```

### EfazRobloxBootstrapAPI.checkIfResponseClass(suspected: EfazRobloxBootstrapAPI.Response?)
Returns true if the provided value is a Response class value, otherwise returns false.

> [!IMPORTANT]
> This function is only available in EfazRobloxBootstrapAPI v1.4.1+

```python 
true_res = EfazRobloxBootstrapAPI.checkIfResponseClass(EfazRobloxBootstrapAPI.getLatestRobloxPid()) # -> True
false_res = EfazRobloxBootstrapAPI.checkIfResponseClass({"a": "b"}) # -> False
```

### EfazRobloxBootstrapAPI.printMainMessage(mes: str)
Print a message on the python console using the bootstrap.

> [!IMPORTANT]
> This function is only available in EfazRobloxBootstrapAPI v1.3.6+

```python 
EfazRobloxBootstrapAPI.printMainMessage("Hello World!") # -> None
```

### EfazRobloxBootstrapAPI.printSuccessMessage(mes: str)
Print a green message on the python console using the bootstrap. [Indicates success]

> [!IMPORTANT]
> This function is only available in EfazRobloxBootstrapAPI v1.3.6+

```python 
EfazRobloxBootstrapAPI.printSuccessMessage("Woo!") # -> None
```

### EfazRobloxBootstrapAPI.printErrorMessage(mes: str)
Print a red message on the python console using the bootstrap. [Indicates error]

> [!IMPORTANT]
> This function is only available in EfazRobloxBootstrapAPI v1.3.6+

```python 
EfazRobloxBootstrapAPI.printErrorMessage("Uh oh!") # -> None
```

### EfazRobloxBootstrapAPI.printDebugMessage(mes: str)
Print a yellow message on the python console using the bootstrap IF debug mode is enabled. [Indicates warning]

> [!IMPORTANT]
> This function is only available in EfazRobloxBootstrapAPI v1.4.0+

```python 
EfazRobloxBootstrapAPI.printDebugMessage("Wait!") # -> None
```

### EfazRobloxBootstrapAPI.printWarnMessage(mes: str)
Print a yellow message on the python console using the bootstrap. [Indicates warning]

> [!IMPORTANT]
> This function is only available in EfazRobloxBootstrapAPI v1.4.0+. For v1.3.6 Users, use EfazRobloxBootstrapAPI.printYellowMessage(mes: str)

```python 
EfazRobloxBootstrapAPI.printWarnMessage("Wait!") # -> None
```

### EfazRobloxBootstrapAPI.about()
Get basic info about the bootstrap such as version of both API and bootstrap itself!

```python 
response = EfazRobloxBootstrapAPI.about() # -> 
# {
#     "bootstrap_version": "1.3.0",
#     "api_version": "1.3.0",
# }
```

## 🍊 Page Wrote by @EfazDev 🍊