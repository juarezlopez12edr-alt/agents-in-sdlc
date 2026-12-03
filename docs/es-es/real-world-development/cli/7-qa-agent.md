---
title: "Lección 7 - Crear un agente de QA"
description: "Crea un agente especializado que revise la función y las pruebas desde la perspectiva de calidad."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Un agente personalizado puede proporcionar a Copilot un conjunto especializado de responsabilidades y criterios de revisión.

## Crea el agente de QA

1. Abre la carpeta `.github/agents`.
2. Crea un agente para revisiones de calidad.
3. Incluye responsabilidades como revisar pruebas, comportamientos de borde, accesibilidad y requisitos.
4. Conserva el frontmatter con `name` y `description`.

## Ejecuta una revisión

Pide al agente de QA que:

- compare la implementación con la incidencia;
- revise las pruebas existentes;
- encuentre casos límite;
- compruebe los errores de interfaz;
- sugiera correcciones concretas.

> [!NOTE]
> Las recomendaciones del agente no sustituyen la revisión humana ni la ejecución de las comprobaciones del proyecto.

## Resumen

Has creado un agente especializado y lo has utilizado para revisar la función desde la perspectiva de calidad.

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
