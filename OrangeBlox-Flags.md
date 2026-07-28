OrangeBlox flags are the configuration system that is used from OrangeBlox and originally started back in the start of Efaz's Roblox Bootstrap v1.0.0. A lot of changes of happened and this guide will give more details to tell which flag tells which. It's useful if you want to set up a configuration for OrangeBlox and loading it through Sync from Configuration.

## Flags Chart (Based on v2.6.0j)
| Flag Name | Type | Description |
|-----------|------|-------------|
| **EFlagRobloxStudioFlags** | `dict[str, Any]` | FFlags used and added when launching the Roblox Studio. |
| **EFlagRobloxPlayerFlags** | `dict[str, Any]` | FFlags used and added when launching the Roblox Player. |
| **EFlagDisableAutosaveToInstallation** | `bool` | Disables autosaving configurations to installation folders. |
| **EFlagOrangeBloxSyncDir** | `str (file path)` | Sets your OrangeBlox sync folder path. |
| **EFlagBootstrapRobloxInstallFolderName** | `str` | Names the Roblox Player Installation Folder on Windows. |
| **EFlagBootstrapRobloxStudioInstallFolderName** | `str` | Names the Roblox Studio Installation Folder on Windows. |
| **EFlagRebuildClangAppFromSourceDuringUpdates** | `bool` | Rebuild Clang apps from source code during updates. (macOS only) |
| **EFlagRebuildPyinstallerAppFromSourceDuringUpdates** | `bool` | Rebuild Pyinstaller apps from source code during updates. |
| **EFlagRebuildNuitkaAppFromSourceDuringUpdates** | `bool` | Rebuild Nuitka apps from source code during updates. |
| **EFlagInstallEfazDevECCCertificates** | `bool` | Installs EfazDev ECC Certificates to Trusted Root of Local User. |
| **EFlagDisableDeleteOtherOSApps** | `bool` | Prevents deleting other OS apps to save space in the installation folder. |
| **EFlagAvailableInstalledDirectories** | `dict[str, Any]` | Identifies directories OrangeBlox is installed to (no effect otherwise). |
| **EFlagDisableURLSchemeInstall** | `bool` | Disables URL Schemes between OrangeBlox and Roblox Clients. |
| **EFlagDisableShortcutsInstall** | `bool` | Disables creating shortcuts for OrangeBlox on Windows. |
| **EFlagRobloxBootstrapUpdatesAuthorizationKey** | `EFlagUpdatesAuthorizationKey` | Maps to the update authorization key for bootstrap. |
| **EFlagUpdatesAuthorizationKey** | `str` | Authorization key for update access on a server. |
| **EFlagEnableDebugMode** | `bool` | Enables Debug Mode in OrangeBlox. |
| **EFlagEnabledMods** | `dict[str, bool]` | Stores Mod configurations (enabled mods and hashes). |
| **EFlagEnabledModOrder** | `list` | Specifies the load order for enabled mods. |
| **EFlagMakeMainBootstrapLogFiles** | `bool` | Enables generating logs for OrangeBlox main. |
| **EFlagCompletedTutorial** | `bool` | Determines if the initial tutorial was completed. |
| **EFlagVerifyRobloxHashAfterInstall** | `bool` | Enables checking Roblox file hashes when installing. |
| **EFlagEnableDuplicationOfClients** | `bool` | Enables multi-instancing of Roblox Player. It is no longer available in v2.5.0. |
| **EFlagAllowActivityTracking** | `bool` | Enables activity tracking in OrangeBlox. |
| **EFlagDisableFastFlagInstallAccess** | `bool` | Disables editing via FFlag Installer. |
| **EFlagBootstrapUpdateServer** | `str` | Specifies which update server to use for OrangeBlox. |
| **EFlagLinkedComputerID** | `str_local` | A local unique identifier for linked computer installations. |
| **EFlagRobloxStudioEnabled** | `bool` | Enables Roblox Studio installation on OrangeBlox. |
| **EFlagRemoveRobloxAppDockShortcut** | `bool` | Removes Roblox app dock in macOS (obsolete in v2.0.0+). |
| **EFlagFreshCopyRoblox** | `bool` | Installs a fresh copy of Roblox every launch. |
| **EFlagRobloxPlayerArguments** | `str` | Arguments passed to Roblox Player when launched. |
| **EFlagRobloxStudioArguments** | `str` | Arguments passed to Roblox Studio when launched. |
| **EFlagRobloxUnfriendCheckEnabled** | `bool` | Enables background checking for unfriended users. |
| **EFlagRobloxUnfriendCheckUserID** | `int` | Roblox User ID used for Unfriend Checks. |
| **EFlagEnableSkipModificationMode** | `bool` | Pushes installing Mods into separate thread and runs Roblox almost immediately. (macOS only) |
| **EFlagDisableRobloxReinstallNeededChecks** | `bool` | Disables Roblox reinstall check (if Roblox fails within 5s). |
| **EFlagEnableMultiAutoReconnect** | `bool` | Enables Auto-connecting to Roblox games in Multi-Instance mode. (obsolete in v2.5.0+) |
| **EFlagEnableURLQuickLaunch** | `bool` | Enables quick launching Roblox instances directly from a URL. |
| **EFlagEnableCPUMemoryUsageViewer** | `bool` | Enables a message in command line for checking CPU and Memory usage. |
| **EFlagNotifyServerLocation** | `bool` | Notifies server location of the Roblox server you're connecting to. |
| **EFlagEnableDiscordRPC** | `bool` | Enables Discord Rich Presence (RPC). |
| **EFlagEnableDiscordRPCStudio** | `bool` | Enables Discord Rich Presence specifically for Roblox Studio. |
| **EFlagEnableDiscordRPCJoining** | `bool` | Allows players to join you directly via Discord RPC. |
| **EFlagShowUserProfilePictureInsteadOfLogo** | `bool` | Shows profile picture instead of the standard OrangeBlox logo in Discord RPC. |
| **EFlagShowUsernameInSmallImage** | `bool` | Shows your username when hovering over the small image on Discord RPC. |
| **EFlagAllowBloxstrapSDK** | `bool` | Enables Bloxstrap RPC support in OrangeBlox. |
| **EFlagAllowBloxstrapStudioSDK** | `bool` | Enables Bloxstrap RPC support in Roblox Studio. |
| **EFlagAllowPrivateServerJoining** | `bool` | Allows joining private servers directly via Discord RPC. |
| **EFlagUseDiscordWebhook** | `bool` | Enables Discord Webhook integration for event tracking. |
| **EFlagDiscordWebhookURL** | `str` | Specifies the URL of the Discord webhook to use. |
| **EFlagDiscordWebhookUserId** | `str` | Specific Discord User ID to ping/associate with webhook events. |
| **EFlagDiscordWebhookConnect** | `bool` | Triggers the Discord webhook when connecting to a game. |
| **EFlagDiscordWebhookDisconnect** | `bool` | Triggers the Discord webhook when disconnecting from a game. |
| **EFlagDiscordWebhookRobloxAppStart** | `bool` | Triggers the Discord webhook when the Roblox client starts. |
| **EFlagDiscordWebhookRobloxAppClose** | `bool` | Triggers the Discord webhook when the Roblox client closes normally. |
| **EFlagDiscordWebhookRobloxCrash** | `bool` | Triggers the Discord webhook if the Roblox client crashes. |
| **EFlagDiscordWebhookBloxstrapRPC** | `bool` | Enables webhook triggers for custom Bloxstrap RPC events. |
| **EFlagDiscordWebhookGamePublished** | `bool` | Triggers a webhook when a game is published via Roblox Studio. |
| **EFlagDiscordWebhookGameSaved** | `bool` | Triggers a webhook when a place is saved in Roblox Studio. |
| **EFlagDiscordWebhookShowPidInFooter** | `bool` | Shows the active Process ID (PID) in the webhook embed footer. |
| **EFlagForceReconnectOnStudioLost** | `bool` | Forces Studio to attempt reconnection if the server connection is lost. |
| **EFlagShowRunningAccountNameInTitle** | `bool` | Displays the active account username in the application title bar. (Windows only) |
| **EFlagShowRunningGameInTitle** | `bool` | Displays the currently running game name in the application title bar. (Windows only) |
| **EFlagShowDisplayNameInTitle** | `bool` | Displays the user's display name in the application title bar. (Windows only) |
| **EFlagSimplifiedEfazRobloxBootstrapPromptUI** | `bool` | Uses a simplified UI for the Bootstrap update/launch prompt. (obsolete in v2.0.0+) |
| **EFlagDisableRobloxReopenAfterRestart** | `bool` | Disable reopening Roblox after restart/sleep (macOS only) |
| **EFlagSkipEfazRobloxBootstrapPromptUI** | `bool` | Skips the Bootstrap UI prompt entirely. (obsolete in v2.0.0+) |
| **EFlagDisableBootstrapChecks** | `bool` | Disables validation and integrity checks during bootstrapper launch. |
| **EFlagDisablePythonUpdateChecks** | `bool` | Disables background checking for Python updates. |
| **EFlagDisablePythonModuleUpdateChecks** | `bool` | Disables background checking for Python module updates. |
| **EFlagDisableBootstrapCooldown** | `bool` | Disables the cooldown timer between subsequent bootstrap launches. |
| **EFlagEnableTkinterDockMenu** | `EFlagEnableGUIOptionMenus` | Points Tkinter menu settings to the primary GUI option menus flag. (macOS only) |
| **EFlagEnableGUIOptionMenus** | `bool` | Enables standard graphical user interface option menus. (macOS only) |
| **EFlagAllowFullDebugMode** | `bool` | Allows complete, unrestricted debug mode functionality. |
| **EFlagBeginMenuCursorAtStart** | `bool` | Instead of starting the selection menu pointer at the end, put it at the start. |
| **EFlagRobloxClientChannel** | `str` | Specifies the deployment channel for the Roblox Player (e.g., LIVE). |
| **EFlagDisableRobloxUpdateChecks** | `bool` | Skips checking for standard Roblox client updates. |
| **EFlagRobloxStudioClientChannel** | `str` | Specifies the deployment channel for Roblox Studio. |
| **EFlagDisableSecureHashSecurity** | `bool` | Bypasses secure file hashing and security integrity checks. (obsolete in v2.6.0h+) |
| **EFlagDisableSettingsAccess** | `bool` | Locks or disables user access to the OrangeBlox settings menu. |
| **EFlagRobloxLinkShortcuts** | `dict[str, dict[str, Any]]` | Configuration dictionary for managing Roblox Link Shortcuts. |
| **EFlagRobloxCodesigningName** | `str` | The code-signing certificate name to sign Roblox with. (macOS only) |
| **EFlagEnableMods** | `bool` | Toggle to enable or disable mods on Roblox. |
| **EFlagSelectedModScripts** | `dict[str, dict[str, Any]]` | Dictionary mapping selected mod scripts with authorized information. |
| **EFlagRemoveBuilderFont** | `bool` | Removes the standard Builder font in the Roblox client. |
| **EFlagAvatarEditorBackground** | `str` | Name for the custom Avatar Editor background mod. |
| **EFlagEnableChangeAvatarEditorBackground** | `bool` | Enables the use of custom backgrounds in the Avatar Editor. |
| **EFlagSelectedCursor** | `str` | Specifies which custom cursor to use in-game. |
| **EFlagEnableChangeCursor** | `bool` | Enables the modification of cursors. |
| **EFlagSelectedBrandLogo** | `str` | Specifies the custom brand logo to display in the client. |
| **EFlagEnableChangeBrandIcons** | `bool` | Enables custom branding and icons for Roblox. |
| **EFlagSelectedBrandLogo2** | `str` | Specifies a custom brand logo for Roblox Studio. |
| **EFlagEnableChangeBrandIcons2** | `bool` | Enables custom branding for Roblox Studio icons. |
| **EFlagShowGameNameInStatusBar** | `bool` | Displays the current game name as the Discord RPC activity name. |
| **EFlagShowStudioGameNameInStatusBar** | `bool` | Displays the active place name running in Studio as the Discord RPC activity name. |
| **EFlagUseRobloxAppIconAsShortcutIcon** | `bool` | Uses the Roblox brand icon for created shortcuts. |
| **EFlagReplaceRobloxRuntimeIconWithModIcon** | `bool` | Replaces the active runtime icon with the custom brand icon. (Windows only) |
| **EFlagSelectedPlayerSounds** | `str` | Specifies a custom sound pack to use. |
| **EFlagEnableChangePlayerSound** | `bool` | Enables modifying player sounds. |
| **EFlagDisableModsManagerAccess** | `bool` | Disables user access to the external Mods Manager UI. |
| **EFlagDisableModScriptsAccess** | `bool` | Disables user access to configure or edit Mod Scripts. |
| **EFlagDisableLinkShortcutsAccess** | `bool` | Disables user access to the Roblox Link Shortcut settings. |
| **EFlagReturnToMainMenuInstant** | `bool` | Enables instant return to the main menu instead of giving options when option is finished. |
| **EFlagRemoveCodeSigningMacOS** | `bool` | Removes code signing from the macOS app bundle. (macOS only) |
| **EFlagModScriptRequestTooFastMessage** | `bool` | Toggles the rate-limit warning popup for rapid Mod Script API requests. (obsolete) |
| **EFlagModScriptAPIRefreshTime** | `float` | Refresh interval duration (in seconds) for the Mod Script API. (obsolete in v2.5.0+) |
| **EFlagRobloxUnfriendCheckCooldown** | `int` | Cooldown time (in seconds) between automatic unfriend checks. |
| **EFlagSetDiscordRPCStart** | `int` | Unix timestamp marking for Discord RPC start argument. |
| **EFlagEndStudioPlaceWhenDisconnected** | `bool` | Automatically closes the Studio place/window if the connection drops. |
| **EFlagDisableAutoOpenOrangeBloxFromStudio** | `bool` | Prevents OrangeBlox from auto-opening when a new Studio window is launched. |
| **EFlagSpecifyPythonExecutable** | `str (file path)` | Absolute path to a specific Python executable. |
| **EFlagEnableSecretJackpot** | `bool` | Enables a hidden/easter-egg visual feature in the bootstrap UI. (macOS only) |
| **EFlagBootstrapCooldownAmount** | `int` | Duration of the bootstrap cooldown timer in seconds. (Windows only) |
| **EFlagSelectedBootstrapLanguage** | `str` | Specifies the language code (default: en) for the Bootstrap UI. |
| **EFlagUseFollowingAppIconPath** | `str (file path)` | Explicit file path to a custom application icon. |
| **EFlagEnableRoValraServerUptime** | `bool` | Enables server uptime fetching from RoValra servers. |
| **EFlagUseConfigurationWebServer** | `bool` | Enables fetching application configuration settings from a remote web server. |
| **EFlagConfigurationWebServerURL** | `str` | URL of the remote configuration web server to query. |
| **EFlagConfigurationAuthorizationKey** | `str` | Authorization key required to access the configuration web server. |
| **EFlagLimitAPIDocsLocalization** | `str` | Limits Studio API documentation to a specific language string. |
| **EFlagOverwriteUnneededStudioFonts** | `bool` | Replaces or deletes unused fonts in Studio to optimize space/memory. |
| **EFlagEnableSeeMoreAwaiting** | `bool` | Enables a see more awaiting system where it only does a few options viewing at a time. |
| **EFlagEnableLoop429Requests** | `bool` | Automatically loops and retries requests when hitting HTTP 429 (Too Many Requests). |
| **EFlagEnableEndingRobloxCrashHandler** | `bool` | Enables termination of RobloxCrashHandler. |
| **EFlagEnablePythonVirtualEnvironments** | `bool` | Uses Python virtual environments (`venv`) for package isolation. |
| **EFlagBuildPythonCacheOnStart** | `bool` | Pre-builds Python bytecode cache (`__pycache__`) heavily on startup. |
| **EFlagEnableSlientPythonInstalls** | `bool` | Installs Python silently in the background without launching a UI prompt. |
| **EFlagEnableDefaultDiscordRPC** | `bool` | Adds a Idling message to Discord RPC |
| **EFlagUseIXPFastFlagsMethod** | `EFlagUseIXPFastFlagsMethod2` | References the secondary IXP Fast Flags fetching method. (DO NOT USE THIS) |
| **EFlagUseIXPFastFlagsMethod2** | `bool` | Enables an alternative method for handling experimental IXP Fast Flags. (DO NOT USE THIS) |
| **EFlagLastModVersionMacOSCaching** | `str` | Caches the previous version of OrangeBlox installed and is used for Mods Reloading. (macOS only) |
| **EFlagRobloxChannelUpdateToken** | `str` | Token used for verifying or accessing specific Roblox client channel updates. |
| **EFlagRobloxSecurityCookieUsage** | `bool` | Allows reading, usage, or injection of Roblox security cookies (`.ROBLOSECURITY`). |
| **EFlagCustomBootstrapName** | `str` | Custom text name to display in the bootstrapper window header. |
| **EFlagCustomBootstrapEmoji** | `str` | Custom emoji displayed within the bootstrapper UI text. |
| **EFlagCustomBootstrapColor** | `str` | Custom hex color string for the bootstrapper UI accents. |
| **EFlagCustomBootstrapInternetURL** | `str` | Custom URL linked/opened via the bootstrapper interface. |
| **EFlagCustomBootstrapIconPath** | `str (file path)` | Path to a custom icon file for the bootstrapper window. |
| **EFlagUseEfazDevAPI** | `bool` | Enables usage of the EfazDev API endpoints. |

## How to add custom configurations

### Installation Folder Method (Post-Install)
Installation Folder Method is more useful for installations of OrangeBlox that are already installed. Of course, this will require the Installation folder to be existing and allowed to be stored during installation. If you didn't do that, create an Installation Folder using OrangeBlox Installer Options.

1. Go to Settings
2. Save Current Configuration using `Sync to Configuration`
3. Go to your installation folder (the folder that was used to install OrangeBlox)
4. Open the Configuration.json file using a certain editor like VS Code, Notepad, etc.
5. Following the JSON syntax, add/remove the configurations you need
6. Save the Configuration file
7. Go back to OrangeBlox and to the Settings Menu
8. Sync the configuration using `Sync from Configuration`
9. Confirm and restart OrangeBlox to fully stablize changes.
10. Done!

### Install Method (Pre-Install)
Install Method is more better for computers that are to install OrangeBlox but still contain configurations based on certain set-ups
1. Go to the Installation Folder
2. Open the Configuration.json file using a certain editor like VS Code, Notepad, etc.
3. Following the JSON syntax, add/remove the configurations you need
4. Save the Configuration file
5. Install OrangeBlox regularly with the Install.py file!
6. Done!

## Adding more to list soon!