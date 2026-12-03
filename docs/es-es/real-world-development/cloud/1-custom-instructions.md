---
title: "Ejercicio 1 - Instrucciones personalizadas (Agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente en la nube de Copilot →][next-lesson]

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta, o Copilot necesita información de contexto, esa orientación debe estar disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa orientación para que Copilot entienda no solo **qué** quieres que haga, sino **cómo** quieres que lo haga.

En este ejercicio:

- explorarás cómo llegan a Copilot el contexto específico del proyecto, las directrices de código y los estándares de documentación mediante instrucciones personalizadas del repositorio y archivos de instrucciones específicos por ruta;
- añadirás un nuevo estándar global del repositorio a `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de las modalidades de VS Code y CLI, aquí no ejecutarás una comparación entre antes y después: el agente en la nube de Copilot trabaja de forma asincrónica en incidencias de GitHub, por lo que es más difícil demostrar el efecto en tiempo real. Verás la influencia del archivo de instrucciones más adelante, al revisar las solicitudes de extracción que genere el agente en la nube.

## Archivos de instrucciones

### Escenario

Como corresponde a un buen equipo de desarrollo, Tailspin Toys tiene directrices y requisitos para sus prácticas de desarrollo:

- La capa de datos debe contar siempre con pruebas unitarias.
- La interfaz debe tener un modo oscuro y una apariencia moderna.
- El código debe incluir documentación en forma de comentarios TSDoc.
- Cada archivo debe comenzar con un bloque de comentarios que describa su propósito.

Mediante los archivos de instrucciones, Copilot tendrá la información necesaria para realizar las tareas conforme a estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que entienda mejor tu estilo de código y tus requisitos. Puedes especificar convenciones de código, bibliotecas y tipos de comentarios preferidos. Las instrucciones pueden aplicarse a todo el repositorio o a tipos de archivo específicos.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en **cada** solicitud realizada sobre el repositorio;
- archivos `.github/instructions/*.instructions.md`, que proporcionan directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Cuando trabajes en el IDE, los archivos de instrucciones solo se utilizan para la generación de código en Copilot Chat, no para completados de código ni sugerencias de edición siguiente.

> Copilot Chat, Copilot CLI y el agente en la nube utilizan tanto el archivo del repositorio como los archivos `*.instructions.md` con frontmatter `applyTo` al generar código.

## Explora los archivos de instrucciones de este proyecto

Tómate un momento para leer los archivos de instrucciones incluidos con el repositorio: hay un `.github/copilot-instructions.md` principal y varios archivos `*.instructions.md` para distintas tareas.

1. Abre `.github/copilot-instructions.md`.
2. Revisa su descripción breve del proyecto y secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre la carpeta `.github/instructions`.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`, que determina los archivos a los que se aplican las instrucciones.
5. Abre `.github/instructions/drizzle.instructions.md` y revisa sus enlaces a otros archivos de instrucciones y archivos existentes del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de código del proyecto, pero todavía no exige documentación dentro del código.

## Añade un nuevo estándar al repositorio

El siguiente cambio consiste en añadir una regla global que exija TSDoc y un encabezado de comentarios a nivel de archivo. El agente en la nube recogerá esta regla al trabajar en las incidencias que le asignarás.

1. Desde el terminal del codespace, crea y cambia a una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abre `.github/copilot-instructions.md`.
3. Localiza la sección **Code formatting requirements** y añade justo debajo de las reglas existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

## Confirma, envía y fusiona la actualización

1. Prepara y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de extracción de `custom-instructions-cloud` hacia `main` en github.com y fusiónala.

> [!TIP]
> También puedes confirmar directamente en `main` si prefieres omitir la rama para este taller.

## Resumen y próximos pasos

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones y has añadido un nuevo estándar global a `.github/copilot-instructions.md`.

Siguiente: [asigna tu primera incidencia al agente en la nube de Copilot][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Awesome Copilot — colección de archivos de instrucciones, agentes personalizados y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
