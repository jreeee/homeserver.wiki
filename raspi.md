setup for my raspberry zero 2W

use-case: have a headless audio player for 90% of the time and watch stuff 10% of the time.

requirements: video must be h264 for 1080p playback, we are _extremely_ ram bound; a super minimal setup is needed.

## software

image: [dietpi](https://dietpi.com)

jellyfin-mpv-shim, mpv

## audio

i decided to use a PCM5102A dac to get decent audio and not rely on a hdmi-audio splitter, info on everything [here](https://raspberrypi.stackexchange.com/questions/76188/how-to-make-pcm5102-dac-work-on-raspberry-pi-zerow)

this is hooked up via 3.5mm jack splitter for L/R to my speakers

## current

i boot into dietpi which starts the `jellyfin-mpv-shim`which then lets me cast from any device to the pi, which is quite convenient.

mpv then uses the internal framebuffer and renders directly to it, forgoing the need for an x server and saving ram in the process.

it works _well enough_ but there are still some rough edges i'd like to work on.

### small stuff

mpv will sometimes detect audio underrun and stop playing _

>[!NOTE]
> this seems to happen when mpv sometimes locks up at 100% cpu usage for some reason
>
> might have something to do with the config

the interaction is a bit laggy

the shim is not a systemd service and restarting is a tad more work because of that

### bigger issues

because of the very limited ram, video playback can sometimes lag and, on occasion, crash mpv

the biggest problem is that the shim always keeps mpv open, which slowly eats up ram.

### possible fixes

migrate from dietpi to alpine for less system ram usage

try to fork and rewrite jellyfin-mpv-shim in a way that it restarts mpv after a video has played (or something similar)


## planned

'smart' outlet to power the system, better way to handle volume

# config

```
/boot/config.txt

hdmi_force_hotplug=1
hdmi_group=1
hdmi_mode=16
framebuffer_width=1920
framebuffer_height=1080
hdmi_blanking=1
disable_overscan=1
gpu_mem_256=16
gpu_mem_512=16
gpu_mem_1024=16
disable_splash=1
dtparam=audio=off
enable_uart=0
dtparam=sd_poll_once
temp_limit=75
initial_turbo=20
over_voltage=2
arm_freq=1200
#core_freq=400
#sdram_freq=450
arm_64bit=1
dtoverlay=vc4-kms-v3d, noaudio,noaudio
dtoverlay=hifiberry-dac

```

>[!NOTE]
> i'm still not sure which mpv is the better choice here

```
~/.config/jellyfin-mpv-shim/conf.json
...
  "enable_gui": false,
  "enable_osc": false,
  "force_video_codec": "h264",
  "mpv_ext": true,
  "mpv_ext_path": "/usr/bin/mpv",
  "mpv_ext_start": true,
...
```

```
~/.config/{mpv,jellyfin-mpv-shim}/mpv.conf

volume=35 # for me 35 for audio 60 for video
vo=gpu
gpu-context=drm
demuxer-max-bytes=10MiB
```