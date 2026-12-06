# UnknownOS local manifest

UnknownOS is an unofficial, privacy-focused custom ROM based on LineageOS 24.0.
This repository tells `repo` to use the UnknownOS forks on top of the LineageOS
source. There is no public release (zip) yet.

## Get the source

Set up your build machine as described in the
[LineageOS wiki](https://wiki.lineageos.org/), then:

```sh
mkdir unknownos && cd unknownos
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
git clone https://github.com/UnknownOS-Project/local_manifests .repo/local_manifests
repo sync
vendor/unknown/fetch-tor.sh
# U Cam (needs the Android SDK and JDK 21, see the script header)
vendor/unknown/build-ucam.sh external/unknownos/UCam debug
```

## Build for the emulator

```sh
source build/envsetup.sh
breakfast sdk_phone_x86_64
m
```

Then start it:

```sh
emulator -skin 1080x2400 -wipe-data
```

The Pixel 8 (`shiba`) is the first real target and has not been built or tested yet.

## Credits

Based on [LineageOS](https://lineageos.org/) and the Android Open Source Project.
UnknownOS is not affiliated with or endorsed by LineageOS, Google or the Tor Project.
