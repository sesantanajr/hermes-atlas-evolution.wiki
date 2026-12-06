# Ciclo de Evolución e Índice

[English](Evolution-Loop-and-Index) · **Español** · [Português (Brasil)](Ciclo-de-Evolucao-e-Indice) · [Inicio de la Wiki](Home)

Cómo Atlas Evolution convierte fallos repetidos en lecciones verificadas estadísticamente y calcula una puntuación diaria transparente de `0–100` por perfil.

## 1. Arquitectura de Lazo Cerrado

```mermaid
flowchart LR
    A["Hooks de Hermes + Historial 14d"] --> B["22 Clases de Fallo (Sin Texto Privado)"]
    B --> C["14 Plantillas Integradas"]
    B -.-> D["Reflector (<= 6/día, Redactado)"]
    C --> E["Playbook (Activas / Candidatas)"]
    D -.->|"Cuarentena"| E
    E --> F["Prompt de Sistema y Pistas Cooperativas"]
    B --> G["Medición Poisson e Índice de Evolución"]
    G --> H["Propuestas Reversibles y Retiro Auto"]
```

1. **Clasificación privada:** Las llamadas fallidas se reducen a `(herramienta, clase_de_fallo, detalle_filtrado)`. Nunca se guarda texto de conversación, prompts ni argumentos crudos.
2. **Plantillas y Reflector en Cuarentena:** Una firma que se repite `>= 3` veces en `>= 2` sesiones o días activa una lección de plantilla (tras 2 ocurrencias en tus propios turnos con `lessons: auto`). Los errores sin plantilla obtienen un borrador JSON del reflector (`<= 300` caracteres redactados) que permanece en **cuarentena** hasta tu aprobación.
3. **Medición real (`lesson_measure`):** Medida desde el instante en que el agente lee la lección por primera vez:
   - **Efectiva (`helps`):** La línea base predice `>= 3,0` fallos posteriores y los fallos caen con Poisson unilateral `p < 0,10`.
   - **Crédito provisional (`0.14.2`):** Lecciones activas leídas durante `>= 3` días que recortan la tasa de fallo en `>= 50%` aportan peso `0,5` mientras acumulan muestra completa.
   - **Retirada (`auto`):** Las lecciones que no reducen fallos tras `>= 30` llamadas o cuya herramienta lleva 30 días sin usarse se retiran automáticamente.

![Pestaña Lessons en v0.14.2 con filtro instantáneo y reducciones medidas de fallos](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-lessons-en.png)

## 2. El Índice de Evolución (`0–100`)

| Componente | Peso | Qué mide | Muestra mín. (7d) |
|---|---:|---|---|
| `tools` | `30%` | Llamadas de herramientas sin error | `40` llamadas |
| `turns` | `25%` | Turnos completados y sin lentitud | `20` turnos |
| `feedback` | `15%` | Correcciones tuyas frente a señales positivas | `20` turnos tuyos |
| `lessons` | `15%` | Lecciones efectivas (`1,0`) + provisionales 3d (`0,5`) | `1` lección |
| `health` | `15%` | Gateway, SQLite WAL, tamaño de contexto, plugins | Lectura activa |

## 3. Modos y Propuestas

- **Asistido** *(por defecto)*: Elimina entradas idénticas entre `MEMORY.md` y `USER.md` (con copia de seguridad); todo lo demás se convierte en propuesta.
- **Auto** *(opcional)*: Además bloquea skills reescritas en exceso, retira lecciones ineficaces, mueve carpetas `.install-*` fallidas a su papelera (30d), repara rutas Python borradas del gateway systemd de usuario, ejecuta `hermes pm gc` semanal cuando es seguro e instala el plugin por catálogo en perfiles activos.
- **Manual**: Solo mide y propone.

![Pestaña Proposals en v0.14.2 con barra de filtro instantáneo y etiquetas de riesgo](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-proposals-en.png)
