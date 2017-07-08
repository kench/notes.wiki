I'm keeping track of notes related to my Blackmagic Decklink Mini Recorder.

* There is an audio sampling/crackling (?) issue that appears mid-broadcast (after around 30 seconds) when capturing gameplay from a Nintendo Switch.
    - **Example:** https://www.twitch.tv/videos/129633274?t=38m04s
    - Changing the audio bitrate (44.1khz -> 48khz) (suggested by Matt@RPI TV) or the audio output (DirectSound -> WaveOut) (suggested by tashnarr on Twitch) in OBS didn't work.
    - Updating the Blackmagic Desktop Video drivers (10.6.6 -> 10.8.5) didn't work.
    - Updating the Blackmagic Desktop Video drivers (10.8.5 -> 10.9) didn't work either.
        - Also, Windows 10 Creators update was installed before the 10.9 update.
        - **Example:** https://www.twitch.tv/videos/146059732?t=29m14s
* I reached out to Blackmagic support (Blackmagic support case #NFZ-192-32977)
    - Blackmagic wants to see if the issue can be reproduced using their Media Express software.
        - Able to reproduce with Blackmagic Media Express 10.9.
    - Blackmagic also wants to know if this issue occurs with other sources.
        - Unable to reproduce with OBS Studio and Sony PlayStation 4
* **Outcome:** Escalated to Blackmagic Design engineering.  Keep an eye out for driver updates.