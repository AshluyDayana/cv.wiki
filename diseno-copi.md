# Informe de Diseño de Software

**Proyecto de Ingeniería del Software 2 SCV 4**

---

**Entregable:**  

**Procesos: Informe de diseño Software – Proyecto 2**

**Equipo:** CodeRush
  
**Fecha de entrega:** Marzo 2026 – I Periodo Lectivo

---

# I. Introducción

## 1.1 Propósito

El presente documento tiene como propósito describir de manera detallada el diseño del sistema **CodeRush**, incluyendo su estructura de aplicación, lineamientos de diseño gráfico, modelo de base de datos, mockups de las interfaces y los estándares de desarrollo utilizados dentro del proyecto.

Este documento funciona como una guía para el desarrollo del sistema, permitiendo comprender la organización del proyecto, los componentes que lo conforman y las decisiones de diseño adoptadas durante su construcción.

## 1.2 Introducción

El desarrollo del sistema **CodeRush** se realiza como parte del proyecto del curso **Ingeniería del Software**, cuyo objetivo es aplicar principios de diseño de software, organización de proyectos y buenas prácticas en el desarrollo de aplicaciones web.

El sistema está orientado a la gestión de información relacionada con fincas, solicitudes, evaluaciones técnicas y planes de pago dentro de un entorno de gestión forestal. A través de esta plataforma se busca organizar la información de manera estructurada, facilitando el acceso, registro y administración de los datos asociados al sistema.

---

# II. Especificación de diseño

## 1. Diseño gráfico

### a. Paleta de colores

<p align="center">
<img src="https://i.postimg.cc/sx4jSPy8/Whats-App-Image-2026-03-06-at-9-45-04-PM.jpg" width="700">
</p>

**Figura 1.** Paleta de colores utilizada en el diseño del sistema CodeRush.

Cada color ha sido seleccionado con el objetivo de transmitir una identidad visual clara, moderna y relacionada con la naturaleza, manteniendo al mismo tiempo una interfaz limpia y fácil de utilizar para los usuarios del sistema.

El primer color es el naranja (#F57C00). Este tono transmite energía, visibilidad y dinamismo dentro de la interfaz. Se utiliza principalmente para resaltar elementos importantes del sistema, como estados de solicitudes, notificaciones o acciones que requieren captar la atención del usuario.

El color amarillo claro (#FED96C) es un tono cálido que complementa la paleta principal del sistema. Este color permite generar contraste visual sin resultar agresivo para la vista, por lo que puede utilizarse en secciones secundarias, indicadores visuales o elementos que requieran diferenciarse ligeramente dentro de la interfaz.

El verde oscuro (#166A1F) representa uno de los colores principales del sistema. Este tono se encuentra asociado con la naturaleza, la estabilidad y la sostenibilidad, características que se relacionan directamente con la temática forestal del proyecto. Por esta razón, se utiliza en elementos estructurales importantes como encabezados, barras de navegación o componentes principales del sitio.

El verde medio (#2E7D32) funciona como un color complementario dentro del diseño. Este tono mantiene coherencia visual con el verde oscuro, pero permite destacar ciertos elementos interactivos como botones, enlaces o acciones dentro de la plataforma.

El verde claro (#97C093) se utiliza principalmente como color de apoyo para fondos suaves o secciones secundarias del sistema. Este color ayuda a separar visualmente distintos bloques de contenido sin generar sobrecarga visual para el usuario.

Finalmente, el color blanco (#FFFFFF) se utiliza como base principal dentro del diseño de la interfaz. Este color permite mantener una apariencia limpia y ordenada, facilitando la lectura del contenido y resaltando los elementos interactivos dentro del sistema.

---

### b. Tipo de Letras

Para el diseño tipográfico del sistema se utiliza la familia de fuentes **Arial, Helvetica, sans-serif** como fuente principal en toda la interfaz de usuario.

Estas fuentes fueron seleccionadas debido a que son tipografías simples, legibles y ampliamente compatibles con la mayoría de navegadores y sistemas operativos. Esto garantiza que todos los usuarios puedan visualizar correctamente el contenido del sistema sin necesidad de instalar fuentes adicionales.

Además, este tipo de tipografía pertenece a la familia **sans-serif**, la cual se caracteriza por no tener remates en las letras. Esto permite una lectura más clara en pantallas, especialmente en interfaces web donde se requiere rapidez y facilidad de comprensión de la información.

Dentro del sistema se utilizan diferentes tamaños y estilos de texto para organizar visualmente la información:

- **Títulos principales**
- **Subtítulos**
- **Texto de contenido**
- **Botones y enlaces**

Esta estructura tipográfica permite mantener una interfaz clara, organizada y fácil de navegar, mejorando la experiencia del usuario dentro del sistema.

---

### c. Tipo y tamaño de imágenes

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

**Resolución recomendada para web:** 72 ppi  

**Peso ideal de las imágenes:** entre **200 KB y 300 KB por archivo**, con el fin de optimizar la velocidad de carga del sitio.

---

# 2. Estructura de la aplicación

Con el fin de asegurar una estructura organizada, mantenible y escalable para el desarrollo del sistema **CodeRush**, se definió una arquitectura de carpetas que permite separar adecuadamente los recursos estáticos, las páginas de la aplicación y los componentes compartidos.

### Estructura del proyecto CodeRush
