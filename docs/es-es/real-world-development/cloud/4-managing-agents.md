---
title: "Ejercicio 4 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Aunque el agente en la nube funciona de forma asincrónica y autónoma, sigue siendo importante supervisar sus tareas. La [página de agentes][agents-page] de GitHub actúa como centro de control: permite ver las tareas con solicitudes de extracción abiertas, explorar las operaciones realizadas y dirigir una sesión en curso.

En esta lección:

- explorarás la página de agentes para supervisar tareas del agente en la nube;
- dirigirás una sesión en curso para solicitar funcionalidades adicionales.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo decide añadir también un modo claro. Como la actualización de estilos y el control de modos ya están en curso, es razonable incluir ambos modos.

## Revisa las tareas del agente

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Revisa la lista de tareas asignadas a Copilot.
3. Selecciona una tarea activa y observa las operaciones realizadas.
4. Utiliza el panel de solicitudes de extracción para revisar los archivos modificados.

> [!NOTE]
> Los pasos exactos varían según el estado y el enfoque de Copilot.

## Dirige al agente en la nube

1. Selecciona la sesión que corresponde al modo de alto contraste.
2. Espera a que el entorno esté preparado y el trabajo haya comenzado.
3. En el diálogo **Steer active session while Copilot is working**, envía:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. Selecciona <kbd>Enter</kbd>.
5. Observa cómo Copilot incorpora la nueva solicitud a su flujo.

## Resumen y próximos pasos

Has utilizado el centro de control de agentes para supervisar y dirigir tareas del agente en la nube.

Continúa con [la iteración sobre las solicitudes de extracción de Copilot][next-lesson].

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
