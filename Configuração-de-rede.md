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
No BeagleBone:

```
sudo ip route add default via 192.168.7.1
```

Compartilhando a internet no Ubuntu
-----------------------------------

Ver instruções em [[https://help.ubuntu.com/community/Internet/ConnectionSharing]].
No Kubuntu 18.04 eu tive que abrir a configuração com comando `nm-connection-editor`, pelo applet não funcionou. Outra alternativa é a interface do terminal `nmtui`. É importante também definir o ip da conexão compartilhada.