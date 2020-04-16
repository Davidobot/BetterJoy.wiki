Feel free to edit *BetterJoyForCemu.exe.config* before running the program to configure it to your liking.

For example, for use with [Citra and Steam simultaneously](https://community.citra-emu.org/t/improvements-to-motion-control/42125), you may consider turning off *UseHIDG* and *ShowAsXInput*.

If you'd like to use BetterJoy with Steam conflict-free, look at the HIDGuardian and Steam (Big Picture) wiki page.

Current settings are:
* IP address of CemuHook motion server  *(default: 127.0.0.1)*
* Port number of CemuHook motion server *(default: 26760)*
* Use CemuHook motion server? *(default: true)*
* Rumble Period of motor in ms          *(default: 300)*
* Frequency of low rumble in Hz         *(default: 20)*
* Frequency of high rumble in Hz        *(default: 400)*
* Rumble - en/disables rumble           *(default: true)*
* Swap A-B                              *(default: false)*
  * Swaps the A-B buttons to mimick the Xbox layout by button name, rather than physical layout 
* Swap X-Y                              *(default: false)*
  * Swaps the X-Y buttons to mimick the Xbox layout by button name, rather than physical layout 
* PurgeWhitelist                        *(default: true)*
  * Determines whether or not HidGuardian's process whitelist is purged on start-up
* UseHIDG                               *(default: true)*
  * Determines whether or not to use HidGuardian (improves compatibility with other programs, like Steam, when set to "false")
* ShowAsXInput                          *(default: true)*
  * Determines whether or not the program will expose detected controllers as Xbox 360 controllers
* PurgeAffectedDevices                  *(default: true)*
  * Determines whether or not the program should purge the affected devices list upon exit
  * Should prevent any more issues of the controller being unusable after the program
* NonOriginalController                 *(default: false)*
  * When "true", click the "Calibrate" button once to calibrate the gyroscope on your connect pro controller
* GyroToJoyOrMouse                      *(default: none)*
  * "mouse" allows you to use gyro input as mouse input. Press stick buttons to reset
* GyroMouseSensitivity                  *(default: 50)*
* GyroMouseLeftHanded                   *(default: false)*
* DragToggle                            *(default: false)*