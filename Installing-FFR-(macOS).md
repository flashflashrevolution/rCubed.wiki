(Draft in progress! TODO: Add pictures)

To run FFR on macOS, Wine needs to be installed. It is software that could run Windows programs on non-Windows operating systems. It currently supports <u>macOS Mountain Lion 10.8 to Catalina 10.15</u>.

1. Go to https://dl.winehq.org/wine-builds/macosx/download.html and click on the option that says 'Installer for "Wine Stable"'. A file should be downloaded onto your computer.
2. Double-click on the downloaded file and the macOS installer program should open. Follow the instructions shown. ([I don't know what password to enter to start the installation!](#i-dont-know-what-password-to-enter-to-start-the-installation))
3. It doesn't matter whether you choose to install the package for all users or for your current user. Either choice is fine.
4. When the installation is done, you should see an entry that says "Wine Stable" in your Launchpad.
5. Click on the entry, and a new Terminal window should open. Close the Terminal window.
6. Download FFR from https://www.flashflashrevolution.com/download. ([Note for macOS Catalina users](#note-for-macos-catalina-users))
7. Extract the downloaded zip.
8. Go into the extracted folder and double-click on the FFR executable.
9. Have fun!

### I don't know what password to enter to start the installation!
If a window pops up prompting you to enter administrator credentials to proceed with the installation, and you don't know what the credentials are, you would have to do one of the following instead:
1. Use or buy other software similar to Wine (e.g. Qemu, CrossOver). This is the most recommended method.
2. Run FFR through a Windows 7/8/8.1/10 virtual machine. This would most likely degrade gameplay performance severely.
3. Manage to get browser Flash working to run FFR online. This isn't recommended as Flash makes your browser more vulnerable, and the web versions might be taken offline one day since they aren't supported anymore.
4. Use Adobe Flash Player to load and play the web version of FFR. This also isn't recommended for basically the same reasons for method 3.

### Note for macOS Catalina users:
<u>Only</u> the 64-bit engine could be run with Wine. For all other supported macOS versions, both the 32-bit and 64-bit engines could be run.