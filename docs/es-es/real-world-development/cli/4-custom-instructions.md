---
title: "Lección 4 - Orientar a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es fundamental al trabajar con IA generativa. Los archivos de instrucciones permiten describir no solo **qué** código quieres, sino **cómo** debe estructurarse.

En esta lección:

- explorarás cómo las instrucciones del repositorio y los archivos específicos por ruta llegan al agente;
- actualizarás el archivo de instrucciones para mantener los estándares de programación;
- observarás el efecto de esas instrucciones en el código.

## Escenario

Tailspin Toys tiene reglas de desarrollo que incluyen:

- los comentarios deben explicar decisiones no obvias;
- las funciones exportadas de `db/` y `src/lib/` deben documentar su propósito, parámetros y valores de retorno mediante TSDoc/JSDoc;
- los componentes reutilizables de Astro deben documentar sus propiedades;
- deben conservarse las reglas existentes de formato y lint.

## Archivos de instrucciones

Hay dos tipos:

- `.github/copilot-instructions.md`, enviado en todas las solicitudes del repositorio;
- `.github/instructions/*.instructions.md`, específico para lenguajes, tipos de archivo o tareas.

## Explora los archivos personalizados

1. Abre `.github/copilot-instructions.md`.
2. Revisa la descripción del proyecto y las directrices de código.
3. Abre `.github/instructions`.
4. Explora las instrucciones de Astro, Drizzle y pruebas.

> [!NOTE]
> Los formatos compatibles pueden variar según el entorno. Consulta la referencia de compatibilidad antes de depender de un formato concreto.

## Actualiza las instrucciones

1. En `.github/copilot-instructions.md`, localiza la sección **Code formatting guidance**.
2. Añade como último elemento:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

## Usa la orientación actualizada

1. Sal de Copilot con `/exit`.
2. Desde la rama `game-filters-cli`, reanuda la conversación:

   ```bash
   copilot --resume
   ```

3. Pide a Copilot que aplique la nueva orientación al código generado.
4. Ejecuta `/diff` y revisa los comentarios TSDoc nuevos.

## Resumen y próximos pasos

Has explorado cómo Copilot recibe contexto de los archivos de instrucciones y has aplicado un nuevo estándar al código.

A continuación, personalizarás y ejecutarás la habilidad reutilizable de comprobaciones de calidad.

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
