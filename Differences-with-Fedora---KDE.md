As there are a million different configurations out there in the linux world, there is no way that I would be able to write for them all. It s highly interesting to see some of the similarities and differences that another distribution or desktop environment would bring. That being said, the below information was submitted in part via an issue that was raised by @jonathanfox5. I thought it would be good information to include it in another wiki page so that people can use as a reference with the main guide to get it running.  Full write up and response is listed [here](https://github.com/Rash-in/StarParseLinux/issues/11).

### Relevant System Info
- Fedora 35
- Wine 7.5 Staging (standard Fedora system version)
- KDE Plasma 5.24.4
- NVIDIA Proprietary Driver 510.60.02, Geforce 3070 Ti
- Wayland
- Running the game with GE-Proton-7-14
- A BGR subpixel monitor rather than RGB subpixel monitor

### Step 2 - Issue 1
> [Install StarParse: Part 1 - Extraction](https://github.com/Rash-in/StarParseLinux#2-install-starparse-part-1---extraction)

On my version of wine, StarParse actually ran without any errors (albeit the text was a bit messed up). Not really an issue from a getting it running point of view, more just from a "trying to work out how this links up with the guide" point of view.

### Step 2 - Issue 2
> [Install StarParse: Part 1 - Extraction](https://github.com/Rash-in/StarParseLinux#2-install-starparse-part-1---extraction)
- Command: `.StarParse/drive_c/users/$USER/Local\ Settings/Application\ Data/StarParse/` - location didn't exist for me. I assume this is due to different versions of wine.

For me, the command was therefore:
`cp -R ~/.StarParse/drive_c/users/$USER/AppData/Local/StarParse/* ~/.StarParse/StarParse/`

### Step 3
> [Install StarParse: Part 2 - App Updater & Test Launch](https://github.com/Rash-in/StarParseLinux#3-install-starparse-part-2---app-updater--test-launch)

`~/.StarParse/StarParse/jre1.8.0_321/bin/java -jar starparse-launcher.jar` failed to launch for me since it couldn't read the main() class name manifest file for some reason or another. This ended up not being an issue as it had already run for me in step 2 (see above).

I could therefore skip this step (after failing to troubleshoot it!) and go straight to: 
`cd /home/$USER/.StarParse/StarParse/app/client/app && ~/.StarParse/StarParse/jre1.8.0_321/bin/java -jar starparse-client.jar`

### Step 4 - Issue 1
> [Finalizing install and final shortcuts](https://github.com/Rash-in/StarParseLinux#3-install-starparse-part-2---app-updater--test-launch)

The steam location was different for me (native fedora install): `~/.steam/steam/steamapps/compatdata/1286830/pfx/`

### Step 4 - Issue 2
> [Finalizing install and final shortcuts](https://github.com/Rash-in/StarParseLinux#3-install-starparse-part-2---app-updater--test-launch)

Since .steam is hidden, StarParse didn't show it in its file picker. Pressing Ctrl-H fixed this.

### Step 4 - Issue 3
> [Finalizing install and final shortcuts](https://github.com/Rash-in/StarParseLinux#3-install-starparse-part-2---app-updater--test-launch)

For some reason, StarParse didn't save my settings the first time I closed it and re-opened it. I re-entered the path and it worked the second time. I'm not sure why this was. Maybe I pressed x the first time and "Save Settings" the second? Not sure!

### Step 5
> [Addendum: Fonts and Font Sizes](https://github.com/Rash-in/StarParseLinux#5-addendum-fonts-and-font-sizes)

I've laid out the steps for Fedora below.

Install corefonts:
* `sudo dnf install curl cabextract xorg-x11-font-utils fontconfig`
* `sudo rpm -i https://downloads.sourceforge.net/project/mscorefonts2/rpms/msttcore-fonts-installer-2.6-1.noarch.rpm`

File to create or change: `~/.config/fontconfig/fonts.conf`
```
<?xml version='1.0'?>
<!DOCTYPE fontconfig SYSTEM 'fonts.dtd'>
<fontconfig>
  <match target="pattern">
  <test qual="any" name="family">
   <string>sans-serif</string>
  </test>
  <edit mode="assign" name="family">
   <string>Arial</string>
  </edit>
 </match>
 <dir>~/.fonts</dir>
</fontconfig>
```
Note that the Arch Wiki has a good article on fontconfig if you need to make any other changes.

Finally, restart StarParse.

### Step 6
> [Addendum: Overlays](https://github.com/Rash-in/StarParseLinux#6-addendum-overlays-gnome)

> This will also should be referenced as it was used for the settings [Overlays with KDE](https://github.com/Rash-in/StarParseLinux/wiki/Overlays-with-KDE)

This was the "fun" part. I was never actually fully successful here but got it to "good enough".

* The wiki article that you wrote was good but confusing. The screenshots are from built in settings, not the widget. The settings are in `System Settings | Window Management | Window Rules`.
* A note of caution on these settings, it's very buggy in here. Several times I had rules randomly disappearing or not applying.
* Despite trying for ages, I couldn't get the widget to work. For context - the reason why the widget is required is because you need some way of hiding the taskbar whenever StarParse is in focus since it's not a fullscreen application. Otherwise you end up with StarParse and the taskbar drawn over the game, rather than just StarParse.
* My specific issue with the widget was that it would cause a system process to crash. Upon rebooting itself, the system would refresh the taskbar and make it visible again. Therefore, it only hid the taskbar for 3 seconds or so!

I spend a long time trying various workarounds to no avail. My eventual solution was as follows:
* Important - Set the ingame graphics options to "windowed" mode (not "fullscreen windowed")
* Set taskbar to autohide itself
* Create a new "activity" with a black wallpaper ("activities" are basically KDE's name for virtual desktops with extra features)
* Set up the StarParse overlay window matching settings as per the screenshot in the wiki. Change "Match whole window class" to "No"
* (this has the side effect of meaning that the main StarParse window is also on top, you can just minimise it. Also, it means that the StarParse file picker gets drawn behind the main window. Disable this setting whenever you need to use it)
* Set up the game window matching setting as per the screenshot in the wiki. However, don't add the "Fullscreen", "Keep below other windows" and "block compositing" lines. I.e. We just want the window selection logic and "No titlebar and frame" forced on so that we can't see them when running in windowed mode
* Whenever launching the game and StarParse, run it from the new "activity" desktop that we created, rather than the default one.

This solution is far from perfect. Setting the game to windowed means that there is a slight gap top and bottom (hence the black wallpaper). This isn't the end of the world for me: When not using StarParse, I press alt-enter to go back to fullscreen and it's as if I never changed anything. Alt-enter returns to windowed mode