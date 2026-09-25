# Troubleshooting

**The plugin doesn't show up in my DAW.**
Make sure the whole `Dubgefahren.vst3` *folder* is in `C:\Program Files\Common Files\VST3\`
(not just a file from inside it), then rescan plugins. Dubgefahren is an **instrument** — look in the
instrument list, not under audio effects. It is 64-bit only.

**Windows warns about the download.**
The binaries are not code-signed. Choose *More info → Run anyway*, or unblock the zip in its
file properties before unzipping.

**Pads don't react.**
Check that your controller sends notes 36–51 to the track. Notes outside that range are ignored.
Some DAWs label note 36 as C1, others as C2.

**A siren doesn't stop.**
It is probably in **Latch** mode — tap its pad again. The **PANIC** button stops everything.
Also check *Latch bei Stopp*: with *Weiterlaufen* latched sirens keep running after you stop the transport.

**Panic only works every other press.**
Panic reacts to the parameter going from off to on. Map it to a momentary button that sends 127 on
press and 0 on release, not to a toggle.

**The delay keeps getting louder.**
That's feedback above 100 % — self-oscillation, a dub feature. The output limiter keeps it below
−0.3 dBFS. Turn *Delay Feedback* below 100 % or reduce *Delay Mix* to tame it.

**My kits folder setting is ignored.**
Check the JSON (backslashes doubled, valid syntax), that the folder exists, and that you edited the
config inside the installed bundle
(`…\VST3\Dubgefahren.vst3\Contents\Resources\Dubgefahren.config.json`). The config is read when the
plugin loads — reload it after editing. An invalid config produces a notice when you open the kit menu.

**A kit won't load.**
The error message tells you why: not JSON, not a Dubgefahren kit, from a newer plugin version, not
exactly 16 slots, or a non-numeric value. Nothing is changed when loading fails.

**Installing with `build.ps1 install` fails.**
Run PowerShell as administrator, and close your DAW first — Windows can't replace a plugin DLL that is loaded.

**Something else?**
Open an issue: https://github.com/atze187/dubgefahren/issues
