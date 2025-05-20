## ⚙️ Instalación y ejecución

### Python (Flask)

1. Clona el repositorio y entra a la carpeta del proyecto:

    ```
    git clone <URL_DEL_REPOSITORIO>
    cd remove-background-w-Python
    ```

2. Crea y activa un entorno virtual:

    ```
    python3 -m venv venv
    source venv/bin/activate
    ```

3. Instala las dependencias de Python:

    ```
    pip install -r requirements.txt
    ```

    * Si no tienes requirements.txt, instala manualmente:

        ```
        pip install flask pillow requests
        ```

4. Instala las herramientas para compilar assets (si usas SASS y esbuild para JS):
    * Node.js y npm deben estar instalados.
    * Instala las dependencias necesarias:

    ```
    npm install
    ```

5. Compila los archivos JS y CSS:
    *Para JS (usando esbuild):

    ```
    npx esbuild src/js/main.js --bundle --minify --outfile=static/js/main.js --watch
    ```

    * Para SASS/SCSS:

    ```
    sass src/scss/styles.scss static/css/styles.css --watch
    ```

6. Ejecuta el servidor Flask:

    ```
    python app.py
    ```

7. Ejecuta el servidor Flask:
Ve a http://127.0.0.1:5000

Notas útiles
Si solo quieres compilar JS o CSS una vez (sin --watch), puedes quitar ese flag.
Si tienes problemas con dependencias, revisa que estés en el entorno virtual correcto.
Puedes detener los procesos de compilación (Ctrl+C) cuando termines de trabajar.