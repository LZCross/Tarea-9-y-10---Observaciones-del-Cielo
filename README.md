# Tarea-9-y-10---Observaciones-del-Cielo
Lizander Cross 2021-1754

Observaciones del Cielo
App móvil offline para el registro de fenómenos celestes — República Dominicana 🇩🇴

Observador: Lizander Cross Matrícula: 2021-1754

📌 Descripción del proyecto

Aplicación móvil desarrollada con Ionic + Angular + Capacitor, dirigida a observadores del cielo en República Dominicana. Permite registrar de forma rápida y sin conexión a internet fenómenos visibles en el cielo: nubes inusuales, fases lunares, lluvias de meteoros, halos solares, alineaciones, aves migratorias, aeronaves/objetos artificiales, etc.

Todos los datos (observaciones, fotos, notas de voz y el perfil del observador) se almacenan localmente en el dispositivo mediante una base de datos SQLite real, sin depender de un servidor ni de conexión a internet para funcionar.

🎯 Objetivos de aprendizaje cubiertos
Objetivo	Cómo se cumple
Manejo de bases de datos locales en apps móviles	@capacitor-community/sqlite con esquema relacional (observacion, perfil) y operaciones CRUD completas
Diseño de interfaz para entornos operativos reales	UI simple, con botones grandes, filtros rápidos y flujo pensado para uso en campo (poca luz, prisa, sin señal)
Seguridad y privacidad en apps de campo	Botón "Borrar Todo" que elimina observaciones, fotos y notas de voz del dispositivo al finalizar la jornada
🧰 Tecnologías utilizadas
Ionic 8 + Angular 17 (componentes standalone, sin NgModules)
@capacitor-community/sqlite — base de datos SQLite local (nativa en Android/iOS)
@capacitor/camera — captura de fotos
@capacitor/geolocation — captura de coordenadas GPS
@capacitor/filesystem — almacenamiento local de fotos y audios
MediaRecorder (Web API) — grabación de notas de voz
🗂️ Funcionalidades implementadas
Registro de observaciones
Título, fecha y hora, categoría, condiciones del cielo, duración estimada
Ubicación por GPS (con permiso) o texto manual (sector/municipio/provincia) si no hay señal
Descripción detallada (qué se vio, dirección aproximada, altura estimada)
Foto opcional (cámara o galería)
Nota de voz opcional (grabación directa desde la app)
Visualización de registros
Listado de todas las observaciones con filtro por categoría y búsqueda por texto/lugar
Detalle completo de cada observación: datos, foto, reproductor de audio y botón para ver la ubicación en la app de mapas del dispositivo
Sección "Acerca de"
Foto, nombre, apellido y matrícula del observador
Frase motivadora sobre la curiosidad científica
Función de seguridad
Botón "Borrar Todo": elimina todas las observaciones registradas junto con sus fotos y notas de voz, para proteger la privacidad de los datos al finalizar la jornada de campo
Diseño
Interfaz con paleta de colores inspirada en el cielo (tonos de noche/día) e íconos de estrella, luna y nube
Ícono de la app nombrado con la matrícula del estudiante: cielo_obs_2021-1754
🗄️ Modelo de datos (SQLite)

Tabla observacion

id (INTEGER, PK autoincrement)
titulo (TEXT)
fecha_hora (TEXT, ISO-8601)
lat (REAL, null)
lng (REAL, null)
ubicacion_texto (TEXT, null)
duracion_seg (INTEGER, null)
categoria (TEXT)
condiciones_cielo (TEXT)
descripcion (TEXT)
foto_path (TEXT, null)
audio_path (TEXT, null)
creado_en (TEXT)

Tabla perfil (un solo registro)

id (INTEGER, PK)
nombre (TEXT)
apellido (TEXT)
matricula (TEXT)
foto_path (TEXT)
frase (TEXT)
🖥️ Instalación y ejecución
bash
# 1. Instalar dependencias
npm install

# 2. Instalar el CLI de Ionic (si no lo tienes)
npm install -g @ionic/cli

# 3. Correr en el navegador (modo desarrollo)
ionic serve
📱 Generar el APK (Android)
bash
ionic build
ionic cap add android
ionic cap copy android
ionic cap sync android
ionic cap open android

Antes de compilar en Android Studio, agregar estos permisos en android/app/src/main/AndroidManifest.xml:

xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

Luego, en Android Studio: Build → Generate Signed Bundle / APK.

✅ Checklist de criterios de evaluación
 Funcionalidad completa según los requisitos del enunciado
 Manejo de almacenamiento local (SQLite) correcto y eficiente
 Interfaz intuitiva y adaptada al uso en campo
 Seguridad básica: función "Borrar Todo" y datos guardados solo en el dispositivo
 Código organizado por capas (models / services / pages)
 Documentación de uso e instalación (este archivo)
 Operatividad 100% offline confirmada
🚫 Funcionamiento offline

La app no requiere conexión a internet para ninguna de sus funciones principales: la base de datos, las fotos, las notas de voz y el GPS funcionan completamente en el dispositivo. La única función que usa conexión (opcional) es "Ver en mapa", que abre la app de mapas del sistema.

📤 Entrega

Junto a este README se entrega:

El código fuente completo del proyecto Ionic (cielo-obs-ionic.zip)
El PDF de entrega con foto personal, matrícula, enlace de descarga y código QR del APK

Proyecto académico — Manejo de bases de datos locales y diseño de interfaces para aplicaciones móviles de campo.
