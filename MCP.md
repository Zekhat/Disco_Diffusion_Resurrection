# 🔌 Servidor MCP · Disco Diffusion Resurrected

Controla **Disco Diffusion Resurrected** desde un asistente de IA (**Claude Code**, **Claude Desktop**, **OpenCode** o cualquier cliente compatible con [MCP](https://modelcontextprotocol.io)).
Pídele en lenguaje natural que genere imágenes o vídeos con cualquier versión de Disco Diffusion (v1 → v5.7): el asistente lanza el render en tu GPU, sigue el progreso y te enseña el resultado.

> El servidor viene incluido en el instalador (carpeta `ddr_mcp/`). No hace falta descargar nada más.

---

## ✨ Qué puede hacer

- 🎨 **Imágenes** con las 14 versiones de Disco Diffusion, con todas las variables editables.
- 🎬 **Vídeo** 2D, 3D y Video Input (vídeo a vídeo), con keyframes de prompts y de movimiento.
- 🖼️ **Imagen de entrada** (img2img) y **ControlNet** (scribble, canny, depth, tile).
- 🧪 **Capa experimental** (CLIP modernos, guía estética, upscaler…).
- 📦 **Modelos**: listar, descargar y desinstalar.
- 👀 **Ver resultados** directamente en el chat.

Los renders corren en segundo plano y van **en cola**, uno detrás de otro. Si la app y el MCP quieren usar la GPU a la vez, uno espera al otro en lugar de chocar.

---

## 📋 Requisitos

- Disco Diffusion Resurrected **instalado y abierto al menos una vez**, para que prepare su entorno de Python.
- Windows 10/11 x64 con GPU NVIDIA (8 GB de VRAM o más recomendados).
- Un cliente MCP: Claude Code, Claude Desktop u OpenCode.

---

## ⚙️ Instalación

### Opción 1: desde la app (recomendada)

1. Abre Disco Diffusion Resurrected.
2. Ve a la pestaña **🔌 MCP**.
3. Pulsa **🔗 Conectar con Claude y OpenCode**. La app detecta Claude Code, Claude Desktop y OpenCode y se añade a los que encuentre. Antes de tocar cualquier archivo de configuración guarda una copia (`.bak-ddr-<fecha>`).
4. Reinicia Claude u OpenCode.

Para quitarlo, en la misma pestaña pulsa **Desconectar**.

### Opción 2: desde la terminal

```powershell
$app = "$env:LOCALAPPDATA\Programs\Disco Diffusion Resurrected"
& "$app\.venv\Scripts\python.exe" "$app\ddr_mcp\register.py"
```

Opciones de `register.py`:

| Opción | Qué hace |
|---|---|
| *(sin opciones)* | Registra en todos los clientes encontrados |
| `--only claude-code opencode` | Solo en los clientes indicados (`claude-code`, `claude-desktop`, `opencode`) |
| `--remove` | Elimina el registro |
| `--print` | Muestra la configuración para copiarla a mano, sin cambiar nada |

### Opción 3: configuración manual

Sustituye `<APP>` por la carpeta de instalación. Por defecto es `C:\Users\<usuario>\AppData\Local\Programs\Disco Diffusion Resurrected`. En JSON, escribe las barras invertidas dobles (`\\`).

**Claude Code**

```powershell
claude mcp add disco-diffusion --scope user -- "<APP>\.venv\Scripts\python.exe" "<APP>\ddr_mcp\server.py"
```

**Claude Desktop**: archivo `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "disco-diffusion": {
      "command": "<APP>\\.venv\\Scripts\\python.exe",
      "args": ["<APP>\\ddr_mcp\\server.py"]
    }
  }
}
```

**OpenCode**: archivo `~/.config/opencode/opencode.json` (o `opencode.jsonc`)

```json
{
  "mcp": {
    "disco-diffusion": {
      "type": "local",
      "command": ["<APP>\\.venv\\Scripts\\python.exe", "<APP>\\ddr_mcp\\server.py"],
      "enabled": true,
      "timeout": 60000
    }
  }
}
```

**Comprobación:** en Claude Code, `claude mcp list` debe mostrar `disco-diffusion … ✓ Connected`.

---

## 💬 Ejemplos de uso

Escríbelos tal cual en el chat de tu asistente:

- *"Genera con Disco Diffusion v5.6 un bosque de cristal al atardecer, by greg rutkowski, trending on artstation, 768×512, seed 42."*
- *"Haz la misma imagen con v1, v3 y v5.7 para compararlas."*
- *"Haz un vídeo 3D de 60 frames de una ciudad flotante, con la cámara avanzando y girando despacio."*
- *"Usa este boceto `C:\ruta\boceto.png` con ControlNet scribble y conviértelo en un paisaje de ciencia ficción."*
- *"Transforma esta foto en estilo Disco con fuerza 0.6."*
- *"¿Qué modelos tengo descargados? Descarga el CLIP experimental SigLIP."*
- *"Enséñame las últimas 5 imágenes que he generado."*

> 💡 **Consejo:** para probar ideas rápido pide *"modo rápido"*, es decir, 50-100 steps y `cutn_batches: 1`. Para la calidad final, usa los valores por defecto.

---

## 🛠️ Herramientas

| Herramienta | Descripción |
|---|---|
| `system_info` | GPU, VRAM libre, carpetas de modelos y resultados, y trabajos en curso |
| `list_versions` | Las 14 versiones con fecha, novedades, samplers, modelos y modos de animación |
| `get_defaults` | Todas las variables por defecto de una versión, para editarlas en `settings` |
| `generate_image` | Lanza un render de imagen y devuelve un `job_id` |
| `generate_video` | Lanza una animación 2D, 3D o Video Input y devuelve un `job_id` (al terminar da el `.mp4`) |
| `job_status` | Progreso de un trabajo; `wait_seconds` (hasta 55) espera a que termine |
| `list_jobs` / `cancel_job` | Lista los trabajos de la sesión o cancela uno |
| `view_image` | Muestra una imagen generada en el chat |
| `list_outputs` / `open_output` | Últimos resultados, o abrir uno con el visor de Windows |
| `list_models` | Catálogo de modelos con estado (descargado o no) y tamaño |
| `download_model` | Descarga un modelo en segundo plano (como trabajo) |
| `delete_model` | Desinstala un modelo; pide confirmación (`confirm=true`) |

### Parámetros principales de `generate_image`

| Parámetro | Valores |
|---|---|
| `prompt` | Texto o lista de prompts (`"texto:peso"`; se admiten pesos negativos) |
| `version` | `v1` … `v5.7` (por defecto `v5.7`) |
| `width`, `height`, `steps`, `seed`, `n_images` | Tamaño, pasos, semilla (`-1` = aleatoria) y número de imágenes |
| `diffusion_model`, `clip_models` | Modelo de difusión y modelos CLIP |
| `input_mode` | `normal` · `image` (img2img) · `controlnet` |
| `input_image`, `strength` | Imagen de entrada y cuánto cambia (0.1-0.95) |
| `controlnet_type`, `controlnet_scale`, `keep_edges` | `scribble` · `canny` · `depth` · `tile` |
| `settings` | Cualquier variable de Disco (ver `get_defaults`) |
| `experimental` | Opciones de la capa experimental |

### Parámetros principales de `generate_video`

| Parámetro | Valores |
|---|---|
| `prompt` | Texto, lista o keyframes: `{"0": "un bosque", "48": "un palacio de hielo"}` |
| `animation_mode` | `2D` · `3D` · `Video Input` (necesita `video_path`) |
| `max_frames`, `fps` | Duración y velocidad |
| `motion` | Keyframes de movimiento. **2D:** `angle`, `zoom`, `translation_x/y`. **3D:** `translation_x/y/z`, `rotation_3d_x/y/z`, `fov`, `turbo_mode`, `vr_mode` |

---

## 🔒 Seguridad

- Funciona **solo en local**, por stdio. No abre puertos ni envía nada a Internet, salvo las descargas de modelos que pidas.
- Solo lee y abre archivos dentro de la carpeta de resultados (`outputs`).
- Solo borra modelos dentro de la carpeta de modelos, y siempre pide confirmación.
- Al registrarse, hace una copia de seguridad de cada archivo de configuración antes de modificarlo.

---

## 🩺 Problemas frecuentes

| Problema | Solución |
|---|---|
| El cliente no ve el servidor | Reinicia Claude u OpenCode después de registrarlo |
| *"abre la app una vez…"* | Abre Disco Diffusion Resurrected para que prepare su entorno y vuelve a registrar |
| El render tarda en empezar | Puede estar descargando un modelo la primera vez, o esperando a que termine un render de la app |
| Colores quemados en v3-v5.0 con pocos steps | Añade `"skip_steps": 10` en `settings` |
| Registro del servidor | `<APP>\logs\mcp.log` |
