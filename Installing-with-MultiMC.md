# Installing with MultiMC

There is a [Video tutorial](https://www.youtube.com/watch?v=KbiA8Xoy6TU) available too, however we recomend you still read this section thoroughly.

## Then follow these installation steps

1. Open [MultiMC](https://multimc.org/)
2. Create a **New Instance** using version the corresponding minecraft version (i.e. 1.12.2, 1.13.2 or 1.14.4), name it `Impact 4.8.1`
3. Right click on instance and click *Edit Instance*
4. Go to the _Version_ tab
5. Click *Add Empty*
6. Choose name `Impact 4.8.1` and uuid `me.zero.clarinet.Impact`
7. Select `Impact 4.8.1` and click *Edit* on right side
8. Type `Ctrl+A` and `Del` to remove any exiting contents
9. Paste the content of the corresponding drop down:


<details> <summary><strong>Impact 4.8.1 for 1.12.2</strong></summary>

```json
{
    "fileId": "me.zero.clarinet.Impact",
    "mainClass": "net.minecraft.launchwrapper.Launch",
    "mcVersion": "1.12.2",
    "name": "Impact 4.8.1",
    "order": 10,
    "version": "1.12.2-Impact_4.8.1",
    "+tweakers": [
        "clientapi.load.ClientTweaker",
        "baritone.launch.BaritoneTweaker"
    ],
    "+libraries": [
      {
        "name": "com.github.ImpactDevelopment:Impact:4.8.1-1.12.2",
        "downloads": {
          "artifact": {
            "path": "com/github/ImpactDevelopment/Impact/4.8.1-1.12.2/Impact-4.8.1-1.12.2.jar",
            "sha1": "3e062fca1890819e1788a33bda7f8a852fcb9398",
            "size": 3337214,
            "url": "https://github.com/ImpactDevelopment/ImpactReleases/releases/download/4.8.1-1.12.2/Impact-4.8.1-1.12.2.jar"
          }
        }
      },
      {
        "name": "cabaletta:baritone-api:1.2.10",
        "downloads": {
          "artifact": {
            "path": "cabaletta/baritone-api/1.2.10/baritone-api-1.2.10.jar",
            "sha1": "827278f5b17279baaaecd127458c59ad1906bd2a",
            "size": 437759,
            "url": "https://github.com/cabaletta/baritone/releases/download/v1.2.10/baritone-api-1.2.10.jar"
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
      "name": "com.github.ImpactDevelopment:Installer:0.7.3",
      "downloads": {
        "artifact": {
          "path": "com/github/ImpactDevelopment/Installer/0.7.3/Installer-0.7.3.jar",
          "sha1": "e228a70b6439b23d7b17c3b1e1b25a643f3caf5f",
          "size": 2189502,
          "url": "https://impactdevelopment.github.io/maven/com/github/ImpactDevelopment/Installer/0.7.3/Installer-0.7.3.jar"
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

<details> <summary><strong>Impact 4.8.1 for 1.13.2</strong></summary>

```json
{
    "fileId": "me.zero.clarinet.Impact",
    "mainClass": "net.minecraft.launchwrapper.Launch",
    "mcVersion": "1.13.2",
    "name": "Impact 4.8.1",
    "order": 10,
    "version": "1.13.2-Impact_4.8.1",
    "+tweakers": [
        "clientapi.load.ClientTweaker",
        "baritone.launch.BaritoneTweaker"
    ],
    "+libraries": [
      {
        "name": "com.github.ImpactDevelopment:Impact:4.8.1-1.12.2",
        "downloads": {
          "artifact": {
            "path": "com/github/ImpactDevelopment/Impact/4.8.1-1.12.2/Impact-4.8.1-1.12.2.jar",
            "sha1": "3e062fca1890819e1788a33bda7f8a852fcb9398",
            "size": 3337214,
            "url": "https://github.com/ImpactDevelopment/ImpactReleases/releases/download/4.8.1-1.12.2/Impact-4.8.1-1.12.2.jar"
          }
        }
      },
      {
        "name": "cabaletta:baritone-api:1.2.10",
        "downloads": {
          "artifact": {
            "path": "cabaletta/baritone-api/1.2.10/baritone-api-1.2.10.jar",
            "sha1": "827278f5b17279baaaecd127458c59ad1906bd2a",
            "size": 437759,
            "url": "https://github.com/cabaletta/baritone/releases/download/v1.2.10/baritone-api-1.2.10.jar"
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
      "name": "com.github.ImpactDevelopment:Installer:0.7.3",
      "downloads": {
        "artifact": {
          "path": "com/github/ImpactDevelopment/Installer/0.7.3/Installer-0.7.3.jar",
          "sha1": "e228a70b6439b23d7b17c3b1e1b25a643f3caf5f",
          "size": 2189502,
          "url": "https://impactdevelopment.github.io/maven/com/github/ImpactDevelopment/Installer/0.7.3/Installer-0.7.3.jar"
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

<details> <summary><strong>Impact 4.8.1 for 1.14.4</strong></summary>

```json 
{
    "fileId": "me.zero.clarinet.Impact",
    "mainClass": "net.minecraft.launchwrapper.Launch",
    "mcVersion": "1.14.4",
    "name": "Impact 4.8.1",
    "order": 10,
    "version": "1.14.4-Impact_4.8.1",
    "+tweakers": [
        "clientapi.load.ClientTweaker",
        "baritone.launch.BaritoneTweaker"
    ],
    "+libraries": [
      {
        "name": "com.github.ImpactDevelopment:Impact:4.8.1-1.14.4",
        "downloads": {
          "artifact": {
            "path": "com/github/ImpactDevelopment/Impact/4.8.1-1.14.4/Impact-4.8.1-1.14.4.jar",
            "sha1": "5a1006049db7fc0d873e8aad0f2bbe0630d052d0",
            "size": 3292895,
            "url": "https://github.com/ImpactDevelopment/ImpactReleases/releases/download/4.8.1-1.14.4/Impact-4.8.1-1.14.4.jar"
          }
        }
      },
      {
        "name": "cabaletta:baritone-api:1.4.2",
        "downloads": {
          "artifact": {
            "path": "cabaletta/baritone-api/1.4.2/baritone-api-1.4.2.jar",
            "sha1": "91cac131268e9f996df2f9aac5a95aa7df12394d",
            "size": 435973,
            "url": "https://github.com/cabaletta/baritone/releases/download/v1.4.2/baritone-api-1.4.2.jar"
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
      "name": "com.github.ImpactDevelopment:Installer:0.7.3",
      "downloads": {
        "artifact": {
          "path": "com/github/ImpactDevelopment/Installer/0.7.3/Installer-0.7.3.jar",
          "sha1": "e228a70b6439b23d7b17c3b1e1b25a643f3caf5f",
          "size": 2189502,
          "url": "https://impactdevelopment.github.io/maven/com/github/ImpactDevelopment/Installer/0.7.3/Installer-0.7.3.jar"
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
}```

</details>

10. Save the file
11. Click Run and you should see Impact launch :smiley:
