all my _normal_ pcs run artix, so this is primarily aimed at arch based systems

## software
- **ssh** to communicate with server and raspi

- a browser like firefox for the web view

- [jellyfin-mpv-shim](https://github.com/jellyfin/jellyfin-mpv-shim) to select mpv as your cast option.

## vpn setup

packages: `wireguard-tools openresolv`

the config provided by the router, say `wg0.conf`

move the config to `/etc/wireguard/wg0.conf`

and then test it by connecting with `wg-quick up wg0`

and you should be connected via the vpn

(except if you need to run `resolvconf -u`)

disconnecting is simply `wg-quick down wg0`

if you only want to tunnel specific connections:

in `wg0.conf` under `Client` find `AllowedIP` and replace `0.0.0.0` with `192.xxx.yyy.1/32` 

## TODO
set up syncthing?

