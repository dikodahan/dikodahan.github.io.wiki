## Prologue
As many of us choose to leave paid streaming services (like; Netflix, Disney+, HBO Max, Hulu...) for the free services offered through this guide, it leaves several unused remote control buttons, especially those that are App Launch buttons for the services you no longer use...

In this section, I will show you how to leverage these button by mapping them from their default behavior, like launching Netflix, to launch your new favorite streaming app.

| DISCLAIMER<br>Unfortunately, this does not work with all remotes and/or all remote buttons. I have had a fairly successful history with most remotes though. |
| --- |

## Remote Control Types
There are many types of remote controls out there. Both ones that are the native remote for your streaming device, but also ones that you can [buy for your streaming device that have a build-in keyboard and air-mouse functionality](https://www.amazon.com/Universal-Wireless-Keyboard-Connection-Projector/dp/B08HV49DCB).

| Fire TV Remote Control | Android TV Remote Control |
| --- | --- |
| <img src="https://github.com/dikodahan/dikodahan.github.io/blob/master/img/FTV-Remotes.png" height="300"> | <img src="https://github.com/dikodahan/dikodahan.github.io/blob/master/img/ATV-Remotes.jpg" height="300"> |

As you can see above, there are many variations of the remote control, but they all have the same functions. Most of them also have the App Launcher buttons that we can use to remap to other apps or operations as we see fit.

## Mapping Process
The process to remap a button is different between GTV/ATV based devices and FTV based devices. The main reason is that both the remote control technology and the OS itself operate a bit differently between FTV & GTV/ATV devices.<br>
**Make sure to expand the relevant collapsible section below based on the streaming device that you have for the mapping process instructions.**

<details>
  <summary>Fire TV based devices mapping process.</summary>
  
***
### Important limitations
* The app for the button that you are remapping cannot be installed on your Fire TV. For example, if you want the Netflix button to open an app other than Netflix, then you cannot have Netflix installed.
* Buttons for preinstalled apps, like Prime Video, IMDb TV, and Amazon Music, cannot be remapped. This is because there is no way to uninstall preinstalled apps and you cannot remap a button if the button’s app is installed.
* Your PS Vue button likely cannot be remapped. If pressing the PS Vue button opens the Fire TV’s “Live” tab, then your PS Vue button cannot be remapped. Only Fire TVs running an old software version, before Amazon changed how the PlayStation Vue button worked, can remap the PS Vue button.

### Mapping steps
1. You must have the app for the button that you want to remap in your Amazon purchase history. If you are not sure if you have ever downloaded/purchased the app, then press the app button and install the app that the button brings up.
1. If the app for the button that you want to remap is installed, you must now uninstall it. Remapping an app button does not work if the actual app for the button is installed on your Fire TV. There is no way to remap an app button and also continue using the original app.
1. Launch the Unlinked app store, head over to the **Remote Control Button Mapping** section and install the specific app corresponding with each button you want to remap.
   1. If you get an error that says “the package appears to be corrupt” it is because you need to first uninstall the original app for the button.
1. Once the correct Remapper app is installed, launch it by pressing the corresponding app button on your remote. It may take a few seconds to launch the first time.
   1. Once it opens, you will see a list of all the installed apps on your FTV device.
1. Select the app that you want to be launched when the app button on your remote is pressed. Note that the list may contain some preinstalled system apps that are not actually launchable.
1. Select the “EXIT” button and you’re done. The app button on your remote should now open the app that you selected in the previous step.

### Changing the mapping
* If you ever need to change the current mapping to a different app, follow these steps:
   * With the app highlighted on your Home screen, press and hold the OK button > App Info > Clear data > Clear data.
   * Press the Back button a couple of times to go back to the main Home screen.
   * Launch the button specific app again and repeat steps 5 & 6 above.
* If you ever need to complete remove the current mapping to use the button for the intended app, follow this step:
   * With the app highlighted on your Home screen, press and hold the OK button > Uninstall > OK.
***
</details>

<details>
  <summary>Google/Android TV based devices mapping process.</summary>
  
***
### Important limitations
* The app for the button that you are remapping cannot be installed on your Android TV. For example, if you want the Netflix button to open an app other than Netflix, then you cannot have Netflix installed.
* This will not work on all remote controls and/or all buttons. I have seen some cases where the app is not able to identify the trigger the button creates when the button is pressed.
* This will perform best on Android OS version 9 and above. Cannot guaranty behavior on versions 8 and below.

### Mapping steps
1. Launch the Unlinked app store, head over to the **Remote Control Button Mapping** section and install the **Key Mapper** app.
   1. Exit back to the Home screen when done.
1. Press and hold the OK button for the side menu to appear. Go to: Android Settings > System (GTV) / Device Preferences (ATV) > Accessibility > Key Mapper > switch on the Enable option for the app > OK.
   1. Exit back to the Home screen when done.
1. Launch the Key Mapper app. Press the OK button a few time to skip over all the initial intro screens, ignoring any so called missing permissions. Press OK on the What's New notification. Press the Back button to skip the Quick Start Guide.
   1. You can ignore the warning message at the top of the screen that mappings will stop working randomly. This is relevant for Android phones and tablets, not Android TV devices.
   1. **NOTE!** You will need to use the MouseToggle functionality in order to complete the steps in this guide. Make sure you remember how to use it. If you need a refresher, head over to [the bottom of section 1.3](https://github.com/dikodahan/dikodahan.github.io/wiki/1.3-Configuring-Misc-Apps) to remember how to use it and/or how to install it if you haven't!
1. Notice that you are now in the screen to record the remote control trigger you want to map. A few things to know:
   1. A Trigger can be one of 3 options for each button. This means that you can actually have the same button do different things based on the trigger you chose. Here are the trigger options:
      1. Short press - a single press and release of the button.
      1. Long press - a single long press (~2 seconds) and release of the button.
      1. Double press - two consecutive Short presses on the same button.
   1. If you do want to record different actions for each button, you will need to record a separate action for each trigger type.
   1. Once you pressed on the RECORD TRIGGER button on-screen, it will wait for 5 seconds for the trigger button to be recorded. You can press the record trigger button again if you missed it.
1. Click on the + button at the bottom of the screen > RECORD TRIGGER > press your selected button and trigger type.
1. Click on ACTIONS at the top of the screen.
1. **MouseToggle required for next steps!**<br>Click on ADD ACTION > select the app you want this trigger to launch, or any other operation you want it to do! > SAVE.
   1. You no longer need MouseToggle mode after this.
1. You can exit back to the home screen and enjoy your new button triggers!

### Changing the mapping
* **MouseToggle required for next steps!**<br>If you ever need to change the current mapping to a different app, you can launch the Key Mapper app and by clicking on any of you existing mappings, it will enter it's parameters to change it.
* **MouseToggle required for next steps!**<br>If you ever need to complete remove the current mapping to use the button for the intended app, launch the Key Mapper app, press and hold the OK button while hovering over a specific mapping and you will be able to select it and then delete it.
***
</details>
