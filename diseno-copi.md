**Proyecto de Ingeniería del Software 2 SCV 4**

---

**Entregable:**  

---

**Procesos: Informe de diseño Software – Proyecto 2**

**Equipo:** CodeRush  

**Fecha de entrega:** -03-2026 – I Periodo Lectivo

---

## I. Introducción

El presente documento describe el diseño del sistema desarrollado por el equipo CodeRush como parte del Proyecto 2 del curso Ingeniería del Software 2. En este informe se detallan los aspectos relacionados con el diseño gráfico de la aplicación, la estructura del sistema, el modelo de base de datos, los mockups del sistema y los estándares de desarrollo utilizados.

El objetivo de este documento es presentar la organización del sistema, las decisiones de diseño adoptadas y los lineamientos técnicos utilizados durante el desarrollo de la aplicación.

---

## II. Especificación de diseño

### 1. Diseño gráfico

#### a. Paleta de colores

<p align="center">
<img src="https://i.postimg.cc/sx4jSPy8/Whats-App-Image-2026-03-06-at-9-45-04-PM.jpg" width="700">
</p>

**Figura 1.** Paleta de colores utilizada en el diseño del sistema.  
*Nota. Elaboración propia.*

Cada color ha sido seleccionado con el objetivo de transmitir una identidad visual clara, moderna y relacionada con la naturaleza, manteniendo al mismo tiempo una interfaz limpia y fácil de utilizar para los usuarios del sistema.

El primer color es el naranja (#F57C00). Este tono transmite energía, visibilidad y dinamismo dentro de la interfaz. Se utiliza principalmente para resaltar elementos importantes del sistema, como estados de solicitudes, notificaciones o acciones que requieren captar la atención del usuario.

El color amarillo claro (#FED96C) es un tono cálido que complementa la paleta principal del sistema. Este color permite generar contraste visual sin resultar agresivo para la vista.

El verde oscuro (#166A1F) representa uno de los colores principales del sistema y está asociado con la naturaleza, la estabilidad y la sostenibilidad.

El verde medio (#2E7D32) funciona como un color complementario dentro del diseño.

El verde claro (#97C093) se utiliza principalmente como color de apoyo para fondos suaves o secciones secundarias del sistema.

Finalmente, el color blanco (#FFFFFF) se utiliza como base principal dentro del diseño de la interfaz.

---

#### b. Tipo de Letras

Para el diseño tipográfico del sistema se utiliza la familia de fuentes **Arial, Helvetica, sans-serif** como fuente principal en toda la interfaz de usuario.

Estas fuentes fueron seleccionadas debido a que son tipografías simples, legibles y ampliamente compatibles con la mayoría de navegadores y sistemas operativos.

Dentro del sistema se utilizan diferentes tamaños y estilos de texto para organizar visualmente la información:

- **Títulos principales:** utilizados en encabezados y secciones importantes.
- **Subtítulos:** utilizados para dividir diferentes secciones dentro de las páginas.
- **Texto de contenido:** utilizado para descripciones e información dentro del sistema.
- **Botones y enlaces:** con texto resaltado para facilitar la interacción del usuario.

Esta estructura tipográfica permite mantener una interfaz clara, organizada y fácil de navegar.

---

#### c. Tipo y tamaño de imágenes

Con el objetivo de mantener un buen rendimiento del sitio web y una correcta visualización en diferentes dispositivos, se establecieron tamaños recomendados para los distintos tipos de imágenes utilizadas dentro del sistema.

| Tipo de Imagen | Dimensiones en escritorio |
|----------------|---------------------------|
| Background | 2560 x 1400 píxeles |
| Imagen principal | 1280 x 720 píxeles |
| Banner | 1200 x 400 píxeles |
| Blog | 1200 x 800 píxeles |
| Logo | 400 x 100 píxeles |
| Favicon | 16 x 16 píxeles |
| Miniatura | 300 x 300 píxeles |
| Iconos | 24 x 24 píxeles |

Resolución recomendada para web: **72 ppi**  
Peso ideal de las imágenes: **200 KB – 300 KB**

---

### 2. Estructura de la aplicación

Con el fin de asegurar una estructura organizada, mantenible y escalable para el desarrollo del sistema **CodeRush**, se definió una arquitectura de carpetas que permite separar adecuadamente los recursos estáticos, las páginas de la aplicación y los componentes compartidos.

En primer lugar, se encuentra la carpeta **wwwroot**, la cual contiene todos los recursos estáticos utilizados por la aplicación.

Dentro de **wwwroot** se ubica la carpeta **css**, que almacena los archivos responsables de la apariencia visual del sistema.

Asimismo, se encuentra la carpeta **images**, destinada a almacenar los recursos gráficos utilizados dentro de la interfaz del sistema.

Por otra parte, la carpeta **js** contiene los archivos JavaScript utilizados para implementar funcionalidades interactivas dentro del sistema.

Posteriormente, se encuentra la carpeta **Pages**, la cual contiene las vistas principales del sistema desarrolladas mediante **Razor Pages**.

Dentro de la carpeta **Pages** se incluye la subcarpeta **Shared**, que contiene componentes reutilizables dentro del sistema.

Finalmente, el proyecto incluye el archivo *favicon.ico*.

#### Estructura del proyecto CodeRush
