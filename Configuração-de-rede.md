DNS
---

Para se ter acesso a rede no BeagleBone é necessário configurar um servidor de DNS. Para isso é só adicionar, no arquivo `/etc/network/interfaces`, a linha com dns-nameservers com um servidor de DNS como [o do Google](https://developers.google.com/speed/public-dns/).

```
iface usb0 inet static
    address 192.168.7.2
    netmask 255.255.255.252
    network 192.168.7.0
    gateway 192.168.7.1
    dns-nameservers 8.8.8.8
```

Rota default para internet
--------------------------
```
ip route add default via 192.168.7.1
```
