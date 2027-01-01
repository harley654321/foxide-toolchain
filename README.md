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

## Paquetes publicados

| Paquete | Arquitectura | Tamaño | Qué trae |
| --- | --- | --- | --- |
| `jdk-21.0.13-aarch64.zip` | arm64-v8a | 63,5 MB | OpenJDK 21.0.13 para Android, sin jmods, demo ni man, con las librerías nativas que necesita y los certificados dentro |
| `build-tools-34.0.4-aarch64.zip` | arm64-v8a | 55,1 MB | `aapt2` estático para Android, `zipalign`, `apksigner`, `d8` y el resto de build-tools |

El sha256 de cada uno está en `manifest.json` y coincide con el que publica
GitHub para cada archivo.

### De dónde salen

Ninguno de los dos se compila aquí todavía:

- **Java 21**: paquete `openjdk-21` de Termux, compilado para bionic en arm64.
  Se quitó `jmods`, `demo`, `man` e `include`, se resolvieron los 214 enlaces
  simbólicos para que el ZIP se pueda descomprimir en Android sin soporte de
  enlaces, y se sustituyó `lib/security/cacerts`, que apuntaba a una ruta de
  Termux, por el archivo real de `ca-certificates-java`.
  Licencia GPLv2 con Classpath Exception. Fuente:
  https://github.com/termux/termux-packages
- **Build tools 34**: los de AOSP compilados para Android por AndroidIDE.
  Licencia Apache 2.0. Fuente:
  https://github.com/AndroidIDEOfficial/androidide-tools

### Pendiente

- **Plataforma 36** (`android.jar`): se publica tal cual, sin recompilar.
- **aapt2 propio**: hoy se usa el de build-tools de AndroidIDE. Compilarlo aquí
  permite actualizarlo por nuestra cuenta.
- **JDK para armeabi-v7a**: Termux no publica OpenJDK 21 de 32 bits.
