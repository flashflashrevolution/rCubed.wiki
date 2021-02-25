(Draft in progress! TODO: Add pictures)

To run FFR on macOS, Wine needs to be installed. It is software that could run Windows programs on non-Windows operating systems. It currently supports <u>macOS Mountain Lion 10.8 to Catalina 10.15</u>.

1. Go to https://dl.winehq.org/wine-builds/macosx/download.html and click on the option that says 'Installer for "Wine Stable"'. A file should be downloaded onto your computer.
2. Double-click on the downloaded file (which should have a '.pkg' file extension), and the macOS installer program should open. Follow the instructions shown. ([I don't know what password to enter to start the installation!](#i-dont-know-what-password-to-enter-to-start-the-installation))
3. It doesn't matter whether you choose to install the package for all users or for your current user. Either choice is fine.
4. When the installation is done, you should see an entry that says "Wine Stable" in your Launchpad.
5. Click on the entry, and a new Terminal window should open. Close the Terminal window.
6. Download FFR from https://www.flashflashrevolution.com/download if you haven't done so yet. ([Note for macOS Catalina users](#note-for-macos-catalina-users))
7. Extract the downloaded zip.
8. Navigate to the extracted folder and double-click on the Windows executable file.
9. Have fun!

### I don't know what password to enter to start the installation!
If a window pops up prompting you to enter administrator credentials to proceed with the installation, and you don't know what the credentials are... you're pretty much out of luck unless you use/buy other software similar to Wine, run FFR through a Windows 7/8/8.1/10 VM, or manage to get browser Flash working to run FFR online.

### Note for macOS Catalina users:
<u>Only</u> the 64-bit engine could be run with Wine. For all other supported macOS versions, both the 32-bit and 64-bit engines could be run.