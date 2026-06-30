# App psicometrica interactiva con Ollama Ministral-3

Sitio estatico para ejecutar la app desde GitHub Pages.

## Uso local de Ollama

La app se publica como HTML estatico, pero Ollama sigue corriendo en la computadora del usuario. El modelo configurado por defecto es:

```text
ministral-3:latest
```

Antes de usar la interpretacion con IA:

```powershell
ollama pull ministral-3
ollama serve
```

En la app, la URL de Ollama debe quedar como:

```text
http://127.0.0.1:11434/api/generate
```

Si el navegador bloquea la conexion por CORS, reinicia Ollama permitiendo el origen de GitHub Pages. Ejemplo:

```powershell
$env:OLLAMA_ORIGINS="https://TU-USUARIO.github.io"
ollama serve
```

## Publicacion con GitHub Pages

Configura Pages para servir desde la rama principal y la carpeta raiz. El archivo `index.html` es la entrada principal.
