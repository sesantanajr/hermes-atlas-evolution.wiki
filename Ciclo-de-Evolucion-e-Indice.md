# Ciclo de Evolución e Índice

[English](Evolution-Loop-and-Index) · **Español** · [Português (Brasil)](Ciclo-de-Evolucao-e-Indice) · [Inicio de la Wiki](Home)

Cómo Atlas Evolution `0.14.3` rastrea recuperaciones causales en el mismo turno, convierte errores recurrentes en lecciones medidas seguras para la caché de prompt y calcula una puntuación diaria transparente de `0–100` en 5 partes por perfil.

## 1. Arquitectura Causal en Bucle Cerrado

```mermaid
flowchart LR
    A["Hooks de Hermes + Historial 14d"] --> B["Firmas Limpias y Recuperaciones Causales"]
    B --> C["14 Plantillas Concisas"]
    B -.-> D["Reflector (<= 6/día, Prioridad Causal)"]
    C --> E["Manual Determinista (Ordenado por ID)"]
    D -.->|"Cuarentena"| E
    E --> F["Prompt Seguro para Caché y Pistas Cooperativas"]
    B --> G["Evaluación Poisson / Provisional e Índice 5 Partes"]
    G --> H["Propuestas Reversibles y Retiro Auto"]
```

1. **Clasificación limpia y causal:** Las llamadas fallidas pasan a `(herramienta, clase, pista_filtrada)` sin guardar texto de conversaciones. La salida `1` benigna de `grep`/`rg`/`diff`/`cmp` se descarta, las pistas `command_failed` incluyen el programa CLI (`git_exit_128`, `rg_exit_2`) y las recuperaciones error→éxito en el mismo turno (`recovery_daily`) indican al reflector qué comando resolvió el error.
2. **Manual seguro para caché y Reflector en Cuarentena:** Las lecciones top-K se ordenan por `lesson.id` para proteger `prompt_caching.cache_ttl: auto`. Los fallos sin plantilla reciben un borrador validado en JSON (`<= 300` caracteres redactados) que permanece en **cuarentena** hasta tu aprobación.
3. **Medición real y provisional con unidad explícita (`lesson_measure`):** Medida desde la primera exposición (`%/llamada` o `/día`):
   - **Efectiva (`helps`):** La línea base predice `>= 3,0` fallos y la caída alcanza Poisson unilateral `p < 0,10`.
   - **Medición provisional en vivo (`0.14.3`):** `evaluate()` persiste `rate_before`, `rate_after` y `basis` mientras `verdict` es `None`; las lecciones leídas `>= 3` días con recorte `>= 50%` muestran `measuring (...)` y aportan peso `0,5` (tope `85`).
   - **Memoria, skills y confusión:** Señala contradicciones numéricas (`conflict`), verifica restauraciones contra amenazas (`unsafe_content`), estratifica skills en turnos con herramientas (`with_tools`) y etiqueta ráfagas de `>= 5` cambios como `confounded`.

![Pestaña Lessons en v0.14.3 con efectos medidos por llamada](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-lessons-en.png)

## 2. El Índice de Evolución en 5 Partes (`0–100`)

| Componente | Peso | Qué mide | Muestra mín. (7d) |
|---|---:|---|---|
| `tools` | `30%` | Llamadas a herramientas sin error | `40` llamadas |
| `turns` | `25%` | Turnos interactivos completados y fluidos | `20` turnos |
| `you` | `20%` | Bajas correcciones y preguntas repetidas | `20` turnos interactivos |
| `lessons` | `10%` | Lecciones efectivas (`1,0`) + provisionales 3d (`0,5`) | `1,0` peso |
| `health` | `15%` | Gateway, SQLite WAL, disco/memoria/swap y servidor | Control activo |

## 3. Modos y Propuestas

- **Asistido** *(por defecto)*: Elimina duplicados exactos entre `MEMORY.md` y `USER.md` (con respaldo); todo lo demás se presenta como propuesta.
- **Auto** *(opcional)*: Además bloquea skills inestables del curador, retira lecciones ineficaces, mueve carpetas `.install-*` fallidas a papelera (30d), repara rutas Python muertas del servicio del gateway, ejecuta `hermes pm gc` semanal cuando es seguro e instala el plugin por catálogo en perfiles activos.
- **Manual**: Solo mide y propone.

![Pestaña Proposals en v0.14.3 con filtro instantáneo e insignias de riesgo](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-proposals-en.png)
