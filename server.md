## hardware

the server is a low power Fujitsu Futro S930 with 4GB of RAM and 16GB of Storage

because especially the storage is a tad low for a media server, i upgraded it using a PCIe Sata expansion card, offering four more sata ports.

i had some trouble installing it, so if your card has a _AHCI (Boot)/IDE (Boot)/ No Boot_ switch, make sure this setting matches your BIOS (most likely AHCI) even if you're not booting from a drive connected to the card. If it still fails, make sure CSM is enabled when booting.

## software

i installed the alpine extended version from their [downloads page](https://www.alpinelinux.org/downloads/)

there is a setup tool included that's quite handy, i opted for the traditional sys approach.

after completing the setup, i downloaded some standard packages like `docker python3` TODO expand

if you have external drives, make sure they're (auto)mounted at the correct mount points, see `/etc/fstab` and you have rw access as your user.

next i set up my $HOME dir structure

- docker
  - jellyfin
    - docker-compose.yml
  - ...
- git
  - _useful repos_

- scripts

on the drive i set it up as such

- jellyfin
  - cache
  - config
  - media
    - music
    - movies
    - shows
  - link (symlink -> /var/lib/docker)
- ...

### jellyfin

the compose is here TODO

plugins used, setup TODO

### keeping up-to-date

for the server i run

```
# apk update
# apk add --upgrade apk-tools
# apk upgrade --available

```
every now and again

for jellyfin
```
$ cd docker/jellyfin
$ docker-compose pull
$ docker-compose up -d
```

> [!NOTE]
> Pulling might take upwards of 10 mins

### cleaning up

on the note of docker:
```
$ docker system df
$ docker image prune -a
```
should free up some storage after updating jellyfin a couple of times

### data transfer
for easy data transfer to/from the server i use `nfs`, found in nfs-utils(-openrc)

whenever i want to upload something i start the nfs service on both the server and the client pc `doas rc-service nfs start`

after that i mount the server dir i want to up/dl to: `doas mount -t nfs server.ip:/server/dir /mnt/server`

if this was a regular thing, i'd edit the fstab to include it and write a proper nfsconf.