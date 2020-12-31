## Background
The default screensaver options in both Fire TV and Android TV devices are not bad to begin with, however, there are some better options out there. One such option is the **Aerial Dream**. Another one is **Dreamy**. The Aerial Dream brings the 4K video fly-through experience from the Apple TV devices (which is AMAZING!) to the Android based devices. Dreamy bring amazing looking still photos from a wide gallery.

Fortunately, on the Google/Android TV based devices the ability to change and control the screensaver options is extremely simple. Unfortunately, it is slightly more complex on Fire TV devices, as they do not have an interface to control these functions and will require running a few ADB commands to make it work.

Choose the relevant option below based on your device to configure this.

### Google/Android TV based Devices (Android OS version 7+ recommended)
1. Download and install the **Aerial Dreams** or **Dreamy** from the Google Play store. Both apps are free.
1. Once installed, run it. They will either prompt you to set up the system settings, or within their settings you will see an option to open the system screensaver options. Make sure to open the system settings for it.
   1. Just in case you cannot find it, go to Settings > System (Google TV) / Device Preferences (Android TV) > Screen Saver.
1. Click on Screen saver > choose the screensaver app you've downloaded.
   1. It may open the screensaver's settings menu. configure it as you see fit (which photos/videos to show, with clock, with location name...).
   1. Click back when done to return to system screensaver settings.
1. In the system settings you can configure the rest of your desired parameters:
   1. Idle time before starting the screensaver presentation.
   1. When to put the device to sleep, which will stop the screensaver and just go blank screen.

### Fire TV based Devices (Fire OS version 6+ recommended)
1. Install either the **Aerial Dream** app from my Filelinked repository under the Screen Saver section. (Unfortunately, the Dreamy app has issues on Fire TV).
1. Make sure you also have the **Remote ADB Shell** installed on your device. If not, you can find it under the Misc section in my repository.
1. Launch the Remote ADB Shell app.
   1. If this is the first time running the Remote ADB Shell app, you will get a prompt to Allow USB Debugging.
   1. Check the box to Always allow from this computer.
   1. Click OK.
1. In the top line to list the host name or IP connect to, type: 127.0.0.1
   1. Leave the port at the default already listed: 5555
1. Click Connect.
   1. You will get a terminal session prompt waiting for commands to be entered.
1. Click on the bottom line to enter a command. The on-screen keyboard will appear.
**In this section you can either just type the command as is using the the on-screen keyboard, or use the Fire TV app on your phone to copy and paste the command**
1. Type the following command: `settings put secure screensaver_components com.codingbuffalo.aerialdream/com.codingbuffalo.aerialdream.AerialDream`
   1. Click RUN when done typing.
   1. This command tells the OS to set the new Aerial Dream app as the default for the device.
1. Fire TV defaults to 5 minutes before kicking off the screensaver. If you want to change this time, type the following command: `settings put system screen_off_timeout xxxxxxx`
   1. **NOTE!** you need to replace the xxxxxx in the command above with a milliseconds value.
      1. The default go to sleep value for Fire TV is: 300000 - which is 5 minutes.
      1. Just open a google converter from milliseconds to minutes to identify your desired value.
   1. Click RUN when done typing.
1. Fire TV defaults to 20 minutes before going to sleep and switching to a blank screen. If you want to change this time, type the following command: `settings put secure sleep_timeout xxxxxx`
   1. **NOTE!** you need to replace the xxxxxx in the command above with a milliseconds value.
      1. The default go to sleep value for Fire TV is: 1200000 - which is 20 minutes.
      1. Just open a google converter from milliseconds to minutes to identify your desired value.
   1. Click RUN when done typing.
1. All set! I would recommend to restart your Fire TV device to make sure that the Remote ADB Shell does not keep the debugging connection live.
   1. An easy way to do that is by just pressing and holding down both the OK + Play/Pause buttons for ~5 seconds.