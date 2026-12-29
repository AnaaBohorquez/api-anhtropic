# Aprendiendo la API de Claude

Notebooks de práctica con la API de Claude (Anthropic) en Python: desde el primer request hasta el uso de herramientas.

## Contenido

### 2. Acceso a la API (`02-accessing-claude-api/`)

| Notebook | Tema |
|---|---|
| [`001_request.ipynb`](<02-accessing-claude-api/001_request.ipynb>) | Primer request, conversaciones con varios turnos, un chat interactivo y system prompts |
| [`003_temperature.ipynb`](<02-accessing-claude-api/003_temperature.ipynb>) | El parámetro `temperature` y lo que pasó al intentar usarlo |
| [`004_streaming.ipynb`](<02-accessing-claude-api/004_streaming.ipynb>) | Recibir la respuesta por partes, a medida que se genera |
| [`005_controlling_output.ipynb`](<02-accessing-claude-api/005_controlling_output.ipynb>) | Controlar la salida: prefill, stop sequences y respuestas en JSON |

### 3. Evaluación de prompts (`03-prompt-evaluation/`)

[`001_prompt_evals.ipynb`](<03-prompt-evaluation/001_prompt_evals.ipynb>): medir un prompt en lugar de juzgarlo a ojo. Genera un dataset de tareas de AWS, ejecuta el prompt y califica cada respuesta con el modelo y con código.

### 4. Ingeniería de prompts (`04-prompt-engineering/`)

[`001_prompting.ipynb`](<04-prompt-engineering/001_prompting.ipynb>): mejorar un prompt y evaluarlo, con el ejemplo de un plan de comidas de un día para atletas. Los resultados quedan en `output.json` y `output.html`.

### 5. Uso de herramientas (`05-tools/`)

[`001_tools.ipynb`](<05-tools/001_tools.ipynb>): definir funciones de Python como herramientas, describirlas con un schema y enviárselas a Claude. *En progreso.*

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
