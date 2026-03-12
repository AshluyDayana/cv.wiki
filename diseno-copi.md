**Proyecto de Ingeniería del Software 2 SCV 4** 
---
**Entregable:** 
---
**Procesos: Informe de diseño Software – Proyecto 2**

**Equipo:** CodeRush
  
**Fecha de entrega:** -03-2026 – I Periodo Lectivo

---

## I. Introducción

### Propósito

El presente documento tiene como propósito describir el diseño del sistema **CodeRush**, incluyendo su estructura de aplicación, lineamientos de diseño gráfico, modelo de base de datos, mockups de las interfaces y los estándares de desarrollo definidos para el proyecto.

Este informe sirve como guía para el desarrollo del sistema, permitiendo comprender la organización del proyecto, los componentes que lo conforman y las decisiones de diseño utilizadas para su construcción.

### Introducción

El desarrollo del sistema **CodeRush** se realiza como parte del proyecto del curso **Ingeniería del Software**, cuyo objetivo es aplicar principios de diseño de software y buenas prácticas en el desarrollo de aplicaciones web.

El sistema está orientado a la gestión de información relacionada con fincas, solicitudes, evaluaciones técnicas y planes de pago dentro de un entorno de gestión forestal. A través de esta plataforma se busca organizar y administrar la información de manera estructurada, facilitando el acceso y manejo de los datos dentro del sistema.

---

## II. Especificación de diseño

### 1. Diseño gráfico
- a. Paleta de Colores  
- b. Tipo de Letras  
- c. Tipo y tamaño de imágenes y archivos  

### 2. Estructura de la aplicación

### 3. Modelo de Base de Datos

### 4. Mockups

### 5. Estándares
- a. Nomenclatura de páginas Razor (.cshtml)  
- b. Nomenclatura de archivos JavaScript  
- c. Nomenclatura de funciones en JavaScript  
- d. Nomenclatura de variables JavaScript  
- e. Nomenclatura de recursos gráficos  
- f. Nomenclatura de archivos CSS  
- g. Nomenclatura de clases CSS  

---

## II. Especificación de diseño

### 1. Diseño gráfico

#### a. Paleta de colores

<p align="center">
<img src="https://i.postimg.cc/sx4jSPy8/Whats-App-Image-2026-03-06-at-9-45-04-PM.jpg" width="700">
</p>

**Figura 1.** Paleta de colores utilizada en el sistema CodeRush.

Cada color ha sido seleccionado con el objetivo de transmitir una identidad visual clara, moderna y relacionada con la naturaleza, manteniendo al mismo tiempo una interfaz limpia y fácil de utilizar para los usuarios del sistema.

El primer color es el naranja (#F57C00). Este tono transmite energía, visibilidad y dinamismo dentro de la interfaz. Se utiliza principalmente para resaltar elementos importantes del sistema, como estados de solicitudes, notificaciones o acciones que requieren captar la atención del usuario.

El color amarillo claro (#FED96C) es un tono cálido que complementa la paleta principal del sistema. Este color permite generar contraste visual sin resultar agresivo para la vista, por lo que puede utilizarse en secciones secundarias, indicadores visuales o elementos que requieran diferenciarse ligeramente dentro de la interfaz.

El verde oscuro (#166A1F) representa uno de los colores principales del sistema. Este tono se encuentra asociado con la naturaleza, la estabilidad y la sostenibilidad, características que se relacionan directamente con la temática forestal del proyecto. Por esta razón, se utiliza en elementos estructurales importantes como encabezados, barras de navegación o componentes principales del sitio.

El verde medio (#2E7D32) funciona como un color complementario dentro del diseño. Este tono mantiene coherencia visual con el verde oscuro, pero permite destacar ciertos elementos interactivos como botones, enlaces o acciones dentro de la plataforma.

El verde claro (#97C093) se utiliza principalmente como color de apoyo para fondos suaves o secciones secundarias del sistema. Este color ayuda a separar visualmente distintos bloques de contenido sin generar sobrecarga visual para el usuario.

Finalmente, el color blanco (#FFFFFF) se utiliza como base principal dentro del diseño de la interfaz. Este color permite mantener una apariencia limpia y ordenada, facilitando la lectura del contenido y resaltando los elementos interactivos dentro del sistema. 

#### b. Tipo de Letras

Para el diseño tipográfico del sistema se utiliza la familia de fuentes **Arial, Helvetica, sans-serif** como fuente principal en toda la interfaz de usuario.

Estas fuentes fueron seleccionadas debido a que son tipografías simples, legibles y ampliamente compatibles con la mayoría de navegadores y sistemas operativos. Esto garantiza que todos los usuarios puedan visualizar correctamente el contenido del sistema sin necesidad de instalar fuentes adicionales.

Además, este tipo de tipografía pertenece a la familia **sans-serif**, la cual se caracteriza por no tener remates en las letras. Esto permite una lectura más clara en pantallas, especialmente en interfaces web donde se requiere rapidez y facilidad de comprensión de la información.

Dentro del sistema se utilizan diferentes tamaños y estilos de texto para organizar visualmente la información:

- **Títulos principales:** utilizados en encabezados y secciones importantes.
- **Subtítulos:** utilizados para dividir diferentes secciones dentro de las páginas.
- **Texto de contenido:** utilizado para descripciones, información y explicaciones dentro del sistema.
- **Botones y enlaces:** con texto resaltado para facilitar la interacción del usuario.

Esta estructura tipográfica permite mantener una interfaz clara, organizada y fácil de navegar, mejorando la experiencia del usuario dentro del sistema.

#### Tamaño de imágenes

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

**Resolución recomendada para web:** 72 ppi.  
**Peso ideal de las imágenes:** entre **200 KB y 300 KB por archivo**, con el fin de optimizar la velocidad de carga del sitio.

---

## 2. Estructura de la aplicación

Con el fin de asegurar una estructura organizada, mantenible y escalable para el desarrollo del sistema **CodeRush**, se definió una arquitectura de carpetas que permite separar adecuadamente los recursos estáticos, las páginas de la aplicación y los componentes compartidos.

### Estructura del proyecto CodeRush

```
CodeRush
│
├── wwwroot
│   ├── css
│   │   ├── site.css
│   │   ├── styles.css
│   │   └── user.css
│   │
│   ├── images
│   │   ├── administrador.png
│   │   ├── cr-cover.jpg
│   │   ├── licenciatura-en-ingenieria-forestal.jpg
│   │   └── propietario.png
│   │
│   └── js
│       └── site.js
│
├── Pages
│   ├── Shared
│   │   ├── _Layout.cshtml
│   │   ├── _ValidationScriptsPartial.cshtml
│   │   ├── _ViewImports.cshtml
│   │   └── _ViewStart.cshtml
│   │
│   ├── Index.cshtml
│   ├── Privacy.cshtml
│   └── Error.cshtml
│
└── favicon.ico
```

---

## 3. Modelo de Base de Datos

![Modelo de Base de Datos](https://i.postimg.cc/CKWw8Yyw/modelo-db.jpg)

**Figura 2.** Modelo relacional de la base de datos del sistema CodeRush.

El sistema utiliza una base de datos relacional que permite almacenar y organizar la información de usuarios, fincas, solicitudes, planes de pago y fotografías asociadas a cada finca.

La tabla **tblUser** almacena la información de los usuarios registrados.  
La tabla **tblFinca** guarda los datos de las fincas asociadas a cada usuario.  
La tabla **tblSolicitud** registra las solicitudes realizadas por los usuarios para una finca específica.  
La tabla **tblPlanPago** contiene la información de los planes de pago asociados a las solicitudes.  
La tabla **tblFotografiaFinca** almacena las imágenes relacionadas con cada finca.

---

## 4. Mockups

### Pantalla principal del sistema
<p align="center">
<img src="https://i.postimg.cc/j5p0m563/Whats-App-Image-2026-03-04-at-1-18-51-PM.jpg" width="700">
</p>
**Figura 3.** Mockup de la pantalla principal del sistema.

### Mapa general del sistema
<p align="center">
<img src="https://i.postimg.cc/Jh8yVrxT/Mokups-sitema-de-gestion.jpg">
</p>
**Figura 4.** Mockup general del sistema.

### Cálculo de pago
<p align="center">
<img src=https://i.postimg.cc/ZqYdvYd1/calculo-de-pago.jpg>
</p>
**Figura 5.** Mockup del cálculo de pago.

### Panel del Ingeniero Forestal
<p align="center">
<img src=https://i.postimg.cc/N0RMGLV2/Ingeniero-Forestal.jpg>
</p>
**Figura 6.** Panel del ingeniero forestal.

### Panel del Administrador
<p align="center">
<img src=https://i.postimg.cc/hPJKPfQ0/Administrador.jpg>
</p>
**Figura 7.** Panel del administrador.

### Registro de Nueva Finca
<p align="center">
<img src=https://i.postimg.cc/t4pydDmz/Registro-Nueva-Finca.jpg>
</p>
**Figura 8.** Registro de finca.

### Inicio de Sesión
<p align="center">
<img src=https://i.postimg.cc/Z5wk8mNB/Inicio-Sesion.jpg>
</p>
**Figura 9.** Inicio de sesión del sistema.

### Crear Cuenta
<p align="center">
<img src=https://i.postimg.cc/dQ2xRvMH/Crear-Cuenta.jpg>
</p>
**Figura 10.** Registro de usuario.

### Evaluación Técnica de Finca
<p align="center">
<img src=https://i.postimg.cc/gjm4tXF9/Evalucion-Tecnicade-Finca.jpg>
</p>
**Figura 11.** Evaluación técnica de finca.

---

## III. Referencias

Google. (s.f.). *Google Fonts*. Recuperado el 10 de marzo de 2026, de  
https://fonts.google.com/

Paleta de Colores. (s.f.). *Paletas de colores para diseño web*. Recuperado el 10 de marzo de 2026, de  
https://paletadecolores.com.mx/

Mozilla Developer Network. (s.f.). *Web design basics*. Recuperado el 10 de marzo de 2026, de  
https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web

Clay Global. (2026). *Color theory in web design: Beginner’s guide*. Recuperado el 10 de marzo de 2026, de  
https://clay.global/blog/web-design-guide/color-theory-in-web-design

Nielsen Norman Group. (s.f.). *User interface design guidelines*. Recuperado el 10 de marzo de 2026, de  
https://www.nngroup.com/articles/