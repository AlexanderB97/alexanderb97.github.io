# Relevamiento y alcance

Portfolio de José Alexander Benítez. Sitio: https://alexanderb97.github.io
Fecha del relevamiento: 30/12/2026.

## 1. Objetivo

Conseguir trabajo como desarrollador full stack con foco en Laravel, en relación de dependencia, freelance o pasantía, de forma remota o en Formosa.

El sitio cumple su objetivo si una persona que selecciona entiende en menos de un minuto quién soy, qué construí y cómo contactarme.

## 2. Usuarios

| Usuario | Qué necesita |
|---|---|
| Reclutador | Ver rápido el rol, la experiencia y el CV |
| Líder técnico | Evidencia de cómo trabajo: código, pruebas, decisiones |
| Cliente freelance | Un ejemplo real en uso y una forma simple de contacto |

## 3. Alcance

**v1.0:** inicio, caso de estudio del portal, tecnologías, formación, contacto, CV en PDF, modo claro y oscuro. En español.

**v1.1:** versión en inglés.

**Fuera de alcance:** blog, formulario de contacto, panel de administración, dominio propio, proyectos de práctica (quedan accesibles desde el enlace a GitHub).

## 4. Reglas de contenido

- Los estudios se muestran con su estado exacto: cursada completa, 2026.
- Sin foto, teléfono ni dirección.
- Capturas solo de la demo, con datos de prueba.
- El portal se presenta como trabajo de un equipo de tres. Lo propio se dice en primera persona del singular; lo compartido, en plural.
- Toda cifra tiene que poder comprobarse.

## 5. Requisitos no funcionales

- Se ve bien desde 360 px de ancho.
- Contraste AA y navegación completa con teclado.
- Lighthouse en celular: 95 o más en rendimiento, accesibilidad, buenas prácticas y SEO.
- Sitio estático, sin cookies ni rastreadores.

## 6. Historias y tareas

El detalle y los criterios de cada una están en su issue. HU es historia de usuario y TT, tarea técnica.

| Issue | Título | Versión | Puntos |
|---|---|---|---|
| [#1](https://github.com/AlexanderB97/alexanderb97.github.io/issues/1) | TT01: Preparar el repositorio y el tablero de trabajo | v0.1 | 2 |
| [#2](https://github.com/AlexanderB97/alexanderb97.github.io/issues/2) | TT02: Crear la base del sitio con Astro y Tailwind | v0.1 | 2 |
| [#3](https://github.com/AlexanderB97/alexanderb97.github.io/issues/3) | TT03: Revisar automáticamente cada cambio antes de aceptarlo | v0.1 | 2 |
| [#4](https://github.com/AlexanderB97/alexanderb97.github.io/issues/4) | TT04: Publicar el sitio automáticamente en GitHub Pages | v0.1 | 2 |
| [#5](https://github.com/AlexanderB97/alexanderb97.github.io/issues/5) | HU01: Entender quién es y qué hace apenas se abre el sitio | v0.1 | 2 |
| [#6](https://github.com/AlexanderB97/alexanderb97.github.io/issues/6) | HU02: Llegar a cada sección desde un menú | v0.1 | 2 |
| [#7](https://github.com/AlexanderB97/alexanderb97.github.io/issues/7) | HU03: Conocer el proyecto principal con un resumen | v0.2 | 2 |
| [#8](https://github.com/AlexanderB97/alexanderb97.github.io/issues/8) | HU04: Leer en detalle cómo se resolvió el proyecto principal | v0.2 | 5 |
| [#9](https://github.com/AlexanderB97/alexanderb97.github.io/issues/9) | HU05: Ver cómo se organizó el trabajo en equipo | v0.2 | 2 |
| [#10](https://github.com/AlexanderB97/alexanderb97.github.io/issues/10) | HU06: Saber qué tecnologías maneja | v0.2 | 1 |
| [#11](https://github.com/AlexanderB97/alexanderb97.github.io/issues/11) | HU07: Conocer los estudios y su estado actual | v0.2 | 1 |
| [#12](https://github.com/AlexanderB97/alexanderb97.github.io/issues/12) | HU08: Contactarlo fácilmente | v0.2 | 1 |
| [#13](https://github.com/AlexanderB97/alexanderb97.github.io/issues/13) | HU09: Descargar el CV en PDF | v0.2 | 1 |
| [#14](https://github.com/AlexanderB97/alexanderb97.github.io/issues/14) | HU10: Elegir entre modo claro y modo oscuro | v1.0 | 3 |
| [#15](https://github.com/AlexanderB97/alexanderb97.github.io/issues/15) | HU11: Mostrar una buena vista previa al compartir el enlace | v1.0 | 2 |
| [#16](https://github.com/AlexanderB97/alexanderb97.github.io/issues/16) | HU12: Leer el sitio en inglés | v1.1 | 5 |
| [#17](https://github.com/AlexanderB97/alexanderb97.github.io/issues/17) | TT05: Comprobar automáticamente que el sitio funciona y es accesible | v1.0 | 3 |

## 7. Plan

Ritmo sugerido: 6 a 8 horas por semana, en sprints de una semana.

| Sprint | Versión | Contenido | Puntos |
|---|---|---|---|
| 1 | v0.1 | TT01 a TT04, HU01, HU02 | 12 |
| 2 | v0.2 | HU03 a HU09 | 13 |
| 3 | v1.0 | TT05, HU10, HU11, correcciones | 8 |
| 4 | v1.1 | HU12 | 5 |

El primer sprint publica el sitio, aunque tenga poco contenido. Así los problemas de publicación aparecen al principio.

## 8. Definición de terminado

- Cumple todos los criterios de aceptación.
- Entró por un PR vinculado a su issue, con las verificaciones en verde.
- Se revisó en celular y en computadora.
- Está publicada y se comprobó en el sitio real.
