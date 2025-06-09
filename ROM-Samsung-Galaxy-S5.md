# 📱 Flashear ROM personalizada en Samsung Galaxy S5

Guía paso a paso para instalar una ROM personalizada en el Galaxy S5 usando ADB, Fastboot, y TWRP.

---

## ✅ Requisitos previos

- Tener cargado el dispositivo (mínimo 50%)
- Desbloquear el bootloader (si aplica)
- Tener la ROM descargada (ZIP)
- Descargar TWRP correspondiente para Galaxy S5
- Tener instalados ADB y Fastboot en tu PC
- Activar "Depuración USB" desde Opciones de desarrollador

---

## 🔌 Conectar el dispositivo y comandos iniciales

```bash
adb devices
adb reboot download
```

---

## 🚀 Modo Download y flasheo de TWRP

1. Con el teléfono apagado, entra a **modo Download**:
   - Presiona **Power + Volumen Abajo + Home**, luego confirma con **Volumen Arriba**

2. Usa **Odin** (no Fastboot en Samsung) para flashear TWRP:
   - Cargar el archivo `.tar` de TWRP en la sección **AP**
   - Desmarcar "Auto Reboot"
   - Clic en **Start**

🖼️ *[Aquí iría una imagen del modo Download y del programa Odin]*

3. Una vez completado, **sin reiniciar Android**, fuerza el reinicio directamente a **recovery**:
   - Presiona **Power + Volumen Arriba + Home**

---

## 💾 Hacer backup desde TWRP

1. En TWRP, selecciona **Backup**
2. Marca las particiones importantes:
   - `Boot`, `System`, `Data`
3. Selecciona destino (se recomienda SD externa)
4. Desliza para hacer el backup

🖼️ *[Aquí iría una imagen del menú de backup de TWRP]*

---

## 📤 Flashear la nueva ROM

1. En TWRP, selecciona **Wipe > Advanced Wipe**
   - Marca: `Dalvik / ART Cache`, `System`, `Data`, `Cache`
2. Desliza para limpiar
3. Ve a **Install** y selecciona el archivo `.zip` de la ROM
4. Desliza para instalar

🖼️ *[Aquí iría una imagen del proceso de instalación de la ROM]*

---

## 📦 (Opcional) Flashear GApps y otros ZIP

1. Repite el proceso de **Install**
   - Selecciona `gapps.zip` y cualquier otro ZIP (como Magisk)
2. Instala los paquetes

---

## 🛡️ (Opcional) Rootear con Magisk

1. Flashea el archivo `Magisk-vXX.X.zip` desde TWRP
2. Reinicia y verifica con la app Magisk

---

## 🔁 Boot al nuevo sistema

1. En TWRP, presiona **Reboot > System**
2. El primer arranque puede tardar entre 5 y 10 minutos

🎉 ¡ROM personalizada instalada con éxito!
