# ⚙️ Instalación de ROM personalizada en Moto E4 Plus y Xiaomi Poco F3

Estos dispositivos tienen procesos distintos. Aquí te explicamos las diferencias importantes y cómo proceder paso a paso.

---

## 🧩 Requisitos generales

- Drivers ADB y Fastboot instalados
- ROM y TWRP correctos para cada modelo
- Bootloader desbloqueado (MUY IMPORTANTE)
- Activar "Desbloqueo OEM" y "Depuración USB"

---

## 📲 Desbloqueo del bootloader

### 🔓 Moto E4 Plus

1. Ejecuta:

```bash
adb reboot bootloader
fastboot oem get_unlock_data
```

2. Copia el código, ve a [Motorola Unlock Site](https://motorola-global-portal.custhelp.com/app/standalone/bootloader/unlock-your-device), sigue los pasos y recibe un token de desbloqueo.

```bash
fastboot oem unlock TOKEN
```

🖼️ *[Aquí iría imagen del fastboot mode en Moto]*

---

### 🔓 Xiaomi Poco F3

1. Crear cuenta en [Mi Unlock](https://en.miui.com/unlock/).
2. Activar "OEM Unlock" y "Mi Unlock Status" desde ajustes.
3. Ejecutar:

```bash
adb reboot bootloader
```

4. En PC, abrir **Mi Unlock Tool**, vincular el dispositivo y desbloquear (puede requerir esperar 168 horas).

---

## 💾 Instalar TWRP o Recovery alternativo

### Moto E4 Plus

```bash
fastboot flash recovery twrp.img
fastboot boot twrp.img
```

### Xiaomi Poco F3

Este modelo usa **Fastboot + boot dinámico**:

```bash
fastboot boot twrp.img
```

🖼️ *[Aquí iría una imagen del arranque a TWRP desde fastboot]*

---

## 🔄 Transición a TWRP

Una vez en TWRP:

1. Permitir modificaciones si se solicita.
2. (Opcional) Hacer un **Backup** como se explicó antes.
3. Ejecutar **Wipe > Advanced Wipe**: `System`, `Data`, `Cache`

---

## 🚀 Instalar la ROM y otros ZIP

1. Ve a **Install**
2. Selecciona la ROM `.zip` y desliza para instalar
3. Luego instala (si quieres):
   - GApps
   - Magisk
   - Otros ZIPs (como módulos de personalización)

---

## 🛡️ Root (opcional)

Flashea `Magisk.zip` desde TWRP.

---

## 🔁 Boot al nuevo sistema

1. En TWRP, toca **Reboot > System**
2. El arranque inicial puede tardar varios minutos

🎉 ¡ROM personalizada instalada correctamente en tu Moto o Xiaomi!
