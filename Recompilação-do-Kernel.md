Obtenha o fonte de [[https://github.com/beagleboard/linux/]].

Definir um alias para simplificar a compilação cruzada
```
alias armmake='make -j7 ARCH=arm CROSS_COMPILE=arm-linux-gnueabi- '
```

Carregar a configuração default do Beaglebone
```
armmake bb.org_defconfig
```

Reconfiguração do kernel
```
armmake menuconfig
```

Compilação do Kernel
```
armmake
armmake modules dtb
```

Instalação
```
mkdir /tmp/install_boot
mkdir /tmp/install_root
armmake INSTALL_PATH=/tmp/install_boot install
armmake INSTALL_MOD_PATH=/tmp/install_root modules_install
armmake INSTALL_PATH=/tmp/install_boot dtbs_install
```

Referências úteis
-----------------

* [[https://elinux.org/Building_for_BeagleBone]]
* [[https://elinux.org/Building_BBB_Kernel]] desatualizada mas tem coisa útil
* [[https://elinux.org/Building_for_BeagleBone]] desatualizada mas tem coisa útil
