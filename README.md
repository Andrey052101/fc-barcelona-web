# Proyecto Web - FC Barcelona
## 📌 Descripción
Este proyecto consiste en una **página web del FC Barcelona**, desarrollada con **HTML y CSS**, que presenta información sobre el club, su historia, plantilla de jugadores, goleadores y contacto con formularios.  
El objetivo del proyecto es practicar **maquetación web**, **estilos CSS**, y organización de contenidos en **secciones y contenedores**.

## 📁 Estructura de archivos
El proyecto se organiza de la siguiente manera:

```
fc-barcelona-web/
│
├── index.html          # Página principal con presentación del club y competiciones
├── historia.html       # Historia del club y línea de tiempo
├── jugadores.html      # Plantilla de jugadores titulares y suplentes
├── contacto.html       # Página de contacto y formularios de contacto y donación
├── css/
│   └── style.css       # Archivo de estilos principal
├── images/
│   ├── logo.jpg
│   ├── portada.jpg
│   ├── canchas.jpg
│   ├── jugadores...
│   └── trofeos...
└── README.md           # Este archivo
````

## 🎨 Estilos CSS
El archivo `style.css` contiene los estilos generales y específicos para cada página:

- **Header y Hero:** Fondo degradado azul-grana y textos centrados con tipografía clara.  
- **Menú de navegación:** Fondo azul con enlaces blancos y efecto hover amarillo.  
- **Secciones y contenedores:** Cada sección está encerrada en **cajas (containers)** con fondo blanco semi-transparente y bordes redondeados, para mejorar la legibilidad.  
- **Formularios:** Inputs, textarea y select estilizados con borde y efecto hover/focus. Los formularios de contacto y donación están dentro de **containers con fondo del escudo del club** en baja opacidad.  
- **Tablas y listas:** Máximos goleadores y títulos oficiales organizados en listas y tablas estilizadas con sombreado y hover.  
- **Cancha y jugadores:** Posicionamiento absoluto para mostrar la formación 4-3-3 dentro de la cancha.  
- **Responsividad básica:** Se emplea `flex` y `max-width` para adaptar competiciones, goleadores y tarjetas de suplentes a diferentes tamaños de pantalla.

## 🖥️ Páginas del proyecto
### 1️⃣ `index.html`
- Presenta la página principal con:  
  - Logo y hero principal.  
  - Información sobre el club y competiciones.  
  - Máximos goleadores y títulos oficiales.

### 2️⃣ `historia.html`
- Contiene la historia del club en una **línea de tiempo**, con imágenes y eventos históricos:  
  - Fundación 1899  
  - Primera liga 1929  
  - Sextete 2009  
  - Quinta Champions League 2015  
  - Campeón La Liga 2023

### 3️⃣ `jugadores.html`
- Plantilla de jugadores **titulares y suplentes**.  
- Formación 4-3-3 en una cancha con imágenes de los jugadores posicionadas con `position:absolute`.  
- Sección del entrenador.

### 4️⃣ `contacto.html`
- Información de contacto: email, teléfono y dirección.  
- **Formulario de contacto** y **formulario de donación** encerrados en cajas (`section` con fondo blanco semi-transparente) sobre un **fondo con el escudo del club** en baja opacidad.  
- Botones estilizados con hover y transición.

## 🛠️ Tecnologías utilizadas
- **HTML5** – Estructura semántica de las páginas.  
- **CSS3** – Estilos, contenedores, flexbox y posicionamiento absoluto.  
- **GitHub** – Control de versiones y repositorio del proyecto.  

> ⚡ No se han usado frameworks externos ni JavaScript por el momento, el proyecto es puro HTML y CSS.

## 📌 Instrucciones para ejecutar el proyecto
1. Clonar o descargar el repositorio:  
bash git clone https://github.com/tu-usuario/fc-barcelona-web.git
2. Abrir el archivo `index.html` en un navegador web.
3. Navegar entre las páginas a través del menú de navegación.
   
## 👀 Mejoras futuras
* Agregar **JavaScript** para validar formularios antes de enviarlos.
* Hacer la página **100% responsive** para móviles y tablets.
* Añadir animaciones en la línea de tiempo e imágenes de jugadores.
* Integrar un backend para **procesar formularios de contacto y donación**.

## 🔗 Enlaces
* Página oficial: [FC Barcelona](https://www.fcbarcelona.com)

## 📜 Créditos

* **Desarrollador:** William Andrey Chaves Peña
* **Instituto:** Instituto Técnico Central de La Salle
* **Año:** 2026
