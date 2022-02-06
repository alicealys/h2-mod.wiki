# Introduction

This is the documentation for H2-Mod's UI scripting API  
The API is in some ways similar to [IW6x](https://github.com/XLabsProject/iw6x-client)' scripting API so if anything isn't clear enough you can check out [their wiki](https://github.com/XLabsProject/iw6x-client/wiki/Scripting)

# File structure
All scripts need to be placed in the `./scripts` folder in your Call of Duty Modern Warfare 2 Campaign Remastered installation folder.  
You will need to create a folder for your script, for example `my_script`. The main entrypoint is always the `__init__.lua` file in there.

The structure should be like this:

```
Call of Duty Modern Warfare 2 Campaign Remastered
├── scripts
│   ├── my_script
│   │   ├── __init__.lua
│   │   └── other_script.lua
│   ├── my_next_script
│   │   ├── __init__.lua
│   │   └── script.lua
└── h2-mod.exe
```

To load another script, you can use the `include` function.  
If you want tofor example include `other_script.lua`, use it like this:

```lua
include("other_script")
-- [...]
```

# UI Events

You can listen to UI events like this:

| Name | Arguments | Targets | Description |
| --- | --- | --- | --- |
| keydown | *int* keynum | Fired when a key is pressed |
| keyup | *int* keynum | Fired when a key is released |
| keypress | *string* key |Fired when a printable key is typed |
| http_request_done | *int* id, *bool* valid, *string* data | Fired when an http request is done |
| http_request_progress | *int* id, *int* progress, *int* total | Fired every 100ms for an http request |

Example

```lua
game:onnotify("keydown", function(keynum)
    print(keynum)
end)
```

# Global functions

Global functions can be executed through the 'game' object

| Name | Description |
| --- | --- |
| *void* executecommand(*string* command) | Executes a console command |
| *listener* onframe(*function* callback) | Executes the callback every render frame |
| *listener* ontimeout(*function* callback, int milliseconds) | Executes the callback after the specified amount of time |
| *listener* oninterval(*function* callback, int milliseconds) | Executes the callback every time the specified amount of time passes |
| *listener* onnotify(*string* event, *function* callback) | Add a global event listener |
| *listener* onnotifyonce(*string* event, *function* callback) | Add a volatile global event listener |
| *listener* notify(*string* event, *(string\|int)* ...args) | Dispatch a global event |
| *bool* isingame() | Returns true if in game |
| *string* getdvar(*string* name) | Gets a dvar as a string |
| *int* getdvarint(*string* name) | Gets a dvar as an integer |
| *float* getdvarfloat(*string* name) | Gets a dvar a float |
| *void* setdvar(*string* name, *string* value) | Sets a dvar value |
| *table* getwindowsize() | Returns the game's window size |
| *void* playmenuvideo(*string* video) | Sets the background cinematic for the main menu |
| *string* sharedget(*string* key) | Get a global key value |
| *string* sharedset(*string* key, *string* value) | Set a global key value |
| *void* sharedclear() | Clear global shared table |
| *table* assetlist(*string* assetname) | Returns a table with the list of the assets of specified type |
| *string* getweapondisplayname(*string* weapon) | Returns a weapon's display name |
| *string* getloadedmod() | Get the current loaded mod |
| *int* httpget(*string* url) | Create an http request, returns the request's id |
| *int* httpgettofile(*string* url, *string* path) | Create an http request that will save data to a file, returns the request's id |
| *string* sha(*string* data) | Returns calculated SHA1 hash for the provided data |
| *string* environment() | Returns the git environment |
| *string* binaryname() | Returns the current process' base name |
| *string* relaunch() | Relaunches the process |
| *bool* isdebugbuild() | Returns true if in debug build |

# Player

| Name | Attribute |
| --- | --- |
| *void* notify(*string* event, *(string|int)* ...args | Notifies the player entity in the GSC VM |

Example:  
```lua
-- [...]

player:notify("my_event", "arg1")
```

# Interacting with the HKS VM

You can call any of the functions/methods used in the game's LUI scripts (which you can find [here](https://github.com/fedddddd/h2-dump/tree/main/ui/lui) either through the `luiglobals` object (which contains all of the global objects of the HKS VM) or through the exposed `LUI`, `Engine`, `Game`, `CoD` objects.  
Alternatively you can expose every member of `luiglobals` globally using this small piece of code:

```lua
setmetatable(_G, {
    __index = function(t, k)
        return rawget(_G, k) or luiglobals[k]
    end
})
```

By doing this you can basically copy and paste the decompiled LUI scripts and they will work just fine.  
Example:

```lua
function mymenu(a1)
    local menu = LUI.MenuTemplate.new(a1, {
        menu_title = "MY AWESOME MENU",
        exclusiveController = 0,
        menu_width = 240,
        menu_top_indent = LUI.MenuTemplate.spMenuOffset,
        showTopRightSmallBar = true
    })
    
    local button = menu:AddButton("BUTTON NAME", function()
        print("Button clicked")
    end, nil, true, nil, {
        desc_text = "BUTTON DESCRIPTION"
    })

    menu:AddBackButton(function(menu)
        Engine.PlaySound(CoD.SFX.MenuBack)
	LUI.FlowManager.RequestLeaveMenu(menu)
    end)

    LUI.Options.InitScrollingList(menu.list, nil)
    menu.optionTextInfo = LUI.Options.AddOptionTextInfo(menu)

    return menu
end

LUI.MenuBuilder.m_types_build["my_awesome_menu"] = mymenu
```

Executing `lui_open my_awesome_menu` will open the menu.

# Built-in function list

Here is a complete list of all the game's LUI functions grouped by category.  
Note that the functions of the **Game** category only exist when in game

## Global

* ConstructLUIElement
* DebugPrint
* Rotate
* Zoom
* UndoLastTransformation
* RegisterMaterial
* RegisterAndCacheMaterial
* RegisterFont
* ProjectRootCoordinate
* GetMaterialDimensions
* GetHtmlDimensions
* GetTextDimensions
* GetTextDimensions2
* DrawRectangle
* DrawText
* SaveBlur
* GetFontPixelHeight
* SetHudMotionEntity

## Engine

* OpenOldMenu
* PlaySound
* StopSound
* FadeSound
* IsSoundPlaying
* PlayMusic
* StopMusic
* FadeMusic
* FlashFade
* GetLuiInUse
* SetLuiInUse
* GetLuiRoot
* GetLuiRootScale
* GetAspectRatio
* AddKeyCatcherSubscriber
* RemoveKeyCatcherSubscriber
* WatchDvar
* StopWatchingDvar
* GetDvarHash
* GetDvarString
* GetDvarInt
* GetDvarFloat
* GetDvarBool
* GetDvarEnumNext
* GetDvarEnumPrev
* GetDvarEnumList
* GetDvarType
* SetDvarFromString
* SetDvarString
* SetDvarInt
* SetDvarFloat
* SetDvarBool
* SetSystemLink
* SetOnlineGame
* SetSplitScreen
* GetSystemLink
* GetOnlineGame
* GetSplitScreen
* GetTimeUTC
* GetTimeMsecs
* MarkLocalized
* Localize
* LocalizeLong
* IsEliteAppAvailable
* AreThereNewEliteItems
* IsNetworkConnected
* IsUserSignedIn
* IsUserSignedInToLive
* IsUserSignedInForCommerce
* IsUserAGuest
* IsProfileSignedIn
* IsControllerInUse
* UserCanPlayOnline
* UserIsGuest
* UserCanAccessMPLiveMenu
* UserCanAccessSystemLinkMenu
* UserOnlineDataFetched
* OfflineProfileCanSave
* LocalClientProfileCanSave
* OfflineProfileIsSelected
* AllSplitscreenProfilesSignedIn
* AllSplitscreenProfilesCanSave
* AllSplitscreenPlayersInParty
* UserWithoutOfflineProfile
* UserCanAccessStore
* UserCanAccessFriendsList
* GetProfileBitfieldData
* SetProfileBitfieldData
* AddAchievement
* EnumerateContent
* Content_IsEnumerationDone
* CheckSPEntitlements
* SendSPMatchData
* GetProfileData
* SetProfileData
* NeedToDeleteSaveData
* DeleteProfile
* DeleteSave
* PlayerStart
* RetrySaveData
* ClearSaveDataErrors
* CanViewClanTags
* IsUserUGCRestricted
* IsAnyUserUGCRestricted
* IsChatRestricted
* SetUiHasNoVisibleChatUserInfo
* GetCustomClanTag
* GetFormattedTag
* SetAndEnableCustomClanTag
* ClearCustomClanTag
* SetProfileDataInitGameMode
* SetProfileDataUseEliteClanTag
* GetProfileDataUseEliteClanTag
* SetIntroMovieViewed
* GetIntroMovieViewed
* GetClientMatchData
* ResetStatsConfirm
* ResetStatsCancel
* HasSaveDevice
* CheckPlayerData
* GetPlayerDataRecentUnlocks
* GetPlayerData
* SetPlayerData
* DoWeHaveStats
* GetPlayerDataMPXP
* SetPlayerCostumeFieldUpdate
* GetCombatRecordWeaponStatsData
* GetScoreStreaksStatsData
* SetOperationsDeadline
* GetOperationsDeadline
* CheckOperationsDeadline
* ToggleInvertedPitch
* IsPitchInverted
* ToggleRumble
* ToggleLean
* ToggleAutoWeaponSwitch
* ToggleAutoMantle
* SetSubtitlesEnabled
* SubtitlesEnabled
* ToggleInvertedFlightPitch
* IsFlightPitchInverted
* ToggleAutoAim
* ToggleRenderColorBlind
* ForceSelectSaveDevice
* MenuDvarsSetup
* MenuDvarsFinish
* GetTimePlayed
* SetGameMode
* TableLookup
* TableLookupFromStart
* TableLookupByRow
* TableLookupGetRowNum
* TableGetRowCount
* UsesMouseCursor
* Exec
* ExecFirstClient
* ExecNow
* StartZombies
* StartMultiplayer
* StartStorePage
* StartMultiplayerIW
* StartSingleplayerIW
* StartSquadVsSquad
* StartSurvival
* StartSingleplayer
* SetBackgroundVideo
* PlayMenuVideo
* StopMenuVideo
* PauseMenuVideo
* IsVideoPaused
* IsVideoFinished
* IsVideoPlaying
* InLoadingScreen
* IsConsoleGame
* ClearError
* ResolveError
* ReportMemory
* SetOldLocalVarInt
* SetOldLocalVarBool
* SetOldLocalVarString
* IsMultiplayer
* IsCoreMode
* IsSurvivalMode
* IsCoopMPMode
* IsAliensMode
* IsSquadVsSquadMode
* IsGoliathMode
* GetCurrentCoDPlayMode
* SwitchToCoreMode
* IsPS3
* IsPS4
* IsVita
* IsXbox360
* IsPCCG
* IsCurrentGen
* IsXB3
* IsPC
* IsPCApp
* IsPCDesktop
* IsPS4Controller
* CorruptSaveGame
* CanResumeGame
* GetIString
* IsItemUnlocked
* IsGuidUnlocked
* SetUI3DWindows
* GetUI3DWindowAspectRatio
* LUICoordsFromUI3DCoords
* AllLocalClientsInactive
* GetSignedInAsController
* GetFirstActiveController
* MakeLocalClientActive
* MakeLocalClientInactive
* HasActiveLocalClient
* IsActiveLocalClientPrimary
* GetMaxControllerCount
* InFrontend
* InLobby
* HasSnapshot
* IsDevelopmentBuild
* IsWaitingForOnlineServices
* AntiCheatBanCheck
* AntiCheatIsFeatureBanned
* CacheUserDataForController
* OpenScreenKeyboard
* CloseScreenKeyboard
* IsProfanity
* TriggerVirtualKeyboardCallback
* Quit
* Exit
* UserGroupsAllowed
* CollectGarbage
* IsUsingExplicitDeletes
* SetUsingScrollbar
* GetKeyBindingLocalizedString
* GetDisplayHeight
* GetDisplayWidth
* GetStatsGroupForGameMode
* GetMaterialAspectRatio
* BindKey
* GetBinding
* SetRecommended
* DepthFromViewZ
* DepthFromClipPlane
* GetWeaponStartAmmo
* GetWeaponClipSize
* GetOffhandWeaponClipSize
* GetLootWeaponBaseName
* DoesWeaponSupportAttachment
* GetRankName
* EmblemsEnabled
* GetItemLockState
* GetItemLockStateByItemRef
* GetOverflowLootGuid
* SetOverflowLootGuid
* LookupStatsTableColumnForGUID
* LookupCostumeTableColumnForGUID
* LookupCostumeOverrideTableColumnForGUID
* GetItemGUIDFromReference
* GetRawItemGUID
* Inventory_GetItemQuantity
* Inventory_GetAllItems
* Inventory_GetArmoryItems
* Inventory_GetArmorySlotsUsed
* Inventory_ClearNewFlag
* Inventory_GetNewItems
* Inventory_GetItemRarity
* Inventory_PurchaseItem
* Inventory_IsPawnableItem
* Inventory_ConvertItemToXP
* Inventory_CrushItem
* Inventory_CrushDuplicateItems
* Inventory_HasDuplicateItemsToCrush
* Inventory_ConsumeItem
* Inventory_GetDoubleXPExpiryDuration
* Inventory_GetDoubleLPExpiryDuration
* Inventory_GetItemExpirationType
* Inventory_GetItemExpiryDuration
* Inventory_GetItemExpirationDateTime
* Inventory_GetItemTypeByReference
* Inventory_GetItemTypeByGuid
* Inventory_AcknowledgeExpiredItemsWrapper
* Inventory_GetExpiredItemsWrapperIDs
* Inventory_GetExpiredItemsWrapperData
* Inventory_IsItemLootRoll
* Inventory_HasEntitlement
* Inventory_ClearPlayerInventory
* Inventory_IsItemUsableForPlayer
* Loot_OpenSupplyDrop
* Loot_FakeOpenSupplyDrop
* Loot_GetSupplyDropPrice
* Loot_GetSupplyDropCount
* Loot_MarkSupplyDropOpened
* Loot_GetUnviewedSupplyDrop
* Loot_HasUnviewedSupplyDrop
* Loot_CanClaimItemSetReward
* Loot_ClaimItemSetReward
* Loot_GetItemSets
* Loot_GetDailyReward
* Loot_GetNextDailyReward
* Loot_TimeUntilNextDailyReward
* Loot_GetWeeklyReward
* Loot_SetDailyRewardViewed
* Loot_SetWeeklyRewardViewed
* BBPrint
* GetBytesFree
* GetHighestDifficultyForLevel
* SupportsDefaultMenu
* IsXenonDownloadedTitle
* IsXenonDiscContentAvailable
* IsXenonDiscContentPackageAvailable
* InstallXenonDiscContent
* SetXenonDiscContentInstalled
* CancelInstallXenonDiscContent
* InstallXenonDiscContentStatus
* DownloadXenonDiscContent
* IsDownloadingXenonDiscContent
* SetSaveExecOnSuccess
* ExecWithResolve
* ClearCompletionResolve
* IsGamepadEnabled
* HasSpeechFeature
* IsSpeechActiveLanguageSupported
* SpeechEnable
* IsSpeechEnabled
* SpeechEnableGrammar
* IsSpeechGrammarEnabled
* SpeechNotify
* SpeechEmitKeyPressAndRelease
* SpeechListGrammars
* SpeechListEvents
* SetActiveMenu
* GetUsernameByController
* GetXUIDByController
* HasAcceptedInvite
* GetPlayerIntelIsFound
* GetPlayerObjectivePositions
* WriteSave
* SaveDelay
* SaveComplete
* SaveRevert
* IsSaveAvailable
* TogglePause
* DismissControllerRemovedPopup
* GetPauseMenuObjectives
* StripTextLocs
* ToUpperCase
* GetBuildNumber
* GetMilliseconds
* GetCurrentDayMonthYear
* GetCurrentYear
* GetFormattedDate
* GetFormattedDateTime
* GetFormattedDateTimeForEvent
* GetFormattedTime
* GetCurrentFormattedDateTime
* FormatTimeHoursMinutesSeconds
* FormatTimeDaysHoursMinutesSeconds
* FormatTimeDaysHoursMinutesSecondsTight
* FormatTimeDaysHoursMinutesTight
* MaxLocalClientCount
* AnyContentDamaged
* UsingStreamingInstall
* StreamingInstallMap
* StreamingCheckInstall
* StreamingIsFullyInstalled
* GetCurrentLanguage
* IsCurrentLanguageJapanese
* AcceptInvite
* DeclineInvitation
* JoinSplitScreenParty
* LeaveSplitScreenParty
* AllowOnline
* IsSpecialRegion
* ClearMatchData
* ConfirmXB3UserProfileChange
* IgnoreXB3UserProfileChange
* PopupClosed
* CanVidRestart
* GetAmtPurchasedArmorySlots
* PartyMemberMissingMapPack
* PartyMissingMapPacks
* PartyEveryoneHasMap
* ControllerHasMap
* AnyoneHasSeasonPass
* AnyoneHasSpecificDLCPack
* CheckSatus
* DLC_CanPurchase
* DLC_CanPurchasePackName
* DLC_GetPackName
* ShowPSPlusUpsell
* ShowXB3GoldUpsell
* GetControllerForLocalClient
* ActivityFeedWriteInGamePost
* ComScoreRecordEvent
* MarketingGetMessage
* MarketingReportMessageViewed
* MarketingClearMessage
* MarketingClearLocation
* MarketingRefreshMessages
* SetStoreEnterTimestamp
* GetUpsellMenuViewTime
* SetUpsellMenuOpenTimestamp
* GetUpsellMenuOpenTimestamp
* SetUpsellMenuCloseTimestamp
* ShowPsStoreIcon
* HidePsStoreIcon
* CloseInGameStore
* OpenPlatformStoreForProduct
* CacheMaterial
* ClearCachedAssets
* CacheCharacterCamos
* AnyoneHasBadReputation
* ToggleAimAssistLockon
* ToggleAimAssistSlowdown
* ToggleExoShieldHold
* SetLobbyPresence
* Help
* ForceUpdateArenas
* IsMainThread
* IsRightToLeftLanguage
* IsAsianLanguage
* ShouldPromptForLanguage
* GetSupportedLanguages
* SetLanguage
* IsLanguageChoiceAllowed
* ShouldShowSubtitlesOption
* GetChallengeState
* GetChallengeProgress
* GetEstimatedVRAMUsageFromUISettingsMB
* GetAvailableTextureMemMB
* HasNoDedicatedVRAM
* ShouldWarnLowVRAM
* GetAdapterList
* GetMonitorList
* GetModeList
* GetRefreshRateList
* GetVSyncControlDisable
* GetDisplayDriverMeetsMinVer
* GetRankedPromotionSlot
* GetServerType
* GetGavelMessages
* SetGavelMessagesSeen
* GetRenderResolutionOptions
* SetNpPlusNotifyAsyncMultiplay
* HaveCustomizedIOTD
* GetEmblemCompositeImageFromPCache
* PopupErrorOnBlockedClanTag
* HasZombieDlc
* PlatformXUIDToHexXUID
* InsertNumericDelimiters
* GetAnyNewCACItemBreadcrumbState
* GetNewItemCategoryBreadcrumbState
* GetNewItemSubCategoryBreadcrumbState
* GetNewItemBreadcrumbState
* SetNewItemBreadcrumbState
* ShouldGrantCSDReward
* GameDVRProhibitSharePlayScreen
* GameDVRProhibitRecording
* GameDVRProhibitScreenshots
* SystemRestart
* HasAcceptedEULA
* AcceptEULA
* WantsDisplayKillstreakCounter
* DisplayKillstreakCounterToggle
* WantsDisplayMedalSplashes
* DisplayMedalSplashesToggle
* ShouldDisplayWeaponEmblems
* DisplayWeaponEmblemsToggle
* GetNATPort
* ShouldDisplayTimebombMessage
* IsDepotEnabled
* IsCODAccountEnabled
* SetCODAccountDebounce
* ChangeController
* ResetControllerChange
* ApplyHDRProfileValues

## Game

* GetTime
* GetPlayerHealth
* GetPlayerMaxHealth
* IsEmpJammed
* IsThermalVisionOn
* GetCompassAlpha
* GetInvalidCmdHintAlpha
* GetInvalidCmdHintWidth
* GetShellShockBlendTime
* GetFlashbangedRemainingTime
* GetPlayerShotCount
* GetSignatureShotCount
* GetPlayerClipAmmo
* GetPlayerPrimaryClipAmmo
* GetPlayerMaxClipAmmo
* GetPlayerPrimaryMaxClipAmmo
* GetPlayerStockAmmo
* GetPlayerPrimaryStockAmmo
* GetPlayerMaxStockAmmo
* GetPlayerClipLowAmmoThreshold
* GetPlayerIsDualWielding
* GetPlayerFragAmmo
* GetPlayerSmokeAmmo
* GetActionSlotIsSelected
* GetPlayerFragMaterial
* GetPlayerSmokeMaterial
* GetPlayerFragWeapon
* GetPlayerSmokeWeapon
* CheckWeapLockBlink
* CheckWeapLockAttackTop
* CheckWeapLockAttackDirect
* CheckPlayerMiscInput
* CheckPlayerAttackButton
* CheckWeaponJitter
* GetPlayerStance
* GetPlayerMelee
* GetPlayerActionSlotMaterial
* GetPlayerActionSlotAmmo
* GetPlayerActionSlotShowAmmo
* GetPlayerActionSlotActive
* GetPlayerActionSlotWeaponId
* GetPlayerVectors
* GetJavelinActive
* GetTurretFov
* GetPlayerWeaponDisplayName
* GetPlayerWeaponAttachmentsDisplayName
* GetPlayerWeaponName
* GetPlayerWeaponBaseName
* GetPlayerWeaponGreebleName
* IsWeaponAltModeUsable
* AnyUnderbarrelWeaponEquipped
* IsWeaponInAltMode
* IsWeaponReloading
* IsWeaponSwitching
* IsWeaponDropping
* IsWeaponAutoReload
* PlayerADS
* PlayerViewPitch
* PlayerViewYaw
* PlayerViewRoll
* PlayerViewPitchRatioInClampRange
* PlayerViewYawRatioInClampRange
* PlayerViewPitchClampRange
* PlayerViewYawClampRange
* PlayerReticleZoom
* PlayerOnTurret
* PlayerOnLadder
* PlayerDrivingVehicle
* PlayerIsSprinting
* PlayerIsUsingUnderbarrelGl
* GetWeaponAltModeMaterial
* GetWeaponAltModeAmmo
* GetCrosshairColor
* GetPlayerGroundSurfaceType
* GetPlayerWeaponClass
* GetPlayerWeaponPrimaryFireType
* GetPlayerWeaponClipType
* IsWeaponOverheated
* IsStockAmmoHidden
* GetPlayerDodgeCurrentMeter
* GetPlayerDodgeMaxMeter
* GetOmnvar
* GetBreathHintAlpha
* IsShowingSubtitles
* IsShowingGameMessages
* GetVehicleSpeed
* IsVideoPlaying
* IsHudEnabled
* DeadQuoteVisible
* PlayerHasPerk
* GetPerkIndexForName
* GetPlayerPerkSlotMaterial
* GetPerkNameForSlot
* GetViewmodelEntNum
* GetViewmodelLeftEntNum
* PlayerCanAttachToViewmodel
* EntityHasTag
* PlayerCanReloadWeapon
* ResetRankedSeason
* IsEntityValid

## Friends

* IsEliteClanAllowed
* OpenSystemFriendsList
* HasPartyGameInvite
* AcceptLivePartyInvitation
* DeclineLivePartyInvitation
* GetOnlineFriendsCursorPos
* GetOnlineFriendsCount
* CountPendingPlaystationInvites
* GetOnlineFriendGamertag
* GetOnlineFriendPresence
* GetOnlineFriendIsOnline
* GetOnlineFriendClanTag
* GetOnlineFriendPatch
* GetOnlineFriendPatchbacking
* GetOnlineFriendBackground
* GetOnlineFriendRank
* GetOnlineFriendCustomRankIcons
* GetOnlineFriendPrestige
* SetOnlineFriendStoredXUID
* GetOnlineFriendXUID
* ShowOnlineFriendGamercard
* CanShowFriendGamercard
* InviteOnlineFriend
* IsFriendInvitable
* IsFriendJoinable
* JoinOnlineFriend
* ReportOnlineFriend
* GetRecentPlayersCursorPos
* GetRecentPlayersCount
* IsRecentPlayerJoinable
* GetRecentPlayerGamertag
* GetRecentPlayerPresence
* GetRecentPlayerClanTag
* GetRecentPlayerPatch
* GetRecentPlayerPatchbacking
* GetRecentPlayerBackground
* GetRecentPlayerRank
* GetRecentPlayerCustomRankIcons
* GetRecentPlayerPrestige
* InviteRecentPlayer
* JoinRecentPlayer
* SetRecentPlayerStoredXUID
* GetRecentPlayerXUID
* ShowRecentPlayerGamercard
* ShowRecentPlayerGroups
* RequestRecentPlayerAsFriend
* ReportRecentPlayer
* IsRecentPlayerAFriend
* ShowPlayerGamercard
* GetGroupPopupText
* GetEliteClanName
* GetEliteClanFriendsCursorPos
* GetEliteClanFriendsCount
* GetEliteClanFriendGamertag
* GetEliteClanFriendPresence
* GetEliteClanFriendClanTag
* GetEliteClanFriendPatch
* GetEliteClanFriendPatchbacking
* GetEliteClanFriendBackground
* GetEliteClanFriendRank
* GetEliteClanFriendCustomRankIcons
* GetEliteClanFriendPrestige
* GetEliteClanFriendMemberStatus
* GetEliteClanFriendMemberStatusIndex
* AmIEliteClanLeader
* IsEliteClanFriendMe
* InviteEliteClanFriend
* JoinEliteClanFriend
* SetEliteClanFriendStoredXUID
* GetEliteClanFriendXUID
* ShowEliteClanFriendGamercard
* IsEliteClanPlayerAFriend
* RequestEliteClanPlayerAsFriend
* ReportEliteClanFriend
* EliteClanIsMember
* IsFacebookLoggedIn
* IsFacebookAllowed
* SetExclusiveController

## SocialGroups

*  CreateGroup
*  JoinGroup
*  LeaveGroup
*  GetGroups
*  GetMembers
*  GetCreatedGroupID
*  GetCreatedGroupName
*  GetGroupCount
*  GetGroupID
*  GetGroupName
*  GetMemberCount
*  GetMemberXUID

## Groups

* CreateNew
* Leave
* UpdateMemberships
* GetName
* GetMembershipCount
* Search
* GetSearchResultCount
* GetSearchResultName
* GetSearchResultId
* GetSearchResultType
* AutoJoin
* ApplyToJoin
* GetApplications
* GetApplicationCount
* GetApplicationName
* AcceptApplication
* RejectApplication
* GetMembers
* GetMemberCount
* GetMemberName
* KickMember

## CharacterScene

* FreeCharacterScene
* FreeCharacter
* CreateCharacter
* PlayAnim
* IsReady
* PositionRelativeToCamera
* SetSpin
* SetBlendedRotation
* SetMovement
* SetAmbient
* SetLightColor
* SetLightDir
* ChangeHead
* ChangeBody
* ChangeWeapon
* ChangeStowedWeapon
* SetAkimbo
* SetLeftHanded
* SetCharacterUVs
* SetVisionSet
* SetFOV

## Leaderboards

* Open
* Refresh
* GetPlayerCount
* GetValue
* GetPlayerValue
* GetOffset
* UpdateOffset
* GetCurrentIndex
* UpdateCurrentIndex
* UpdateLeaderboard
* OnSelect
* IsUpdating
* Clear
* ShowGamercard
* CanInviteToClan
* InviteToClan
* IsPlayerAFriend
* IsPlayerMe
* SendFriendRequest

## Clan 

* IsEnabled
* IsDownloadingData
* IsDownloadingRemoteData
* AlreadyMember
* Create
* GetName
* GetLevel
* GetCurrentXP
* GetXPToNext
* GetNextLevelProgress
* GetTag
* GetMotto
* GetBackground
* CanISendInviteToFriend
* InviteFriendToClan
* CanISendInviteToLiveParty
* InviteLivePartyToClan
* CanISendInviteToRecentPlayer
* InviteRecentPlayerToClan
* AmILeader
* GetNumProposals
* GetTotalNumProposals
* GetProposalClanName
* GetProposalClanLeaderName
* GetProposalClanLevel
* GetProposalClanKD
* GetProposalClanMemberCount
* GetProposalInfo
* AcceptClanProposal
* DeclineClanProposal
* CanIKickMember
* KickMemberFromClan
* SetTag
* CanAcceptInvites
* CanIChangeMemberStatus
* SetToCoLeader
* SetToClanMember
* TransferLeadership
* LeaveClan
* GetModifierForPlaylist
* CanUseEntitlement
* GetKDRatio
* GetWinPercent
* GetMemberCount
* GetRewardCount
* GetClanPoints
* GetHeldNodeCount
* GetWarPosition
* GetBonusCount
* GetBonusValueByIndex
* GetBonusTypeByIndex
* GetClanDivision
* GetHighlightName
* DownloadClanPlayercardCache
* IsDownloadingClanPlayercards
* GetLeaderPlayercard
* GetHighlightCacheInfo
* ViewHighlightGamercard
* IsRemoteViewEnabled
* GetRemoteClanInfo
* GetRemoteClanWarInfo
* GetRemoteClanBonusCount
* GetRemoteClanBonusByIndex
* DownloadRemoteClanPlayercardCache
* IsDownloadingRemoteClanPlayercards
* GetRemoteLeaderPlayercard
* GetRemoteHighlightCacheInfo
* GetRemoteName
* GetCurrentClanWarName
* GetClanInfo
* GetClanWarInfo
* GetActiveTarget
* DoesPlaylistContainTarget
* GetIntelData
* GetRemoteClanIntelData
* IsEntitlementUnlocked
* SavePublicProfile
* CanAccessClanManage
* GetTokenCountAsString
* SavePlayerEmblemToClan
* CanIUploadEmblemToClan
