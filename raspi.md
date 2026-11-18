setup for my raspberry zero 2W

use-case: have a headless audio player for 90% of the time and watch stuff 10% of the time.

requirements: video must be h264 for 1080p playback, we are _extremely_ ram bound; a super minimal setup is needed.

## software

image: artix 32bit, armv7

jellyfin-mpv-shim, dropbear

## audio

i decided to use a PCM5102A dac to get decent audio and not rely on a hdmi-audio splitter, info on everything [here](https://raspberrypi.stackexchange.com/questions/76188/how-to-make-pcm5102-dac-work-on-raspberry-pi-zerow)

this is hooked up via 3.5mm jack splitter for L/R to my speakers

## current

i boot into artix which starts the `jellyfin-mpv-shim` as an openrc service which then lets me cast from any device to the pi, which is quite convenient.

mpv uses the internal framebuffer and renders directly to it, forgoing the need for an x server and saving ram in the process.

### problems encountered with dietpi

mpv will sometimes detect audio underrun and stop playing _

>[!NOTE]
> this seems to happen when mpv locks up at 100% cpu usage for some reason
>
> might have something to do with the config


## planned

'smart' outlet to power the system, better way to handle volume

## installation process

i had a really rough time installing alpine on the raspi because the sd card is both boot device and also the primary storage later on.

i mainly went through the steps detailed in this guide [maxrodrigo's post](https://www.maxrodrigo.com/posts/how-to-install-alpine-on-raspberry-pi), the [wiki](https://wiki.alpinelinux.org/wiki/Raspberry_Pi) did partially help.

essentially you want a Fat 32 lba partition to unzip the image onto (that will later be the /boot) and a ext4 partition for the system.

since i run everything in sys mode, this means after the setup is (mostly) complete, you say that you want to use sd card the boot device. this will unmount your disk which is needed for the next steps

after having a booting system, i changed the fstab entry for my boot partition from `dev/mmcblk0p1 /media/mmcblk0p1` to `dev/mmcblk0p1 /boot`

otherwise you might run into issues when upgrading your system and its easier than solving it via hooks.

one last thing, setting `gpu_mem(_*)` in the /boot/config.txt below 32 will prevent it from booting for some reason (did not happen with dietpi)

## packages

couple of packages i have installed

```apk add jellyfin-mpv-shim fontconfig ttf-dejavu nano``` 

(don't forget to) `fc-cache -f -v`

## power on/off

getting the raspberry to power on or off using a switch is actually really simple. if you connect PIN3 and any GROUND pin while the raspberry is shut down but gets power, it'll boot right up.
to use the same switch for powering it off, just add 
`dtoverlay=gpio-shutdown,gpio_pin=3,active_low=1,gpio_pull=up` in the usercfg.txt (included in the sample one below).

## configs / scripts
if you see a `*` in the location e.g. /home/user/myscrip.sh* that means the file should be executable, so don't forget to `chmod +x` it
```
/boot/cmdline.txt

modules=loop,squashfs,sd-mod,usb-storage quiet console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 rootwait video=HDMI-A-1:1920x1080@60D
# or
#modules=loop,squashfs,sd-mod,usb-storage root=/dev/mmcblk0p2 rootfstype=ext4 cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1 quiet console=tty1 rootwait video=HDMI-A-1:1920x1080@60D
# (but idk what the cgroups do better than the base config)
```

```
/boot/config.txt

...
gpu_mem=32
arm_64bit=0
include usercfg.txt
```

```
/boot/usercfg.txt

hdmi_force_hotplug=1
hdmi_group=1
hdmi_mode=16
framebuffer_width=1920
framebuffer_height=1080
hdmi_blanking=1
disable_overscan=1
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
dtoverlay=vc4-kms-v3d, noaudio,noaudio
dtoverlay=hifiberry-dac
dtoverlay=gpio-shutdown,gpio_pin=3,active_low=1,gpio_pull=up

```

>[!NOTE]
> i'm still not sure which mpv is the better choice here

```
~/.config/jellyfin-mpv-shim/conf.json
...
  "enable_gui": false,
  "enable_osc": false,
  "force_video_codec": "h264",
  "mpv_ext": false,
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


```
/etc/init.d/jelly*

#!/sbin/openrc-run

description="Jellyfin MPV Shim headless service"

# ideally run as non-root user
USER="root"
GROUP="video"


# path to binary and arguments
command="/usr/bin/jellyfin-mpv-shim"
# command_args="--no-gui --headless" # old args, deprecated
command_user="${USER}:${GROUP}"
command_background="yes"

pidfile="/run/jellyfin-mpv-shim.pid"

# auto restart
supervisor=supervise-daemon
respawn_delay=5
respawn_max=3

# logging
output_log="/var/log/jellyfin-mpv-shim.log"
error_log="/var/log/jellyfin-mpv-shim.err"

depend() {
    need net
    after firewall
}

start_pre() {
    # ensure /run exists
    checkpath --directory --mode 0755 /run
    checkpath --directory --mode 0755 /var/log
}
```
to add to default runlevel: `rc-update add jelly default`

```
/etc/inittab

::sysinit:/sbin/openrc sysinit
::sysinit:/sbin/openrc boot
::wait:/sbin/openrc default

# Set up a couple of getty's
tty1::respawn:/sbin/getty -n -l /usr/sbin/autologin -n -l /usr/sbin/autologin 38400 tty1
tty2::respawn:/sbin/getty 38400 tty2
#tty3::respawn:/sbin/getty 38400 tty3
#tty4::respawn:/sbin/getty 38400 tty4
#tty5::respawn:/sbin/getty 38400 tty5
#tty6::respawn:/sbin/getty 38400 tty6

# Put a getty on the serial port
#ttyS0::respawn:/sbin/getty -n -l /usr/sbin/autologin -L 115200 ttyS0 vt100

# Stuff to do for the 3-finger salute
::ctrlaltdel:/sbin/reboot

# Stuff to do before rebooting
::shutdown:/sbin/openrc shutdown
```

```
/usr/sbin/autologin*

#!/bin/sh
exec login -f root
```
```
/etc/apk/repositories

http://dl-3.alpinelinux.org/alpine/latest-stable/main
http://dl-3.alpinelinux.org/alpine/latest-stable/community
```