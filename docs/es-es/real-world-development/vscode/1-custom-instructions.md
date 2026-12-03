---
title: "Ejercicio 1 - Instrucciones personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta, las directrices deben estar disponibles para Copilot.

Los archivos de instrucciones permiten explicar qué debe hacer Copilot y cómo debe hacerlo:

- `.github/copilot-instructions.md` proporciona orientación para todo el repositorio.
- `.github/instructions/*.instructions.md` proporciona orientación específica por lenguaje, tipo de archivo o tarea.

> [!NOTE]
> Copilot Chat y Copilot en modo agente utilizan ambos tipos de archivo al generar código.

## Explora las instrucciones del proyecto

1. Abre `.github/copilot-instructions.md`.
2. Revisa las secciones de estándares de código y estructura del repositorio.
3. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`.
4. Abre `.github/instructions/astro.instructions.md` y las instrucciones de la capa de datos.

## Añade un estándar de documentación

1. Abre `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**.
3. Añade reglas para que las funciones exportadas tengan comentarios TSDoc y los archivos tengan un comentario descriptivo.
4. Guarda el archivo.

Comprueba que Copilot utilice estas instrucciones al generar una modificación.

## Resumen

Has añadido contexto específico del proyecto y aprendido cómo las instrucciones personalizadas afectan a las sugerencias de Copilot.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
