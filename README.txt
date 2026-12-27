QUICIO — ESPACIO PERSONAL
========================

QUICIO es una aplicación web progresiva (PWA) para organizar objetivos y seguir el progreso personal desde el móvil. Está diseñada y optimizada principalmente para iPhone y Safari en iOS. También puede abrirse en otros navegadores modernos.

FUNCIONES
---------

- Inicio: resumen de ahorro, tareas de la semana, deporte y hábitos del periodo.
- Deporte: registra los días de entrenamiento, define una meta semanal y consulta semanas anteriores.
- Finanzas: anota aportaciones y retiradas, consulta el saldo y define un objetivo de ahorro mensual.
- Estudios e Inicio: las tareas pendientes se ordenan por fecha límite, con las tareas sin fecha al final. Las tareas incompletas con fecha pasada aparecen en una sección de Vencidas en Estudios, visible solo cuando hay alguna. Se conservan como máximo las 20 vencidas más recientes y las 20 tareas completadas más recientes; las tareas más nuevas aparecen primero en Completadas.
- Hábitos: crea hábitos diarios o semanales. Las secciones están separadas y cada hábito puede marcarse de nuevo en el siguiente día o semana.
- Configuración: exporta e importa una copia de seguridad de tus datos.

USO EN IPHONE
-------------

1. Publica la aplicación en un alojamiento estático con HTTPS, por ejemplo GitHub Pages.
2. Abre la URL publicada en Safari en el iPhone. No abras index.html desde Archivos: una ruta local no instala ni ejecuta la PWA de la misma manera.
3. En Safari, toca Compartir y selecciona “Añadir a pantalla de inicio”.
4. Abre QUICIO desde el icono de la pantalla de inicio.

La interfaz contempla el uso táctil y las áreas seguras de pantalla del iPhone. La aplicación no necesita una cuenta para guardar información.

DATOS Y PRIVACIDAD
------------------

Los datos se guardan localmente en IndexedDB del navegador/dispositivo. El alojamiento estático sirve los archivos de la aplicación; no funciona como base de datos de tus movimientos, hábitos o tareas. El proveedor de alojamiento puede registrar solicitudes web normales.

Si borras los datos del sitio, cambias de dispositivo o reinstalas, puedes perder la información local. Antes de hacerlo, ve a Configuración, exporta una copia JSON y guárdala en un lugar seguro. Importar una copia sustituye los datos locales actuales.

No incluyas información personal en el repositorio ni en los archivos del código. La copia exportada puede contener tus datos personales; guárdala de forma privada.

ARCHIVOS PRINCIPALES
--------------------

- index.html: estructura y pantallas de la aplicación.
- styles.css: estilos adaptables a móvil y escritorio.
- app.js: navegación, funciones y almacenamiento local.
- sw.js: service worker y recursos de la PWA.
- manifest.webmanifest: nombre, iconos y ajustes de instalación.
