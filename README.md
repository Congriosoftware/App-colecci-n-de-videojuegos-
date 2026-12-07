# Mi colección de videojuegos (APK)

1. Crea un repositorio en GitHub y sube todo el contenido de esta carpeta (incluida la carpeta `.github`).
2. Ve a la pestaña **Actions**. Se ejecuta solo «Compilar APK» (o lánzalo con **Run workflow**).
3. Al terminar (unos 5-10 min), entra en la ejecución y descarga **mi-coleccion-apk** (un zip con `mi-coleccion.apk`).
4. Copia el APK al móvil y ábrelo. Android pedirá permitir instalar apps de orígenes desconocidos.

Para publicar el APK en la sección Releases: `git tag v1.0 && git push origin v1.0`.

La app web está en `www/index.html`. Cada cambio que subas a `main` genera un APK nuevo.
