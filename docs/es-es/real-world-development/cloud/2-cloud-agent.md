---
title: "Ejercicio 2 - Agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Son pocas las organizaciones que no tienen problemas de deuda técnica: incidencias de seguridad pendientes, código heredado que requiere actualizaciones o solicitudes de funciones relegadas por falta de tiempo. El agente en la nube de GitHub Copilot puede actualizar código y añadir funcionalidades de forma autónoma. Cuando termina, genera una solicitud de extracción en borrador lista para que la revise una persona desarrolladora.

Con el agente en la nube explorarás:

- cómo personalizar el entorno de generación de código;
- cómo garantizar operaciones seguras;
- la importancia de definir bien el alcance de las incidencias;
- cómo asignar incidencias a Copilot.

## Escenarios

Tailspin Toys quiere reducir deuda técnica. El equipo que creó el sitio dejó una documentación deficiente y, como primer paso, quiere añadir comentarios TSDoc a todas las funciones exportadas.

El equipo de diseño también quiere mostrar juegos relacionados en la página de detalles de cada juego. No necesitan una implementación pulida todavía, sino un resultado utilizable para probar la experiencia de usuario.

Ambas tareas son adecuadas para delegarlas en el agente en la nube.

## Introduce el agente en la nube de GitHub Copilot

[El agente en la nube de GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, como lo haría una persona desarrolladora. Puedes asignarle una [incidencia de GitHub](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Cuando se le asigna, crea una solicitud de extracción en borrador, prepara un entorno y comienza a trabajar.

## La importancia de las instrucciones bien definidas

No existe una opción automática que elimine la necesidad de pensar. Las tareas aparentemente sencillas pueden ser complejas. [Define cuidadosamente el alcance de las tareas para el agente en la nube][cloud-agent-best-practices].

## Instrucciones personalizadas en este repositorio

Abre `.github/copilot-instructions.md` y `.github/instructions/unit-tests.instructions.md` para ver qué orientación recibirá Copilot antes de asignarle trabajo.

- En `.github/copilot-instructions.md`, revisa la sección **Code standards**, especialmente las convenciones de TypeScript y los comentarios TSDoc.
- En `.github/instructions/unit-tests.instructions.md`, observa el frontmatter `applyTo`, que define los archivos `**/*.test.ts`.

## Configura el entorno de desarrollo del agente

El agente en la nube utiliza [GitHub Actions][github-actions] para preparar su entorno. Puede personalizarse mediante `.github/workflows/copilot-setup-steps.yml`.

Este flujo ya está preconfigurado para instalar Node.js, las dependencias del proyecto, los navegadores de Playwright y la base de datos SQLite migrada y poblada.

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

## Añade documentación

1. Abre tu repositorio en github.com.
2. Selecciona **Issues** y después **New issue**.
3. Selecciona **Blank issue**.
4. Pon como título `Code lacks documentation`.
5. Añade esta descripción:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Crea la incidencia.
7. En la barra lateral, selecciona **Assign to Copilot** y asigna la incidencia.
8. Abre la solicitud de extracción que se genere y sigue su sesión.

> [!NOTE]
> Puede tardar varios minutos en aparecer la lista de tareas del agente y en comenzar el trabajo.

## Añade una sección de juegos relacionados

Asigna una segunda incidencia para mostrar otros juegos de la misma categoría en la página de detalles:

```markdown
We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

- Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
- Show a "Related games" section on the game details page that uses the helper
- Handle the case where a game has no related games
- There should be unit tests created for the new helper
- Before creating the PR, ensure all tests pass
```

## Resumen y próximos pasos

Has explorado el agente en la nube de GitHub Copilot y cómo asignarle incidencias para trabajar de forma asincrónica.

A continuación, [crea y utiliza agentes personalizados][next-lesson].

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-best-practices]: https://docs.github.com/copilot/concepts/agents/coding-agent/coding-agent-best-practices
[github-actions]: https://docs.github.com/actions
