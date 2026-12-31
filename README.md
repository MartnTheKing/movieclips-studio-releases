# MovieClips Studio — Guía Completa y Compilados

**MovieClips Studio** es la aplicación de escritorio nativa (desarrollada en **Rust** con `egui`/`eframe`) diseñada para creadores y colaboradores del ecosistema **MovieClips**. Permite publicar películas, series, shows, documentales, capítulos y enlaces de reproducción de forma ágil, segura y con métricas de impacto en tiempo real.

---

## Descarga de Compilados

| Plataforma | Archivo | Tamaño | Estado |
| :--- | :--- | :--- | :--- |
| **Windows (x64)** | [https://github.com/MartnTheKing/movieclips-studio-releases/blob/main/movieclips-studio.exe) | ~8.0 MB | Listo para ejecutar (portable, sin instalador) |
| **Linux (x64)** | `dist/linux/movieclips-studio` | — | Compilable en Linux con `build-linux.sh` |

> **Nota:** En Windows es un ejecutable portable: solo descárgalo y ábrelo con doble clic. Tus credenciales de API se guardan cifradas en el llavero nativo del sistema operativo (*Windows Credential Manager* / *Secret Service* en Linux).

---

## Ecosistema: Con qué Apps está conectado

MovieClips Studio no trabaja aislado; forma parte de una arquitectura conectada de 4 piezas principales:

```mermaid
flowchart LR
    Studio["MovieClips Studio (Desktop)"] -->|"Publica títulos, capítulos y enlaces"| PB["PocketBase (Base de Datos Central)"]
    Admin["Backend Admin (Panel Web)"] -->|"Aprueba aportes (+1 pt) y configura banners/reglas"| PB
    PB -->|"Catálogo, enlaces aprobados y puntos"| App["MovieClips App (Android)"]
    App -->|"Abre Magnet / Embed Iframe"| PureMedia["PureMedia Player (Android)"]
    Studio -.->|"Opcional: Metadata IMDb"| CollectAPI["CollectAPI (IMDb)"]
```

1. **PocketBase (Backend Central)**
   - Almacena usuarios (`users`), perfiles y saldos (`user_profiles`), catálogo (`movies`, `episodes`), enlaces (`url_routes`), registros de vistas (`route_hits`), historial de puntos (`points_ledger`) y configuraciones dinámicas (`studio_config`, `app_config`).
2. **MovieClips App (Android — `com.cmgcentergdi.movieclips`)**
   - Es la aplicación móvil final donde los usuarios descubren el catálogo, califican, comentan y ven el contenido usando los enlaces aportados desde Studio. Cada vista válida registrada en la app genera puntos para el creador del enlace.
3. **PureMedia Player (Reproductor Android)**
   - Reproductor externo integrado con MovieClips. Al hacer clic en un enlace `Magnet` o `Embed / Iframe` dentro de MovieClips App, la app lanza un *Intent* directo hacia **PureMedia** para reproducir torrents o iframes compatibles.
4. **Panel Administrativo (Node.js)**
   - Desde aquí los administradores moderan la cola de aportes enviados desde Studio, aprueban o rechazan títulos/capítulos/enlaces, gestionan reportes de enlaces caídos y editan los banners, avisos y tasa de conversión (`puntos por $1 USD`) que aparecen en Studio.
5. **CollectAPI (IMDb API — Opcional)**
   - Permite buscar cualquier película o serie por nombre o `IMDb ID` y autocompletar sinopsis, póster, año, duración, director, géneros y reparto en segundos.

---

## Utilidades Principales

- **Publicación rápida y masiva:** Crea títulos manualmente, mediante búsqueda automática en IMDb o importando decenas de títulos y capítulos de golpe mediante **JSON**.
- **Anti-duplicados inteligente:** Antes de enviar un enlace, Studio calcula su huella digital (`info_hash` en Magnets o hash `SHA-256` normalizado en URLs Embed/Descarga) para evitar aportes repetidos.
- **Validación dinámica de contenido:** Detecta automáticamente si un título es película/documental unitario o serie/documental episódico para mostrar u ocultar campos de Temporada y Capítulo.
- **Medición de impacto real:** Analítica avanzada en ventanas de **1 día (24h)**, **1 mes (30d)** y **1 año (12m)** con comparativa porcentual y ranking de tus enlaces más vistos.
- **Sistema de recompensas integrado:** Gana `+1 punto` por cada título, capítulo o enlace aprobado, más puntos continuos por cada vista válida generada en la app móvil, con conversión dinámica a USD.

---

## Guía Completa Módulo por Módulo

### 1. Inicio de Sesión (`Login`)
- Inicia sesión con tu **correo electrónico o usuario** y contraseña de MovieClips (la misma cuenta de la app móvil).
- La aplicación recuerda tu correo en configuración local y bloquea el acceso si la cuenta está suspendida por moderación.

---

### 2. Dashboard de Creador (`Dashboard`)
Es tu pantalla principal de resumen al iniciar sesión:
- **Banner y Avisos del Administrador:** Muestra novedades, avisos importantes y paneles configurados en tiempo real desde el backend admin.
- **KPIs principales:**
  - **Puntos Disponibles:** Tu saldo actual y su equivalente aproximado en dólares (`USD`) calculado dinámicamente según la configuración vigente del servidor.
  - **Títulos Aportados:** Total de películas, series, shows o documentales enviados, desglosados en *aprobados* y *pendientes*.
  - **Capítulos y Enlaces:** Conteo total de episodios y rutas aportadas junto al incentivo por aprobación.
- **Resumen de Cuenta:** Muestra tu nivel actual, rango (`bronze`, `silver`, `gold`, etc.), puntos históricos acumulados y vistas válidas totales, además de un acceso directo a **Estadísticas**.

---

### 3. Estadísticas de Impacto (`Estadísticas`)
Módulo avanzado para medir tu crecimiento y el rendimiento real de tus aportes en tres lapsos:
- **1 Día (24h):** Desglose hora por hora de las últimas 24 horas.
- **1 Mes (30d):** Desglose día por día de los últimos 30 días.
- **1 Año (12m):** Desglose mes por mes de los últimos 12 meses.

Incluye:
- **Cards KPI con comparativa (`delta %`):** Compara tus **Vistas Válidas**, **Puntos Ganados** y **Aportes Publicados** contra el periodo inmediatamente anterior, además de mostrar la **Tasa de Aprobación** y efectividad de hits.
- **Gráfico de barras interactivo:** Alterna entre *Vistas Válidas*, *Puntos Ganados* y *Aportes Publicados*; al pasar el cursor sobre cada barra muestra el detalle exacto de ese bloque de tiempo.
- **Distribución por Tipo de Enlace:** Proporción y vistas generadas por `Magnet`, `Embed / Iframe` y `Descarga Directa`.
- **Filtros Antifraude:** Visibilidad de hits descartados en el periodo (vistas repetidas en 24h, auto-clics o límites de frecuencia).
- **Top Enlaces de Mayor Impacto:** Ranking de tus hasta 8 enlaces con más vistas únicas, indicando el título, calidad y tipo.
- **Actividad de Puntos:** Registro cronológico de movimientos de `points_ledger` dentro del periodo seleccionado.

---

### 4. Publicar Aportes (`Publicar Aportes`)
Todo lo que envíes desde este módulo entra en cola de revisión (`pending`) y al ser aprobado por un administrador suma puntos a tu cuenta. Se divide en **4 sub-pestañas**:

#### A. `+ Agregar Título Manual`
Formulario completo para registrar una película (`movie`), serie (`series`), show (`show`) o documental (`documentary`).
- Si dejas vacío **URL Tráiler YouTube**, Studio genera automáticamente un enlace de búsqueda en YouTube con el título.

#### B. `+ Agregar Título Vía API`
Buscador conectado a **CollectAPI (IMDb)**.
1. Escribe el nombre de la película o serie y presiona **Buscar**.
2. Selecciona un resultado para cargar sus metadatos completos (sinopsis, póster, año, duración, IMDb ID, puntuación, género, director y reparto).
3. Revisa o ajusta cualquier campo y presiona **Enviar Título para Aprobación**.

#### C. `+ Agregar vía JSON`
Importador masivo para subir múltiples títulos en una sola operación:
- Pega un arreglo JSON `[ { ... }, { ... } ]` (incluye botón para cargar JSON de ejemplo y validador instantáneo antes de subir).

#### D. `Capítulos y Enlaces`
Tiene dos modos claros de trabajo:
1. **Modo `Enlaces`:**
   - Busca y selecciona cualquier título del catálogo (película, serie, show o documental).
   - Elige el tipo de enlace:
     - **Magnet (PureMedia):** Enlaces `magnet:?xt=urn:btih:...`
     - **Embed / Iframe (PureMedia):** URLs `https://...` limpias de reproductor embebido (ej. `vimeos.net/embed-...` o `videoapp.zip/e/movie/...`).
     - **Descarga Directa:** Enlaces `https://...` de descarga directa.
   - Si el título seleccionado es una **película** o un **documental de un solo enlace**, los campos *Temporada* y *Capítulo* **desaparecen automáticamente** (se guardan en `0 / 0`). Si es una serie, show o documental episódico, aparecen para asignar el enlace al episodio exacto.
2. **Modo `Capítulos`:**
   - El selector **Título destino** filtra automáticamente para mostrar **únicamente series, shows y documentales con temporadas/capítulos**.
   - Permite agregar capítulos de forma individual o en bloque mediante **JSON** (usando la portada del título si la miniatura viene vacía).

---

### 5. Guía y Tutoriales (`Guía y Tutoriales`)
Sección integrada dentro de la aplicación con instrucciones paso a paso para:
- Elegir y formatear enlaces `Magnet`, `Embed / Iframe` y `Descarga Directa`.
- Identificar páginas y URLs Embed compatibles (extrayendo únicamente la URL del atributo `src="..."`, nunca pegando código HTML `<iframe ...>`).
- Publicar títulos, capítulos y aprovechar la carga masiva JSON sin errores.

---

### 6. Ajustes & API Key (`Ajustes & API Key`)
- **Tu CollectAPI Key:** Guarda tu token personal de CollectAPI cifrado en el llavero del sistema operativo.
- **Guía rápida:** Explica paso a paso cómo obtener una API Key gratuita en CollectAPI y enlaza directamente a la guía de tipos de enlaces Embed.

---

## Seguridad y Buenas Prácticas

- Los aportes de títulos, capítulos y enlaces siempre pasan por moderación (`approval_status = "pending"`) antes de hacerse públicos.
- No se permiten enlaces duplicados en la plataforma (`info_hash` único).
- Tus claves personales (`CollectAPI Key`) nunca se guardan en texto plano en archivos del proyecto ni se envían al repositorio: residen en el llavero seguro del sistema operativo.
