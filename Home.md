Welcome to the STM32F411 wiki!

Mis primeros pasos con la tarjeta SMT32F411.

En esta dirección se encuentra toda la información:
[web stm32f411](http://www.st.com/content/st_com/en/products/evaluation-tools/product-evaluation-tools/mcu-eval-tools/stm32-mcu-eval-tools/stm32-mcu-nucleo/nucleo-f411re.html)



He actualizado el firmware (hay que registrarse para descargarlo) desde esta dirección 
[firmware stm32f411](http://www.st.com/content/st_com/en/products/embedded-software/development-tool-software/stsw-link007.html)

ya se puede actualizar desde Gnu/Linux, con un programa java que viene junto con el firmware, se ejecuta con
`java -jar STLinkUpgrade.jar`  este mismo programa se encarga de detectar el firmware que tiene en la tarjeta y de bajar el nuevo firmware y actualizarlo.

Desde la web se compilan los [programas de ejemplo](https://developer.mbed.org/platforms/ST-Nucleo-F411RE/) y una vez compilados descargamos el binario y se guarda en el dispositivo NUCLEO y automáticamente se carga en la tarjeta.

Para compilar con gcc, primero instalar el compilador para ARM Embedded:
`root@debian:~# apt install gcc-arm-none-eabi`

Desde el compilador online mbed, [exportar el código](https://developer.mbed.org/handbook/Exporting-to-GCC-ARM-Embedded) 

Si quieres usar el entorno de Arduino para programar esta tarjeta visita esta web [stm32duino](http://www.stm32duino.com/index.php)