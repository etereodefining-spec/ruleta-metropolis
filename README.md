# 🎡 Ruleta Metrópolis – APK para Google TV

## ¿Qué contiene este proyecto?
Proyecto Android Studio listo para compilar. Empaqueta el juego de ruleta
en una app nativa para Google TV / Android TV con:

- Pantalla completa e inmersiva (sin barras de sistema)
- Soporte de control remoto (botón OK gira la ruleta, ATRÁS cierra el premio)
- Orientación forzada en landscape
- Pantalla siempre encendida mientras la app está activa
- Ícono y banner para la pantalla de inicio de Google TV

---

## Requisitos para compilar
| Herramienta | Versión mínima |
|-------------|---------------|
| Android Studio | Hedgehog (2023.1) o superior |
| JDK | 17 |
| Android SDK | API 34 |
| Gradle | 8.4 (se descarga automáticamente) |

---

## Pasos para compilar el APK

### Opción A – Android Studio (recomendado)
1. Abre Android Studio → **File > Open** → selecciona la carpeta `RuletaMetropolis`
2. Espera a que sincronice Gradle (puede tardar unos minutos la primera vez)
3. Menú **Build > Build Bundle(s) / APK(s) > Build APK(s)**
4. El APK quedará en:
   ```
   app/build/outputs/apk/debug/app-debug.apk
   ```

### Opción B – Línea de comandos
```bash
cd RuletaMetropolis
./gradlew assembleDebug
# APK generado en: app/build/outputs/apk/debug/app-debug.apk
```

---

## Instalar en Google TV

### Método 1 – ADB por Wi-Fi (sin cable)
1. En el Google TV: **Ajustes > Sistema > Acerca del dispositivo > Compilación** (clic 7 veces para activar modo desarrollador)
2. **Ajustes > Sistema > Opciones de desarrollador > Depuración ADB** → Activar
3. Desde tu PC (en la misma red Wi-Fi):
```bash
adb connect IP_DEL_TV:5555
adb install app/build/outputs/apk/debug/app-debug.apk
```
4. La app aparece en **"Tus apps"** en la pantalla de inicio del Google TV

### Método 2 – USB (si el TV tiene puerto USB-A accesible)
```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```

### Método 3 – Apps de sideload (Downloader)
1. Instala **Downloader** desde Google Play en el TV
2. Sube el APK a Google Drive / Dropbox
3. Usa Downloader para instalarlo desde la URL pública

---

## Control remoto
| Botón remoto | Acción en la app |
|-------------|-----------------|
| **OK / Centro** | Girar la ruleta |
| **OK / Centro** (si hay premio) | Cerrar la tarjeta de premio |
| **ATRÁS** | No cierra la app (para evitar salidas accidentales) |

---

## Notas
- La app carga fuentes de Google Fonts y una imagen de postimg.cc,
  por lo que el TV debe tener conexión a Internet.
- Si quieres que funcione sin internet, abre `assets/index.html` y
  reemplaza la URL de la imagen del logo con una imagen en Base64.
