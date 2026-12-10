# Hermes 1.0 y Compatibilidad Cero-Conflicto

[English](Zero-Conflict-Compatibility) · **Español** · [Português (Brasil)](Compatibilidade-Zero-Conflito) · [Inicio de la Wiki](Home)

En Hermes Agent, múltiples plugins se suscriben a `pre_llm_call` y `post_tool_call` de forma aditiva, **pero `transform_tool_result` (además de `transform_api_error_classification` y `pre_verify` en Hermes 1.0) conserva solo el primer retorno distinto de `None`**. Atlas Evolution `0.14.3` está diseñado para coexistir en sub-milisegundos y sin conflictos desde **Hermes `0.23.1` hasta `1.0.0+`**.

## 1. Cesión Cooperativa y Precarga Asíncrona (`integration.py`, `hints.py`)

```mermaid
sequenceDiagram
    participant T as Herramienta Fallida
    participant AE as Atlas Evolution (with_lesson)
    participant LP as Plugin Posterior (transform_tool_result)
    participant LLM as Siguiente pre_llm_call

    T->>AE: status in ("error", "blocked") y no {"success": true}
    alt Plugin posterior activo transforma errores en esa herramienta (precargado)
        AE-->>LP: return None (cede transform_tool_result en ~0 ms!)
        LP-->>LLM: Transformación del plugin posterior intacta
        AE->>LLM: Entrega la pista de forma aditiva en pre_llm_call
    else Ningún plugin posterior transforma errores en esa herramienta
        AE-->>LLM: Añade pista de 1 línea una vez por sesión
    end
```

- **Cero bloqueo frío en AST (`0.14.3`):** `compute_later_transforms()` se precarga en segundo plano en `_preload` y cede de forma conservadora si la configuración aún no se leyó — cero análisis AST síncrono en mitad de un turno.
- **Solo errores y seguro para JSON:** `hints.attach()` omite llamadas `ok` y rechaza sobres `{"success": true}`, respetando plugins de solo éxito (`atlas-token-cache`, `security-guidance`, `atlas-jev-research`).
- **Linaje Multiplex de Hermes 1.0:** `_process_lineage` compartido en proceso + respaldo `mode=ro` en `state.db` conservan la confianza del propietario entre `profile_routes` (`advanced-delegation`), `delegation.auto_resume` y rutinas continuadas en Inbox sin filtrar a terceros.

## 2. Analizador AST de 51 Hooks por Resultado y `BoolOp` (`environment.py`, `knowledge/`)

El análisis estático examina hasta `4 MB` de archivos `.py` de cada plugin vía `ast` (jamás importa ni ejecuta código):

| Capa de Análisis | Qué Entiende `0.14.3` | Resultado |
|---|---|---|
| **51 hooks de Hermes 1.0 y wrappers** | `register_hook` posicional/por clave, wrappers `measured(...)`, `_tool_vars_of` por parámetros reales | Ámbito exacto sin contaminación falsa de variables |
| **Disyunción por resultado y `BoolOp`** | Guardas `BoolOp(Or/And)`, cadenas `elif`, manejadores de solo `ok` vs solo `error` | `atlas-token-cache` + `security-guidance` + `tool_hints` = **cero conflicto** |
| **Reescritores, Skills Hub y `+local`** | Binarios `atlas-rtk` / `rtk-rewrite`, `name` en frontmatter de `SKILL.md`, `.hub/lock.json`, SemVer 2.0, builds `+local` | Cero falsas lecciones `missing_dependency` ni sobrescrituras de parches locales |

![Pestaña Environment en v0.14.3 mostrando doctor 1.0 offline y escaneo cero-conflicto](https://raw.githubusercontent.com/sesantanajr/hermes-atlas-evolution/1bf4a7e847ab4507841346a5a75223076589ee05/screenshots/panel-environment-en.png)
