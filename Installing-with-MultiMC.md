# Instruction for installing Impact with MultiMC

There is a [Video tutorial](https://www.youtube.com/watch?v=KbiA8Xoy6TU) available too, however we recomend you still read this section thoroughly.

## First, install Impact

See [[Installation]]

## Then follow these installation steps

1. Open [MultiMC](https://multimc.org/)
2. Create a **New Instance** using version the corresponding minecraft version (i.e. 1.12.2 or 1.13.2), name it `Impact 4.6`
3. Right click on instance and click *Edit Instance*
4. Go to the _Version_ tab
5. Click *Add Empty*
6. Choose name `Impact 4.6` and uuid `me.zero.clarinet.Impact`
7. Highlight `Impact 4.6` and click *Edit*
8. Type `Ctrl+A` and `Del` to remove any exiting contents
9. Paste the content of the corresponding drop down:

<details> <summary><strong>Impact 4.6 for 1.12.2</strong></summary>

```json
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
            "insert": "append",
            "MMC-depend": "hard",
			"downloads": {
                "artifact": {
                    "path": "org/spongepowered/mixin/0.7.10-SNAPSHOT/0.7.10-SNAPSHOT.jar",
                    "size": 1017668,
                    "sha1": "62282bd6b2a4a3b3a068e4900309858d91187df3",
                    "url": "https://repo.spongepowered.org/maven/org/spongepowered/mixin/0.7.10-SNAPSHOT/mixin-0.7.10-20180611.151716-1.jar"
                }
	        }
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


<details> <summary><strong>Impact 4.6 for 1.13.2</strong></summary>

```json
{
    "fileId": "me.zero.clarinet.Impact",
    "mainClass": "net.minecraft.launchwrapper.Launch",
    "mcVersion": "1.13.3",
    "name": "Impact 4.6",
    "order": 10,
    "version": "1.13.2-Impact_4.6",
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
            "name": "cabaletta:baritone-api:1.3",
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
            "insert": "append",
            "MMC-depend": "hard",
			"downloads": {
                "artifact": {
                    "path": "org/spongepowered/mixin/0.7.10-SNAPSHOT/0.7.10-SNAPSHOT.jar",
                    "size": 1017668,
                    "sha1": "62282bd6b2a4a3b3a068e4900309858d91187df3",
                    "url": "https://repo.spongepowered.org/maven/org/spongepowered/mixin/0.7.10-SNAPSHOT/mixin-0.7.10-20180611.151716-1.jar"
                }
	        }
        },
        {
            "name": "net.jodah:typetools:0.5.0",
            "url": "https://repo.maven.apache.org/maven2/",
            "insert": "append",
            "MMC-depend": "hard"
        },
        {
            "name": "org.ow2.asm:asm-all:5.2",
            "url": "http://repo1.maven.org/maven2/",
            "insert": "append",
            "MMC-depend": "hard"
        }
    ]
}
```

</details>

10. Save the file
11. Click Run and you should see Impact launch :smiley:
