---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Utiliza Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia y el modo interactivo para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Las funciones mayores requieren un proceso más sólido. GitHub Copilot CLI puede integrarse en el flujo de desarrollo de tu organización para ayudarte a crear lo correcto y validarlo.

En esta lección:

- iniciarás una conversación de Copilot desde una incidencia de GitHub;
- definirás los requisitos en el modo Plan;
- implementarás la función en el modo Autopilot;
- revisarás el código;
- validarás la función en un navegador reenviado.

## Escenario

El catálogo de Tailspin Toys está creciendo y las personas necesitan filtrar los juegos por categoría y editorial. La incidencia describe la función, pero algunos detalles deben acordarse antes de escribir código.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar:

- **Interactive**: tú y el agente trabajáis juntos y el agente espera tu aprobación antes de continuar.
- **Plan**: el agente crea un plan y no puede editar archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma, escribe código, ejecuta pruebas e itera hasta completar la tarea.

## Empieza desde la incidencia

1. Vuelve a tu codespace y confirma que el repositorio y el terminal están preparados.
2. Confirma que la solicitud de extracción de las valoraciones está fusionada.
3. Actualiza `main` y crea una rama:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

4. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

5. Pulsa <kbd>Tab</kbd> dos veces para abrir **Issues**.
6. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
7. Selecciona la incidencia titulada **Allow users to filter games by category and publisher**.
8. Pulsa <kbd>C</kbd> para añadirla a la indicación y volver a **Session**.

## Planifica la función

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan.
2. Después de la referencia a la incidencia, introduce:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Revisa el plan y pide a Copilot que revise cualquier parte que no coincida con tus decisiones.

## Aprueba Autopilot

1. Selecciona **Accept plan and build on autopilot (recommended)**.
2. Confirma que el indicador muestra **Autopilot**.
3. Observa cómo Copilot implementa el plan y ejecuta las pruebas.

> [!NOTE]
> Una aprobación puede iniciar la implementación de inmediato. Revisa el plan primero y resuelve las dependencias o conflictos de puerto que aparezcan.

## Revisa y verifica

1. Cambia al modo Interactive.
2. Ejecuta `/diff` y revisa la implementación y las pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas.
4. Revisa las comprobaciones del proyecto y pide a Copilot que corrija los fallos.

## Explora la función

Pide a Copilot que inicie la aplicación:

```plaintext
Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
```

Comprueba los filtros por categoría, editorial y combinaciones; también reinicio y estados sin resultados.

## Resumen y próximos pasos

Has utilizado los distintos modos de conversación para crear y revisar una función.

A continuación, aprenderás a usar instrucciones personalizadas para orientar la generación de código.

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
