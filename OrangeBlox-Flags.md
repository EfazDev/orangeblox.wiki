OrangeBlox flags are the configuration system that is used from OrangeBlox and originally started back in the start of Efaz's Roblox Bootstrap v1.0.0. A lot of changes of happened and this guide will give more details to tell which flag tells which. It's useful if you want to set up a configuration for OrangeBlox and loading it through Sync from Configuration.

## EFlagRobloxPlayerFlags
Type: dict[str, Any] <br>
This is the FFlags that are used and added when launching the Roblox Player.

## EFlagRobloxStudioFlags
Type: dict[str, Any] <br>
This is the FFlags that are used and added when launching the Roblox Studio.

## EFlagDisableAutosaveToInstallation
Type: bool <br>
This flag is used to disable autosaving to installation folders.

## EFlagOrangeBloxSyncDir
Type: str <br>
This flag is used to set your installation folder path for OrangeBlox to recognize.

## EFlagBootstrapRobloxInstallFolderName
Type: str <br>
This flag is used to name the Roblox Player Installation Folder on Windows.

## EFlagBootstrapRobloxStudioInstallFolderName
Type: str <br>
This flag is used to name the Roblox Studio Installation Folder on Windows.

## EFlagRebuildClangAppFromSourceDuringUpdates
Type: bool <br>
This flag is used to identify if it should rebuild Clang apps from source code during updates.

## EFlagRebuildPyinstallerAppFromSourceDuringUpdates
Type: bool <br>
This flag is used to identify if it should rebuild Pyinstaller apps from source code during updates.

## EFlagRebuildNuitkaAppFromSourceDuringUpdates
Type: bool <br>
This flag is used to identify if it should rebuild Nuitka apps from source code during updates.

## EFlagInstallEfazDevECCCertificates
Type: bool <br>
This flag is used to identify if it should install EfazDev ECC Certificates to Trusted Root of Local User.

## EFlagDisableDeleteOtherOSApps
Type: bool <br>
This flag is used to identify if it should delete other OS apps to save space in the Installation folder.

## EFlagAvailableInstalledDirectories
Type: dict[str, str] <br>
This flag is used to identify which directories OrangeBlox is installed to. This flag does not bring any effect on OrangeBlox.

## EFlagDisableURLSchemeInstall
Type: bool <br>
This flag is used to disable URL Schemes between OrangeBlox and Roblox Clients.

## EFlagDisableShortcutsInstall
Type: bool <br>
This flag is used to disable making shortcuts for OrangeBlox on Windows.

## EFlagUpdatesAuthorizationKey
Type: str <br>
This flag is used to give an authorization key to give update access for a certain server.

## EFlagEnableDebugMode
Type: bool <br>
This flag is used to enable Debug Mode on OrangeBlox.

## EFlagEnabledMods
Type: dict[str, dict[str, Any]] <br>
This flag is used to store Mod configurations such as enabled mods and hashes.

## EFlagMakeMainBootstrapLogFiles
Type: bool <br>
This flag is used to enable making logs for OrangeBlox.

## EFlagCompletedTutorial
Type: bool <br>
This flag is used to determine if you have completed the tutorial at start.

## EFlagVerifyRobloxHashAfterInstall
Type: bool <br>
This flag is used to enable checking hashes on Roblox files when installing.

## EFlagEnableDuplicationOfClients
Type: bool <br>
This flag is used to enable multi-instancing of Roblox Player with OrangeBlox.

## EFlagAllowActivityTracking
Type: bool <br>
This flag is used to enable activity tracking with OrangeBlox.

## EFlagDisableFastFlagInstallAccess
Type: bool <br>
This flag is used to disable access to editing using FFlag Installer.

## EFlagBootstrapUpdateServer
Type: str <br>
This flag is used to specify which update server to use for OrangeBlox.

## EFlagRobloxStudioEnabled
Type: bool <br>
This flag is used to enable Roblox Studio with OrangeBlox.

## EFlagRemoveRobloxAppDockShortcut
Type: bool <br>
This flag is used to remove the Roblox app dock in macOS. This is not needed much anymore since Vanilla Roblox support was removed.

## EFlagFreshCopyRoblox
Type: bool <br>
This flag is used to enable installing a fresh copy of Roblox every launch.

## EFlagRobloxPlayerArguments
Type: str <br>
This flag is used to give arguments to Roblox Player when launched.

## EFlagRobloxStudioArguments
Type: str <br>
This flag is used to give arguments to Roblox Studio when launched.

## EFlagRobloxUnfriendCheckEnabled
Type: bool <br>
This flag is used to enable Unfriend Checks.

## EFlagRobloxUnfriendCheckUserID
Type: int <br>
This flag is used for which Roblox user to check friends on.

## EFlagEnableSkipModificationMode
Type: bool <br>
This flag is used to enable Skip Modification Mode of which it pushes installing Mods into a separate thread and run Roblox almost immediately.

## EFlagDisableRobloxReinstallNeededChecks
Type: bool <br>
This flag is used to disable Roblox Reinstall Needed Checks of which if Roblox doesn't launch in the first 5 seconds, it would reinstall Roblox.

## EFlagEnableMultiAutoReconnect
Type: bool <br>
This flag is used to enable Auto-connecting to Roblox games in Multi-Instance mode.

## EFlagNotifyServerLocation
Type: bool <br>
This flag is used to enable notifying you of the server location of the Roblox server you're trying to connect to.

## EFlagVerifyRobloxHashAfterInstall
Type: bool <br>
This flag is used to enable checking hashes on Roblox files when installing.

## EFlagEnableDiscordRPC
Type: bool <br>
This flag is used to enable Discord RPC.

## EFlagEnableDiscordRPCJoining
Type: bool <br>
This flag is used to enable the ability for players to join you through your Discord RPC.

## EFlagShowUserProfilePictureInsteadOfLogo
Type: bool <br>
This flag is used to enable showing your profile picture on your Discord RPC.

## EFlagShowUsernameInSmallImage
Type: bool <br>
This flag is used to enable showing your username on your Discord RPC when hovering the small image.

## EFlagAllowBloxstrapSDK
Type: bool <br>
This flag is used to enable Bloxstrap SDK support for OrangeBlox.

## EFlagAllowBloxstrapStudioSDK
Type: bool <br>
This flag is used to enable Bloxstrap SDK support in Roblox Studio.

## EFlagAllowPrivateServerJoining
Type: bool <br>
This flag is used to enable the ability of users to join your private servers using Discord RPC.

## EFlagUseDiscordWebhook
Type: bool <br>
This flag is used to enable using Discord Webhooks with OrangeBlox.

## EFlagDiscordWebhookURL
Type: str <br>
This flag is used to specify which Discord webhook to use.

## More coming soon!