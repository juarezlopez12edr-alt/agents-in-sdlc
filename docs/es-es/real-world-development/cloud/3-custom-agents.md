---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Qué son los agentes personalizados

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes especializados para tareas o ámbitos concretos del flujo de desarrollo. Se definen mediante archivos Markdown en `.github/agents`; contienen instrucciones, buenas prácticas y patrones que guían a Copilot en ese tipo de trabajo.

Los agentes personalizados pueden existir en el proyecto o en `~/.copilot/agents`. Cada archivo debe tener frontmatter YAML con `name` y `description`, seguido de una indicación Markdown que define su comportamiento.

### Agentes personalizados frente a habilidades de agente

Un **agente personalizado** actúa como trabajador, mientras que las **habilidades** proporcionan herramientas. Los agentes tienen su propio contexto y pueden coordinar habilidades o otros agentes.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Prueba e itera para encontrar el enfoque que mejor funcione en tu entorno.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

En este ejercicio explorarás:

- cómo se define un agente personalizado;
- cómo asignar una tarea a un agente personalizado.

## Escenario

Tailspin Toys quiere mejorar la accesibilidad de su plataforma. El equipo ha detectado que el tema oscuro actual tiene poco contraste para algunas personas. Se necesita un modo de alto contraste que se pueda activar y desactivar y que conserve la preferencia en el navegador.

## Revisa el agente personalizado de accesibilidad

En tu codespace, abre `.github/agents/accessibility.md`. Revisa su frontmatter, las responsabilidades principales, las prácticas de accesibilidad, los ejemplos de código y los errores habituales.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios para los agentes personalizados.

## Crea y asigna una incidencia

1. Abre tu repositorio.
2. Selecciona **Issues** y después **New issue**.
3. Selecciona **Blank issue** y crea una incidencia con el título `Add high contrast mode to website`.
4. Como descripción, utiliza:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. Selecciona **Create**.
6. En la barra lateral, selecciona **Assign to Copilot** y elige **Accessibility agent**.
7. Selecciona **Assign** y deja que Copilot trabaje en segundo plano.

## Resumen y próximos pasos

Este ejercicio ha mostrado cómo crear expertos reutilizables mediante agentes personalizados y cómo asignarles tareas.

Continúa con [supervisar y dirigir la sesión del agente][next-lesson].

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
