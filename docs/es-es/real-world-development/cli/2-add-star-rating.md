---
title: "Lección 2 - Añadir valoraciones con estrellas: una victoria rápida"
description: "Utiliza Copilot CLI para realizar un cambio pequeño en las tarjetas de juegos, revisarlo en un navegador reenviado y fusionarlo como tu primera solicitud de extracción."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, es el momento de realizar el primer cambio en el proyecto. Empezarás con algo pequeño: los juegos ya tienen una valoración por estrellas en sus datos, pero las tarjetas de la página principal todavía no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo fusionarás como tu primera solicitud de extracción.

En esta lección:

- iniciarás una conversación centrada de Copilot en una rama nueva;
- pedirás al agente que realice un cambio pequeño;
- revisarás el cambio con `/diff`;
- ejecutarás la aplicación para comprobarlo en un navegador reenviado;
- abrirás y fusionarás tu primera solicitud de extracción.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración por estrellas, que ya aparece en la página de detalles. Las tarjetas de la página principal solo muestran el título, la categoría, la editorial y la descripción. Como ejercicio inicial, harás que el agente muestre la valoración existente en cada tarjeta.

## Anatomía de una conversación

Una **conversación** es el lugar donde trabajas con Copilot CLI en una tarea. A diferencia de la aplicación Copilot, una conversación normal de CLI utiliza el repositorio y la rama de Git actualmente seleccionados en el terminal, sin crear un worktree dedicado.

Dentro de una conversación verás las indicaciones y respuestas, la actividad de las herramientas y los cambios que puedes inspeccionar con `/diff`.

## Inicia una conversación y solicita el cambio

1. Vuelve a tu codespace.
2. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Inicia Copilot con:

   ```bash
   copilot --yolo
   ```

4. Inicia una sesión nueva mediante `/new` y pulsa <kbd>Enter</kbd>.
5. Envía esta indicación:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot explorará el proyecto, localizará los archivos de los detalles y creará el código necesario.

## Revisa el diff

Todos los cambios generados por IA deben revisarse antes de fusionarse.

1. Introduce `/diff` e inspecciona cada archivo modificado.
2. Confirma que la tarjeta muestra la valoración numérica cuando existe y `No rating yet` cuando `starRating` es `null`.
3. Confirma que las pruebas cubren ambos estados.
4. Revisa el resultado de las comprobaciones y pide a Copilot que corrija cualquier fallo.
5. Pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.

> [!NOTE]
> Como Copilot, al igual que otras herramientas de IA generativa, es probabilístico, el código exacto puede variar. Revisa el comportamiento, no una implementación concreta.

## Comprueba los cambios

Pide a Copilot que inicie la aplicación:

```plaintext
Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
```

Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**. Confirma que las tarjetas muestran la valoración sobre cinco y pide a Copilot que detenga el servidor.

## Abre y fusiona la solicitud de extracción

1. Pide al agente predeterminado que confirme el cambio.
2. Introduce `/pr create`.
3. Abre la solicitud de extracción y revisa los archivos y las comprobaciones.
4. Selecciona **Merge pull request** y confirma la fusión.
5. Regresa a tu codespace y utiliza `/exit`.
6. Actualiza `main`:

   ```bash
   git checkout main
   git pull
   ```

## Resumen y próximos pasos

Has realizado tu primer cambio con GitHub Copilot CLI y lo has revisado y fusionado.

A continuación, usarás los modos Plan y Autopilot para crear una función mayor.

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
