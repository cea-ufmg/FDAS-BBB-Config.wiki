Nó da device tree para declaração de trigger associado a interrupção de GPIO. Mais informação em [1, pág 239].

```
mylabel: my_trigger@0{
    compatible = "iio_interrupt_trigger";
    interrupt-parent = <&gpio4>;
    interrupts = <30 0x0>;
};
```
**[1]** Madieu (2017) Linux Device Drivers Development: Develop customized drivers for embedded Linux. 
