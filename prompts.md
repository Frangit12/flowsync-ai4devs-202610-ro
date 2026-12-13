# Prompts

Aquí van **todos los prompts que lanzaste** para hacer el ejercicio, en el orden en que los
lanzaste, con el modelo y la herramienta de cada uno.

Esto no es papeleo. Lo que se revisa es **cómo pediste las cosas**, no solo lo que salió: un
resultado flojo con un prompt bueno y un resultado flojo con un prompt vago necesitan feedback
distinto, y sin este archivo no se distinguen.

## Cómo rellenarlo

- Un apartado `## Prompt N` por cada prompt.
- **Pega el prompt tal cual lo lanzaste**, dentro del bloque de código, aunque ocupe diez líneas
  y aunque tenga faltas. No lo reescribas para que quede bien: el que arreglaste mentalmente
  después no es el que lanzaste.
- Incluye también los que **no funcionaron**. Suelen ser los más útiles de leer.
- `Modelo` y `Herramienta` en todos. Si cambiaste de una a otra a mitad, se nota aquí.

---

## Prompt 1

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
git checkout -b evals-fmj
```

**Qué salió:** creó la rama a la primera; avisó de que la convención del repo es `feat/<slug>`.

## Prompt 2

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
a partir de ahora rellena los prompts en el archivos de promtp.md segun sus instrucciones
```

**Qué salió:** encontró `prompts.md`, borró el ejemplo y registró los prompts lanzados hasta ahora.

## Prompt 3

**Modelo:** Opus 5.5
**Herramienta:** Claude Code

```
crea el archivo docs/evals/fmj.md
```

**Qué salió:** creó la plantilla con la parte A (regla, encargo, comprobaciones, apuesta, tabla de intentos) y la parte B vacías para rellenar.
