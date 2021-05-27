1. Download [ReaBlink](https://github.com/ak5k/reablink/releases/latest).
2. Place reaper_reablink.{dll,dylib,so} into REAPER UserPlugins directory.
3. Start REAPER.
4. Load helper/example scripts into REAPER (Actions > Show action list... > New action... > Load ReaScript... and select ReaBlink .lua files).
5. Start ReaBlink Monitor from action list.
6. Use ReaBlink scripts to control REAPER in sync with Link session.
7. Optionally, use ToggleStartStopSync and TogglePuppet to enable continuous syncronization between REAPER and Link session. When using Master or Puppet mode, REAPER timeline can be divided into 'scene-like' sections by using Tempo/time signature markers.

ReaScript API documentation is provided (Help > ReaScript documentation > 'Blink_' prefixed entries).
