# Apps de Arturo

Repositorio público de actualizaciones de las apps Android de Arturo:

- **Radio Arturo** — radio FM genérica para pantallas Android de coche (horizontal y vertical) con radio por internet, logos de emisoras y tema de color personalizable.
- **OBD Arturo** — diagnóstico OBD diésel (DPF, sensores en tiempo real y adaptaciones guiadas) para Opel y VAG con adaptador ELM327 Bluetooth.
- **GPS Arturo** — navegador con mapas OpenStreetMap y rutas en coche, mapas 3D con edificios, buscar destino por voz, navegación paso a paso con voz en español, buscador de destinos y favoritos, para pantallas horizontales y verticales.
- **Launcher Arturo** — pantalla de inicio para pantallas Android de coche (horizontal y vertical): reloj y velocidad GPS en grande, accesos enormes a Radio/GPS/OBD Arturo, cajón de aplicaciones con buscador, favoritos personalizables y temas de color.
- **Casa Arturo** — domótica Smart Life / Tuya por wifi local (sin nube): luces, enchufes, persianas, clima y sensores por habitaciones, escenas, favoritos y temas de color. Necesita el ID y la clave local de cada aparato desde Tuya IoT.

© 2026 Arturo. Todos los derechos reservados.

## Cómo se actualizan las apps

Cada app comprueba al abrirse, como máximo una vez al día y solo si hay conexión, su manifiesto público en este repositorio:

- Radio: `https://raw.githubusercontent.com/arturotorresalonso/arturo-apps/main/updates/radio.json`
- OBD: `https://raw.githubusercontent.com/arturotorresalonso/arturo-apps/main/updates/obd.json`
- GPS: `https://raw.githubusercontent.com/arturotorresalonso/arturo-apps/main/updates/gps.json`
- Launcher: `https://raw.githubusercontent.com/arturotorresalonso/arturo-apps/main/updates/launcher.json`
- Casa: `https://raw.githubusercontent.com/arturotorresalonso/arturo-apps/main/updates/casa.json`

Si hay una versión nueva, la app avisa con la versión y las novedades. Al tocar «Actualizar ahora» descarga el APK de la release de GitHub, verifica su SHA-256 y que el paquete coincide, y abre el instalador del sistema para confirmar (Android no permite instalar en silencio fuera de Play Store). Los ajustes, favoritos, presintonías y perfiles se conservan porque cada versión mantiene el mismo paquete y la misma firma.

También se puede buscar a mano: Radio, GPS, Launcher y Casa en Ajustes → «Buscar actualizaciones»; OBD en Más → «Buscar actualizaciones». «Recordármelo luego» pospone el aviso un día.

Sin cuentas y sin rastreo: las apps solo descargan el manifiesto público y, si el usuario acepta, el APK de la release.

## Formato del manifiesto

```json
{
  "versionCode": 8,
  "versionName": "1.7",
  "apkUrl": "https://github.com/arturotorresalonso/arturo-apps/releases/download/radio-v1.7/RadioArturo.apk",
  "sha256": "<sha256 del APK exacto>",
  "notes": "Novedades de la versión",
  "minVersionCode": 0
}
```

`minVersionCode` es opcional: si la versión instalada queda por debajo, el aviso se marca como necesario.

## Cómo publicar una versión nueva

1. Compilar el APK final con el mismo paquete y la misma firma de siempre, subiendo `versionCode` y `versionName`.
2. Calcular su SHA-256 (`sha256sum Archivo.apk`) y anotar el tamaño exacto.
3. Crear una release en este repositorio con etiqueta `radio-vX.Y`, `obd-vX.Y`, `gps-vX.Y`, `launcher-vX.Y` o `casa-vX.Y` y subir el APK como asset con su nombre exacto: `RadioArturo.apk`, `OBDArturo.apk`, `GPSArturo.apk`, `LauncherArturo.apk` o `CasaArturo.apk`.
4. Actualizar `updates/radio.json`, `updates/obd.json`, `updates/gps.json`, `updates/launcher.json` o `updates/casa.json` con el nuevo `versionCode`, `versionName`, `apkUrl` de la release, `sha256` y `notes`, y hacer commit a `main`.
5. Las apps instaladas detectarán la versión nueva en su siguiente comprobación diaria o al buscar actualizaciones a mano.

Importante: el `sha256` del manifiesto debe ser el del APK exacto subido a la release; si no coincide, las apps descartan la descarga y no instalan nada.

## Versiones publicadas

| App | Versión | versionCode | Tamaño | SHA-256 |
|---|---|---|---|---|
| Radio Arturo | 1.9 | 10 | 124.114 bytes | `c7c21373f762dd7a1d806e0637bdef184fd4f5d40e0d5f42ea32e10e67ce34d7` |
| OBD Arturo | 1.10 | 11 | 107.180 bytes | `b6df4572b23ecad428d7e785f4514f2f0d81550e3590c002334a1f3ea797dadd` |
| GPS Arturo | 1.1 | 2 | 185.544 bytes | `f09bac17db69f3554ca38a06d50e347818bc56f218177670c952a8a12bc78d5e` |
| Launcher Arturo | 1.0 | 1 | 124.149 bytes | `11f2d779675582d941c987ee4be8c86ee975164c90cb12f098886085c138f760` |
| Casa Arturo | 1.0 | 1 | 79.053 bytes | `76654692e1e1c2905a4dea6182fb6e8a8c9fc9ce8838b8c07eacd4db535b0cf0` |
