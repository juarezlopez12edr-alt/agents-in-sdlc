---
title: "Ejercicio 5: Iteración sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisión del trabajo

Has utilizado GitHub Copilot para añadir documentación, crear una función de juegos relacionados e implementar funciones de accesibilidad. Ahora revisa los cambios y, si hace falta, solicita mejoras.

## Seguridad y agente en la nube

El agente en la nube trabaja de forma asincrónica y tiene restricciones de seguridad:

- Solo tiene acceso de lectura al repositorio y permisos de escritura en la rama que utiliza.
- Ejecuta el trabajo en GitHub Actions dentro de un entorno separado y temporal.
- Los flujos de trabajo de GitHub Actions requieren la aprobación de una persona.
- El acceso a recursos externos está limitado de forma predeterminada, incluidos los servidores MCP.

## Revisa la documentación generada

1. Abre tu repositorio en github.com.
2. Selecciona **Pull Requests** y abre la solicitud titulada, por ejemplo, **Add missing documentation**.
3. Selecciona **Files changed** y revisa los comentarios TSDoc, las convenciones de TypeScript y los encabezados.
4. Revisa el contenido de la solicitud en la pestaña **Conversation**.
5. Si los flujos de trabajo esperan aprobación, selecciona **Approve and run workflows**.

> [!NOTE]
> Puede aparecer una advertencia sobre el firewall de Copilot. Es una condición esperada: el acceso externo está limitado de forma predeterminada.

## Solicita cambios a Copilot

Puedes etiquetar a Copilot en comentarios de la solicitud de extracción o en comentarios dentro del código. También puedes solicitar cambios en línea.

Después de revisar una actualización:

1. Añade un comentario de solicitud de cambio y etiqueta a `@copilot`.
2. Selecciona **View session** para seguir el trabajo.
3. Vuelve a la solicitud y revisa el nuevo commit cuando termine.

## Revisa la función de juegos relacionados

Abre la solicitud de extracción relacionada con los juegos relacionados. Selecciona **Files changed**, revisa el código generado y realiza una comprobación manual si es necesario:

```bash
git fetch origin
git checkout <branch-name>
```

## Revisa las funciones de accesibilidad

Revisa la solicitud que implementa el modo de alto contraste y el modo claro. Comprueba especialmente:

- los componentes de selección de modo;
- el uso de almacenamiento local;
- los cambios de CSS;
- los atributos de accesibilidad;
- el código JavaScript o TypeScript que cambia de modo.

## Ejercicio opcional: sigue delegando

En tu propio repositorio puedes asignar más incidencias a Copilot:

- Crear un formulario de interés de patrocinadores.
- Implementar paginación en la lista de juegos.
- Añadir validación de entrada y gestión de errores.

## Resumen

Has completado la modalidad del agente en la nube. En estas lecciones has inspeccionado instrucciones personalizadas, asignado incidencias, utilizado un agente personalizado, supervisado sesiones y revisado solicitudes de extracción.

## Revisa los próximos pasos

Puedes continuar con la [modalidad de VS Code][vscode] o la [modalidad CLI][cli]:

- 🖥️ [Modalidad VS Code][vscode] — explora el modo agente de Copilot Chat y MCP desde tu IDE.
- 💻 [Modalidad CLI][cli] — realiza cambios revisados desde el terminal con Plan, Autopilot y herramientas adicionales.

[previous-lesson]: ../4-managing-agents/
[vscode]: ../../vscode/
[cli]: ../../cli/
