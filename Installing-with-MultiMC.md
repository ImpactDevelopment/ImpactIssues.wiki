# Installing with MultiMC

<!-- commented out as video is outdated -->
<!-- There is a [Video tutorial](https://www.youtube.com/watch?v=KbiA8Xoy6TU) available too, however we recomend you still read this section thoroughly. -->

## Step 1: Download Impact Installer and install MultiMC

- You can find the latest version of Impact Installer [here](https://github.com/ImpactDevelopment/Installer/releases). Note you'll need at least version 0.8.0 for this process.
- You can download MultiMC from their [website](https://linkify.me/yvgrATe). See their instructions for [how to install MultiMC](https://multimc.org/#Download) on your Operating System.

## Step 2: Just Install It™

1. Open Impact Installer (see [[Setup FAQ]] if you have issues)
2. Select `Install for: "MultiMC Instance"`
3. Use `Browse` to select your MultiMC install directory
4. Choose the Minecraft/Impact version combo you want (`latest` is recommended)
5. Select if you would like to include OptiFine in your Impact instance
6. Click "Install"

---

## ⚠️ **This section (and onwards) is for older (before 0.9.3) Impact Installer versions only.**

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
 
## Adding OptiFine for 1.14+

**Impact Installer's optifine json not working so set optifine version to none**

1. Have Minecraft 1.14.4 installed on the default MC launcher.
1. Run the OptiFine installer and extract, then move the extracted JAR to your instance's libraries folder and remove the "_MOD" suffix from the filename.
1. Run the OptiFine installer again but now Install OptiFine for default MC launcher.
1. Go to %appdata%\.minecraft\libraries\optifine\launchwrapper-of\2.1 and copy the JAR to your instance's libraries folder.
1. Go to the Version tab for your instance in MultiMC.
1. Add Empty
1. Name: OptiFine
1. uid: optifine.Optifine
1. Edit it
1. Paste the following into the file (if your optifine version isn't same change line 13, 15 and 27 )

<details>
  <summary><b>Click for lines</b></summary>

```
{
    "+tweakers": [
        "optifine.OptiFineTweaker"
    ],
    "formatVersion": 1,
    "libraries": [
        {
            "MMC-filename": "launchwrapper-of-2.1.jar",
            "MMC-hint": "local",
            "name": "optifine:launchwrapper-of:2.1"
        },
        {
            "MMC-filename": "OptiFine_1.14.4_HD_U_F5.jar",
            "MMC-hint": "local",
            "name": "optifine:OptiFine:1.14.4_HD_U_F5"
        }
    ],
    "mainClass": "net.minecraft.launchwrapper.Launch",
    "name": "OptiFine",
    "requires": [
        {
            "equals": "1.14.4",
            "uid": "net.minecraft"
        }
    ],
    "uid": "optifine.Optifine",
    "version": "1.14.4_HD_U_F5"
}
```

</details>