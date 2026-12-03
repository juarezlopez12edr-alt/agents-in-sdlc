---
title: "Lección 8 - Crear una solicitud de extracción"
description: "Prepara y crea una solicitud de extracción con los cambios revisados."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Después de implementar y validar la función, prepara una solicitud de extracción para revisarla con tu equipo.

## Prepara los cambios

1. Ejecuta `/diff` y revisa cada archivo.
2. Confirma que no quedan cambios accidentales.
3. Ejecuta las comprobaciones requeridas.
4. Escribe un resumen claro de la función y su comportamiento.

## Crea la solicitud

Introduce `/pr create` y deja que Copilot genere el título y el cuerpo a partir de los cambios.

Antes de enviar:

- verifica que la rama contiene todos los commits necesarios;
- confirma que las comprobaciones se ejecutan;
- añade una descripción que explique el motivo y el comportamiento;
- incluye instrucciones para la revisión manual si hace falta.

> [!WARNING]
> Revisa cada cambio y confirmación antes de fusionar. Copilot puede generar código válido con detalles que no coincidan exactamente con los requisitos.

## Resumen

Has preparado una solicitud de extracción clara y revisable con las modificaciones validadas.

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
