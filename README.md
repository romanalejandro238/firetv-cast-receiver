# Fire TV Cast — Receptor

App Android TV / Fire TV que reproduce el video que le manda
[Fire TV Cast](https://github.com/romanalejandro238/firetv-cast) (la app de teléfono) por ADB.
Usa Media3 ExoPlayer, para no depender de que la tele tenga instalado VLC u otro reproductor de
terceros — permite seek exacto, pausar/reanudar, cache en disco y reanudar un video interrumpido.

Separado del repo de la app de teléfono a propósito: son dos apps independientes (una se instala
en el teléfono, la otra en la tele) y no tiene sentido que una traiga el código de la otra.

## Qué hace

- Reproduce la URL de video que recibe por `Intent` (`ACTION_VIEW`, `video/*`), lanzado por ADB
  desde el teléfono.
- Expone el estado de reproducción (posición, duración, buffer, play/pausa) a través de un
  `ContentProvider` propio (`PlaybackStatusProvider`), consultado por la app de teléfono con
  `adb shell content query` para alimentar la barra de progreso y el control remoto.
- Responde a comandos de control remoto (play/pausa, seek absoluto, seek relativo) enviados por
  `Intent` desde la app de teléfono.
- `launchMode="singleTask"` con manejo de `onNewIntent`: si ya está abierta reproduciendo algo y
  llega un nuevo video, lo reemplaza en vez de abrir una instancia nueva.

## Cómo se instala

No requiere estar en la Amazon Appstore: la app de teléfono ofrece una instalación asistida
(detecta si ya está instalada; si no, abre **Downloader** en la tele con la URL del APK de la
última versión publicada aquí, o la ficha de Downloader en la Appstore si Downloader tampoco
está). Para instalarla a mano: habilitar "Aplicaciones de origen desconocido" en la tele y usar
Downloader con la URL del APK de la [última release](../../releases).

## Stack

Kotlin, Media3 ExoPlayer (HLS + datasource), sin Compose ni Activity de UI más allá de la pantalla
de reproducción — es una app leanback mínima, pensada solo para recibir y reproducir, controlada
siempre desde el teléfono.

## Estructura

```
src/main/kotlin/com/romandev/firetvcast/receiver/
├── PlayerActivity.kt            # Única Activity: recibe el Intent, arma ExoPlayer, atiende
│                                 # los comandos de control remoto y onNewIntent
├── ActivePlayer.kt              # Referencia al reproductor activo, para que el ContentProvider
│                                 # y los comandos de control remoto lo alcancen sin acoplarse
│                                 # directo a la Activity
└── PlaybackStatusProvider.kt    # ContentProvider de solo lectura: expone posición/duración/
                                  # buffer/estado para que la app de teléfono haga polling por ADB
```

## Build

```
./gradlew assembleDebug
```

Sin dependencias de backend ni claves de API — todo el video llega por `Intent` desde el teléfono.

## Estado

En desarrollo activo, validado en vivo en una Fire TV real. Ver
[`firetv-cast`](https://github.com/romanalejandro238/firetv-cast) para la app de teléfono que la
controla.
