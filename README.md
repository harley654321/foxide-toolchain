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

Los tres paquetes que la compilación necesita están publicados con `available: true`:
`jdk`, `build-tools` y `platform`. El JDK y build-tools son para arm64; la
plataforma vale para cualquier arquitectura, porque `android.jar` es bytecode.

## Paquetes publicados

| Paquete | Arquitectura | Tamaño | Qué trae |
| --- | --- | --- | --- |
| `jdk-21.0.13-2-aarch64.zip` | arm64-v8a | 63,9 MB | OpenJDK 21.0.13 para Android, sin jmods, demo ni man, con las librerías nativas que necesita (incluida `libc++_shared.so`) y los certificados dentro |
| `build-tools-34.0.4-aarch64.zip` | arm64-v8a | 55,1 MB | `aapt2` estático para Android, `zipalign`, `apksigner`, `d8` y el resto de build-tools |
| `platform-36.zip` | cualquiera | 25,9 MB | `android.jar` de la API 36 con `build.prop`, `framework.aidl`, `package.xml` y las anotaciones. Sin `data/`, `skins` ni `templates`: para compilar no hacen falta |

El sha256 de cada uno está en `manifest.json` y coincide con el que publica
GitHub para cada archivo.

### El JDK necesitó `libc++_shared.so` (release v2)

La primera versión del JDK no arrancaba en el teléfono: `libjvm.so` carga
`libandroid-spawn.so`, que es de Termux y depende de `libc++_shared.so`. Esa
librería no venía en el paquete, así que la JVM moría antes de ejecutar una
línea de Java con `dlopen failed: library "libc++_shared.so" not found`.

`jdk-21.0.13-2-aarch64.zip` es el mismo OpenJDK con
`jdk/android-libs/libc++_shared.so` añadido (paquete `libc++` 30 de Termux,
compilado con NDK r28 para Android 21 o más). Por eso la versión del paquete es
`21.0.13-2`: la app ve la diferencia y ofrece actualizar en Herramientas.
`build-tools` y `platform` no cambian y siguen en `v1`.

### De dónde salen

Ninguno se compila aquí todavía:

- **Java 21**: paquete `openjdk-21` de Termux, compilado para bionic en arm64, más
  `libc++_shared.so` del paquete `libc++` de Termux.
  Se quitó `jmods`, `demo`, `man` e `include`, se resolvieron los 214 enlaces
  simbólicos para que el ZIP se pueda descomprimir en Android sin soporte de
  enlaces, y se sustituyó `lib/security/cacerts`, que apuntaba a una ruta de
  Termux, por el archivo real de `ca-certificates-java`.
  Licencia GPLv2 con Classpath Exception. Fuente:
  https://github.com/termux/termux-packages
- **Build tools 34**: los de AOSP compilados para Android por AndroidIDE.
  Licencia Apache 2.0. Fuente:
  https://github.com/AndroidIDEOfficial/androidide-tools
- **Plataforma 36**: el `android.jar` oficial del SDK de Google, empaquetado tal
  cual con lo que la compilación necesita. Licencia Apache 2.0.

### Pendiente

- **aapt2 propio**: hoy se usa el de build-tools de AndroidIDE. Compilarlo aquí
  permite actualizarlo por nuestra cuenta.
- **JDK para armeabi-v7a**: Termux no publica OpenJDK 21 de 32 bits.

## La plataforma 36

`platform-36.zip` se descomprime en `platforms/android-36/`. Trae:

- `android.jar`: contra esto compila javac y contra esto enlaza `aapt2`.
- `build.prop` y `source.properties`: de aquí sale la versión que AGP reporta.
- `package.xml`: para que el SDK local reconozca el paquete como instalado.
- `optional/annotations.zip` y `framework.aidl`: anotaciones de nulabilidad y AIDL.

Se dejaron fuera `data/` (107 MB de recursos del sistema), `skins`, `templates` y
`android-stubs-src.jar`: ninguno hace falta para compilar un proyecto.
