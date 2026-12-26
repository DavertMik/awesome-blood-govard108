# Video source

The videos of this list are programs in Blood, made with [Bloodshot](https://github.com/anomalyco/bloodshot).

| Film | Video | Size |
| --- | --- | --- |
| `awesome_blood.blood` | [awesome-blood-launch.mp4](../awesome-blood-launch.mp4) | 1080 × 1350 |
| `awesome_blood_wide.blood` | [awesome-blood-wide.mp4](../awesome-blood-wide.mp4) | 1920 × 1080 |

To render one, set up a Bloodshot checkout as its README describes and install the font JetBrains Mono. The films expect the font in `/usr/share/fonts/TTF`; change `FontSpec` if yours is elsewhere. Then run these commands in the checkout, with `LIST` pointing at your copy of this repository:

```sh
mkdir -p target/awesome-blood
cp -r "$LIST"/media/launch-video/assets* target/awesome-blood/
cp "$LIST"/media/launch-video/*.blood src/examples/flagship/
./scripts/bloodshot render awesome_blood_wide target/awesome-blood-wide.mp4
```

Pictures of projects belong to their authors, see [showcase](../showcase/README.md). The CC0 license of this list does not cover them.
