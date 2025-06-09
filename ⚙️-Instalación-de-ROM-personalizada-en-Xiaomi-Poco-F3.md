
# ⚙️ Instalación de ROM personalizada en Xiaomi Poco F3

---

## 🧩 Requisitos generales

- Drivers ADB y Fastboot instalados en tu PC  
- ROM y TWRP/OrangeFox correctos para Poco F3 (modelo exacto)  
- Bootloader desbloqueado (MUY IMPORTANTE)  
- Activar "Desbloqueo OEM" y "Depuración USB" en opciones de desarrollador  

---

## 📲 Desbloqueo del bootloader

1. Crea una cuenta en [Mi Unlock](https://en.miui.com/unlock/).  
2. En el teléfono, activa desde **Ajustes → Acerca del teléfono → Pulsar 7 veces en “Versión MIUI”** para activar opciones de desarrollador.  
3. En **Ajustes → Opciones de desarrollador**, activa:  
   - **Desbloqueo OEM**  
   - **Estado de Mi Desbloqueo (Mi Unlock Status)**  
4. Ejecuta en PC:

```bash
adb reboot bootloader
```

5. Abre la herramienta **Mi Unlock Tool** en tu PC, conecta el teléfono, vincula la cuenta y desbloquea el bootloader.  
   > ⚠️ *Este proceso puede tardar hasta 168 horas de espera, es normal.*  

---

## 💾 Instalación de TWRP (o recovery alternativo)

El Poco F3 usa particiones A/B y arranque dinámico, por lo que:

- No se recomienda flashear TWRP con `fastboot flash recovery` porque puede ser sobrescrito.  
- En su lugar, inicia TWRP temporalmente con:

```bash
fastboot boot twrp.img
```

- Desde TWRP, para instalarlo permanentemente, usa la opción para flashear TWRP a la partición de recovery o instala **OrangeFox Recovery**, que es más estable para dispositivos A/B.

---

## 🔄 Uso de TWRP para flashear la ROM

1. En TWRP, si aparece, permite modificaciones del sistema.  
2. (Opcional pero recomendado) Haz un **Backup completo** del sistema.  
3. Ve a **Wipe > Advanced Wipe** y selecciona solo:  
   - **System**  
   - **Data**  
   - **Cache**  
   
   > ⚠️ *No selecciones “Internal Storage” para no borrar tus archivos zip.*  

---

## 🚀 Flasheo de la ROM y otros paquetes

1. Ve a **Install** y selecciona la ROM `.zip` para instalar.  
2. (Opcional) Después instala:  
   - Paquete GApps compatible con la arquitectura y versión de Android de la ROM (si no incluye Google Apps)  
   - Magisk para root (si quieres acceso root)  
   - Otros módulos o personalizaciones en formato ZIP  

---

## 🛡️ Root (opcional)

- Flashea `Magisk.zip` desde TWRP para obtener acceso root.  

---

## 🔁 Reinicio al sistema

1. En TWRP, toca **Reboot > System**.  
2. El primer arranque puede tardar varios minutos, ten paciencia.  

---

## 🔍 Consejos finales

- Verifica la integridad del archivo `.zip` antes de flashear (MD5/SHA si está disponible).  
- Usa siempre versiones de TWRP o recovery compatibles con Poco F3 y la versión Android de la ROM.  
- Lee el hilo oficial en XDA para instrucciones y advertencias específicas del desarrollador.  

🎉 ¡ROM personalizada instalada correctamente en tu Xiaomi Poco F3!
