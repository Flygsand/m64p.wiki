# Using the VRU (voice recognition unit)
Snaps don't connect the "audio-record" functionality automatically. You need to run:
```
sudo snap connect m64p:audio-record
```
to grant it permission to listen to audio.