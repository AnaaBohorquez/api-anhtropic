# Aprendiendo la API de Claude

Notebooks de práctica con la API de Claude (Anthropic) en Python: desde el primer request hasta el uso de herramientas.

## Contenido

### 1. Acceso a la API (`2. Accesing Calude API/`)

| Notebook | Tema |
|---|---|
| [`001_request.ipynb`](<2. Accesing Calude API/001_request.ipynb>) | Primer request, conversaciones con varios turnos, un chat interactivo y system prompts |
| [`003_temperature.ipynb`](<2. Accesing Calude API/003_temperature.ipynb>) | El parámetro `temperature` y lo que pasó al intentar usarlo |
| [`004_streaming.ipynb`](<2. Accesing Calude API/004_streaming.ipynb>) | Recibir la respuesta por partes, a medida que se genera |
| [`005_controlling_output.ipynb`](<2. Accesing Calude API/005_controlling_output.ipynb>) | Controlar la salida: prefill, stop sequences y respuestas en JSON |

### 2. Evaluación de prompts (`3. Prompt evaluaton/`)

[`001_prompt_evals.ipynb`](<3. Prompt evaluaton/001_prompt_evals.ipynb>): medir un prompt en lugar de juzgarlo a ojo. Genera un dataset de tareas de AWS, ejecuta el prompt y califica cada respuesta con el modelo y con código.

### 3. Ingeniería de prompts (`4. Prompt engenieering/`)

[`001_prompting.ipynb`](<4. Prompt engenieering/001_prompting.ipynb>): mejorar un prompt y evaluarlo, con el ejemplo de un plan de comidas de un día para atletas. Los resultados quedan en `output.json` y `output.html`.

### 4. Uso de herramientas (`5. Tools/`)

[`001_tools.ipynb`](<5. Tools/001_tools.ipynb>): definir funciones de Python como herramientas, describirlas con un schema y enviárselas a Claude. *En progreso.*

## Cómo ejecutarlo

1. Crea y activa un entorno virtual (PowerShell):

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

2. Instala las dependencias:

   ```powershell
   pip install anthropic python-dotenv jupyter
   ```

3. Crea un archivo `.env` en la raíz del proyecto con tu API key:

   ```
   ANTHROPIC_API_KEY=tu_api_key
   ```

4. Abre los notebooks con Jupyter o VS Code.

El archivo `.env` está en `.gitignore`: no subas tu API key al repositorio. Cada ejecución hace llamadas a la API que tienen costo.
