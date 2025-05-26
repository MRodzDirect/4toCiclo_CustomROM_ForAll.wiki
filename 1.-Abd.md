# ¿Qué es ADB y para qué sirve?
ADB (Android Debug Bridge) es como un “control remoto” desde tu PC para manejar tu celular Android. Lo usas por consola (línea de comandos) y te deja hacer un montón de cosas, como:

* Meterte al sistema del celular.

* Instalar o borrar apps desde la PC.

* Pasar archivos entre el celular y la compu.

* Reiniciar el celular en distintos modos (como recovery o bootloader).

* Ver los registros del sistema (como si espiaras todo lo que pasa por dentro).

Ejemplos de comandos útiles:

* **adb devices**        --> Ver qué celulares están conectados
* **adb reboot recovery** --> Reinicia en modo recovery
* **adb push archivo.zip /sdcard/**  --> Copia un archivo al celular
* **adb shell**           --> Te metes como en una terminal del sistema

## ¿Qué es Fastboot?
Fastboot es otra herramienta, parecida a ADB, pero se usa cuando el celular está en modo bootloader (pantalla previa a que arranque Android).

Sirve para cosas más técnicas y potentes, como:

* Cambiar partes del sistema (como el recovery o el arranque).

* Desbloquear el bootloader (para poder instalar una ROM personalizada).

* Reiniciar el celular desde ese modo.

Ejemplos:

* **fastboot devices **             --> Muestra si detecta el celular en fastboot
* **fastboot oem unlock**          --> Desbloquea el bootloader (borra todo)
* **fastboot flash recovery twrp.img**  --> Instala un recovery personalizado
* **fastboot reboot**              --> Reinicia el celular

## ¿Qué es la Shell de Android?
Es como entrar al “corazón” del celular. Usando el comando:
**adb shell**

Te abre una terminal donde puedes:

* Navegar carpetas del sistema.

* Cambiar permisos.

* Ver procesos que están corriendo.

* Hacer comandos para automatizar tareas.

Piensa en esto como si tuvieras acceso a los “archivos secretos” del sistema.

¿Cómo se usa todo esto para instalar una Custom ROM?
Si quieres cambiar el sistema Android por una ROM personalizada (como LineageOS, por ejemplo), el camino más común es:

1. Desbloquear el bootloader
Usando fastboot oem unlock (esto borra TODO el celular).

2. Instalar un recovery personalizado (como TWRP)
Con este comando:
**fastboot flash recovery twrp.img**

3. Reiniciar en modo recovery, y desde ahí:

* Hacer backup del sistema actual.

* Hacer "wipe" (borrar datos y sistema).

* Instalar la nueva ROM (archivo ZIP).

* Instalar si quieres las apps de Google (GApps) o Magisk (para rootear).

* Reiniciar el celular y listo.

## **IMPORTANTE**
Antes de todo eso, necesitas:

* Activar Depuración USB en las Opciones de desarrollador del celular.

* Instalar los drivers del celular en tu PC (para que lo reconozca).

* Tener descargado ADB y Fastboot (Android SDK Platform Tools).