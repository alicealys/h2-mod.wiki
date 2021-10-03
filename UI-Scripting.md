# Introduction

This is the documentation for H2-Mod's UI scripting API  
The API is in some ways similar to [IW6x](https://github.com/XLabsProject/iw6x-client)' scripting API so if anything isn't clear enough you can check out [their wiki](https://github.com/XLabsProject/iw6x-client/wiki/Scripting)

# Example
This example script creates a text box that can be dragged across the screen using the mouse cursor:

`./ui_scripts/test/__init__.lua`

```lua
local menu = game:newmenuoverlay("my_awesome_menu", "main_campaign")
menu.cursor = true

local text = element:new()
text:setrect(100, 100, 200, 50)
text:setborderwidth(1)
text:setbordercolor(0.5, 0.5, 0.5, 1)
text:settext("Hello world!")
text:sethorzalign("center")
text:setfont("bank", 24)
text:settextoffset(0, -3)
text:setvertalign("center")
text:setbackcolor(0, 0, 0, 0.5)

local mousedown = false
local offset = {x = 0, y = 0}
text:onnotify("mousedown", function(x, y)
    mousedown = true
    offset.x = text.x - x
    offset.y = text.y - y
end)

text:onnotify("mouseenter", function()
    text:animate("text_hover", {
        bordercolor = {r = 1, g = 1, b = 1, a = 1}
    }, 50)
end)

text:onnotify("mouseleave", function()
    text:animate("text_hover", {
        bordercolor = {r = 0.5, g = 0.5, b = 0.5, a = 1}
    }, 50)
end)

text:onnotify("mouseup", function(x, y)
    mousedown = false
end)

local mouse = game:getmouseposition()
local cursor = element:new()
cursor:setrect(mouse.x - 46, mouse.y - 40, 98, 98)
cursor:setmaterial("ui_cursor")
cursor:setbackcolor(1, 1, 1, 1)

game:onnotify("mousemove", function(x, y)
    cursor:setrect(x - 46, y - 40, 98, 98)

    if (mousedown) then
        local x = math.max(0, math.min(1920, x + offset.x, 1920 - text.w))
        local y = math.max(0, math.min(1080, y + offset.y, 1080 - text.h))

        text.x = x
        text.y = y
    end
end)

menu:addchild(text)
menu:addchild(cursor)
```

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

# Types

There are two main types:

## Menu

A menu contains the elements that are rendered on the screen.
It can be of two types:
* **Default**

   Default menu, has a name and can be opened either using the `menu:open` method or `game:openmenu` function.  
   It can also be opened through the console by executing `openluamenu <name>`  
   Example:

   ```lua
   local menu = game:newmenu("my_awesome_menu")

   -- [...]

* **Overlay** 

   An overlay menu is only rendered when one of the game's menu's is visible.  
   Example:

   ```lua
   -- Creates a menu called "campaign_menu_overlay" that is rendered when the game's "menu_campaign" menu is visible
   local menu = game:newmenuoverlay("campaign_menu_overlay", "main_campaign")

   -- [...]
   ```

Menus can also have the mouse cursor enabled by setting `menu.cursor = true`.  
Note that the actual cursor image isn't rendered by default so you have to create your own cursor element as such:

```lua
local cursor = element:new()
cursor:setrect(mouse.x - 46, mouse.y - 40, 98, 98)
cursor:setmaterial("ui_cursor")
cursor:setbackcolor(1, 1, 1, 1)

game:onnotify("mousemove", function(x, y)
    cursor:setrect(x - 46, y - 40, 98, 98)

    if (mousedown) then
        local x = math.max(0, math.min(1920, x + offset.x, 1920 - text.w))
        local y = math.max(0, math.min(1080, y + offset.y, 1080 - text.h))

        text.x = x
        text.y = y
    end
end)
```

### Menu methods

| Name | Description |
| --- | --- |
| *listener* onnotify(*string* event, *function* callback) | Adds an event listener to the menu |
| *listener* onnotifyonce(*string* event, *function* callback) | Adds a volatile event listener to the menu |
| *void* notify(*string* event, *(string\|int)* ...args) | Dispatches an event on the menu |
| *void* addchild(*element* element) | Adds an element to the menu |
| *void* open() | Opens the menu |
| *void* close() | Closes the menu |
| *bool* isopen() | Returns true if the menu is open |
| *table* getelement(*string* value, *string* attribute) | Gets the first menu's element that matches the attribute value |
| *table* getelements(*string* value, *string* attribute) | Gets all the elements that match the attribute value |

### Menu fields

| Name | Description |
| --- | --- |
| *bool* cursor | Whether to enable the cursor when the menu is open |
| *bool* hidden | Hide the menu even if it's open |
| *bool* ignoreevents | Ignore UI events dispatched on the menu |

## Element

Elements are added to a menu and can be used to render text or images on the screen.  
Elements have 4 main properties: x, y coordinates and width and height.
All of these (including other properties like the border width) are relative to the screen size so they will look the same regardless of the screen size.  
The maximum x and y values are `1920` and `1080` respectively.  
Example:

```lua
-- This will cover the entire screen regardless of the actual window size
local el = element:new()
el:setrect(0, 0, 1920, 1080)
el:setbackcolor(0, 0, 0, 1)
```

### Element methods

| Name | Description |
| --- | --- |
| *listener* onnotify(*string* event, *function* callback | Adds an event listener to the element |
| *listener* onnotify(*string* event, *function* callback | Adds a volatile event listener to the element |
| *void* notify(*string* event, *(string\|int)* ...args) | Dispatches an event on the element |
| *void* setvertalign(*string* align) | Set the text vertical alignment |
| *void* sethorzalign(*string* align) | Set the text horizontal alignment |
| *void* setrect(*float* x, *float* y, *float* w, *float* h) | Set the x, y coordinates and width and height |
| *void* setfont(*string* font[, *int* size]) | Set the font and fontsize |
| *void* settext(*string* text) | Set the text |
| *void* setmaterial(*string* material) | Set the background material (image) |
| *void* setcolor(*float* r, *float* g, *float* b, *float* a) | Set the text's color (rgba from 0 to 1) |
| *void* setsecondcolor(*float* r, *float* g, *float* b, *float* a) | Set the text's second color to create a gradient |
| *void* setglowcolor(*float* r, *float* g, *float* b, *float* a) | Set the text's glow color |
| *void* setbackcolor(*float* r, *float* g, *float* b, *float* a) | Set the background material's color |
| *void* setbordercolor(*float* r, *float* g, *float* b, *float* a) | Set the border's color |
| *void* setborderwidth(*float* top[, *float* right[, *float* bottom[, *float* left]]]) | Set the border's width |
| *void* settextoffset(*float* x, *float* y) | Set the text's x and y offset |
| *void* setscale(*float* x, *float* y) | Set the text's x and y scale |
| *void* setrotation(*float* rotation) | Set the text's rotation |
| *void* setstyle(*int* style) | Set the text's style |
| *void* setslice(*float* startx, *float* starty, *float* endx, *float* endy) | Set the backgroud material's slice (values from 0 to 1) |
| *table* getrect() | Gets the element's x, y, width and height as a table |
| *void* animate(*string* name, *table* state, *int* milliseconds) | Change the element's fields over time |
| *void* cancelanimations(*string* name) | Cancels all the element's animations with the given name |

### Element fields

| Name | Description |
| --- | --- |
| *float* x | x coordinate |
| *float* y | y coordinate |
| *float* w | width |
| *float* h | height |
| *float* scalex | Text x scale |
| *float* scaley | Text y scale |
| *float* rotation | Text rotation |
| *int* style | Text style |
| *table* color | Text color (table with r, g, b, a fields) |
| *table* secondcolor | Text second color |
| *bool* usegradient | Whether to use the second color to create a gradient |
| *table* glowcolor | Text glow color |
| *table* backcolor | Text background color |
| *table* bordercolor | Text border color |
| *table* borderwidth | Text borderwidth (table with top, right, bottom, left fields) |
| *string* font | Text font |
| *int* fontsize | Text font size |
| *bool* hidden | Whether to hide the element |

### Element attributes

You can add custom attributes to an element to distinguish or categorize them:

```lua
local el = element:new()

el.my_attribute = "attribute1"
```

# UI Events

UI events are dispatched globally or on targeted (when the cursor is on top of an element) elements whenever the user clicks, presses keys or moves the mouse.

| Name | Arguments | Targets | Description |
| --- | --- | --- | --- |
| mousemove | *float* x, *float* y | *element* | Fired when the mouse moves |
| mouseover | - | *element* | Fired on an element when the mouse moves on its rect |
| mouseenter | - | *element* | Fired on an element when the mouse enters its rect |
| mouseleave | - | *element* | Fired on an element when the mouse leaves its rect |
| click | *float* x, *float* y | *global*, *element* | Fired when the left mouse button is pressed and released |
| mousedown | *float* x, *float* y | *global*, *element* | Fired when the left mouse button is pressed |
| mouseup | *float* x, *float* y | *global*, *element* | Fired when the left mouse button is released |
| rightclick | *float* x, *float* y | *global*, *element* | Fired when the right mouse button is pressed and released |
| rightmousedown | *float* x, *float* y | *global*, *element* | Fired when the right mouse button is pressed |
| rightmouseup | *float* x, *float* y | *global*, *element* | Fired when the right mouse button is released |
| scrollup | *float* x, *float* y | *global*, *element* | Fired when the mouse wheel is scrolled up |
| scrolldown | *float* x, *float* y | *global*, *element* | Fired when the mouse wheel is scrolled down |
| keydown | *int* keynum | *global* | Fired when a key is pressed |
| keyup | *int* keynum | *global* |Fired when a key is released |
| keypress | *string* key | *global* |Fired when a printable key is typed |

Example

```lua
local mymenu = game:newmenu("my_menu")
mymenu.cursor = true

local el = element:new()
el:setrect(100, 100, 100, 100)
el:setbackcolor(1, 1, 1, 0.3)
el:onnotify("click", function()
    print("element clicked!")
end)

mymenu:addchild(el)
game:ontimeout(function()
    mymenu:open()
end, 0)
```

```lua
-- Global event
game:onnotify("mousemove", function(x, y)
    print(x, y)
end)
```

# Commands

| Name | Description |
| --- | --- |
| reloadmenus | Reloads all the ui scripts |
| openluamenu | Opens a menu by its name |
| closeluamenu | Closes a menu by its name |

# Global functions

Global functions can be executed through the 'game' object

| Name | Description |
| --- | --- |
| *menu* getmenu(*string* name) | Gets a menu by its name |
| *table* getelement(*string* value, *string* attribute) | Gets the first element that matches the attribute value |
| *table* getelements(*string* value, *string* attribute) | Gets all the elements that match the attribute value |
| *uint64* gettime() | Returns the current time in milliseconds |
| *menu* newmenu(*string* name) | Creates a new menu |
| *menu* newmenuoverlay(*string* name, *string* menuname) | Creates a new menu overlay |
| *void* executecommand(*string* command) | Executes a console command |
| *void* luiopen(*string* name) | Opens a game's LUI menu |
| *table* getmouseposition() | Gets the mouse positions (table with x, y fields) |
| *void* openmenu(*string* name) | Opens a menu by its name |
| *void* closemenu(*string* name) | Closes a menu by its name |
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
| *void* playsound(*string* sound) | Plays a sound |
| *table* getwindowsize() | Returns the game's window size |
| *void* playmenuvideo(*string* video) | Sets the background cinematic for the main menu |
| *mixed* call(*string* function, *mixed* args) | Calls a game's built-int LUI function |

# Player

| Name | Attribute |
| --- | --- |
| *void* notify(*string* event, *(string|int)* ...args | Notifies the player entity in the GSC VM |
| *vector* getorigin() | Gets the player's origin as a vector (x, y, z) |
| *void* setorigin(*vector* origin) | Sets the player's origin |
| *vector* getvelocity() | Gets the player's velocity |
| *void* getvelocity(*vector* velocity) | Sets the player's velocity |

Example:  
```lua
-- [...]

player:notify("my_event", "arg1")

-- [...]

player:setvelocity(player:getvelocity() + vector:new(0, 0, 1000))

-- [...]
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

It is also possible to call the game's built-in LUI functions.  
Example:

```lua
game:playsound("h1_ui_menu_back")
-- or
game:call("playsound", "h1_ui_menu_back")
-- the function names are not case sensitive so this is also valid:
game:PlaySound("h1_ui_menu_back")
```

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
