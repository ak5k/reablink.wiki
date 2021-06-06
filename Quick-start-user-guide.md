1. Download [ReaBlink](https://github.com/ak5k/reablink/releases/latest). REAPER 5.62 running on Windows Vista or macOS Mojave 64-bit or later required. Pre-built Linux releases require a quite recent distro to run. For older Linux platforms, see [build from source on Linux](https://github.com/ak5k/reablink/wiki/Building-from-source-on-Linux). Technically works with any audio drivers, but ALSA, ASIO or CoreAudio are strongly recommended. 
2. Place reaper_reablink...{dll,dylib,so} into REAPER UserPlugins directory.
3. Start REAPER.
4. Load helper/example scripts into REAPER (Actions > Show action list... > New action... > Load ReaScript... and select ReaBlink .lua files).
5. Start ReaBlink Monitor from action list.
6. ReaBlink Monitor enables Blink (SetEnabled), SetStartStopSyncEnabled, SetCaptureTransportCommands and SetPuppet. REAPER should now be listening for transport and tempo changes in Link session, and broadcast local changes in transport state or tempo. Master and Puppet modes use current active tempo/time signature marker, so they be used to divide REAPER timeline into 'scene-like' sections.

ReaScript API documentation is provided (Help > ReaScript documentation > 'Blink_' prefixed entries). When developing Link session scripts using ReaBlink, it's probably beneficial to modify ReaBlink Monitor (or create new), and remove SetEnabled, SetStartStopSyncEnabled, SetCaptureTransportCommands and SetPuppet entries.

Check forum thread for [more information](https://forum.cockos.com/showthread.php?t=254027) and discussion.