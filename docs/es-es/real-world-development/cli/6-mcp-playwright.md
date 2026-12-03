---
title: "Lección 6 - Validar con Playwright MCP"
description: "Conecta Playwright MCP y utiliza un navegador para validar el resultado generado por Copilot."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

MCP permite a Copilot conectarse a herramientas externas. En esta lección utilizarás Playwright MCP para comprobar la aplicación en un navegador real.

## Escenario

Las comprobaciones automatizadas pueden pasar aunque una interacción no funcione correctamente. Playwright MCP permite a Copilot navegar por la interfaz y comprobar el comportamiento visible.

## Configura Playwright MCP

1. Abre la configuración de MCP del proyecto.
2. Comprueba que el servidor de Playwright está registrado.
3. Inicia la aplicación si aún no está activa.

> [!NOTE]
> Revisa antes de autorizar cualquier acción que abra o modifique una página.

## Valida la función

Pide a Copilot que utilice Playwright para:

- abrir la página principal;
- aplicar los filtros;
- comprobar las combinaciones;
- confirmar el reinicio;
- comprobar los estados vacíos;
- informar de cualquier fallo.

Revisa las capturas o el resultado textual y solicita correcciones si el comportamiento no coincide con la incidencia.

## Resumen

Has utilizado Playwright MCP para validar visualmente y funcionalmente el trabajo generado por Copilot.

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
