# Apps de Arturo

Repositorio público de actualizaciones de las apps Android de Arturo:

- **Radio Arturo** — radio FM genérica para pantallas Android de coche (horizontal y vertical) con radio por internet, logos de emisoras y tema de color personalizable.
- **OBD Arturo** — diagnóstico OBD diésel (DPF, sensores en tiempo real y adaptaciones guiadas) para Opel y VAG con adaptador ELM327 Bluetooth.

© 2026 Arturo. Todos los derechos reservados.

## Cómo se actualizan las apps

Cada app comprueba al abrirse, como máximo una vez al día y solo si hay conexión, su manifiesto público en este repositorio:

- Radio: `https://raw.githubusercontent.com/arturotorresalonso/arturo-apps/main/updates/radio.json`
- OBD: `https://raw.githubusercontent.com/arturotorresalonso/arturo-apps/main/updates/obd.json`

Si hay una versión nueva, la app avisa con la versión y las novedades. Al tocar «Actualizar ahora» descarga el APK de la release de GitHub, verifica su SHA-256 y que el paquete coincide, y abre el instalador del sistema para confirmar (Android no permite instalar en silencio fuera de Play Store). Los ajustes, favoritos, presintonías y perfiles se conservan porque cada versión mantiene el mismo paquete y la misma firma.

También se puede buscar a mano: Radio en Ajustes → «Buscar actualizaciones»; OBD en Más → «Buscar actualizaciones». «Recordármelo luego» pospone el aviso un día.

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
3. Crear una release en este repositorio con etiqueta `radio-vX.Y` u `obd-vX.Y` y subir el APK como asset con su nombre exacto: `RadioArturo.apk` u `OBDArturo.apk`.
4. Actualizar `updates/radio.json` u `updates/obd.json` con el nuevo `versionCode`, `versionName`, `apkUrl` de la release, `sha256` y `notes`, y hacer commit a `main`.
5. Las apps instaladas detectarán la versión nueva en su siguiente comprobación diaria o al buscar actualizaciones a mano.

Importante: el `sha256` del manifiesto debe ser el del APK exacto subido a la release; si no coincide, las apps descartan la descarga y no instalan nada.

## Versiones publicadas

| App | Versión | versionCode | Tamaño | SHA-256 |
|---|---|---|---|---|
| Radio Arturo | 1.7 | 8 | 107.730 bytes | `c5abe21aa3a59525d1cf2666b4376332b75e72fb4af562c63119efd11bd6edf6` |
| OBD Arturo | 1.9 | 10 | 94.892 bytes | `9553d53fc6288969c76548a7e4a12e151faec9598f5990e2dc8c393785e3679c` |
