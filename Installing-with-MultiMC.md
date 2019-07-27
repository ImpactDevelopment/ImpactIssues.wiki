# Installing with MultiMC

There is a [Video tutorial](https://www.youtube.com/watch?v=KbiA8Xoy6TU) available too, however we recomend you still read this section thoroughly.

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


<details> <summary><strong>Impact 4.7 for 1.12.2</strong></summary>

```json
{
    "+tweakers": [
        "clientapi.load.ClientTweaker",
        "baritone.launch.BaritoneTweaker"
    ],
    "formatVersion": 1,
    "libraries": [
        {
            "name": "net.minecraft:launchwrapper:1.12"
        },
        {
      "name": "com.github.ImpactDevelopment:Impact:4.7.2-1.12.2",
      "downloads": {
        "artifact": {
          "path": "com/github/ImpactDevelopment/Impact/4.7.2-1.12.2/Impact-4.7.2-1.12.2.jar",
          "sha1": "57ece968d697b20acd51a5a8b6f6448b77b81aec",
          "size": 3246893,
          "url": "https://github.com/ImpactDevelopment/ImpactReleases/releases/download/4.7.2-1.12.2/Impact-4.7.2-1.12.2.jar"
        }
      }
    },
        {
            "name": "com.github.ImpactDevelopment:SimpleTweaker:1.2",
            "url": "https://impactdevelopment.github.io/maven/"
        },
        {
            "name": "pw.knx:feather:1.0-R1",
            "url": "https://impactdevelopment.github.io/maven/"
        },
        {
      "name": "cabaletta:baritone-api:1.2.8",
      "downloads": {
        "artifact": {
          "path": "cabaletta/baritone-api/1.2.8/baritone-api-1.2.8.jar",
          "sha1": "5b80c69e7afc59474332a978f6626c4a66ca981e",
          "size": 294546,
          "url": "https://github.com/cabaletta/baritone/releases/download/v1.2.8/baritone-api-1.2.8.jar"
        }
      }
    },
        {
            "name": "com.github.ZeroMemes:Alpine:1.8",
            "url": "https://impactdevelopment.github.io/maven/"
        },
        {
            "name": "club.minnced:java-discord-rpc:2.0.1",
            "url": "https://jcenter.bintray.com/"
        },
        {
            "name": "club.minnced:discord-rpc-release:v3.3.0",
            "url": "https://jcenter.bintray.com/"
        },
        {
            "downloads": {
                "artifact": {
                    "path": "org/spongepowered/mixin/0.7.10-SNAPSHOT/0.7.10-SNAPSHOT.jar",
                    "sha1": "62282bd6b2a4a3b3a068e4900309858d91187df3",
                    "size": 1017668,
                    "url": "https://repo.spongepowered.org/maven/org/spongepowered/mixin/0.7.10-SNAPSHOT/mixin-0.7.10-20180611.151716-1.jar"
                }
            },
            "name": "org.spongepowered:mixin:0.7.11-SNAPSHOT"
        },
        {
            "name": "net.jodah:typetools:0.5.0",
            "url": "https://repo.maven.apache.org/maven2/"
        },
        {
            "name": "org.ow2.asm:asm-all:5.2",
            "url": "http://repo1.maven.org/maven2/"
        }
    ],
    "mainClass": "net.minecraft.launchwrapper.Launch",
    "name": "Impact 4.7.2",
    "requires": [
        {
            "equals": "1.12.2",
            "uid": "net.minecraft"
        }
    ],
    "uid": "me.zero.clarinet.Impact",
    "version": "1.12.2-Impact_4.7.2"
}

```

</details>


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
