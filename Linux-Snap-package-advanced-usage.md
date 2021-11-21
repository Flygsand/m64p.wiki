# Using the VRU (voice recognition unit)
Snaps don't connect the "audio-record" functionality automatically. You need to run:
```
sudo snap connect m64p:audio-record
```
to grant it permission to listen to audio.
# Using the Raphnet Raw Input Plugin
Run the following commands:
```
sudo wget "https://raw.githubusercontent.com/raphnet/gcn64tools/master/scripts/10-raphnet.rules" -O /etc/udev/rules.d/10-raphnet.rules
sudo reboot
```