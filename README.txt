Robux Manager — actualización con nombres de cuentas

## Publicación
Sube index.html, manifest.json, sw.js y README.txt directamente a la raíz del repositorio GitHub. En GitHub Pages selecciona Deploy from a branch, rama main y carpeta /(root).

## Nombres personalizados
En Ajustes puedes asignar nombres a Cuenta 1–4. Los nombres se guardan en el mismo almacenamiento local y se incluyen en las copias de seguridad. Los registros mantienen su número interno de cuenta, por lo que renombrar una cuenta no altera los cálculos ni el historial.

## Cálculos y datos
Cada envío ocupa capacidad hasta su fecha + 30 días, individualmente. La aplicación no consulta Roblox ni solicita contraseñas. Los datos se guardan en el navegador del dispositivo y no se sincronizan automáticamente entre equipos. Exporta respaldos periódicamente.

Las ganancias se introducen manualmente en cada envío; la moneda se selecciona en Ajustes.

## Actualizar desde una versión anterior
En GitHub, abre el repositorio y usa Add file > Upload files. Sube los archivos de esta carpeta directamente a la raíz del repositorio (no la carpeta contenedora). Si GitHub pregunta si deseas reemplazar archivos existentes, confirma y luego pulsa Commit changes. El nuevo Service Worker usa caché v2 para retirar la caché anterior. Después abre la web y recarga; si Chrome conserva la versión vieja, cierra la pestaña y vuelve a abrirla.
