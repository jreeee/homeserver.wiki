all my _normal_ pcs run artix, so this is primarily aimed at arch based systems

## software
- **ssh** to communicate with server and raspi

- a browser like firefox for the web view

- [jellyfin-mpv-shim](https://github.com/jellyfin/jellyfin-mpv-shim) to select mpv as your cast option.

- (nfs to mount server volumes over the network)

- (picard for tagging music)

## vpn setup

packages: `wireguard-tools openresolv`

the config provided by the router¹, say `wg0.conf`

move the config to `/etc/wireguard/wg0.conf`

and then test it by connecting with `wg-quick up wg0`

and you should be connected via the vpn

(when installing you need to run `resolvconf -u`)²

disconnecting is simply `wg-quick down wg0`

if you only want to tunnel specific connections:

in `wg0.conf` under `Client` find `AllowedIP` and replace `0.0.0.0` with `192.xxx.yyy.1/32` 

> [!NOTE]
> ¹ you can do this by hand but some routers e.g. fritz box can create them too. 
> 
>² if `wg-quick up wg0` fails and tells you to regenerate the resolv conf and it still does not work after restarting,
make sure that your /etc/resolve.conf is a symlink of /run/resolvconf/resolv.conf, so `ls -l /etc/resove.conf` should output something along the lines of `lrwxrwxrwx 1 root root [DATE] /etc/resolv.conf -> /run/resolvconf/resolv.conf`. if it is a regular file instead: (back it up,) remove it create the `/run/resolvconf/resolv.conf` and symlink it to `/etc/resolv.conf` (`ln -s /run/resolvconf/resolv.conf /etc/resolv.conf`)
## TODO
set up syncthing?

