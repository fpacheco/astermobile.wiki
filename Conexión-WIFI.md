## Para ver redes
Uso: 
> wicd-curses

De allí saco el nombre de la red y pregunto la contraseña.

## Para conectarme
Armo archivo /etc/wpa_supplicant.conf:

```bash
ctrl_interface=/var/run/wpa_supplicant
network={
        ssid="ingesur"
        psk="LaContraseñaASCII-NO_EN_HEXADECIMAL!!!!"
        key_mgmt=WPA-PSK
        proto=RSN WPA
        pairwise=CCMP TKIP
        group=CCMP TKIP
}
```

```bash
#!/bin/sh
# Conectar a una wifi
# EL nombre de la red y contraseña ASCII en archivo SCONFIG
WFACE="wlan0"
SCONFIG="/etc/wpa_supplicant.conf"
DRIVER="wext"

sudo ifconfig $WFACE down
sudo dhclient -r $WFACE
sudo wpa_supplicant -D $DRIVER -i $WFACE -c $SCONFIG
sudo dhclient $WFACE
```
Para ver si estoy conectado vuelvo a usar:
> wicd-curses  

## Para hacerlo _**on every boot**_
Uso: 
> wicd-curses