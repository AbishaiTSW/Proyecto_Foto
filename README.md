# FotoVista

Aplicación web responsiva para buscar, explorar y guardar fotografías gratuitas de Unsplash.

**Materia:** Fundamentos de computación · **Grupo:** 1-B · **Docente:** Ubaldo Montoya
**Integrantes:** Abishai, Angel y Allison
**Repositorio:** https://github.com/allisonmontejo/Proyecto_Foto

---

## Introducción

FotoVista es un proyecto integrador desarrollado por tres estudiantes del Tecnológico de Software. Es una aplicación web responsiva que se usa desde el navegador de una computadora o de un teléfono, sin instalar nada y sin crear una cuenta, y que permite buscar, explorar y guardar fotografías gratuitas de Unsplash sin pagar suscripciones ni lidiar con los resultados desordenados de un buscador general.

El proyecto se construyó siguiendo las etapas de las actividades del cuatrimestre: propuesta inicial (Actividad 09), análisis del problema y definición de requerimientos (Actividad 11), diseño y planificación de la solución (Actividad 12) y esta versión final (Actividad 14). Este README concentra la documentación textual de todas esas etapas.

## Descripción de la problemática

No existe una herramienta gratuita y especializada que permita encontrar fotografías de calidad con licencia clara de forma cómoda. Las causas identificadas son:

- **Costo de los bancos de pago:** muchos bancos de imágenes exigen suscripción.
- **Desorden de los buscadores generales:** mezclan fotografías con otros tipos de resultados y no ofrecen una organización clara.
- **Licencia poco clara:** con frecuencia no es evidente quién es el autor de una imagen ni cómo debe darse el crédito.
- **Imposibilidad de guardar lo que gusta:** el usuario no puede conservar una lista de las fotos que le interesaron ni repetir fácilmente búsquedas anteriores.
- **Experiencia poco cómoda:** falta un visor que permita ver la imagen en grande y pasar a la anterior o siguiente sin salir de él.

## Objetivo del proyecto

Desarrollar una aplicación web responsiva y gratuita que permita buscar, explorar y guardar fotografías del catálogo de Unsplash mediante su API oficial, mostrando siempre el crédito del fotógrafo y el enlace a la fuente original, y que funcione correctamente desde una pantalla de 320 px hasta una de 1920 px de ancho.

## Identificación de usuarios y necesidades

### Usuario explorador (principal)

Persona que busca fotografías para uso personal, escolar o creativo, desde computadora o teléfono. Sus necesidades son:

- Usar la aplicación sin registrarse ni pagar.
- Buscar por palabra clave o elegir una categoría predefinida.
- Recorrer los resultados en una cuadrícula ordenada y pedir más resultados cuando los necesite.
- Ver la fotografía en grande, con su descripción y el crédito del fotógrafo.
- Guardar sus fotos favoritas y consultarlas después.
- Repetir búsquedas recientes sin volver a escribirlas.

### Usuario administrador (equipo de desarrollo)

No tiene un panel dentro de la aplicación. Mantiene el sistema desde GitHub (código y versiones), el panel del hosting (despliegue y registros de errores) y el panel de Unsplash (vigencia de la clave y uso de la API). Actualiza las categorías editando el archivo de configuración del proyecto.

## Requerimientos funcionales

| ID | Requerimiento | Descripción |
|----|---------------|-------------|
| RF01 | Buscador de fotografías | Recibe la palabra clave del usuario y realiza la búsqueda. |
| RF02 | Filtro por categorías | Botones de categorías predefinidas (Naturaleza, Ciudad, Animales, Arquitectura, Viajes, etc.) que lanzan una búsqueda automática. |
| RF03 | Galería en cuadrícula y «Cargar más» | Muestra miniaturas en cuadrícula y solicita la siguiente página de resultados bajo demanda. |
| RF04 | Visor ampliado | Muestra la foto en grande y permite cerrarlo y pasar a la foto anterior o siguiente. |
| RF05 | Gestión de favoritos | Permite agregar o eliminar fotos de la lista del usuario, guardada en el navegador. |
| RF06 | Diseño responsivo | La interfaz se adapta a escritorio y móvil. |
| RF07 | Consumo de la API de Unsplash | Envía las peticiones y recibe los resultados en formato JSON. |
| RF08 | Historial de búsquedas | Guarda y muestra las últimas 10 búsquedas, sin repetir. |
| RF09 | Metadatos y atribución | Muestra descripción, nombre del fotógrafo con enlace a su perfil y enlace a la página original en Unsplash. |
| RF10 | Estados de carga y errores | Muestra un indicador de carga y mensajes claros ante fallas de red, límite de solicitudes o búsquedas sin resultados. |

## Requerimientos no funcionales

| ID | Requerimiento | Descripción |
|----|---------------|-------------|
| RNF01 | Rendimiento | Los resultados deben mostrarse en menos de 3 segundos. |
| RNF02 | Usabilidad | La interfaz debe ser clara y fácil de usar sin instrucciones previas. |
| RNF03 | Compatibilidad de navegadores | Funcionamiento correcto en los navegadores modernos más usados. |
| RNF04 | Responsividad | Adaptación de 320 px a 1920 px de ancho. |
| RNF05 | Seguridad de la clave de API | La clave de Unsplash solo existe en el servidor (proxy); el cliente nunca la recibe. |
| RNF06 | Disponibilidad | Disponibilidad objetivo del 95 %, que depende en parte de Unsplash y del hosting. |
| RNF07 | Mantenibilidad | Estructura modular, código comentado y documentación para facilitar cambios. |
| RNF08 | Accesibilidad | Texto alternativo en imágenes, contraste adecuado y navegación por teclado. |
| RNF09 | Eficiencia de carga | Miniaturas con carga diferida; la imagen grande solo se solicita al abrir el visor. |

## Alcance y limitaciones

### Alcance (lo que sí incluye)

- Búsqueda por palabra clave y por categorías.
- Galería en cuadrícula con «Cargar más».
- Visor ampliado con metadatos y atribución.
- Favoritos e historial de búsquedas guardados en el navegador (localStorage).
- Diseño responsivo y manejo de errores.

### Fuera del alcance

- Registro de usuarios, cuentas y autenticación.
- Base de datos propia.
- Subida o edición de fotografías.
- Inteligencia artificial.
- Aplicación móvil nativa.
- Otros bancos de imágenes distintos de Unsplash.
- Panel de administración propio dentro de la aplicación.

### Limitaciones

- **Económicas:** se usan únicamente servicios gratuitos (API de Unsplash, GitHub y hosting gratuito en Vercel o Netlify).
- **Límite de solicitudes:** el modo demostración de la API de Unsplash tiene un límite por hora. Para cuidarlo se piden 12 fotos por página y el proxy guarda una caché breve de resultados repetidos.
- **Dependencia externa:** la disponibilidad y el tiempo de respuesta dependen en parte de Unsplash y del hosting.
- **Datos locales:** los favoritos y el historial pertenecen a cada navegador y dispositivo; no se sincronizan.
- **Tiempo:** el proyecto se planeó para 4 semanas, del 23 de noviembre al 18 de diciembre de 2026.
- **Equipo:** tres integrantes.

## Descripción general de la solución

### Tipo de software

Aplicación web responsiva construida con HTML, CSS y JavaScript, apoyada en una pequeña función serverless (proxy) cuyo único trabajo es conectarse a la API de Unsplash sin exponer la clave de acceso. El código se versiona en GitHub y la aplicación se publica en un hosting gratuito (Vercel o Netlify).

### Cómo funciona

El usuario interactúa con el frontend, que corre en su navegador. Cuando necesita fotografías, el cliente de API envía una petición al proxy serverless; este agrega la clave (guardada como variable de entorno en el hosting), consulta a la API de Unsplash y devuelve el JSON con las fotos y sus metadatos. Los favoritos y el historial no viajan a ningún servidor: se guardan en el localStorage del navegador. Los favoritos guardan identificador, miniatura, descripción, fotógrafo y enlaces (no la imagen completa).

### Cómo resuelve la problemática

- **Costo:** toda la información proviene del catálogo gratuito de Unsplash; el usuario no paga ni se registra.
- **Desorden:** solo se muestran fotografías, en cuadrícula y con categorías predefinidas.
- **Licencia:** cada foto muestra el nombre del fotógrafo con enlace a su perfil y el enlace a la página original.
- **Guardado:** los favoritos y el historial permiten conservar y repetir lo que le interesó al usuario.
- **Comodidad:** el visor ampliado permite navegar entre fotos sin salir de él y el diseño se adapta a cualquier pantalla.

### Módulos principales

| Módulo | Función | Requerimientos |
|--------|---------|----------------|
| Interfaz responsiva (HTML/CSS) | Estructura visual: encabezado, buscador, categorías, galería, visor y favoritos. | RF06, RNF02, RNF04, RNF08 |
| Buscador | Recibe la palabra clave y dispara la búsqueda. | RF01 |
| Categorías | Botones que lanzan una búsqueda automática. | RF02 |
| Galería y «Cargar más» | Muestra miniaturas y pide la siguiente página. | RF03, RNF09 |
| Visor ampliado y metadatos | Foto en grande con descripción, fotógrafo y enlaces. | RF04, RF09 |
| Cliente de API (fetch) | Envía peticiones al proxy y recibe JSON. | RF07 |
| Proxy serverless | Agrega la clave de API, consulta a Unsplash y devuelve la respuesta. | RNF05, RNF01 |
| Favoritos | Agrega o elimina fotos guardadas en localStorage. | RF05 |
| Historial | Guarda y muestra las últimas 10 búsquedas. | RF08 |
| Estados de carga y errores | Indicador de carga y mensajes ante fallas. | RF10 |

## Organización de actividades y responsabilidades

### Cronograma

Calendario estimado del 23 de noviembre al 18 de diciembre de 2026 (20 días hábiles). Las actividades se ordenaron por dependencia: primero repositorio, clave de API y wireframes; después la base visual y el proxy; luego las funciones principales; y al final pruebas, despliegue y documentación.

| ID | Actividad | Prioridad | Responsable | Fechas |
|----|-----------|-----------|-------------|--------|
| A01 | Crear el repositorio en GitHub, estructura de carpetas y README inicial | Alta | Allison | 23 nov |
| A02 | Registrar la aplicación en Unsplash y obtener la clave de API | Alta | Angel | 23 nov |
| A03 | Elaborar wireframes y guía de estilo | Alta | Abishai | 23 – 24 nov |
| A05 | Programar el proxy serverless y guardar la clave como variable de entorno | Alta | Angel | 24 – 27 nov |
| A04 | Maquetar en HTML/CSS: encabezado, buscador, categorías y cuadrícula | Alta | Abishai | 25 nov – 2 dic |
| A06 | Módulo de búsqueda y consumo de la API (RF01, RF07) | Alta | Angel | 30 nov – 2 dic |
| A08 | Visor ampliado con metadatos y atribución (RF04, RF09) | Alta | Allison | 30 nov – 4 dic |
| A07 | Filtro por categorías y botón «Cargar más» (RF02, RF03) | Alta | Angel | 3 – 4 dic |
| A09 | Diseño responsivo con media queries (RF06, RNF04) | Alta | Abishai | 3 – 8 dic |
| A10 | Gestión de favoritos con localStorage (RF05) | Media | Allison | 7 – 8 dic |
| A12 | Carga diferida, indicadores de carga y manejo de errores (RF10, RNF09) | Media | Angel | 7 – 9 dic |
| A11 | Historial de las últimas 10 búsquedas (RF08) | Media | Allison | 9 – 10 dic |
| A13 | Accesibilidad: texto alternativo, contraste y teclado (RNF08) | Media | Abishai | 9 – 10 dic |
| A14 | Pruebas integrales: navegadores, resoluciones y tiempos de respuesta | Alta | Allison (con apoyo de todos) | 11 – 15 dic |
| A15 | Pulido visual: transiciones, iconos y ajustes de estilo | Baja | Abishai | 11 – 15 dic |
| A16 | Despliegue en Vercel o Netlify y verificación del proxy (RNF06) | Alta | Angel | 16 – 17 dic |
| A17 | Documentación final, comentarios en el código y README completo (RNF07) | Media | Allison | 16 – 17 dic |
| A18 | Demostración final y entrega del proyecto | Media | Todos | 18 dic |

### Responsabilidades por integrante

| Integrante | Área | Qué realiza | Actividades |
|------------|------|-------------|-------------|
| Abishai | Diseño de interfaz y experiencia de usuario | Wireframes y guía de estilo; maquetación HTML/CSS; adaptación a escritorio y móvil con media queries; accesibilidad; pulido visual. | A03, A04, A09, A13, A15 |
| Angel | Conexión con Unsplash y lógica de búsqueda | Registro de la aplicación y clave de API; proxy serverless; módulo de búsqueda y consumo de la API; categorías, «Cargar más», carga diferida y manejo de errores; despliegue. | A02, A05, A06, A07, A12, A16 |
| Allison | Funciones del usuario, calidad y documentación | Repositorio de GitHub; visor ampliado con metadatos y atribución; favoritos e historial en localStorage; pruebas integrales; documentación final y README. | A01, A08, A10, A11, A14, A17 |

Los tres participan en las pruebas, en la revisión mutua del código mediante Pull Requests y en la demostración final. Además, se reúnen una vez por semana para revisar el avance y resolver dependencias.

### Uso de Git y GitHub

- Los tres integrantes son colaboradores del repositorio y cada uno trabaja con su propia cuenta de GitHub.
- Rama principal: `main`.
- Ramas individuales: `feature/abishai`, `feature/angel` y `feature/allison`.
- Cada integrante realiza commits con sus aportaciones en su rama.
- Los cambios se integran a `main` mediante Pull Requests, revisados por otro integrante del equipo.

## Estado del proyecto y pruebas

> Completar esta sección con el estado real del proyecto antes de entregar.

### Funcionalidades desarrolladas y pendientes

| ID | Funcionalidad | Estado | Observaciones |
|----|---------------|--------|---------------|
| RF01 | Buscador | (Completado / Parcial / Pendiente) | |
| RF02 | Categorías | (Completado / Parcial / Pendiente) | |
| RF03 | Galería y «Cargar más» | (Completado / Parcial / Pendiente) | |
| RF04 | Visor ampliado | (Completado / Parcial / Pendiente) | |
| RF05 | Favoritos | (Completado / Parcial / Pendiente) | |
| RF06 | Diseño responsivo | (Completado / Parcial / Pendiente) | |
| RF07 | Consumo de la API / proxy | (Completado / Parcial / Pendiente) | |
| RF08 | Historial | (Completado / Parcial / Pendiente) | |
| RF09 | Metadatos y atribución | (Completado / Parcial / Pendiente) | |
| RF10 | Carga y errores | (Completado / Parcial / Pendiente) | |

### Pruebas realizadas

- **Funcionan correctamente:** (listar)
- **Errores encontrados y corregidos:** (listar)
- **Problemas pendientes:** (listar)

## Tecnologías utilizadas

| Tecnología | Uso en el proyecto |
|------------|--------------------|
| HTML5 | Estructura de la página. |
| CSS3 (media queries, cuadrícula) | Diseño visual y responsivo. |
| JavaScript | Lógica de la aplicación, manejo del DOM y consumo del proxy con `fetch`. |
| API de Unsplash | Fuente de las fotografías y sus metadatos. |
| Función serverless (Vercel o Netlify) | Proxy que oculta la clave de API mediante una variable de entorno. |
| localStorage | Almacenamiento local de favoritos e historial. |
| Git y GitHub | Control de versiones, ramas, Pull Requests y colaboración. |
| Visual Studio Code | Editor de código. |

## Conclusión

FotoVista convierte los requerimientos definidos en las actividades anteriores en una propuesta concreta: una aplicación web responsiva y gratuita que protege la clave de Unsplash mediante un proxy serverless, mantiene una estructura modular y atribuye correctamente a cada fotógrafo. El proyecto permitió aplicar los conocimientos del cuatrimestre sobre análisis de requerimientos, diseño, planificación, desarrollo web, control de versiones y trabajo colaborativo con ramas y Pull Requests. Las mejoras posibles a futuro incluyen ampliar las categorías, mejorar la accesibilidad y optimizar los tiempos de respuesta.

## Fuentes de consulta

- Unsplash API. Documentación oficial: https://unsplash.com/documentation
- Directrices de la API de Unsplash (atribución y uso): https://help.unsplash.com/en/articles/2511245-unsplash-api-guidelines
- MDN Web Docs. Window.localStorage: https://developer.mozilla.org/es/docs/Web/API/Window/localStorage
