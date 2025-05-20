# Remove Background - Wiki Técnica

Bienvenido/a a la wiki técnica del proyecto **Remove Background**.  
Aquí encontrarás toda la información necesaria para instalar, entender, contribuir y personalizar este proyecto, tanto en Python (Flask), React como en Vanilla JS.

---

## 🚀 Tecnologías soportadas

- **Python (Flask):** Backend y frontend clásico.
- **React:** Frontend moderno con componentes.
- **Vanilla JS:** Sin frameworks de UI, pero usando 
      [Vite](https://vitejs.dev/) como entorno de desarrollo y build para aprovechar hot reload, SASS y módulos modernos. En producción, los archivos se sirven con 
      [Express](https://expressjs.com/) (solo como servidor estático).

---

## 📁 Estructura del repositorio

- **remove-background-w-Python:** Versión Flask (backend y frontend clásico).
- **remove-background-w-React:** Versión SPA con React.
- **remove-background-w-Vanilla-JS:** Versión sin frameworks.
- **wiki:** Documentación técnica (esta sección).


---

## ⚙️ Instalación y ejecución

[Python](https://github.com/Francover/remove_background/wiki/Instalaci%C3%B3n-y-ejecuci%C3%B3n-con-Python).
[React](https://github.com/Francover/remove_background/wiki/Instalaci%C3%B3n-y-ejecuci%C3%B3n-con-React).
[Vanilla JS](https://github.com/Francover/remove_background/wiki/Instalaci%C3%B3n-y-ejecuci%C3%B3n-con-Vanilla-JS).

---

## 🖼️ Procesamiento de imágenes

1. El usuario sube una imagen.
2. El backend (o frontend) llama a la API externa para remover el fondo.
3. En la versión Python, se puede aplicar un fondo personalizado usando Pillow.
4. El usuario puede descargar la imagen procesada.

---

## 🎨 Personalización de estilos

Los estilos se gestionan con SASS/SCSS.
Puedes modificar los colores y gradientes en los archivos .scss.
Compila los estilos antes de ejecutar el servidor.

---

## ❓ Preguntas frecuentes

1. ¿Cómo cambio el fondo por defecto?
Edita la función de fondo en el backend (Python) o en el frontend (JS/React).

2. ¿Cómo cambio la API de procesamiento?
Modifica la URL y los headers en el archivo correspondiente.