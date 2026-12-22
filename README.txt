QUICIO — PWA lista para publicar

PUBLICACIÓN GRATUITA EN GITHUB PAGES
1. Crea un repositorio en GitHub.
2. Sube el CONTENIDO de esta carpeta al directorio raíz del repositorio:
   index.html, styles.css, app.js, manifest.webmanifest, sw.js e icons/.
3. En Settings > Pages, configura Deploy from a branch, selecciona main y /(root), y guarda.
4. Espera a que GitHub Pages muestre la URL HTTPS publicada.
5. En el iPhone, abre esa URL en Safari, pulsa Compartir y después Añadir a pantalla de inicio.

IMPORTANTE SOBRE PRIVACIDAD
Los datos de QUICIO se guardan en IndexedDB del navegador/dispositivo. GitHub Pages sirve los archivos estáticos de la aplicación; no es una base de datos de tus movimientos, hábitos o tareas. Aun así, el alojamiento puede registrar solicitudes web normales. No incluyas datos personales en el repositorio ni en los archivos del código.

COPIAS DE SEGURIDAD
Antes de cambiar de dispositivo, borrar datos del navegador o reinstalar, exporta una copia desde Configuración y guárdala en un lugar seguro. La importación sustituye los datos locales actuales.

PRUEBA LOCAL
Para probar desde un servidor local, abre una terminal en esta carpeta y ejecuta:
  python -m http.server 8000
Después abre http://localhost:8000

NOTA
Para iPhone, instala desde Safari usando la URL HTTPS publicada. Abrir index.html directamente como archivo no equivale a instalar la PWA.
