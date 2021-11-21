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
After your machine has rebooted, run this command to figure out which hidraw devices represent your Raphnet adapter:
```
wget -qO - "https://raw.githubusercontent.com/loganmc10/m64p/main/scripts/list_hidraw.sh" | bash
```
The output should look something like this:
```
hidraw0 	 raphnet technologies Dual N64 to USB v3.6
hidraw1 	 raphnet technologies Dual N64 to USB v3.6
hidraw2 	 raphnet technologies Dual N64 to USB v3.6
hidraw3 	 Logitech USB Receiver
hidraw4 	 Logitech Wireless Mouse
hidraw5 	 Logitech K540/K545
hidraw6 	 ASUS ROG Gladius II
hidraw7 	 ASUS ROG Gladius II
hidraw8 	 ASUS ROG Gladius II
```
So you can see that on my machine, the raphnet adapter is hidraw0, hidraw1, and hidraw2.