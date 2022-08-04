# Frequently Asked Questions


### 1. What are the requirements for M64p?

The only main requirements are:
* A GPU that can support Vulkan 1.1 or higher
* A CPU that is capable of x86-64-v3 instruction flags (Haswell or better).

**It is not recommended to use integrated GPUs like Intel.**


### 2. How can I use cheats?

You can't. There is no cheat interface available with M64p.
You would have to patch the ROM for cheats yourself, google how to do this.


### 3. Can you add feature <xyz>?

No, sorry it takes a lot of time. You are welcome to add the feature yourself.


### 4. Can I use X plugin?

No, M64p only supports Parallel.

There is an older build from May 2021 that uses Glide64 but you'll be missing out on the latest features including bugfixes and optimizations.


### 5. What does m64p support?

M64p supports Memory Pak, Rumble Pak and Voice Recognition Unit emulation.
Also has support for Netplay and Save states.


### 6. Where can I get ROMs?

We can't help you with that as downloading ROMs for games you don't own is illegal.


### 7. I have an issue with mupen64plus or mupen64 fz can you fix it?
These emulators are not m64p, you will have to get in touch with their maintainers.

* [Mupen64PLus](https://github.com/mupen64plus)

* [Mupen64FZ Android](https://github.com/mupen64plus-ae/mupen64plus-ae)


### 8. I'm getting stuttering in-game.

Stuttering could be how the game was on original n64 hardware, these days we notice 'stutter' more because we are used to 60fps.

If you're absolutely sure its the emulator then open a ticket on the GitHub page: https://github.com/m64p/m64p/issues


### 9. Is it possible to add custom HD Textures?

Sorry, m64p cannot do this. Parallel-RDP (responsible for graphics) is a low-level graphics emulator that is not capable of recognizing HD textures.

Other N64 emulators can do this if they use an HD texture-capable graphics plugin.


### 10. This emulator won't open, it works fine on Retroarch.

Retroarch is not m64p and as such has different system requirements.

Make sure you meet the minimum requirements outlined in #1 and also complete the steps in #11.


### 11. It still won't open. Help!

Have you updated the drivers for your GPU?


**Do not use Windows Update for your video drivers!**

**Windows Update nearly always selects the wrong type of driver or installs a really old version, always get them from your chipset manufacturer.**


* [AMD Drivers](https://www.amd.com/en/support)

* [Nvidia Drivers](https://www.nvidia.co.uk/Download/index.aspx?lang=en-uk)

**I really recommend using DDU for clean driver installs.**

* [DDU Download](https://www.guru3d.com/files-details/display-driver-uninstaller-download.html)