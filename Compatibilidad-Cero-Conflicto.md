# Compatibilidad Cero-Conflicto

[English](Zero-Conflict-Compatibility) · **Español** · [Português (Brasil)](Compatibilidade-Zero-Conflito) · [Inicio de la Wiki](Home)

En Hermes Agent, múltiples plugins pueden suscribirse a `pre_llm_call` y `post_tool_call` de forma aditiva, **pero `transform_tool_result` conserva únicamente el primer valor devuelto distinto de `None`**. Atlas Evolution `0.14.2` está diseñado para no eclipsar ni romper jamás tus demás plugins — y para no generar falsas alarmas de conflicto.

## 1. Cesión Cooperativa en Tiempo de Ejecución (`integration.py`, `hints.py`)

```mermaid
sequenceDiagram
    participant T as Herramienta con Fallo
    participant AE as Atlas Evolution (with_lesson)
    participant LP as Plugin Posterior (transform_tool_result)
    participant LLM as Siguiente pre_llm_call

    T->>AE: status in ("error", "blocked") y no {"success": true}
    alt Otro plugin activo cargado después transforma errores en esta herramienta
        AE-->>LP: return None (¡cede transform_tool_result!)
        LP-->>LLM: Mutación del plugin posterior conservada intacta
        AE->>LLM: Entrega la pista de forma aditiva en pre_llm_call
    else Ningún plugin posterior transforma errores en esta herramienta
        AE-->>LLM: Añade pista breve de 1 línea una vez por sesión
    end
```

- **Apagado por defecto (`tool_hints: false`):** `transform_tool_result` ni siquiera se registra salvo que actives explícitamente `tool_hints: true` en `config.yaml`.
- **Solo en errores y seguro con JSON:** Incluso con `tool_hints: true`, `hints.attach()` ignora llamadas `ok` y rechaza respuestas JSON con `{"success": true}` — de modo que los plugins de solo éxito (`security-guidance`, enriquecedores de citas, cachés de lectura) jamás se ven afectados.
- **Cesión cooperativa automática:** Si un plugin habilitado cargado *después* de `hermes-atlas-evolution` también transforma resultados no-`ok` (`"error"` o `"any"`) en esa herramienta, `with_lesson` devuelve `None` en `transform_tool_result` y encola la pista para entregarla aditivamente en el siguiente `pre_llm_call`.

## 2. Escáner Estático AST por Resultado y Predicados Regex (`environment.py`, `radar.py`)

El escaneo estático analiza hasta `4 MB` del código `.py` de cada plugin mediante `ast` (sin importar ni ejecutar código):

| Capa de Análisis | Qué Comprende `0.14.2` | Resultado |
|---|---|---|
| **Desenvoltura de wrappers** | `measured("transform_tool_result", plugin.with_lesson)` y `self.<helper>(tool_name)` | Alcance exacto en lugar de `unclear` |
| **Disyunción de resultados** | `status not in OK_SET`, `payload.get("success") is not True`, `"error" in parsed` vs. guardas de solo error | Solo `ok` + solo `error` = **cero conflicto** |
| **Predicados regex multi-helper** | Constantes `frozenset`/`set` + regex `re.compile` de permiso/veto (`VERBOS_LEITURA`, `VETO_EFEITO`) | Cachés de lectura vs. escáneres de escritura (`write_file`/`patch`) = **cero conflicto** |
| **Respeto de `+local` y `--ref`** | Builds parcheados SemVer `+local` (`0.8.0+atlas.1`) y pines `--ref` alineados | Parches locales intactos; cero bucles |

![Pestaña Environment en v0.14.2 mostrando chequeos de doctor y detección genuina de solapamientos](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1c5ce608e232f99f1d268dfd50010e8b609aad2d/screenshots/panel-environment-en.png)
