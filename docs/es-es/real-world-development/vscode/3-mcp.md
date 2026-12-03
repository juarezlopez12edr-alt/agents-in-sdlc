---
title: "Ejercicio 3 - MCP con Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El Protocolo de Contexto de Modelo (MCP) permite a Copilot utilizar herramientas externas. En este ejercicio conectarás el servidor MCP de Playwright para probar la aplicación en un navegador.

## Configura Playwright MCP

1. Abre la configuración de MCP en VS Code.
2. Añade el servidor de Playwright disponible en el proyecto.
3. Confirma que Copilot puede ver las herramientas de Playwright.

> [!NOTE]
> Revisa cada acción que la herramienta vaya a ejecutar antes de autorizarla.

## Prueba la función

Pide a Copilot que abra la aplicación en Playwright y compruebe:

- el filtrado por categoría;
- el filtrado por editorial;
- las combinaciones de filtros;
- el estado sin resultados;
- el reinicio de los filtros.

Revisa las capturas y los resultados antes de continuar.

## Resumen

Has conectado una herramienta externa mediante MCP y utilizado Playwright para validar la función.

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
