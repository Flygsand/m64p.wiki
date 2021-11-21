# Using the VRU (voice recognition unit)
Snaps don't connect the "audio-record" functionality automatically. You need to run:
```
sudo snap connect m64p:audio-record
```
to grant it permission to listen to audio.
# Using the Raphnet Raw Input Plugin
**The Snap package does not currently support Raphnet adapters. I am waiting for better hotplug support (https://snapcraft.io/docs/hotplug-support)**
