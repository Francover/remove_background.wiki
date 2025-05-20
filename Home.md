# Remove Background - Wiki Técnica

Bienvenido/a a la wiki técnica del proyecto **Remove Background**.  
Aquí encontrarás toda la información necesaria para instalar, entender, contribuir y personalizar este proyecto, tanto en Python (Flask), React como en Vanilla JS.

---

## 🚀 Tecnologías soportadas

- **Python (Flask):** Backend y frontend clásico.
- **React:** Frontend moderno con componentes.
- **Vanilla JS:** Lógica pura sin frameworks.

---

## 📁 Estructura del repositorio

- **remove-background-w-Python:** Versión Flask (backend y frontend clásico).
- **remove-background-w-React:** Versión SPA con React.
- **remove-background-w-Vanilla-JS:** Versión sin frameworks.
- **wiki:** Documentación técnica (esta sección).


---

## ⚙️ Instalación y ejecución

### Python (Flask)

1. Clona el repositorio y entra a la carpeta:
   ```bash
   git clone <url-del-repo>
   cd remove-background-w-Python

2. Crea y activa un entorno virtual:

`python3 -m venv venv`
`source venv/bin/activate`

3. Instala dependencias:
pip install -r requirements.txt


---

##🖼️ Procesamiento de imágenes
El usuario sube una imagen.
El backend (o frontend) llama a la API externa para remover el fondo.
En la versión Python, se puede aplicar un fondo personalizado usando Pillow.
El usuario puede descargar la imagen procesada.

---

##🎨 Personalización de estilos
Los estilos se gestionan con SASS/SCSS.
Puedes modificar los colores y gradientes en los archivos .scss.
Compila los estilos antes de ejecutar el servidor.

---

##❓ Preguntas frecuentes
¿Cómo cambio el fondo por defecto?
Edita la función de fondo en el backend (Python) o en el frontend (JS/React).

¿Cómo cambio la API de procesamiento?
Modifica la URL y los headers en el archivo correspondiente.