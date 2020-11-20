Edit profile for currently running app. \
**SELECT** could be used to toggle between **Primary** and **Secondary** profiles.

### Menu entries
* [Remap rules](Profile#remap-rules)
* [Analog sticks](Profile#analog-sticks)
* [Touch](Profile#touch)
* [Gyroscope](Profile#gyroscope)
* [Controller](Profile#controller)
* [Turbo](Profile#turbo)
* [Compatibility](Profile#compatibility)
* [Manage profiles](Profile#manage-profiles)

## [Remap rules](remap-rules)
Add/Edit/Remove [remap rules](remap-rules).

## Analog sticks
Change options for analog sticks 
  * **Deadzone** - is used to prevent Analog Stick drift / as threshold for **analog**\>**button** emulation. 
    * **Left Analog** (Default: **OFF**) - enable deadzone for Left Analog stick. Needed only for original input, as deadzone is automatically applied to remap rules.
    * **Left Analog - X Axis** (Default: **20**) - set deadzone (0-127) for Left Analog X Axis (left<>right movements)
    * **Left Analog - Y Axis** (Default: **20**) - set deadzone (0-127) for Left Analog Y Axis (up<>down movements)
    * **Right Analog** (Default: **OFF**) - enable deadzone for Right Analog stick. Needed only for original input, as deadzone is automatically applied to remap rules.
    * **Right Analog - X Axis** (Default: **20**) - set deadzone (0-127) for Right Analog X Axis (left<>right movements)
    * **Right Analog - Y Axis** (Default: **20**) - set deadzone (0-127) for Right Analog Y Axis (up<>down movements)

## Touch
Change option for touchpads
  * **General**
    * **Swipe duration** (Default: **50**) - set duration (1-1000 ms) of emulated swipe.
    * **Smart swipe sensitivity** (Default: **10**) - set how fast (1-100 %) touch pointer is moving.
    * **Swap touchpads** (Default: **OFF**) - allows to swap front and back touchpads. 
  * **Draw Pointer**
    * **Touch Point** (Default: **ON**) - shows emulated touch pointer.
    * **Touch Swipe** (Default: **ON**) - shows emulated touch pointer in swipe mode.
    * **Smart Swipe** (Default: **ON**) - shows emulated touch pointer in controllable swipe mode.
    * **Native** (Default: **OFF**) - shows touch pointers, when you touch touchpads. Works for ds4 touchpanel too.

## Gyroscope
Configure gyroscope
* **General**
  * **Used ds34motion** (Default: **ON**) - enables use of ds34motion. Overrides vita's gyroscope.
  * **Auto Analog Deadzone** (Default: **ON**) - anables deadzone to native analog sticks, if **_gyro > analog_** remapping rule is active.
  * **Deadband** (Default: **'Game default'**) - can override app deadband (internal gyro deadzone) settings. Setting to OFF will greatly improve sensitivity in FPS games, at the cost of some shaking.
* **Sensitivity** - controls how gyroscope movements are scaled to analog stick output.
  * **X Axis** (Default: 25) - set sensitivity (1-100 %) of gyroscope _**left<>right**_ movement.
  * **Y Axis** (Default: 25) - set sensitivity (1-100 %) of gyroscope _**up<>down**_ movement.
  * **Z Axis** (Default: 25) - set sensitivity (1-100 %) of gyroscope _**roll left<>roll**_ right movement.
* **Deadzone** - use it to ignore Slightest movements. No reason to use with deadband set to ON.
  * **X Axis** (Default: 0) - set deadzone (1-100 %) of gyroscope _**left<>right**_ movement.
  * **Y Axis** (Default: 0) - set deadzone (1-100 %) of gyroscope _**up<>down**_ movement.
  * **Z Axis** (Default: 0) - set deadzone (1-100 %) of gyroscope _**roll left<>roll**_ right movement.
* **Anti-Deadzone** - use it to override app deadzone settings for Analog sticks. High values will cause drift.
  * **X Axis** (Default: 20) - set anti-deadzone (1-100 %) of gyroscope _**left<>right**_ movement.
  * **Y Axis** (Default: 20) - set anti-deadzone (1-100 %) of gyroscope _**up<>down**_ movement.
  * **Z Axis** (Default: 20) - set anti-deadzone (1-100 %) of gyroscope _**roll left<>roll**_ right movement.
* **Calibration** - used in Fligt/Racing mode to keep "Center" position.
  * **Calibrate now** calibrate gyroscope by setting axis values, using current position as "Center".
  * **X Axis** (Default: 0) - set calibration value (-1000-1000) of gyroscope _**left<>right**_ movement.
  * **Y Axis** (Default: 0) - set calibration value (-1000-1000) of gyroscope _**up<>down**_ movement.
  * **Z Axis** (Default: 0) - set calibration value (-1000-1000) of gyroscope _**roll left<>roll**_ right movement.

## Controller
Options for controllers. \
Also, shows connected controllers.
  * **Swap L2 R2 <> L1 R1** (Default: **OFF**) - swaps shoulder buttons.
  * **Vita as Virtual DS4** (Default: **OFF**) - creates virtual DS4 in port 1 using Vita inputs. Combined with minivitatv, allows to use Vita as Player1 controller in Adrenaline/Retroarch.

## Turbo
Options for turbo mode
  * **Slow** (Default: **500**) - set delay(16-5000 ms) for Slow Turbo mode.
  * **Medium** (Default: **150**) - set delay(16-5000 ms) for Medium Turbo mode.
  * **Fast** (Default: **50**) - set delay(16-5000 ms) for Fast Turbo mode.

## Compatibility
Compatibility options.
  * **Enable System buttons (hack)** (Default: **OFF**) - allows you to properly remap volume buttons. Could cause crash on app start and some other issues.
  * **Limit buffers to 1 (hack)** (Default: **OFF**) - could solve rapid inputs in some games (God Eater Resurrection).
  * **Select/Cancel keys** (Default: **System default**) - allows to override Select/Cancel button layout on per-app basis. Unfortunately, it is rarly used by apps.
  * **Delayed start** (Default: **10**) - allows to delay (0-60 m) reVita initialization. Increasing it could fix app startup crashes.
  * **Prevent flicker** (Default: **ON**) - prevents menu flicker in some apps. Will cause double displayed fps in PSVShell, when reVita menu is open. Could cause stuck inputs, if both reVita and PSVShell menus are open.
  * **Clear screen on close** (Default: **OFF**) - adds one black frame after menu is closed.

## Manage profiles
Manage app progfiles
* **Local _%TITLEID%_** - profile for current app.
  * **Save** - save profile for current app.
  * **Load** - load profile for current app.
  * **Reset** - reset profile to default values.
  * **Delete** - delete profile of current app.
* **Global default** - Global default profile is used if no app profile exists.
  * **Save as global default** - save current profile as Global default.
  * **Load from global default** - load Global default profile.
  * **Reset global default** - reset Global default profile to default values.
* **Shared** - shared profile is designed to share profile between apps.
  * **Save as shared** - save current profile as shared one.
  * **Load from shared** - load shared profile.
  * **Reset shared** - reset shared profile to default values.