# APK entregas 2

App de entregas para repartidores, empaquetada con Capacitor para Android.

## Cómo obtener el APK (sin instalar nada en la laptop)

1. Crea un repositorio en GitHub llamado `APK-entregas-2` (privado o público).
2. Sube todos los archivos de esta carpeta. Asegúrate de que se suba la carpeta `.github`.
3. Entra a la pestaña **Actions** del repositorio.
4. Elige **Compilar APK** y pulsa **Run workflow**.
5. Espera 5 a 10 minutos. Cuando termine en verde, abre la ejecución y descarga el archivo **APK-entregas** (un ZIP que contiene `app-debug.apk`).
6. Copia el APK al teléfono e instálalo.

Si el teléfono pide permiso para instalar apps desconocidas, actívalo solo para el navegador o el gestor de archivos que uses.

## Estructura

- `www/index.html`: la aplicación (pantallas, reglas y datos de prueba).
- `capacitor.config.json`: identificador de la app (`cu.entregas.repartidor`).
- `.github/workflows/build-apk.yml`: compilación automática en GitHub.

## Notas

- La versión actual usa datos de prueba. La carga real desde el ERP se añade en la siguiente etapa.
- Es un APK de depuración, válido para instalar directamente. Para publicar en Google Play se necesitará firma de producción.
