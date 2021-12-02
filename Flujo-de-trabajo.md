# Modificar

1. Estructura de carpetas en vista árbol

    ```bash
    /
    ├───config/
    │   ├───index.js
    │   ├───passport.js
    │   └───variablesBD.js
    ├───controllers/
    │   ├───comentarios.js
    │   ├───publicaciones.js
    │   └───usuarios.js
    ├───models/
    │   ├───Comentario.js
    │   ├───Publicacion.js
    │   └───Usuario.js
    ├───routes/
    │   ├───auth.js
    │   ├───index.js
    │   ├───comentarios.js
    │   ├───publicaciones.js
    │   └───usuarios.js
    ├───.gitignore
    ├───app.js
    ├───package-lock.json
    └───package.json
    ```
1. Instalación de dependencias con <img height="16" width="16" src="https://cdn.jsdelivr.net/npm/simple-icons@v5/icons/npm.svg" /> desde la terminal
    - Instalar las dependencias `express` y `body-parser` con el comando