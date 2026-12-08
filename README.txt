# Robux Manager

Aplicación web gratuita para registrar envíos, calcular límites móviles de 30 días y llevar ganancias.

## Uso local
1. Descomprime el archivo.
2. Abre `index.html` en un navegador moderno.
3. Los datos se guardan en el almacenamiento local de ese navegador.

La instalación como app y el funcionamiento offline mediante Service Worker requieren publicar el sitio en HTTPS (o usar localhost).

## Publicación gratuita en GitHub Pages
1. Crea una cuenta gratuita en GitHub e inicia un repositorio público, por ejemplo `robux-manager`.
2. Sube `index.html`, `manifest.json` y `sw.js` a la raíz del repositorio.
3. En el repositorio entra a **Settings > Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**, rama `main`, carpeta `/ (root)` y guarda.
5. Espera a que GitHub Pages publique la dirección HTTPS que aparece en esa pantalla.
6. Abre esa dirección en Chrome Android. En el menú de Chrome elige **Instalar aplicación** o **Añadir a pantalla principal**.

También puedes usar cualquier hosting estático gratuito que ofrezca HTTPS y permita subir estos tres archivos.

## Cómo funciona el cálculo
- Cada envío ocupa capacidad hasta su propia fecha de envío + 30 días.
- Al llegar a la fecha de liberación, ese envío deja de ocupar límite.
- Los registros se evalúan individualmente; no existe un reinicio global de 30 días.
- La fecha de envío no puede ser futura.
- Al registrar una operación histórica, se valida la disponibilidad que existía en esa fecha.
- La calculadora distribuye usando la disponibilidad actual y nunca propone más de lo registrado como disponible.

## Ganancias
Al registrar un envío, escribe en **Dinero ganado** el ingreso correspondiente a esa operación. La moneda se elige en Ajustes. Se puede registrar 0 si no hubo ganancia.

## Datos y privacidad
No hay conexión con Roblox, no se solicitan contraseñas y no se consulta el límite real. Los datos permanecen en el navegador/dispositivo mediante `localStorage`. No se sincronizan automáticamente entre celular y PC; usa Exportar/Restaurar para mover una copia. Si borras los datos del navegador, puedes perder los registros: exporta respaldos periódicamente.

## Límites de la versión
Es una app local de un solo usuario. El campo de ganancias guarda el importe neto que tú introduzcas; no calcula comisiones, tasas de cambio ni tarifas automáticamente.
