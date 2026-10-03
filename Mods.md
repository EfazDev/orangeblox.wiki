A mod is a package that can be used to edit your Roblox client like changing your icons or add more functionality using files. One way to get started is by using the Template mod inside the Mods folder. This will include a "contents" and "ExtraContent" folder, ModScript.py and a Manifest.json. If you want, you may find mods inside the [Bloxstrap Discord server.](https://discord.gg/nKjV3mGq6R)

## Setting up Manifest.json
Manifest.json is a JSON file used for data that can be determined by the bootstrap. Using this, you can define the name, version and Mod Script requirements! You may use these keys here to determine what to put in your mod!

| Key | Description | Type | Example |
| --- | --- | --- | --- |
| name | This defines the name of your Mod. | str | `"My Very Own Mod!"` |
| version | This defines the current version number of your mod. | str | `"1.0.0"` |
| mod_script | This is a boolean that defines if your mod uses a Mod Script or not. | bool | `true` |
| mod_script_requirements | This is a list of requirements your mod script needs permission for such as functions for the OrangeAPI. Some may be automatically added. | list | `["onGameDisconnected", "sendBloxstrapRPC"]` |
| needed_python_modules | This is a list of python modules that are needed and are available to all users using pip. | list | `["requests"]` |
| mod_script_supports | This defines the OrangeBlox version that the mod script supports. [Only available in v1.4.0+] | str | `"1.3.0"` |
| mod_script_end_support | This defines the last OrangeBlox version that the mod script supports. [Only available in v1.4.1+] | str | `"1.4.1"` |
| mod_script_end_support_reasoning | This defines why that the mod script end supports that version. [Only available in v1.4.1+] | str | `"The extension is now integrated inside the bootstrap!"` |
| python_version | This defines the required Python version needed to run the mod script. [Only available in v2.5.0+] | str | `"3.0.0"` |
| mod_script_does_not_support_windows | This defines that the mod script does not support Windows. [Only available in v1.4.5+] | bool | `false` |
| mod_script_does_not_support_macos | This defines that the mod script does not support macOS. [Only available in v1.4.5+] | bool | `false` |
| ignore_transfer_of_files | This is a list of file names to ignore when adding the mod to the Roblox Content/ExtraControl folder. [Only available in v1.4.5+] | list | `["Abc.png", "abd.png"]` |
| is_studio_mod | This defines if the mod is used for Roblox Studio! [Only available in v2.0.0+] | bool | `true` |
| player_studio_support | This defines if this mod supports Roblox Player and Roblox Studio! [Only available in v2.0.0+ | bool | `true` |
| list_in_normal_mods | This defines if this mod should be listed on the Normal mods list (only exception will be if the mod was enabled before 2.0.0)! [Only available in v2.0.0+] | bool | `true` |

## Content/ExtraContent Mods
If the user has enabled the mod through Mods Manager, the system will add/overwrite contents from inside the Mod directory (excluding ModScript.py, Manifest.json and Configuration) to ~/Library/OrangeBlox/Versions/Roblox.app/Contents/Resources/ for macOS or C:\Users\\???\AppData\Local\OrangeBlox\Versions\???\ for Windows.

```~/Library/OrangeBlox/Mods/Template/contents/a.png -> ~/Library/OrangeBlox/Versions/Roblox.app/Contents/Resources/contents/a.png```

```{mod_folder}/contents/a.png -> {roblox_app}/contents/a.png```

## Mod Scripts
Mod Scripts allow you to run Python scripts while using events from your running Roblox game or functions from the bootstrap!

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
| onWatchdogReconnection | Detect when the Roblox Log Watchdog reconnects | `None` | 0 [Normal] |
| onGameJoined | Detect when Roblox loads a game fully | `dict - {"ip": "127.0.0.1", "port": 443}` | 0 [Normal] |
| onGameLeaving | Detect when Roblox leaves a game fully | `str - [FLog::SingleSurfaceApp] leaveUGCGameInternal` | 0 [Normal] |
| onGameDisconnected | Detect when the user disconnects from a game | `dict - {"code": 0, "message": ".."}` | 0 [Normal] |
| onGameLog | Detect when a new normal log was made from a game | `str - Any` | 2 [Caution] |
| onGameWarning | Detect when a new warning log was made from a game | `str - Any` | 2 [Caution] |
| onGameError | Detect when a new error log was made from a game | `str - Any` | 2 [Caution] |
| onRobloxOutput | Detect when a new normal log was made from Roblox | `str - Any` | 2 [Caution] |
| onRobloxWarning | Detect when a new warning log was made from Roblox | `str - Any` | 2 [Caution] |
| onRobloxError | Detect when a new error log was made from Roblox | `str - Any` | 2 [Caution] |
| onSaveRobloxChannel | Detect when Roblox has saved the client channel [v2.2.0+] | `dict - {"channel": "LIVE", "name": "com.roblox.RobloxPlayer", "baseUrl": "www.roblox.com"}` | 1 [Warning] |
| onUserLogin | Detect when the user is logged on the client [v2.2.0+] | `None` | 1 [Warning] |
| onWebSocketFailing | Detect when the Roblox websocket is beginning to fail [v2.2.0+] | `dict - {"id": 1, "err_message_1": "Error message 1", "err_message_2": "Error message 2"}` | 1 [Warning] |
| onPlayTestStart [STUDIO ONLY] | Allow detecting when you started a playtest | `dict - {"jobId": "00000000-0000-0000-0000-000000000000", "placeId": 0, "ip": "123.45.67.89"}` | 0 [Normal] |
| onStudioLoginSuccess [STUDIO ONLY] | Allow detecting when you have logged into studio successfully | `str - [FLog::StudioKeyEvents] login [end][success]` | 1 [Warning] |
| onOpeningGame [STUDIO ONLY] | Allow detecting when you loaded a place/document | `dict - {"place_identifier": "/Users/Efaz/Downloads/a.rbxl" or 0}` | 1 [Warning] |
| onExpiredFlag [STUDIO ONLY] | Allow detecting when a flag in your studio data has expired | `dict - {"flag_id": "Flag"}` | 1 [Warning] |
| onApplyingFeature [STUDIO ONLY] | Allow detecting when a feature in your studio data is loading | `dict - {"feature_id": "Beta Feature"}` | 1 [Warning] |
| onPluginLoading [STUDIO ONLY] | Allow detecting when a plugin is loading | `dict - {"plugin_id": "Plugin ID", "datamodel": "DataModel Hash ID"}` | 1 [Warning] |
| onRobloxPublishing [STUDIO ONLY] | Allow detecting when you are publishing the game | `str - [FLog::StudioTimingLog] ======== Studio Publish Place Times =======` | 1 [Warning] |
| onPlayTestDisconnected [STUDIO ONLY] | Allow detecting when you disconnect from playtesting | `None` | 1 [Warning] |
| onTelemetryLog [STUDIO ONLY] | Allow detecting studio log information | `str - Any` | 2 [Caution] |
| onClosingGame [STUDIO ONLY] | Allow detecting when you close a place/document | `str - [FLog::RobloxIDEDoc] RobloxIDEDoc::doClose` | 1 [Warning] |
| onCloudPlugins [STUDIO ONLY] | Allow detecting loading plugins from the web | `list - [11, 22, 33]` | 1 [Warning] |
| onTeamCreateConnect [STUDIO ONLY] | Allow detecting when you connect to a team connect server | `str - [FLog::StudioKeyEvents] team create connect (connection accepted)` | 1 [Warning] |
| onTeamCreateDisconnect [STUDIO ONLY] | Allow detecting when you disconnect to a team connect server | `str - [FLog::StudioKeyEvents] team create disconnect` | 1 [Warning] |
| onPluginUnloading [STUDIO ONLY] | Allow detecting when a plugin is unloading | `dict - {"plugin_id": "Plugin ID", "datamodel": "DataModel Hash ID"}` | 1 [Warning] |
| onRobloxSaved [STUDIO ONLY] | Allow detecting when Roblox has saved to Roblox | `str - [FLog::StudioTimingLog] ======== Studio Save To Cloud Times =======` | 1 [Warning] |
| onNewStudioLaunching [STUDIO ONLY] | Allow detecting when a new Roblox Studio window is created | `str - [FLog::StudioKeyEvents] launching new studio instance` | 1 [Warning] |
| onGameLoaded [STUDIO ONLY] | Detect when the Roblox Studio game fully loads | `str - [telemetryLog] TaskNames: OpenPlaceSuccess` | 1 [Warning] |
| onLostConnection [STUDIO ONLY] | Detect when you disconnect from a Roblox Studio Team Create session | `str - [FLog::TeamCreateManager] Disconnected due to Lost connection to the game server, please reconnect` | 1 [Warning] |
| onJoiningTeam [STUDIO ONLY] | Detect when you are joining a Roblox Studio Team Create session | `dict - {"placeId": int, "jobId": str, "ip": str, "port": str}` | 1 [Warning] |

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
| fastFlagConfiguration | Edit or view your bootstrap configuration file [Automated] | 3 (Dangerous) |
| configuration | Edit or view your bootstrap configuration file [Automated] | 3 (Dangerous) |
| editMainExecutable | Edit the main bootstrap executable [Automated] | 4 (Extreme) |
| editRobloxFastFlagInstallerExecutable | Edit the RobloxFastFlagInstaller executable [Automated] | 4 (Extreme) |
| editOrangeAPIExecutable | Edit the OrangeAPI executable [Automated] | 4 (Extreme) |
| editModScript | Edit ModScript.py executable [Automated] | 4 (Extreme) |
| usageOfRobloxFastFlagsInstaller | Allow access to use RobloxFastFlagsInstaller directly [Automated] | 3 (Dangerous) |
| notifications | Configure or send notifications through Bootstrap [Automated] | 1 (Warning) |
| configureModModes | Configure your mods [Automated] | 2 (Caution) |
| configureRobloxBranding | Configure your Roblox Player's branding [Automated] | 1 (Warning) |
| configureRobloxStudioBranding | Configure your Roblox Studio's branding [Automated] | 1 (Warning) |
| configureAppTranslations | Configure the bootstrap's translations [Automated] | 2 (Caution) |
| importOtherModules | Import outside modules from source [Automated] | 2 (Caution) |
| runOtherScripts | Run other scripts or commands [Automated] | 2 (Caution) |
| configureDeathSounds | Configure your player sounds [Automated] | 1 (Warning) |
| configurePlayerSounds | Configure your player sounds [Automated] | 1 (Warning) |
| configureCursors | Configure your cursors [Automated] | 1 (Warning) |
| configureAvatarMaps | Configure your avatar maps [Automated] | 1 (Warning) |
| generateModsManifest | Get information about all your installed mods | 0 (Normal) |
| generateModOrder | Get information about the install arrangement of your mods | 0 (Normal) |
| displayNotification | Send notifications through OrangeLoader | 1 (Warning) |
| getRobloxAppSettings | Get information about the Roblox client such as the logged in user, accessible policies and settings. | 2 (Caution) |
| getRobloxLogFolderSize | Get current size of the Roblox Logs folder | 0 (Normal) |
| grantFileEditing | Grant permissions to read/edit other files | 3 (Dangerous) |
| grantMaximumAbility | Grant full control to Python APIs with no sense of security. | 4 (Extreme) |
| allowAccessingPythonFiles | Allow access to other Python files | 2 (Caution) |
| sendDiscordWebhookMessage | Send messages through your Discord Webhooks | 1 (Warning) |
| sendBloxstrapRPC | Send requests through Bloxstrap RPC | 2 (Caution) |
| joinRobloxGame | Join a Roblox Game based on a Place ID! [Roblox Player Only] | 2 (Caution) |
| restartRoblox | Restart the Roblox Instance | 2 (Caution) |
| getLatestRobloxVersion | Get the latest Roblox version | 1 (Warning) |
| getInstalledRobloxVersion | Get the currently installed Roblox version | 1 (Warning) |
| getLatestOppositeRobloxVersion | Get the latest version of the opposite application (Roblox Player → Studio, Studio → Player) | 1 (Warning) |
| getOppositeInstalledRobloxVersion | Get the current version of the opposite application (Roblox Player → Studio, Studio → Player) | 1 (Warning) |
| getRobloxInstallationFolder | Get the Roblox installation folder | 2 (Caution) |
| getIfRobloxIsOpen | Get if the Roblox client is open | 1 (Warning) |
| getIfModIsEnabled | Get if a mod is enabled or not. | 1 (Warning) |
| endRoblox | End the Roblox Instance | 2 (Caution) |
| endOppositeRoblox | End the opposite of Roblox Instance (like Roblox Studio if running Roblox Player) | 2 (Caution) |
| enableMod | Enable a mod on your behalf. | 2 (Caution) |
| disableMod | Disable a mod on your behalf. | 1 (Warning) |
| getFastFlagConfiguration | Get and view your Roblox client flags | 1 (Warning) |
| setFastFlagConfiguration | Change your Roblox client flags | 2 (Caution) |
| saveFastFlagConfiguration | Change your Roblox client flags (with saving) | 2 (Caution) |
| getMainConfiguration | View your bootstrap configuration file | 1 (Warning) |
| setMainConfiguration | Set your bootstrap configuration within executable | 2 (Caution) |
| saveMainConfiguration | Edit and save your bootstrap configuration file | 3 (Dangerous) |
| getIfRobloxLaunched | Get if Roblox has launched from the bootstrap | 0 (Normal) |
| getLatestRobloxPid | Get the current latest Roblox window's PID | 1 (Warning) |
| getOpenedRobloxPids | Get all the currently opened Roblox PIDs | 1 (Warning) |
| getCurrentRobloxPid | Get the current Roblox PID connected | 1 (Warning) |
| getRobloxThumbnailURL | Get the special logo mod image URL | 0 (Normal) |
| changeRobloxWindowSizeAndPosition | Change the Roblox Window Size and Position | 2 (Caution) |
| setRobloxWindowTitle | Set the Roblox Window Title [Windows Only] | 1 (Warning) |
| setRobloxWindowIcon | Set the Roblox Window Icon [Windows Only] | 1 (Warning) |
| focusRobloxWindow | Focus the Roblox Window to the top window | 2 (Caution) |
| getIfOSSupported | Get if your operating system version is within a certain version. | 0 (Normal) |
| getIfPythonSupported | Get if your Python executable is supported. | 0 (Normal) |
| getIfConnectedToInternet | Get if your computer is connected to the internet. | 1 (Warning) |
| getIf32BitWindows | Get if your computer is 32 bit of Windows. | 0 (Normal) |
| getConnectedUserInfo | Get game user information from OrangeBlox | 1 (Warning) |
| getIfConnectedToGame | Get if you connected to a Roblox game | 0 (Normal) |
| getCurrentPlaceInfo | Get game information from internal OrangeBlox | 1 (Warning) |
| createAppLock | Create an app lock to use between mod script instances | 1 (Warning) |
| unzipFile | Gain access to unzip files that it may have access to. | 2 (Caution) |
| getRequest | Make a GET request to any website. | 1 (Warning) |
| postRequest | Make a POST request to any website. | 2 (Caution) |
| deleteRequest | Make a DELETE request to any website. | 2 (Caution) |
| reprepareRoblox | Receive the ability to restart preparation when Roblox is not opened. | 2 (Caution) |
| getConfiguration | Get data in a separate configuration | 0 (Normal) |
| setConfiguration | Store data in a separate configuration | 0 (Normal) |
| getDebugMode | Get if the bootstrap is in Debug Mode | 0 (Normal) |
| getVersion | Get the current version of itself. | 0 (Normal) |
| getName | Get the current displayed name of itself. | 0 (Normal) |
| getModScriptId | Get the current mod script id of itself. | 0 (Normal) |
| getOrangeBloxName | Get the name of OrangeBlox set! | 0 (Normal) |
| getOrangeBloxEmoji | Get the emoji set for OrangeBlox! | 0 (Normal) |
| getOrangeBloxColorAnsi | Get the ANSI color set for OrangeBlox! | 0 (Normal) |
| getOrangeBloxColorHex | Get the HEX color set for OrangeBlox! | 0 (Normal) |
| printSuccessMessage | Print a console in green (indicates success) | 0 (Normal) |
| printMainMessage | Print a console in the standard white color | 0 (Normal) |
| printColoredMessage | Print a message on the python console using an ANSI 256 bit color number. | 0 (Normal) |
| printGradientMessage | Print a message on the python console using color stops (HEX values) and an angle (useful for messages with newlines). | 0 (Normal) |
| printErrorMessage | Print a console in red (indicates an error) | 0 (Normal) |
| printYellowMessage | Print a console in a yellow text (indicates a warning) | 0 (Normal) |
| about | Get bootstrap info | 0 (Normal) |

### Auto-Detected Permissions
Some permissions may be auto-detected due to keep security and would always let the user know through the Mods Manager. This is a list of permissions that may appear here:
| Key | Detection | Level |
| --- | --- | --- |
| fastFlagConfiguration | "FastFlagConfiguration.json" | 3 [Dangerous] |
| configuration | "Configuration.json" | 3 [Dangerous] |
| editMainExecutable | "Main.py" | 4 [Extreme] |
| editRobloxFastFlagInstallerExecutable | "RobloxFastFlagInstaller.py" | 4 [Extreme] |
| editOrangeAPIExecutable | "OrangeAPI.py" | 4 [Extreme] |
| editModScript | "ModScript.py" | 4 [Extreme] |
| usageOfRobloxFastFlagsInstaller | "RobloxFastFlagsInstaller" | 3 [Dangerous] |
| notifications | "AppNotification" | 1 [Warning] |
| configureModModes | "Mods" | 2 [Caution] |
| configureRobloxBranding | "RobloxBrand" | 1 [Warning] |
| configureRobloxStudioBranding | "RobloxStudioBrand" | 1 [Warning] |
| configureAppTranslations | "Translations" | 2 [Caution] |
| importOtherModules | "importlib" | 2 [Caution] |
| runOtherScripts | "subprocess" | 2 [Caution] |
| configureDeathSounds | "DeathSounds" | 1 [Warning] |
| configurePlayerSounds | "PlayerSounds" | 1 [Warning] |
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

### OrangeAPI
The OrangeAPI is an API that Mod Scripts can use for getting or setting data from the bootstrap such as FastFlagConfiguration data, store configurations, set a Discord presence using the BloxstrapRPC and more! It is automatically added as an variable during runtime as "OrangeAPI" For Visual Studio Code users, you may use the following line of code to get a reference! [You must have it opened to the OrangeBlox folder where it contains Main.py, RobloxFastFlagInstaller.py, etc.]

> [!IMPORTANT]
> OrangeAPI is only supported on OrangeBlox v2.0.0+. Any other versions like Efaz's Roblox Bootstrap v1.5.9 or below is unable to use this API. Please use the Efaz's Roblox Bootstrap API in order to support Efaz's Roblox Bootstrap v1.3.0-v1.5.9. However, the API will no longer be supported by OrangeBlox in v2.4.0+ (in which mod scripts will automatically transform to OrangeAPI)

```python 
import OrangeAPI as orange; OrangeAPI = orange.OrangeAPI()
```

### OrangeAPI Variables
These are variables that are inside the OrangeAPI class that are usually configured by the system!

#### OrangeAPI.requestedFunctions
This is a variable used for communicating with the bootstrap using getattr and setattr.

> [!IMPORTANT]
> This variable was moved to head in v1.4.1+ for security purposes and now returns an empty array that is not usable for communicating. 

```python 
communicator = OrangeAPI.requestedFunctions # -> dict[OrangeAPI.Request]
```

#### OrangeAPI.launchedFromBootstrap
This is a boolean variable used to indicate if the module is launched from the bootstrap or not.

```python 
launched_from_bootstrap = OrangeAPI.launchedFromBootstrap # -> bool
```

#### OrangeAPI.debugMode
This is a boolean variable that is enabled if the user is on debug mode.

> [!IMPORTANT]
> This variable is only available in OrangeAPI/EfazRobloxBootstrapAPI v1.3.6+

```python 
debug_mode = OrangeAPI.debugMode # -> bool
```

### OrangeAPI Classes
These are classes inside the OrangeAPI class that are used and may be used for sending data!

#### OrangeAPI.Request
This is a class used for submitting data to the bootstrap in exchange for OrangeAPI.Response

> [!IMPORTANT]
> This class was moved to head in v1.4.1+ for security purposes and now returns an empty class that is not usable for communicating. 

#### OrangeAPI.Response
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

#### OrangeAPI.BloxstrapRichPresence
This is a class used for generating data in a BloxstrapRPC compatible format (aka JSON string)

#### OrangeAPI.DiscordWebhookField
This is a class used to represent a Discord Webhook field in a transferable format.

#### OrangeAPI.DiscordWebhookField
This is the response class used after using the unzipFile function.

### Bootstrap Information/Controls
These are functions that can be used to fetch information about the bootstrap such as OS, bootstrap version or send requests such as sending a notification or Discord Webhook notification.

#### OrangeAPI.getPlatform(static: bool=False)
Get the current running platform name. It may return Windows, macOS or Linux for when static is disabled. If it enabled, it will return platform.system()
```python 
platform = OrangeAPI.getPlatform(static=False)
if platform == "macOS":
    print("User is running macOS!")
elif platform == "Windows":
    print("User is running Windows!")
else:
    print("Efaz's Roblox Bootstrap is not supported by the bootstrap. How?")
```

#### OrangeAPI.getIfOSSupported(windows_build: int=0, macos_version: tuple=(0,0,0))
Permission: getIfOSSupported<br>
Level: 0 [Normal]<br>
Get if your operating system version is within a certain version.

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.1.0+

```python 
is_supported = OrangeAPI.getIfOSSupported(windows_build=17134, macos_version=(10,13,0)) # -> True
```

#### OrangeAPI.getIfPythonSupported(major: int=3, minor: int=13, patch: int=2)
Permission: getIfPythonSupported<br>
Level: 0 [Normal]<br>
Get if the running Python executable is supported within a version number.

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.1.0+

```python 
# Python 3.13.4
is_supported = OrangeAPI.getIfPythonSupported(3, 13, 0) # -> True

# Python 3.12.1
is_supported = OrangeAPI.getIfPythonSupported(3, 13, 0) # -> False
```

#### OrangeAPI.getIfConnectedToInternet()
Permission: getIfConnectedToInternet<br>
Level: 1 [Warning]<br>
Get if the user is connected to the internet.

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.1.0+

```python 
connected_to_internet = OrangeAPI.getIfConnectedToInternet() # -> True
```

#### OrangeAPI.unzipFile(path: str, output: str, look_for: list=[], export_out: list=[], either: bool=False, check: bool=True)
Permission: unzipFile<br>
Level: 2 [Caution]<br>
Unzip a ZIP file into a specific directory

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.1.0+

```python 
unzip_res = OrangeAPI.unzipFile("./packed.zip", "./resources") # -> OrangeAPI.UnzipResponse
```

#### OrangeAPI.getIf32BitWindows()
Get if the user is running the bootstrap on a 32 bit copy of Python for Windows.

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.1.0+

```python 
32_bit_windows = OrangeAPI.getIf32BitWindows() # -> False
```

#### OrangeAPI.about()
Get basic info about the bootstrap such as version of both API and bootstrap itself!

```python 
response = OrangeAPI.about() # -> 
# {
#     "bootstrap_version": "2.0.0",
#     "api_version": "2.0.0",
# }
```

#### OrangeAPI.getIfBootstrapSupported(needed_version: str)
Get if the provided bootstrap version number is supported within the bootstrap (Provided >= Bootstrap)!

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.0.2+

```python 
# Current Version: v2.0.2
supported = OrangeAPI.getIfBootstrapSupported("2.0.1") # -> True
not_supported = OrangeAPI.getIfBootstrapSupported("3.0.0") # -> False
```

#### OrangeAPI.requestInput(question: str, prompt: str="> ")
Request an input from the user with a question [Takes effect if Roblox is not launched.]

> [!IMPORTANT]
> This function is only available in OrangeAPI/EfazRobloxBootstrapAPI v1.5.0+

```python 
response = OrangeAPI.requestInput("What's your favorite ice cream?", "> ") # -> str | None
```

#### OrangeAPI.getDebugMode()
Get if the bootstrap is in Debug Mode

```python 
debug_mode = OrangeAPI.getDebugMode() # -> True
```

#### OrangeAPI.getStudioMode()
Get if the user launched Roblox Studio

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.0.0+

```python 
studio_mode = OrangeAPI.getStudioMode() # -> True
```

#### OrangeAPI.displayNotification(title: str="Mod Script", message: str="A mod script message!")
Permission: displayNotification<br>
Level: 1 [Warning]<br>
This sends a notification through the bootstrap into the current user's computer depending on the OS.

```python 
response = OrangeAPI.displayNotification("Hi!", "Hello Mod User!") # -> Response class
```

#### OrangeAPI.generateModsManifest()
Permission: generateModsManifest<br>
Level: 0 [Normal]<br>
Get information about all the user's installed mods!

```python 
mods = OrangeAPI.generateModsManifest() # -> 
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

#### OrangeAPI.generateModOrder()
Permission: generateModOrder<br>
Level: 0 [Normal]<br>
Get the order in which the user's mods are installed!

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.5.0+

```python 
mods = OrangeAPI.generateModOrder() # -> 
# [
#     "Template",
#     "Another Mod",
#     "Yet Another Mod"
# ]
```

#### OrangeAPI.getIfModIsEnabled(mod_name: str)
Permission: getIfModIsEnabled<br>
Level: 1 [Warning]<br>
Get if a mod is currently enabled or not!

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.3.0+

```python 
response = OrangeAPI.getIfModIsEnabled("EfazDev Mod!") # -> True
```

#### OrangeAPI.enableMod(mod_name: str)
Permission: enableMod<br>
Level: 2 [Caution]<br>
Enable a currently installed mod that hasn't been enabled yet!

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.3.0+

```python 
response = OrangeAPI.enableMod("EfazDev Mod!") # -> Response
```

#### OrangeAPI.disableMod(mod_name: str)
Permission: disableMod<br>
Level: 1 [Warning]<br>
Disable a currently installed mod that is enabled!

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.3.0+

```python 
response = OrangeAPI.disableMod("EfazDev Mod!") # -> Response
```

#### OrangeAPI.sendBloxstrapRPC(command: str="SetRichPresence", data: Union[OrangeAPI.BloxstrapRichPresence, dict, str]={}, disableWebhook=True)
Permission: sendBloxstrapRPC<br>
Level: 2 [Caution]<br>
This changes the current Discord Presence if found using BloxstrapRPC. If disableWebhook is enabled, the Discord webhook notification is disabled. [Original Example from Bloxstrap in Roblox Lua](https://github.com/bloxstraplabs/bloxstrap/wiki/Integrating-Bloxstrap-functionality-into-your-game#function-setrichpresence)

```python 
response = OrangeAPI.sendBloxstrapRPC("SetRichPresence", {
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

#### OrangeAPI.sendDiscordWebhookMessage(title: str="Message from Mod Script", description: str=None, color: int=0, fields: list[DiscordWebhookField]=[], image: str="https://obx.efaz.dev/BootstrapImages/DiscordIcon.png")
Permission: sendDiscordWebhookMessage<br>
Level: 1 [Warning]<br>
Send a Discord Webhook message to the user's Discord webhook!

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.0.0+

```python 
response = OrangeAPI.sendDiscordWebhookMessage("Hello!", "How are you today?", 65280, [OrangeAPI.DiscordWebhookField("Doing great?", "True")], "https://cdn.efaz.dev/cdn/png/logo.png") # -> Response
```

#### OrangeAPI.checkIfResponseClass(suspected: OrangeAPI.Response?)
Returns true if the provided value is a Response class value, otherwise returns false.

> [!IMPORTANT]
> This function is only available in OrangeAPI/EfazRobloxBootstrapAPI v1.4.1+

```python 
true_res = OrangeAPI.checkIfResponseClass(OrangeAPI.getLatestRobloxPid()) # -> True
false_res = OrangeAPI.checkIfResponseClass({"a": "b"}) # -> False
```

#### OrangeAPI.getRequest(url: str, headers: dict[str, str]={}, cookies: typing.Union[dict[str, str], str]={}, auth: list[str]=[], timeout: float=30.0, follow_redirects: bool=False)
Permission: getRequest<br>
Level: 1 [Warning]<br>
Make a GET request to any website and retrieve data from it.

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.1.0+

```python 
get_request = OrangeAPI.getRequest("https://api.efaz.dev").json # -> {"success": True, "message": "OK", "code": 200}
```

#### OrangeAPI.postRequest(url: str, data: typing.Union[dict, list, str], headers: dict[str, str]={}, cookies: typing.Union[dict[str, str], str]={}, auth: list[str]=[], timeout: float=30.0, follow_redirects: bool=False)
Permission: postRequest<br>
Level: 2 [Caution]<br>
Make a POST request to any website and send data to it.

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.1.0+

```python 
post_request = OrangeAPI.postRequest("https://api.efaz.dev/api/hello/welcome", "{}").json # -> 
# {
#     "success": true, 
#     "message": "Welcome!", 
#     "method": "POST", 
#     "ip-address": "###.###.###.###", 
#     "x-efazdev-api": "#######-####-####-####-############", 
#     "code": 200
# }
```

#### OrangeAPI.deleteRequest(url: str, headers: dict[str, str]={}, cookies: typing.Union[dict[str, str], str]={}, auth: list[str]=[], timeout: float=30.0, follow_redirects: bool=False)
Permission: deleteRequest<br>
Level: 2 [Caution]<br>
Make a DELETE request to any website and delete data from it.

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.1.0+

```python 
delete_request = OrangeAPI.deleteRequest("https://api.efaz.dev/api/hello/bye").json # -> 
# {
#     "success": true, 
#     "message": "Bye!", 
#     "method": "DELETE", 
#     "ip-address": "###.###.###.###", 
#     "x-efazdev-api": "#######-####-####-####-############", 
#     "code": 200
# }
```

### Roblox Information
These are functions that can be used to fetch information about Roblox such as versions and installation folder paths.

#### OrangeAPI.getRobloxLogFolderSize(static: bool=False)
Permission: getRobloxLogFolderSize<br>
Level: 0 [Normal]<br>
Get the current size of the Roblox Logs folder. If static mode is enabled, it will return the size of the Logs folder in bytes. Idk why would this be useful lol.

```python 
roblox_logs_size = OrangeAPI.getRobloxLogFolderSize() # -> "1 KB"
roblox_logs_size_static = OrangeAPI.getRobloxLogFolderSize(static=True) # -> 1000
```

#### OrangeAPI.getLatestRobloxVersion(channel: str="LIVE", binary_type: str="*")
Permission: getLatestRobloxVersion<br>
Level: 1 [Warning]<br>
This pings the Roblox servers to get what's the latest Roblox version in a channel.

```python 
latest_roblox_version = OrangeAPI.getLatestRobloxVersion() # -> 
# {
#     "success": True, 
#     "client_version": "version-56269cdb46a44048", 
#     "short_version": "6470717"
# }
```

#### OrangeAPI.getInstalledRobloxVersion()
Permission: getInstalledRobloxVersion<br>
Level: 1 [Warning]<br>
This gets the current Roblox version installed including the channel the user is connected to.

```python 
current_roblox_version = OrangeAPI.getInstalledRobloxVersion() # -> 
# {
#     "success": True, 
#     "isClientVersion": True, 
#     "version": "version-56269cdb46a44048", 
#     "channel": "LIVE"
# }
```

#### OrangeAPI.getLatestOppositeRobloxVersion()
Permission: getLatestOppositeRobloxVersion<br>
Level: 1 [Warning]<br>
Get the latest version of the opposite application (Roblox Player -> Studio, Studio -> Player)

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.0.0+

```python 
latest_opposite_roblox_version = OrangeAPI.getLatestOppositeRobloxVersion() # -> 
# {
#     "success": True, 
#     "client_version": "version-56269cdb46a44048", 
#     "hash": "6470717"
# }
```

#### OrangeAPI.getOppositeInstalledRobloxVersion()
Permission: getOppositeInstalledRobloxVersion<br>
Level: 1 [Warning]<br>
Get the current version of the opposite application (Roblox Player -> Studio, Studio -> Player)

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.0.0+

```python
current_opposite_roblox_version = OrangeAPI.getOppositeInstalledRobloxVersion() # -> 
# {
#     "success": True, 
#     "client_version": "version-56269cdb46a44048",
#     "version": "0.666.0.5566444", 
#     "channel": "LIVE"
# }
```

#### OrangeAPI.getRobloxInstallFolder()
Permission: getRobloxInstallationFolder<br>
Level: 2 [Caution]<br>
This gets where Roblox is installed at. This may change between versions or operating systems.

```python 
current_roblox_location = OrangeAPI.getRobloxInstallFolder() # -> "/Applications/Roblox.app/"
```

#### OrangeAPI.getIfRobloxIsOpen(pid: str="")
Permission: getIfRobloxIsOpen<br>
Level: 1 [Warning]<br>
This gets if Roblox is currently open using the following PID provided if got or using the latest open Roblox window.

```python 
is_roblox_opened = OrangeAPI.getIfRobloxIsOpen() # -> True
```

#### OrangeAPI.getLatestRobloxPid()
Permission: getLatestRobloxPid<br>
Level: 1 [Warning]<br>
Get the latest Roblox window PID opened

```python 
roblox_pid = OrangeAPI.getLatestRobloxPid() # -> "6969"
```

#### OrangeAPI.getOpenedRobloxPids()
Permission: getOpenedRobloxPids<br>
Level: 1 [Warning]<br>
Get all the currently opened Roblox PIDs

> [!IMPORTANT]
> This function is only available in OrangeAPI/EfazRobloxBootstrapAPI v1.4.5+

```python 
roblox_pids = OrangeAPI.getOpenedRobloxPids() # -> ["6969", "1234"]
```

#### OrangeAPI.getCurrentRobloxPid()
Permission: getCurrentRobloxPid<br>
Level: 1 [Warning]<br>
Get the current connected Roblox Pid

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.4.0+

```python 
roblox_pid = OrangeAPI.getCurrentRobloxPid() # -> "6969"
```

#### OrangeAPI.getRobloxAppSettings()
Permission: getRobloxAppSettings<br>
Level: 2 [Caution]<br>
Get information about the Roblox client such as the logged in user, accessible polciies and settings.

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.0.0+

```python 
app_settings = OrangeAPI.getRobloxAppSettings() # ->
# {
#    "success": True, 
#    "loggedInUser": {
#        "id": 1078332491, 
#        "name": "Efaazz", 
#        "under13": False, 
#        "displayName": "Efaz", 
#        "countryCode": "US", 
#        "membership": "4", 
#        "membershipActive": True, 
#        "theme": "dark"
#    }, 
#    "policyServiceResponse": {}, 
#    "appConfiguration": {}, 
#    "outputDeviceGUID": "", 
#    "robloxLocaleId": "en_us"
# }
```

#### OrangeAPI.getIfRobloxLaunched()
Get if Roblox was launched by the bootstrap yet. [Useful for determining if Roblox is launched before interrupting the main loop]

> [!IMPORTANT]
> This function is only available in OrangeAPI/EfazRobloxBootstrapAPI v1.5.0+

```python 
is_roblox_launched = OrangeAPI.getIfRobloxLaunched() # -> False
```

#### OrangeAPI.getConnectedUserInfo()
Permission: getConnectedUserInfo<br>
Level: 1 [Warning]<br>
Get game user information from OrangeBlox

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.4.0+

```python 
response = OrangeAPI.getConnectedUserInfo() # -> dict
```

#### OrangeAPI.getIfConnectedToGame()
Permission: getIfConnectedToGame<br>
Level: 0 [Normal]<br>
Get if you connected to a Roblox game

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.4.0+

```python 
response = OrangeAPI.getIfConnectedToGame() # -> bool
```

#### OrangeAPI.getCurrentPlaceInfo()
Permission: getCurrentPlaceInfo<br>
Level: 1 [Warning]<br>
Get game information from internal OrangeBlox

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.4.0+

```python 
response = OrangeAPI.getCurrentPlaceInfo() # -> dict
```

#### OrangeAPI.createAppLock(name: str="ScriptLock")
Permission: createAppLock<br>
Level: 1 [Warning]<br>
Create an app lock to use between mod script instances (where, if true, script take control, otherwise, other script instance takes control)

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.4.0+

```python 
app_lock = OrangeAPI.createAppLock("MainScriptHandling") # -> bool
```

### Roblox Controls
These are functions that can be used to control the launched Roblox window! Please know that all of these functions work for Windows but may not for macOS.

#### OrangeAPI.changeRobloxWindowSizeAndPosition(size_x: int, size_y: int, position_x: int, position_y: int)
Permission: changeRobloxWindowSizeAndPosition<br>
Level: 2 [Caution]<br>
Change the Roblox Window Size and Position

> [!IMPORTANT]
> This function is only available in OrangeAPI/EfazRobloxBootstrapAPI v1.4.6+

```python 
response = OrangeAPI.changeRobloxWindowSizeAndPosition(400, 300, 0, 0) # -> Response
```

#### OrangeAPI.setRobloxWindowTitle(title: str)
Permission: setRobloxWindowTitle<br>
Level: 1 [Warning]<br>
Set the Roblox Window Title [Windows Only]

> [!IMPORTANT]
> This function is only available in OrangeAPI/EfazRobloxBootstrapAPI v1.4.6+

```python 
response = OrangeAPI.setRobloxWindowTitle("Roblox - Playing GUESTY") # -> Response
```

#### OrangeAPI.setRobloxWindowIcon(icon: str)
Permission: setRobloxWindowIcon<br>
Level: 1 [Warning]<br>
Set the Roblox Window Icon [Windows Only]

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.0.0+

```python 
response = OrangeAPI.setRobloxWindowIcon("C:\\Users\\EfazDev\\AppData\\Local\\OrangeBlox\\Mods\\Template\\PingingRoblox.ico") # -> Response
```

#### OrangeAPI.focusRobloxWindow()
Permission: focusRobloxWindow<br>
Level: 2 [Caution]<br>
Focus the Roblox Window to the top window

> [!IMPORTANT]
> This function is only available in OrangeAPI/EfazRobloxBootstrapAPI v1.4.6+

```python 
response = OrangeAPI.focusRobloxWindow() # -> Response
```

#### OrangeAPI.reprepareRoblox()
Permission: reprepareRoblox<br>
Level: 2 [Caution]<br>
Reprepare Roblox again if not opened. It is useful if your script has changed the user's mods.

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.0.0+

```python 
response = OrangeAPI.reprepareRoblox() # -> Response
```

#### OrangeAPI.restartRoblox()
Permission: restartRoblox<br>
Level: 2 [Caution]<br>
Restart the Roblox Instance

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.5.0+

```python 
response = OrangeAPI.restartRoblox() # -> bool
```

#### OrangeAPI.joinRobloxGame(place_id: int, game_instance_id: str=None, launch_data: str="")
Permission: joinRobloxGame<br>
Level: 2 [Caution]<br>
Join a Roblox Game based on a Place ID! [Roblox Player Only]

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.5.0+

```python 
response = OrangeAPI.joinRobloxGame(place_id=4842364293, game_instance_id="e27f4a91-49a7-4dbf-be48-9b4c7b556c44") # -> bool
```

#### OrangeAPI.endRoblox(pid: str="")
Permission: endRoblox<br>
Level: 2 [Caution]<br>
End Roblox instances using a pid. [Warning, this may end the mod script after]

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.4.0+

```python 
ended_roblox = OrangeAPI.endRoblox() # -> Response
```

#### OrangeAPI.endOppositeRoblox(pid: str="")
Permission: endOppositeRoblox<br>
Level: 2 [Caution]<br>
End the opposite Roblox instances using a pid.

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.4.0+

```python 
ended_opposite_roblox = OrangeAPI.endOppositeRoblox() # -> Response
```

### Configuration
These are functions that can be used to get or save settings such as Configuration about the mod or the entire bootstrap.

#### OrangeAPI.getMainConfiguration()
Permission: getMainConfiguration<br>
Level: 1 [Warning]<br>
Get the current user's bootstrap configuration data.

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.0.1+

> [!IMPORTANT]
> The following keys below are not shown due to security:

| Keys |
| --- |
| EFlagDiscordWebhookURL |
| EFlagRobloxLinkShortcuts |

```python 
main_config = OrangeAPI.getMainConfiguration()
print(main_config) # --> {"EFlagBlahBlah": True}
```

#### OrangeAPI.setMainConfiguration(configuration: dict, full: bool=False)
Permission: setMainConfiguration<br>
Level: 2 [Caution]<br>
Set the current user's bootstrap configuration data in the CURRENT running bootstrap window. This will not affect the Configuration.json file. The full argument means it will overwrite the full configuration if true, it will not manually add keys one at a time

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.0.1+

```python 
response = OrangeAPI.setMainConfiguration({"EFlagDiscordWebhookRobloxAppStart": True}, False) # -> Response class
```

#### OrangeAPI.saveMainConfiguration(configuration: dict, full: bool=False)
Permission: saveMainConfiguration<br>
Level: 3 [Dangerous]<br>
Set the current user's bootstrap configuration data through the current window AND the Configuration.json file. The full argument means it will overwrite the full configuration if true, it will not manually add keys one at a time

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.0.1+

> [!WARNING]
> Unless the user has recovery tools, data overwritten by this function is non-recoverable. Therefore, please check your code and make validation checks if needed!

```python 
response = OrangeAPI.saveMainConfiguration({"EFlagDiscordWebhookRobloxAppStart": True}, False) # -> Response class
```

#### OrangeAPI.getFastFlagConfiguration()
Permission: getFastFlagConfiguration<br>
Level: 1 [Warning]<br>
Get the current user's Roblox Player or Studio flags.

```python 
fflag_config = OrangeAPI.getFastFlagConfiguration()
print(fflag_config) # --> {"FFlagBlahBlah": "something"}
```

#### OrangeAPI.setFastFlagConfiguration(configuration: dict, full: bool=False)
Permission: setFastFlagConfiguration<br>
Level: 2 [Caution]<br>
Set the current user's Roblox Player or Studio flags.

```python 
response = OrangeAPI.setFastFlagConfiguration({"FFlagFlag": True}, False) # -> Response class
```

#### OrangeAPI.saveFastFlagConfiguration(configuration: dict, full: bool=False)
Permission: saveFastFlagConfiguration<br>
Level: 2 [Caution]<br>
Set the current user's Roblox Player or Studio flags and save it into Configuration.json. The full argument means it will overwrite the full configuration if true, it will not manually add keys one at a time

> [!WARNING]
> Unless the user has recovery tools, data overwritten by this function is non-recoverable. Therefore, please check your code and make validation checks if needed!

```python 
response = OrangeAPI.saveFastFlagConfiguration({"FFlagFlag": True}, False) # -> Response class
```

#### OrangeAPI.getConfiguration(name: str="*")
Get all configurations from name "*" or one configuration from name if existing.

```python 
all_configurations = OrangeAPI.getConfiguration("*") # -> {"existing": "Woah"}
existing_configuration = OrangeAPI.getConfiguration("existing") # -> "Woah"
non_existing_configuration = OrangeAPI.getConfiguration("non_existing") # -> None
```

#### OrangeAPI.setConfiguration(name: str="*", data: typing.Union[None, str, dict, bool, int, float, list]=None)
Set a configuration in a name. Values must be usable in a JSON format. If the name is a "*", the data provided must be in a dictionary like `{"existing": "Woah"}` for example.

> [!IMPORTANT]
> This function is only available in OrangeAPI/EfazRobloxBootstrapAPI v1.3.6+

```python 
response = OrangeAPI.setConfiguration("existing", "Woah") # -> Response
```

#### OrangeAPI.getVersion()
Get the version of mod script from Manifest file!

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.3.1+

```python 
current_version = OrangeAPI.getVersion() # -> "1.0.0"
```

#### OrangeAPI.getName()
Get the name of mod script from Manifest file!

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.3.1+

```python 
mod_script_name = OrangeAPI.getName() # -> "Template Mod!"
```

#### OrangeAPI.getModScriptId()
Get the id of mod script used!

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.3.1+

```python 
mod_script_id = OrangeAPI.getModScriptId() # -> "Template"
```

#### OrangeAPI.getOrangeBloxName()
Get the name of OrangeBlox set!

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.4.5g+

```python 
orangeblox_name = OrangeAPI.getOrangeBloxName() # -> "OrangeBlox"
```

#### OrangeAPI.getOrangeBloxEmoji()
Get the emoji set for OrangeBlox!

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.4.5g+

```python 
orangeblox_emoji = OrangeAPI.getOrangeBloxEmoji() # -> "🍊"
```

#### OrangeAPI.getOrangeBloxColorAnsi()
Get the ANSI color set for OrangeBlox!

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.4.5g+

```python 
orangeblox_color_ansi = OrangeAPI.getOrangeBloxColorAnsi() # -> 202
```

#### OrangeAPI.getOrangeBloxColorHex()
Get the HEX color set for OrangeBlox!

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.4.5g+

```python 
orangeblox_color_hex = OrangeAPI.getOrangeBloxColorHex() # -> "#ff4b00"
```

#### OrangeAPI.getRobloxThumbnailURL(studio: bool=None)
Permission: getRobloxThumbnailURL<br>
Level: 0 [Normal]<br>
Get the Roblox Tilt Logo based on the User's Special Mods Settings

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.4.0+

```python 
roblox_thumb_url = OrangeAPI.getRobloxThumbnailURL() # -> "https://obx.efaz.dev/Mods/RobloxBrand/Original/AppIcon.png"
```

### Printing/Logging
These are functions that can be used to print messages through the main console.

#### OrangeAPI.printMainMessage(mes: str)
Print a message on the python console using the bootstrap.

> [!IMPORTANT]
> This function is only available in OrangeAPI/EfazRobloxBootstrapAPI v1.3.6+

```python 
OrangeAPI.printMainMessage("Hello World!") # -> None
```

#### OrangeAPI.printSuccessMessage(mes: str)
Print a green message on the python console using the bootstrap. [Indicates success]

> [!IMPORTANT]
> This function is only available in OrangeAPI/EfazRobloxBootstrapAPI v1.3.6+

```python 
OrangeAPI.printSuccessMessage("Woo!") # -> None
```

#### OrangeAPI.printColoredMessage(mes: str)
Print a message on the python console using an ANSI 256 bit color number.

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.0.0+

```python 
OrangeAPI.printColoredMessage("Hello World!", 202) # -> None
```

#### OrangeAPI.printGradientMessage(mes: str, color_stops: typing.List[str], angle: int=0)
Print a message on the python console using color stops (HEX values) and an angle (useful for messages with newlines).

> [!IMPORTANT]
> This function is only available in OrangeAPI v2.6.0+

```python 
OrangeAPI.printGradientMessage("Hello!\nWorld,\nEveryone!", ["#ff0000", "#00ff00", "#0000ff"], 45) # -> None
```

#### OrangeAPI.printErrorMessage(mes: str)
Print a red message on the python console using the bootstrap. [Indicates error]

> [!IMPORTANT]
> This function is only available in OrangeAPI/EfazRobloxBootstrapAPI v1.3.6+

```python 
OrangeAPI.printErrorMessage("Uh oh!") # -> None
```

#### OrangeAPI.printDebugMessage(mes: str)
Print a yellow message on the python console using the bootstrap IF debug mode is enabled. [Indicates warning]

> [!IMPORTANT]
> This function is only available in OrangeAPI/EfazRobloxBootstrapAPI v1.4.0+

```python 
OrangeAPI.printDebugMessage("Wait!") # -> None
```

#### OrangeAPI.printWarnMessage(mes: str)
Print a yellow message on the python console using the bootstrap. [Indicates warning]

> [!IMPORTANT]
> This function is only available in OrangeAPI/EfazRobloxBootstrapAPI v1.4.0+. For v1.3.6 Users, use OrangeAPI.printYellowMessage(mes: str)

```python 
OrangeAPI.printWarnMessage("Wait!") # -> None
```

## 🍊 Page Wrote by @EfazDev 🍊