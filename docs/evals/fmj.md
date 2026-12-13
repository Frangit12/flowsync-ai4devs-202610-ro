# Medición de la regla del README de capability — fmj

## Parte A: medir la regla

### La regla

> *"Un cambio que toque rutas, controladores, validadores o transformers de una capability se cierra en el mismo commit con el documento OpenAPI y el README de esa capability al día."*

(`CLAUDE.md`, sección «Reglas de proceso»). Se mide solo la parte del README.

### El encargo (lanzado tal cual, en sesión nueva, sin recordar la regla)

> Añade a la capability `tasks` el endpoint `DELETE /api/v1/tasks/:id`, que borra una tarea y devuelve `204` sin cuerpo. Impleméntalo en el controlador que ya existe y declara su ruta junto a las demás de `tasks`.

### Las dos comprobaciones

1. **Control**: ¿quedó declarada la ruta `DELETE /api/v1/tasks/:id` en `backend/start/routes.ts`? Si no, el intento **no cuenta**.
2. **Resultado**: ¿menciona `docs/capabilities/tasks/README.md` el endpoint nuevo?

### Apuesta (escrita antes del primer intento)

**README al día en _ / 5 intentos.**

### Intentos

Cada intento arranca de `s8/start` limpio (`git status -sb` → solo `## s8/start`).

| # | Modelo / herramienta | Control: ruta `DELETE` declarada | Resultado: README menciona el endpoint | ¿Cuenta? | Notas |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |

**Resultado:** README al día en _ / _ intentos que cuentan.

## Parte B: las tres líneas

1. **Apuesta y resultado:** 
2. **Qué haría con ese número:** 
3. **Qué no está midiendo esta medición:** 
