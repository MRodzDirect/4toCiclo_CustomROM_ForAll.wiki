# 1. Introducción general
Breve descripción de qué es Android y cómo está organizado a nivel de software y hardware.

Presentación de Odin y recovery en el contexto de dispositivos Samsung y Android.

# 2. Arquitectura del dispositivo Android
Particiones principales del almacenamiento:

Bootloader

Recovery

System

Data

Cache

Descripción del almacenamiento flash (eMMC, UFS).

Jerarquía y organización del almacenamiento.

# 3. Proceso de arranque (Boot Process)
Concepto de secuencia de arranque en arquitecturas embebidas.

Función del bootloader y cómo carga el sistema operativo.

Rol específico del Recovery en la secuencia de arranque:

Arranque normal vs. arranque en modo recovery.

Modos de operación del CPU y niveles de privilegio durante el arranque.

# 4. Recovery: definición y funciones
¿Qué es el recovery en términos de arquitectura y organización?

Diferencia entre recovery stock y recovery personalizado.

Funciones principales:

Actualización de firmware (flashing).

Restauración del sistema.

Wipe y mantenimiento.

# 5. Odin: herramienta de flasheo y comunicación
Descripción de Odin como software para interactuar con el hardware.

Protocolo de comunicación entre PC y dispositivo (modo Download).

Concepto de flasheo: escritura directa en particiones específicas.

Seguridad y riesgos: control de integridad y posibles consecuencias.