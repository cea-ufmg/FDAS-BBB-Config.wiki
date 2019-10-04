Copie o módulo para a pasta apropriada dentro de `/lib/modules/<versão>`.

```bash
cp iio-trig-hrtimer.ko /lib/modules/4.14.71-ti-r80/kernel/drivers/iio/trigger/
```

Rode ```depmod``` para atualizar as dependências dos módulos no Kernel.