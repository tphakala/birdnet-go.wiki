Realtime analysis requires audio capture device from which audio is ingested for analysis, input audio format should be 16 bit, 48000 hz, stereo input fine as it is downmixed to 1 channel within BirdNET-Go. Mismatching capture settings may reduce analysis accuracy.

Realtime analysis works by reading PCM audio to internal buffer, this buffer is read by another thread as sliding window buffer in 1.5 second intervals until 3 seconds of unprocessed audio is captured. 3 second chunks are fed to BirdNET model for analysis.

Results of realtime analysis can be saved to log file and SQLite or MySQL database. Log file format is suitable to be used as chat log overlay in [Open Broadcaster Software](https://obsproject.com/fi) for wildlife streams etc. Database is suitable for BirdNET-Pi like interface for visualizing bird observations.

## Setting up audio device

BirdNET-Go uses miniaudio library for audio device access, supported audio backends for miniaudio are 

Linux
* ALSA
* Pulse Audio
* JACK

Windows
* WASAPI
* DirectSound
* WinMM

macOS
* Core Audio

On Linux I have tested ALSA and Pulse Audio, of which latter is recommended.

### Configuring Pulse Audio on Linux

Make sure Pulse Audio is installed on your system and set Pulse Audio to output 16bit 48000 hz audio by editing /etc/pulse/daemon.conf to contain following

```
default-sample-format = s16le
default-sample-rate = 48000
```

### Configuring Recording device properties on Windows

Make sure that recording device is set to 16 bit 48000 hz mode, 2 channel source is downmixed to 1 channel internally in BirdNET-Go. I also recommend unchecking "Allow applications to take exclusive control of this device" especially if you plan to run OBS on same system.

![windows_recording_properties](https://github.com/tphakala/birdnet-go/assets/7030001/f994f01a-7614-428d-b7e5-eca274261889)

## Birdweather support

BirdNET-Go supports Birdweather API for uploading captured audio clips and BirdNET results to birdweather.com. For Birdweather API access you need a token which can be requested by email from tim@birdweather.com. You can use following template for token request

```
Hi, Tim, and thank you so much for BirdWeather.com!

Below is the information I would like to use to request a BirdWeather ID

Latitude=
Longitude=
City= [ City ]
State= [ State ]
Country= [ Country ]


Thank you so much!
[ Your Name ]

Disclaimer: By requesting this BirdWeather ID, I acknowledge that my location
and recording data will be made p