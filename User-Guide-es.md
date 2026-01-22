# Guía del Usuario

Bienvenido a la Guía del Usuario del Administrador de Modo de Audio Bluetooth. Esta guía le ayudará a descargar, instalar y usar la aplicación.

**Otros idiomas:** [English](User-Guide) | [简体中文](User-Guide-zh-CN) | [繁體中文](User-Guide-zh-TW) | [Deutsch](User-Guide-de) | [Français](User-Guide-fr) | [日本語](User-Guide-ja)

---

## Tabla de Contenidos

1. [¿Qué hace esta aplicación?](#qué-hace-esta-aplicación)
2. [Descarga e Instalación](#descarga-e-instalación)
3. [Primer Inicio](#primer-inicio)
4. [Mantener el Icono Visible](#mantener-el-icono-visible)
5. [Entendiendo los Iconos](#entendiendo-los-iconos)
6. [Usando el Menú](#usando-el-menú)
7. [Configuración](#configuración)
8. [Preguntas Frecuentes](#preguntas-frecuentes)
9. [Solución de Problemas](#solución-de-problemas)

---

## ¿Qué hace esta aplicación?

### El Problema

Cuando usa auriculares Bluetooth con Windows, puede notar que la calidad del audio empeora repentinamente cuando:
- Se une a una videollamada (Zoom, Teams, Discord, etc.)
- Usa el chat de voz en juegos
- Graba audio con cualquier aplicación
- Usa cualquier aplicación que active el micrófono

Esto sucede porque los auriculares Bluetooth tienen dos modos:
- **Modo Estéreo (A2DP)**: Audio de alta calidad para escuchar música y videos
- **Modo Manos Libres (HFP)**: Audio de menor calidad que permite usar el micrófono

Windows cambia automáticamente al modo Manos Libres cada vez que una aplicación intenta usar el micrófono, incluso si no lo desea.

### La Solución

Esta aplicación le ayuda a:
- **Ver** en qué modo están sus auriculares actualmente
- **Saber** cuándo cambia el modo
- **Identificar** qué aplicación causó el cambio
- **Forzar** sus auriculares a permanecer en modo Estéreo de alta calidad

---

## Descarga e Instalación

### Paso 1: Descargar

1. Vaya a la [**Página de Releases**](https://github.com/Z-M-Huang/win-bt-stereo-vs-handsfree/releases)
2. Encuentre la última versión (arriba)
3. Haga clic en el archivo `.zip` para descargarlo (ej., `win-bt-stereo-vs-handsfree-v0.3.0-windows-x64.zip`)

### Paso 2: Extraer

1. Encuentre el archivo `.zip` descargado (normalmente en su carpeta de Descargas)
2. Haga clic derecho en el archivo y seleccione **"Extraer todo..."**
3. Elija dónde quiere poner la aplicación (ej., `C:\Programs\BluetoothAudioManager`)
4. Haga clic en **"Extraer"**

### Paso 3: Verificar Archivos

Después de extraer, debería tener:
```
win_bt_stereo_vs_handsfree.exe    (la aplicación principal)
resources/                         (carpeta con iconos)
  ├── app.ico
  ├── tray_stereo.ico
  ├── tray_handsfree.ico
  └── tray_unknown.ico
```

**Importante:** Mantenga la carpeta `resources` en la misma ubicación que el archivo `.exe`.

---

## Primer Inicio

### Iniciando la Aplicación

1. Haga doble clic en `win_bt_stereo_vs_handsfree.exe`
2. La aplicación iniciará y aparecerá en la **bandeja del sistema** (el área con iconos pequeños cerca del reloj, esquina inferior derecha de su pantalla)

### Encontrando la Aplicación

La aplicación se ejecuta en la **bandeja del sistema** (también llamada área de notificaciones). Busque el icono pequeño cerca del reloj:

- Si no ve el icono, haga clic en **^** (flecha arriba) en la bandeja del sistema para mostrar los iconos ocultos
- El icono cambiará según el modo de audio actual

---

## Mantener el Icono Visible

Por defecto, Windows oculta la mayoría de los iconos de la bandeja. Recomendamos hacer que el icono de esta aplicación sea siempre visible para ver rápidamente el modo de audio.

### Windows 11

1. **Haga clic derecho** en un área vacía de la barra de tareas
2. Haga clic en **"Configuración de la barra de tareas"**
3. Desplácese hacia abajo y haga clic en **"Otros iconos de la bandeja del sistema"** para expandirlo
4. Encuentre **"Bluetooth Audio Mode Manager"** en la lista
5. Active el interruptor **ON**

### Windows 10

1. **Haga clic derecho** en un área vacía de la barra de tareas
2. Haga clic en **"Configuración de la barra de tareas"**
3. Desplácese hacia abajo y haga clic en **"Seleccionar qué iconos aparecen en la barra de tareas"**
4. Encuentre **"Bluetooth Audio Mode Manager"** en la lista
5. Active el interruptor **ON**

¡Ahora el icono siempre será visible en su barra de tareas!

---

## Entendiendo los Iconos

El icono de la bandeja cambia según el modo de audio Bluetooth:

| Icono | Modo | Significado |
|-------|------|-------------|
| 🎵 (Nota musical) | **Estéreo** | Modo de audio de alta calidad. Mejor para música, videos y juegos. |
| 🎤 (Auricular) | **Manos Libres** | Modo de audio de menor calidad. El micrófono está activo. |
| ❓ (Signo de interrogación) | **Desconocido** | No se detectó dispositivo de audio Bluetooth o la app no puede determinar el modo. |

---

## Usando el Menú

Haga clic derecho en el icono de la bandeja para abrir el menú.

### Opciones del Menú

#### Visualización del Modo
Arriba verá el modo actual: **"Modo: Estéreo"** o **"Modo: Manos Libres"**

#### Opciones del Dispositivo
Para cada dispositivo de audio Bluetooth, verá un submenú con:

- **Forzar Estéreo**: Deshabilita el servicio manos libres en este dispositivo. Sus auriculares permanecerán en modo estéreo, pero no podrá usar el micrófono.
- **Permitir Manos Libres**: Vuelve a habilitar el servicio manos libres. Sus auriculares pueden cambiar al modo manos libres nuevamente.
- **Reconectar**: Desconecta y reconecta el dispositivo Bluetooth. Útil si el audio tiene problemas.

#### Apps Usando HFP
Cuando está en modo Manos Libres, esto muestra qué aplicaciones están usando el micrófono y causando el cambio de modo.

#### Otras Opciones
- **Configuración**: Abrir la ventana de configuración
- **Buscar Actualizaciones**: Verificar si hay una nueva versión disponible
- **Acerca de**: Mostrar información y créditos de la aplicación
- **Salir**: Cerrar la aplicación

---

## Configuración

Haga clic en **"Configuración"** en el menú para abrir la ventana de configuración.

### Idioma
Elija su idioma preferido para la interfaz de la aplicación. Seleccione **"Por defecto del sistema"** para usar automáticamente el idioma de Windows.

### Iniciar con Windows
Cuando está habilitado, la aplicación iniciará automáticamente cuando inicie sesión en Windows.

### Mostrar notificaciones para:
- **Cambios de modo de audio**: Recibir notificación cuando los auriculares cambien entre modo Estéreo y Manos Libres
- **Uso del micrófono**: Recibir notificación cuando una aplicación comience o deje de usar el micrófono
- **Errores y advertencias**: Recibir notificaciones sobre problemas o mensajes importantes

### Buscar actualizaciones automáticamente
Cuando está habilitado, la aplicación verificará periódicamente si hay nuevas versiones y le notificará cuando haya una actualización disponible.

---

## Preguntas Frecuentes

### P: ¿Necesito privilegios de administrador?
**R:** No. La aplicación funciona sin derechos de administrador para operación normal.

### P: ¿Esta aplicación usará mucha batería?
**R:** No. La aplicación es muy ligera y usa recursos mínimos del sistema.

### P: ¿Puedo usar mi micrófono con Forzar Estéreo habilitado?
**R:** No. Cuando "Fuerza Estéreo", el servicio manos libres está deshabilitado, lo que significa que el micrófono Bluetooth no funcionará. Si necesita usar el micrófono, primero haga clic en "Permitir Manos Libres".

### P: ¿Por qué mi calidad de audio baja durante las llamadas?
**R:** Este es un comportamiento normal de Bluetooth. Cuando cualquier aplicación usa el micrófono, Windows cambia al modo Manos Libres que tiene menor calidad de audio. Esta es una limitación de la tecnología Bluetooth, no un error.

### P: La aplicación no detecta mis auriculares Bluetooth
**R:** Asegúrese de que:
1. Sus auriculares están conectados vía Bluetooth (no USB)
2. El audio se está reproduciendo a través del dispositivo Bluetooth
3. El dispositivo aparece en la Configuración de Sonido de Windows

### P: ¿Esta aplicación puede mejorar mi calidad de audio Bluetooth?
**R:** La aplicación no puede mejorar la calidad de audio más allá de lo que proporciona el modo Estéreo (A2DP). Le ayuda a permanecer en modo Estéreo y evitar el modo Manos Libres de menor calidad cuando no necesita el micrófono.

---

## Solución de Problemas

### El icono no aparece en la bandeja del sistema
1. Verifique si la aplicación está ejecutándose (busque en el Administrador de Tareas)
2. Haga clic en la flecha **^** en la bandeja del sistema para ver los iconos ocultos
3. Siga los pasos en [Mantener el Icono Visible](#mantener-el-icono-visible) para hacerlo siempre visible

### La aplicación muestra modo "Desconocido"
- Asegúrese de que su dispositivo de audio Bluetooth esté conectado
- Reproduzca algo de audio a través del dispositivo
- Espere unos segundos para que la aplicación detecte el modo

### Forzar Estéreo no funciona
- El dispositivo puede necesitar reconectarse después de cambiar esta configuración
- Intente usar la opción "Reconectar" en el menú del dispositivo
- Algunos dispositivos pueden no soportar deshabilitar HFP

### Las notificaciones no aparecen
1. Verifique la configuración de notificaciones de Windows
2. Asegúrese de que "Asistente de concentración" / "No molestar" esté desactivado
3. Verifique que la configuración de notificaciones esté habilitada en la Configuración de la aplicación

### La aplicación se cierra inesperadamente o no inicia
1. Asegúrese de que la carpeta `resources` esté en la misma ubicación que el archivo `.exe`
2. Intente ejecutar la aplicación como Administrador (clic derecho → Ejecutar como administrador)
3. Verifique si su antivirus está bloqueando la aplicación

---

## ¿Necesita Más Ayuda?

Si tiene preguntas o problemas no cubiertos aquí:

1. Revise la página de [GitHub Issues](https://github.com/Z-M-Huang/win-bt-stereo-vs-handsfree/issues) para problemas similares
2. Cree un nuevo issue si su problema no ha sido reportado

---

*Esta documentación es para Bluetooth Audio Mode Manager v0.3.0 y posterior.*
