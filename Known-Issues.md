This page describes long time issues that have not been fixed yet and often require fixing a third-party library first.

* [Spotify Ads are louder than actual songs](#user-content-spotify-ads-are-louder-than-actual-songs)

Spotify Ads are louder than actual songs
-----------------------------------------

Spotify uses two technologies for audio streams: **Flash plugin** for music playback and **HTML5 Audio** for commercials. Unfortunately, these two audio streams have **incompatible volume scaling** in PulseAudio. There are two scenario that seems to works though.

### With PulseAudio flat volumes disabled (recommended)

1. Make sure PulseAudio flat volumes feature is disabled (see [instructions bellow](#user-content-pulseaudio-flat-volumes)).
2. Set an *output volume (master/system)* to 0%.
3. Make sure a volume of the *Alsa plug-in [WebKitPluginProcess2] stream* is set to 100%.
4. Start playback in Spotify web app and use the volume slider in the right sidebar of the web app to set volume to 100%.
5. Increase the *output volume (master/system)* according to your wish.
6. If you want to change volume later:
  * Never change volume of the *Alsa plug-in [WebKitPluginProcess2] stream* or music/commercials volumes will get out of sync.
  * You can use volume slider in the Spotify web app to lower its volume and retain volume of other apps.
  * You can change *master/system volume* or use hardware knobs on your speakers to adjust volume of all apps.

### With PulseAudio flat volumes enabled

1. Make sure PulseAudio flat volumes feature is **enabled** (see [instructions bellow](#user-content-pulseaudio-flat-volumes)).
2. Use hardware knobs on your speakers to lower volume to a safe value (e.g. near 0%).
3. Make sure a volume of the *Alsa plug-in [WebKitPluginProcess2] stream* is set to 100%.
4. Make sure an *output volume (master/system)* is set to 100% as well.
5. Start playback in Spotify web app and use the volume slider in the right sidebar of the web app to set volume to 100%.
6. Use hardware knobs on your speakers to increase volume according to your wish.
7. If you want to change volume later:
  * Never change *master/system volume* or music/commercials volumes will get out of sync.
  * Never change volume of the *Alsa plug-in [WebKitPluginProcess2] stream* or music/commercials volumes will get out of sync.
  * You can use volume slider in the Spotify web app to lower its volume and retain volume of other apps.
  * You can use  hardware knobs on your speakers to adjust volume of all apps.

### Incompatible Flash/HTML5 Audio Volume Scaling

HTML5 Audio volume works as expected. If Spotify creates a HTML5 Audio stream for commercials, its PulseAudio input stream has volume according to the volume slider in the Spotify web page (e.g. 60%). On the other hand, the Flash audio has **double scaling**. Spotify creates the Flash audio stream for music with an "inner" volume according to the volume slider in the Spotify web page (e.g. 60%). However, its PulseAudio input stream claims its volume is 100%. If you decrease volume of this stream in PulseAudio to e.g. 80%, the **actual volume** will be 60% × 80% = 48%. As a result, the commercials are louder than music (60% > 48%).

### PulseAudio flat volumes

**Note:** Configuration lines starting with a semicolon `;` don't apply, because they are commented out.

* You can get your settings via command `grep flat-volumes /etc/pulse/* ~/.pulse/* 2>/dev/null`. If output is empty, flat volumes are enabled.
* Set `flat-volumes = yes` (without a semicolon `;` at the beginning of the line) in `/etc/pulse/daemon.conf` to enable flat volumes. Restart PulseAudio or reboot to apply changes.
* Set `flat-volumes = no` (without a semicolon `;` at the beginning of the line) in `/etc/pulse/daemon.conf` to disable flat volumes. Restart PulseAudio or reboot to apply changes.
