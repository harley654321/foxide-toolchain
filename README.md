# foxide-toolchain

Herramientas que FoxIDE descarga para compilar en el teléfono, sin engordar el APK.
La app no lleva el JDK ni el SDK dentro: lee este `manifest.json`, baja lo que el
teléfono necesita y comprueba el sha256 antes de usarlo.

## Cómo lo lee la app

`manifest.json` es el contrato. Cada paquete dice:

| Campo | Qué es |
|---|---|
| `id` | Identificador estable (`jdk`, `platform`, `build-tools`, `aapt2`). |
| `title` | Nombre que ve la persona. |
| `version` | Versión publicada. |
| `arch` | `arm64-v8a`, `armeabi-v7a`, `x86_64` o `any`. |
| `kind` | `JDK`, `SDK_PLATFORM`, `BUILD_TOOLS`, `AAPT2` o `EXTRA`. |
| `url` | Descarga por **https**. |
| `sha256` | 64 caracteres en hexadecimal. Si no coincide, no se instala. |
| `sizeBytes` | Lo que pesa el ZIP. Se comprueba al terminar. |
| `unpackedBytes` | Lo que ocupa descomprimido. Sirve para no llenar el teléfono. |
| `available` | `false` mientras el paquete no esté publicado. |
| `note` | Texto libre para la app. |

`schema` es la versión del formato; la app entiende la `1`.

## Cómo se publica un paquete

1. Prepara la carpeta con la herramienta y empaquétala en ZIP con un nombre
   `id-version-arch.zip`.
2. Súbela a una release con etiqueta `id-version-arch`.
3. Calcula el sha256 y el tamaño y pégalos en `manifest.json`:

```bash
sha256sum jdk-21.0.5-arm64.zip
stat -c%s jdk-21.0.5-arm64.zip
```

4. Cambia `available` a `true` y sube el manifiesto.

## Qué va en cada paquete

- **jdk**: Java 21 compilado para Android (bionic, arm64). El de Adoptium es glibc
  y no arranca en el teléfono.
- **platform**: `android.jar` de la API elegida, con su `source.properties`.
- **build-tools**: `d8`, `r8`, `zipalign`, `apksigner` y sus librerías.
- **aapt2**: binario para bionic. El de Google es un ELF x86_64 y no corre aquí.

## Estado

Los cuatro paquetes están declarados con `available: false`: el contrato y la app
ya existen, los binarios se publican en cuanto estén preparados. La app muestra
"Sin publicar" y no intenta descargarlos.
