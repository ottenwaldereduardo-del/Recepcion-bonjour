APP RECEPCIÓN BONJOUR — versión independiente (2026-12-14)

Contenido:
  index.html            La app completa (reglas y datos de la Matriz Maestra incluidos).
  manifest.webmanifest  Permite instalarla en la pantalla de inicio del teléfono.
  sw.js                 Guarda la app en el teléfono para que abra sin conexión.
  icon-192.png / icon-512.png   Íconos.

Publicación (TI):
  1. Copiar TODOS los archivos de esta carpeta a una misma carpeta de un servidor web con HTTPS
     (intranet, servidor interno o servicio de hosting estático).
  2. Compartir con las tiendas la dirección de esa carpeta (por ejemplo https://servidor/recepcion/).
  3. No requiere base de datos, inicio de sesión ni programas adicionales.

Actualización:
  Cuando cambie la Matriz Maestra se genera un nuevo paquete; reemplazar los archivos en el servidor.
  Los teléfonos toman la versión nueva la próxima vez que abran la app con conexión.

Nota: index.html también puede abrirse directamente en un navegador (sin servidor), pero así
no se instala ni funciona sin conexión.
