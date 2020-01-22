# Installing with MultiMC

<!-- commented out as video is outdated -->
<!-- There is a [Video tutorial](https://www.youtube.com/watch?v=KbiA8Xoy6TU) available too, however we recomend you still read this section thoroughly. -->

## Step 1: Download Impact Installer and install MultiMC

- You can find the latest version of Impact Installer [here](https://github.com/ImpactDevelopment/Installer/releases). Note you'll need at least version 0.8.0 for this process.
- You can download MultiMC from their [website](https://multimc.org/). See their instructions for [how to install MultiMC](https://multimc.org/#Download) on your Operating System.

## Step 2: Generate a MultiMC JSON patch using Impact Installer

1. Open Impact Installer (see [[Setup FAQ]] if you have issues)
2. Select `Install for: "Show MultiMC JSON"`
3. Choose the Minecraft/Impact version combo you want (`latest` is recommended)
4. Click "Install"

![Impact Installer screenshot](https://i.imgur.com/PyW5Xuo.png)

5. A window will appear saying "Here is the MultiMC JSON...", click "OK"

![Here is the MultiMC JSON confirmation](https://i.imgur.com/ZyemrM0.png)

6. Somewhere else on your screen will be a window containing a bunch of complicated looking JSON code. You'll need that for step 3...

![Generated JSON window](https://i.imgur.com/a8PATem.png)

NOTE: You can use `Ctrl+A` followed by `Ctrl+C` to copy the generated JSON code

## Step 3: Then follow these installation steps

1. Open [MultiMC](https://multimc.org/)
2. Create a **New Instance** using version the corresponding minecraft version, choose a memorable name, e.g. `Impact 4.8.3`
3. Right click on instance and click *Edit Instance*
4. Go to the _Version_ tab
5. Click *Add Empty*
6. Choose an appropriate name, e.g. `Impact 4.8.3 for 1.12.2`, and exact uuid: `net.impactclient.Impact`
7. Select `Impact 4.8.3 for 1.12.2` (or whatever you just typed) and click *Edit* on right side
8. Type `Ctrl+A` and `Del` to remove any exiting contents
9. Paste the JSON content generated earlier by Impact Installer:
    - Click on the window (containing generated JSON code) that Impact Installer opened earlier in Step 2
    - Enter `Ctrl+A` and then `Ctrl+C` to copy the JSON code
    - Click on the window MultiMC just opened to edit your new version entry
    - Enter `Ctrl+V` to paste in the generated JSON code
10. Save the file
11. Click Run and you should see Impact launch :smiley:
 
