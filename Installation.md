## Installation

> This guide is for Impact 4.5 and 4.6

_Before installing, make sure that you have the corresponding version _ **`Vanilla 1.12.2 or Vanilla 1.13.2`** _installed (start Minecraft with the corresponding version)._

1. Open up "Run" (`WIN+R`)
2. Type `%appdata%`
3. Press "OK"
4. Open the folder `.minecraft`
5. Drag+Drop the folder into `versions`
6. Launch Minecraft
7. Create a new profile using the just installed version
8. Launch the profile, and you're done!

### Other operating systems

Rather than using `WIN+R` and navigating to `%appdata%\.minecraft`, instead navigate to the [.minecraft directory](https://minecraft.gamepedia.com/.minecraft) location for your Operating System. All subsequent steps are the same.

- Windows: `%appdata%\.minecraft`
- Linux: `~/.minecraft`
- Mac OS X: `~/Library/Application Support/minecraft`

## (Advanced) Installing Impact with MultiMC
1. Open [MultiMC](https://multimc.org/)
2. Create a **New Instance** using version `1.12.2` or `1.13.2`, name it `Impact 4.5` or `Impact 4.6` 
3. Right click on instance and click *Edit Instance*
4. Go to the _Version_ tab
5. Click *Add Empty*
6. Choose name `Impact 4.5` or `Impact 4.6` and uuid `me.zero.clarinet.Impact`
7. Highlight Impact 4.5 and click *Edit*
<details> <summary><strong>8. Paste this: (Impact 4.5) (replacing anything in there already)</strong></summary>

```
{
    "fileId": "me.zero.clarinet.Impact",
    "mainClass": "net.minecraft.launchwrapper.Launch",
    "mcVersion": "1.12.2",
    "name": "Impact 4.5",
    "order": 10,
    "version": "1.12.2-Impact_4.5",
    "+tweakers": [
        "clientapi.load.ClientTweaker",
        "baritone.launch.BaritoneTweaker"
    ],
    "+libraries": [
        {
      "name": "net.minecraft:launchwrapper:1.12",
      "insert": "append",
      "MMC-depend": "hard"

    },
    {
      "name": "com.github.ImpactDevelopment:Impact:4.5-1.12.2",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "com.github.ImpactDevelopment:SimpleTweaker:1.2",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "pw.knx:feather:1.0-R1",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "cabaletta:baritone-api:1.2",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "com.github.ZeroMemes:Alpine:1.8",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "club.minnced:java-discord-rpc:2.0.1",
      "url": "https://jcenter.bintray.com/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "club.minnced:discord-rpc-release:v3.3.0",
      "url": "https://jcenter.bintray.com/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "org.spongepowered:mixin:0.7.11-SNAPSHOT",
      "url": "http://dl.liteloader.com/versions/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "net.jodah:typetools:0.5.0",
      "url": "https://repo.maven.apache.org/maven2/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "org.ow2.asm:asm-all:5.0.3",
      "url": "http://repo1.maven.org/maven2/",
      "insert": "append",
      "MMC-depend": "hard"
    }
    ]
}
```

</details>   
‌‌ 

<details> <summary><strong>8. Paste this: (Impact 4.6 for 1.12.2) (replacing anything in there already)</strong></summary>

```
{
    "fileId": "me.zero.clarinet.Impact",
    "mainClass": "net.minecraft.launchwrapper.Launch",
    "mcVersion": "1.12.2",
    "name": "Impact 4.6",
    "order": 10,
    "version": "1.12.2-Impact_4.6",
    "+tweakers": [
        "clientapi.load.ClientTweaker",
        "baritone.launch.BaritoneTweaker"
    ],
    "+libraries": [
        {
      "name": "net.minecraft:launchwrapper:1.12",
      "insert": "append",
      "MMC-depend": "hard"

    },
    {
      "name": "com.github.ImpactDevelopment:Impact:4.6-1.12.2",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "com.github.ImpactDevelopment:SimpleTweaker:1.2",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "pw.knx:feather:1.0-R1",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "cabaletta:baritone-api:1.2",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "com.github.ZeroMemes:Alpine:1.8",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "club.minnced:java-discord-rpc:2.0.1",
      "url": "https://jcenter.bintray.com/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "club.minnced:discord-rpc-release:v3.3.0",
      "url": "https://jcenter.bintray.com/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "org.spongepowered:mixin:0.7.11-SNAPSHOT",
      "url": "http://dl.liteloader.com/versions/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "net.jodah:typetools:0.5.0",
      "url": "https://repo.maven.apache.org/maven2/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "org.ow2.asm:asm-all:5.0.3",
      "url": "http://repo1.maven.org/maven2/",
      "insert": "append",
      "MMC-depend": "hard"
    }
    ]
}
```

</details>   


<details> <summary><strong>8. Paste this: (Impact 4.6 for 1.13.2) (replacing anything in there already)</strong></summary>

```
{
    "fileId": "me.zero.clarinet.Impact",
    "mainClass": "net.minecraft.launchwrapper.Launch",
    "mcVersion": "1.13.2",
    "name": "Impact 4.6",
    "order": 10,
    "version": "1.13.2-Impact_4.6",
    "+tweakers": [
        "clientapi.load.ClientTweaker",
        "baritone.launch.BaritoneTweaker"
    ],
    "+libraries": [
        {
      "name": "net.minecraft:launchwrapper:1.13",
      "insert": "append",
      "MMC-depend": "hard"

    },
    {
      "name": "com.github.ImpactDevelopment:Impact:4.6-1.13.2",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "com.github.ImpactDevelopment:SimpleTweaker:1.2",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "pw.knx:feather:1.0-R1",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "cabaletta:baritone-api:1.2",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "com.github.ZeroMemes:Alpine:1.8",
      "url": "https://impactdevelopment.github.io/maven/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "club.minnced:java-discord-rpc:2.0.1",
      "url": "https://jcenter.bintray.com/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "club.minnced:discord-rpc-release:v3.3.0",
      "url": "https://jcenter.bintray.com/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "org.spongepowered:mixin:0.7.11-SNAPSHOT",
      "url": "http://dl.liteloader.com/versions/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "net.jodah:typetools:0.5.0",
      "url": "https://repo.maven.apache.org/maven2/",
      "insert": "append",
      "MMC-depend": "hard"
    },
    {
      "name": "org.ow2.asm:asm-all:5.0.3",
      "url": "http://repo1.maven.org/maven2/",
      "insert": "append",
      "MMC-depend": "hard"
    }
    ]
}
```

</details>   
9. Save the file
10. Click Run and you should see Impact launch :smiley:
