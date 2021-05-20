Change **reVita** settings

### Menu entries
* [Global](Settings#global)
* [Popups](Settings#popups)
* [Hotkeys](Settings#hotkeys)

## Global
  Holds global settings
  * **Plugin enabled** (Default: **ON**) - toggles the state of **reVita** plugin.
  * **Save profile on close** (Default: **ON**) - automatically save current profile, when **reVita** menu is closed.
  * **Animation** (Default: **ON**) - toggles menu open animation.
  * **Propagate hotkeys** (Default: **OFF**) - decides if original inputs are sent when [hotkeys](#hotkeys) are used.
  * **Themes** (Default: **DARK**) - select theme. Currently, only two themes are available, **DARK** and **LIGHT**, but they could be customised using text editor under **ux0:data/reVita/Themes** folder. 
## Popups
  Used to enable/disable popups.
  * **General**
    * **Allow popups** (Default: **ON**) - toggles the state of all popups.
  * **Toggle individual popups**
    * **Toggle RemaPSV2** (Default: **ON**) - toggles the state of this popup.
    * **RemaPSV2 ready** (Default: **ON**) - toggles the state of this popup.
    * **RemaPSV2 Loading** (Default: **OFF**) - toggles the state of this popup.
    * **Profile Save** (Default: **ON**) - toggles the state of this popup.
    * **Profile Load** (Default: **OFF**) - toggles the state of this popup.
    * **Toggle secondary profile** (Default: **OFF**) - toggles the state of this popup.
    * **Brightness** (Default: **ON**) - toggles the state of this popup.
    * **Kill application** (Default: **ON**) - toggles the state of this popup.
## Hotkeys
  Used to set up global hotkeys using available [buttons](Buttons) combination.
  * **reVita**
    * **Open menu** (Default: **START**+**SQUARE**) - open **reVita** menu 
    * **Safe Start** (Default: **START**) - hold when starting app, to enter 'Safe Start' mode.
    * **Toggle state** (Default: **START**+**TRIANGLE**) - used to enable/disable **reVIta** plugin.
    * **Reset profile** (Default: **NONE**) - reset current app profile.
    * **Import profile from Shared** (Default: **START**+**CROSS**) - loads Shared profile and saves it for current app.
    * **Toggle secondary profile** (Default: **NONE**) - switch to secondary profile.
  * **System**
    * **Soft reset** (Default: **NONE**) - quickly goes to deep sleep and back On.
    * **Reboot** (Default: **HOME**+**POWER**) - reboot console.
    * **Power Off** (Default: **NONE**) - power off console.
    * **Suspend** (Default: **NONE**) - go to deep sleep without waiting.
    * **Display Off** (Default: **NONE**) - turn of the screen.
    * **Kill App** (Default: **HOME**+**SELECT**) - kill currently running app.
    * **Brightness +** (Default: **START**+**VOLUME_UP**) increase brightness.
    * **Brightness -** (Default: **START**+**VOLUME_DOWN**) decrease brightness.
  * **Savegame**
    * **Backup** (Default: **START**+**L1**) backup savegame for current app.
    * **Restore** (Default: **START**+**R1**) restore savegame from backup for current app.
    * **Remove backup** (Default: **NONE**) remove savegame backup for current app.
  * **Gyroscope**
    * **Calibrate** (Default: **START**+**CIRCLE**) calibrate gyroscope for **'Flight/Racing'** mode.
  