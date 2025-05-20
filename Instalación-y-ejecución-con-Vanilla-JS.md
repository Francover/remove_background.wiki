## ⚙️ Instalación y ejecución

### VANILLA JS

1. Clona el repositorio y entra a la carpeta de Vanilla JS:

    ```
    git clone <URL_DEL_REPOSITORIO>
    cd remove-background-w-Vanilla-JS
    ```

2. Instala las dependencias de Node.js:

    ```
    npm install
    ```

3. Ejecuta la aplicación en modo desarrollo (con Vite):

    ```
    npm run dev
    ```

    * Esto iniciará el servidor de desarrollo (por ejemplo, Vite) y te mostrará la URL local, normalmente http://localhost:5173 o similar. Si quieres reiniciar un puerto que ya iniciaste en vite puedes usar `npx kill-port PORT_NUMBER`

4. Abre la aplicación en tu navegador:

    Ve a la URL que te indique la terminal (por defecto suele ser http://localhost:5173).

## Notas útiles

* Para generar una versión optimizada para producción, ejecuta: `npm run build` Los archivos listos para producción estarán en la carpeta dist/.

* (Opcional) Sirve la aplicación en producción con Express: `npm run serve`


