If you're reading this, you're probably curious about my personal audio setup.

# Hardware
## Shopping List

* Wireless microphone system (options)
    - [Sennheiser AVX wireless microphone system](https://en-us.sennheiser.com/avx)
    - [Sennheiser ew-G3](https://en-us.sennheiser.com/wireless-clip-on-lavalier-microphone-set-presentation-ew-100-eng-g3)

## Current Setup

### Hardware

#### Video

* [Magewell USB Capture HDMI](http://www.magewell.com/usb-capture-hdmi)


#### Audio

* Focusrite Scarlett 2i4 USB audio interface ([B&H](https://www.bhphotovideo.com/c/product/1251657-REG/Scarlett_2i4_USB_Audio_Interface_2nd), [Amazon.com](https://www.amazon.com/dp/B01E6T50LY))
* Audio-Technica AT2020 XLR condenser microphone ([B&H](https://www.bhphotovideo.com/c/product/356521-REG/AT2020_Cardioid_Condenser_Microphone), [Amazon.com](https://www.amazon.com/dp/B0006H92QK))
* NEEWER microphone stand ([Amazon.com](https://www.amazon.com/dp/B00DY1F2CS/))
* BTOOP shock mount with pop filter ([Amazon.com](https://www.amazon.com/gp/product/B01LY7QM1N/))

### Notes

You'll also need an XLR cable (to connect the microphone to the audio interface).  Remember to press the 48V button to supply phantom power to the microphone - it won't work without it!  The NEEWER microphone stand has an adapter that you'll need to remove from the included microphone holder - use a quarter to remove it.

## Other/Alternative Setups

### Hardware

#### Video

* Blackmagic Decklink Mini Recorder - **Not recommended.**  There is an audio sampling (?) issue that appear mid-broadcast when capturing gameplay from a Nintendo Switch.
    - **Example:** https://www.twitch.tv/videos/129633274?t=38m04s
    - Changing the audio bitrate (44.1khz -> 48khz) (suggested by Matt) or the audio output (DirectSound -> WaveOut) (suggested by tashnarr) in OBS didn't work.
    - Updating the Blackmagic Desktop Video drivers (10.6.6 -> 10.8.5) didn't work.
    - Updating the Blackmagic Desktop Video drivers (10.8.5 -> 10.9) didn't work either.
        - Also, Windows 10 Creators update was installed before the 10.9 update.
        - **Example:** https://www.twitch.tv/videos/146059732?t=29m14s

#### Audio

* Yamaha MG10XU mixer (recommended by DanieltheDemon)
* Rode NT1 Kit (recommended by DanieltheDemon and UPACJames)
* Blue Yeti (widely-suggested starter USB microphone) - it's ok