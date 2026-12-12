# EduContext

**Aprendizaje con inteligencia artificial adaptado a tu mundo.**

EduContext es una plataforma educativa gratuita que reúne herramientas de IA, prompts listos para usar y recursos de aprendizaje pensados para cada profesión, oficio y contexto de vida. Está hecha para que cualquier persona, sin importar su punto de partida, pueda empezar a usar inteligencia artificial en su día a día.

Sitio en vivo: https://gomezcelena21.github.io/EduContext/

## Dos versiones de EduContext

EduContext existe en dos versiones distintas, aunque se parecen:

- **Esta versión (GitHub Pages):** el sitio estático que se publica desde este repositorio. Es la base del proyecto: perfiles, herramientas, prompts y recursos, sin asistente de IA.
- **Versión de Webflow:** una versión aparte, más completa, que incluye su propio asistente de IA integrado con Chatbase. Se mantiene por separado y no se edita desde este repositorio.

Este repositorio fue el punto de partida para construir la versión con asistente.

## Qué incluye

- **34 perfiles** organizados en 6 categorías: oficios, profesiones, emprendimiento, estudiantes, tecnología y vida y cultura.
- **Herramientas de IA** recomendadas para cada perfil, con una explicación clara de para qué sirve cada una.
- **Prompts listos para copiar** y usar en ChatGPT, Claude u otras IAs.
- **Recursos educativos** seleccionados por área.
- **Aplicaciones reales** y consejos prácticos.
- Una guía introductoria, **Empezar con IA**, para quienes nunca usaron inteligencia artificial.

## Tecnologías

HTML, CSS y JavaScript puro, sin frameworks ni dependencias. Los contenidos de los perfiles viven en `data/profiles.js`.

## Estructura

```
index.html        Estructura de las vistas (inicio, perfiles, panel)
css/styles.css    Estilos
js/app.js         Navegación, búsqueda, filtros y copiado de prompts
data/profiles.js  Datos de los perfiles, herramientas, prompts y recursos
```

## Ejecutarlo en local

No requiere instalación. Alcanza con abrir `index.html` en el navegador, o servir la carpeta con cualquier servidor estático:

```
python3 -m http.server 8000
```

## Participar

¿Falta tu profesión u oficio? ¿Conocés una herramienta que debería estar? Dejá tu sugerencia desde el formulario del sitio.

## Autora

Celena Belén Gómez · Estudiante de Ciencia de Datos e Inteligencia Artificial

- Portfolio: https://gomezcelena21.github.io
- LinkedIn: https://www.linkedin.com/in/celena-gomez/

## Licencia

Ver el archivo LICENSE.
