# GymMasterPro

Sistema web tipo entrenador personal digital, diseñado para ayudar al usuario a gestionar su progreso físico, registrar rutinas y visualizar estadísticas de forma sencilla y amigable.

## Autor

- **Nombre:** Kevin Daniel Rincón
- **Módulo:** Programación Web
- **Institución:** Fundación Universitaria Comfamiliar

---

## Objetivo del proyecto

Desarrollar una aplicación web que permita al usuario:

- Registrar datos personales y objetivos de entrenamiento.
- Generar rutinas personalizadas según nivel y objetivo.
- Llevar un historial de rutinas generadas.
- Registrar y visualizar el progreso físico (peso y medidas).
- Consultar un panel tipo “admin” con resumen general de la información almacenada.

---

## Tecnologías utilizadas

- **HTML5** – Estructura de las páginas.
- **CSS3** – Estilos, diseño visual y responsividad básica.
- **JavaScript (ES6, módulos)** – Lógica del sistema, manejo de formularios y localStorage.
- **LocalStorage** – Almacenamiento de datos en el navegador.
- **Chart.js** – Gráficos de peso y medidas corporales.
- **Git y GitHub** – Control de versiones y despliegue.
- **GitHub Pages** – Publicación del sitio web.

---

## Estructura principal del proyecto

- `index.html` – Página de inicio.
- `sobre-mi.html` – Información del autor y del proyecto.
- `perfil.html` – Datos del usuario y generación de rutinas.
- `historial.html` – Historial de rutinas generadas.
- `progreso.html` – Registro y visualización del progreso físico.
- `admin.html` – Panel de administrador con resumen general.
- `login.html` – Pantalla de inicio de sesión.
- `register.html` – Registro de usuario (si aplica).

- `CSS/style.css` – Estilos globales del sitio.
- `JS/app.js` – Lógica general, navegación, notificaciones, chat virtual, etc.
- `JS/rutinas.js` – Manejo de rutinas, almacenamiento y lectura desde localStorage.

---

## Cómo ejecutar el proyecto

### Opción 1: Desde GitHub Pages (recomendada)

Abrir el siguiente enlace en cualquier navegador moderno:

**https://krincon-ctrl.github.io/GymMasterPro2/**

### Opción 2: Ejecutar localmente

1. Descargar el repositorio o el archivo `.zip`.
2. Descomprimir en una carpeta local.
3. Abrir el archivo `index.html` con un navegador (Chrome, Edge, Firefox, etc.).
4. Mantener la estructura de carpetas (`CSS`, `JS`) tal como está en el repositorio.

---

## Manual de uso (resumen)

- **Mi perfil / Rutinas:**  
  El usuario ingresa sus datos y selecciona objetivo y nivel. El sistema genera una rutina y la guarda en el historial.

- **Historial:**  
  Muestra todas las rutinas generadas y permite filtrar por objetivo y nivel.

- **Progreso:**  
  El usuario registra peso y medidas. Se muestran gráficos con Chart.js.

- **Admin:**  
  Muestra usuario registrado, resumen de rutinas y progreso, y registros almacenados.

- **Login / Register:**  
  Simulan el acceso del usuario al sistema.

---

## Aprendizajes y conclusiones

Durante el desarrollo de GymMasterPro se aplicaron conceptos de:

- HTML, CSS y JavaScript.
- Uso de módulos JS y localStorage.
- Integración de librerías externas como Chart.js.
- Control de versiones con Git y GitHub.
- Publicación mediante GitHub Pages.

El proyecto permitió reforzar la lógica de programación, la organización del código y el flujo completo de una aplicación web desde el desarrollo hasta el despliegue.
