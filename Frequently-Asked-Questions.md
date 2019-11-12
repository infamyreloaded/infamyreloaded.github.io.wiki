# Infamy Reloaded Frequently Asked Questions

## How do I download the modpack?
1. Download the Technic Launcher [here](https://www.technicpack.net/download)
2. In the top left corner where it says `Add Pack or Search`, paste this in `http://api.technicpack.net/modpack/totalwarcraft-factions`
3. Then click install
4. Once installed change the ram amount to 3 or more. `*WARNING* THIS VALUE CANNOT BE MORE THAN HALF OF YOUR SYSTEM TOTAL RAM`. We recommend allocating 4 or more.
5. If you can't change allocated ram to more then 1gb then you need to upgrade your java version to 64bit!

## The Modpack crashes on startup
If you haven't allocated 3gbs or more of ram, do that first. We recommend using 4gbs for the pack. If you can't allocate more than 1gb of ram to the Technic Launcher, you need to install [64bit Java](https://github.com/infamyreloaded/infamyreloaded.github.io/wiki/Frequently-Asked-Questions#how-do-i-upgrade-my-java-version-to-64-bit).

![](https://i.imgur.com/sOMWar4.png)

If you still crash after that, then there is some other issue. Have you added any extra mods? If so remove those and try to start the pack. If it works, then that extra mod was the problem. Also be sure you are only using whitelisted mods and those are located in the `#whitelisted-mods` channel on our discord server.

If you are still crashing, please ask us in our Discord support channel. Be sure to follow the [support guidelines](https://github.com/infamyreloaded/infamyreloaded.github.io/wiki/Support-Guidelines).

## How do I upgrade my Java version to 64 bit?
Running a 32bit Java version on a 64bit Operating System will prevent you from allocating more than 1GB of ram to the Technic launcher.
**In order to update to Java 8 64-Bit, please follow these instructions:**
1. Close the Technic launcher.
2. Open http://java.com/en/download/manual.jsp in your web browser
3. Download the version that has 64-bit in it for you operating system. If you're using Windows download the one that says Windows Offline (64-Bit).
4. After the download is complete. You must install it. You can do so by double clicking on the icon to run it.
5. After it installs start up the Technic launcher again.
6. Click on Launcher Options in the top right of the screen.
7. Click on the tab called Java Settings
8. Click on the dropdown called Minecraft Java Version and select the option that says 1.8_181 64-Bit.
9. Click the dropdown called Memory and select an option that's greater than 2gbs. We recommend running 4gbs!

## "Timed Out" when connecting to the server.
This happens when the client isn't able to connect within the default Minecraft timeout threshold. It can be caused by slow internet, slow computer, being incredibly far away from the server location and loading into an area that has lots and lots of machines in it.

1. Open the Technic Launcher and click **Launcher Options** on the top right.
2. Click on the tab **Java Settings**
3. Add `-Dfml.readTimeout=60` where it says **Java Args**.
4. Start the modpack
5. If you still time out, change it to `-Dfml.readTimeout=120` instead.

![](https://i.imgur.com/PiMlVBL.png)
