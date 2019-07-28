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
    "fileId": "me.zero.clarinet.Impact",
    "mainClass": "net.minecraft.launchwrapper.Launch",
    "mcVersion": "1.12.2",
    "name": "Impact 4.7",
    "order": 10,
    "version": "1.12.2-Impact_4.7",
    "+tweakers": [
        "clientapi.load.ClientTweaker",
        "baritone.launch.BaritoneTweaker"
    ],
    "+libraries": [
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
      "name": "com.github.ImpactDevelopment:SimpleTweaker:1.2",
      "downloads": {
        "artifact": {
          "path": "com/github/ImpactDevelopment/SimpleTweaker/1.2/SimpleTweaker-1.2.jar",
          "sha1": "d1d3856e7d9ba0c43f6d6a1d488cdd35e5098127",
          "size": 9938,
          "url": "https://impactdevelopment.github.io/maven/com/github/ImpactDevelopment/SimpleTweaker/1.2/SimpleTweaker-1.2.jar"
        }
      }
    },
    {
      "name": "com.github.ZeroMemes:Alpine:1.8",
      "downloads": {
        "artifact": {
          "path": "com/github/ZeroMemes/Alpine/1.8/Alpine-1.8.jar",
          "sha1": "dc6480b5df4f275d7f07a1c86079b653606d4547",
          "size": 11163,
          "url": "https://impactdevelopment.github.io/maven/com/github/ZeroMemes/Alpine/1.8/Alpine-1.8.jar"
        }
      }
    },
    {
      "name": "net.jodah:typetools:0.5.0",
      "downloads": {
        "artifact": {
          "path": "net/jodah/typetools/0.5.0/typetools-0.5.0.jar",
          "sha1": "f61380c805c48c98305157e2543ca0bfc91583fe",
          "size": 11800,
          "url": "https://repo.maven.apache.org/maven2/net/jodah/typetools/0.5.0/typetools-0.5.0.jar"
        }
      }
    },
    {
      "name": "org.spongepowered:mixin:0.7.11-SNAPSHOT",
      "downloads": {
        "artifact": {
          "path": "org/spongepowered/mixin/0.7.11-SNAPSHOT/mixin-0.7.11-SNAPSHOT.jar",
          "sha1": "7a670207bdb97db418118ad1e9bb42424ff3776d",
          "size": 1017668,
          "url": "https://impactdevelopment.github.io/maven/org/spongepowered/mixin/0.7.11-SNAPSHOT/mixin-0.7.11-SNAPSHOT.jar"
        }
      }
    },
    {
      "name": "com.github.ImpactDevelopment:Installer:0.5.4",
      "downloads": {
        "artifact": {
          "path": "com/github/ImpactDevelopment/Installer/0.5.4/Installer-0.5.4.jar",
          "sha1": "209e740dd35bdb6abc76d825a8c7d809a07b7085",
          "size": 1634680,
          "url": "https://impactdevelopment.github.io/maven/com/github/ImpactDevelopment/Installer/0.5.4/Installer-0.5.4.jar"
        }
      }
    },
    {
      "name": "club.minnced:java-discord-rpc:2.0.1",
      "downloads": {
        "artifact": {
          "path": "club/minnced/java-discord-rpc/2.0.1/java-discord-rpc-2.0.1.jar",
          "sha1": "ead41bb260edbf8dd93fad38f0a85b52d6da844c",
          "size": 7194,
          "url": "https://impactdevelopment.github.io/maven/club/minnced/java-discord-rpc/2.0.1/java-discord-rpc-2.0.1.jar"
        }
      }
    },
    {
      "name": "net.minecraft:launchwrapper:1.12",
      "downloads": {
        "artifact": {
          "path": "net/minecraft/launchwrapper/1.12/launchwrapper-1.12.jar",
          "sha1": "111e7bea9c968cdb3d06ef4632bf7ff0824d0f36",
          "size": 32999,
          "url": "https://libraries.minecraft.net/net/minecraft/launchwrapper/1.12/launchwrapper-1.12.jar"
        }
      }
    },
    {
      "name": "org.ow2.asm:asm-all:5.2",
      "downloads": {
        "artifact": {
          "path": "org/ow2/asm/asm-all/5.2/asm-all-5.2.jar",
          "sha1": "2ea49e08b876bbd33e0a7ce75c8f371d29e1f10a",
          "size": 247787,
          "url": "http://repo1.maven.org/maven2/org/ow2/asm/asm-all/5.2/asm-all-5.2.jar"
        }
      }
    },
    {
      "name": "club.minnced:discord-rpc-release:v3.3.0",
      "downloads": {
        "artifact": {
          "path": "club/minnced/discord-rpc-release/v3.3.0/discord-rpc-release-v3.3.0.jar",
          "sha1": "df54530ca097f94abc9a28d3b5153d8828a3f5b5",
          "size": 609446,
          "url": "https://impactdevelopment.github.io/maven/club/minnced/discord-rpc-release/v3.3.0/discord-rpc-release-v3.3.0.jar"
        }
      }
    }
    ]
}

```

</details>

<details> <summary><strong>Impact 4.7 for 1.13.2</strong></summary>

```json
{
    "fileId": "me.zero.clarinet.Impact",
    "mainClass": "net.minecraft.launchwrapper.Launch",
    "mcVersion": "1.13.2",
    "name": "Impact 4.7",
    "order": 10,
    "version": "1.13.2-Impact_4.7",
    "+tweakers": [
        "clientapi.load.ClientTweaker",
        "baritone.launch.BaritoneTweaker"
    ],
    "+libraries": [
    {
      "name": "com.github.ImpactDevelopment:Impact:4.7.2-1.13.2",
      "downloads": {
        "artifact": {
          "path": "com/github/ImpactDevelopment/Impact/4.7.2-1.13.2/Impact-4.7.2-1.13.2.jar",
          "sha1": "0f243fd1fd53cab48786588e4d1b1f725ad068e9",
          "size": 3262497,
          "url": "https://github.com/ImpactDevelopment/ImpactReleases/releases/download/4.7.2-1.13.2/Impact-4.7.2-1.13.2.jar"
        }
      }
    },
    {
      "name": "cabaletta:baritone-api:1.3.4",
      "downloads": {
        "artifact": {
          "path": "cabaletta/baritone-api/1.3.4/baritone-api-1.3.4.jar",
          "sha1": "a897c0078df05d885bff9fc8fb97ce50e49ad319",
          "size": 298298,
          "url": "https://github.com/cabaletta/baritone/releases/download/v1.3.4/baritone-api-1.3.4.jar"
        }
      }
    },
    {
      "name": "net.minecraft:launchwrapper:1.12",
      "downloads": {
        "artifact": {
          "path": "net/minecraft/launchwrapper/1.12/launchwrapper-1.12.jar",
          "sha1": "111e7bea9c968cdb3d06ef4632bf7ff0824d0f36",
          "size": 32999,
          "url": "https://libraries.minecraft.net/net/minecraft/launchwrapper/1.12/launchwrapper-1.12.jar"
        }
      }
    },
    {
      "name": "com.github.ImpactDevelopment:SimpleTweaker:1.2",
      "downloads": {
        "artifact": {
          "path": "com/github/ImpactDevelopment/SimpleTweaker/1.2/SimpleTweaker-1.2.jar",
          "sha1": "d1d3856e7d9ba0c43f6d6a1d488cdd35e5098127",
          "size": 9938,
          "url": "https://impactdevelopment.github.io/maven/com/github/ImpactDevelopment/SimpleTweaker/1.2/SimpleTweaker-1.2.jar"
        }
      }
    },
    {
      "name": "com.github.ZeroMemes:Alpine:1.8",
      "downloads": {
        "artifact": {
          "path": "com/github/ZeroMemes/Alpine/1.8/Alpine-1.8.jar",
          "sha1": "dc6480b5df4f275d7f07a1c86079b653606d4547",
          "size": 11163,
          "url": "https://impactdevelopment.github.io/maven/com/github/ZeroMemes/Alpine/1.8/Alpine-1.8.jar"
        }
      }
    },
    {
      "name": "net.jodah:typetools:0.5.0",
      "downloads": {
        "artifact": {
          "path": "net/jodah/typetools/0.5.0/typetools-0.5.0.jar",
          "sha1": "f61380c805c48c98305157e2543ca0bfc91583fe",
          "size": 11800,
          "url": "https://repo.maven.apache.org/maven2/net/jodah/typetools/0.5.0/typetools-0.5.0.jar"
        }
      }
    },
    {
      "name": "org.spongepowered:mixin:0.7.11-SNAPSHOT",
      "downloads": {
        "artifact": {
          "path": "org/spongepowered/mixin/0.7.11-SNAPSHOT/mixin-0.7.11-SNAPSHOT.jar",
          "sha1": "7a670207bdb97db418118ad1e9bb42424ff3776d",
          "size": 1017668,
          "url": "https://impactdevelopment.github.io/maven/org/spongepowered/mixin/0.7.11-SNAPSHOT/mixin-0.7.11-SNAPSHOT.jar"
        }
      }
    },
    {
      "name": "com.github.ImpactDevelopment:Installer:0.5.4",
      "downloads": {
        "artifact": {
          "path": "com/github/ImpactDevelopment/Installer/0.5.4/Installer-0.5.4.jar",
          "sha1": "209e740dd35bdb6abc76d825a8c7d809a07b7085",
          "size": 1634680,
          "url": "https://impactdevelopment.github.io/maven/com/github/ImpactDevelopment/Installer/0.5.4/Installer-0.5.4.jar"
        }
      }
    },
    {
      "name": "club.minnced:java-discord-rpc:2.0.1",
      "downloads": {
        "artifact": {
          "path": "club/minnced/java-discord-rpc/2.0.1/java-discord-rpc-2.0.1.jar",
          "sha1": "ead41bb260edbf8dd93fad38f0a85b52d6da844c",
          "size": 7194,
          "url": "https://impactdevelopment.github.io/maven/club/minnced/java-discord-rpc/2.0.1/java-discord-rpc-2.0.1.jar"
        }
      }
    },
    {
      "name": "org.ow2.asm:asm-all:5.2",
      "downloads": {
        "artifact": {
          "path": "org/ow2/asm/asm-all/5.2/asm-all-5.2.jar",
          "sha1": "2ea49e08b876bbd33e0a7ce75c8f371d29e1f10a",
          "size": 247787,
          "url": "http://repo1.maven.org/maven2/org/ow2/asm/asm-all/5.2/asm-all-5.2.jar"
        }
      }
    },
    {
      "name": "club.minnced:discord-rpc-release:v3.3.0",
      "downloads": {
        "artifact": {
          "path": "club/minnced/discord-rpc-release/v3.3.0/discord-rpc-release-v3.3.0.jar",
          "sha1": "df54530ca097f94abc9a28d3b5153d8828a3f5b5",
          "size": 609446,
          "url": "https://impactdevelopment.github.io/maven/club/minnced/discord-rpc-release/v3.3.0/discord-rpc-release-v3.3.0.jar"
        }
      }
    }
  ]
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
