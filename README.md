# Muévete

Webapp de ejercicio en casa. Un solo `index.html`, sin registro, sin anuncios, sin APIs externas y con funcionamiento sin conexión. Pensada para Chrome en Android.

## Qué hace

Dos modos, con un selector «Básico / Completo» arriba (abre en Básico y recuerda el último usado):

- **Básico:** una sesión fija de 6 ejercicios (sentarse y levantarse de la silla, flexión con las manos en la silla, remo con mancuerna, peso muerto rumano, press de hombros y plancha), 3 rondas, con calentamiento y estiramientos, sin saltos ni impacto (unos 32 min con 60 s de descanso). 3 series de 8-15 repeticiones con «Serie hecha» y descanso de 60, 75 o 90 s; la plancha por tiempo (20-40 s). Guarda fecha, repeticiones y kg, enseña lo de la última vez y avisa de subir cuando llegas a 15 en las 3 series (o a 40 s en la plancha). Historial y copia de datos (exportar/importar un archivo `.json`). No toca la rutina del modo Completo.
- **Completo:** todo lo anterior:

- **Mi rutina:** una rutina guardada en el móvil, con calentamiento, bloque principal y vuelta a la calma. Se rellena con «Autorrellenar» (a medida o con una plantilla de huecos), se edita (fijar, cambiar, más fácil o difícil, subir, bajar, quitar) y se evalúa en directo con nota sobre 10 y sugerencias.
- **Catálogo:** los 75 ejercicios con su animación y descripción, filtros por grupo, búsqueda, favoritos y descartados, y botones para añadirlos a la rutina.
- **Modo en ejecución:** temporizador con descanso, pausa, saltar y volver, pitidos, vibración y pantalla encendida.
- **Memoria mínima** (solo en el móvil): ajustes, ejercicios descartados y la última rutina hecha, para no repetirla.
- **Aviso médico** antes de la primera sesión y tope de intensidad para principiantes (intensidad Equilibrada y 30 min como máximo).

## Archivos

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | Toda la app (HTML, CSS y JavaScript) |
| `manifest.webmanifest` | Datos para instalarla en el móvil |
| `sw.js` | Service worker para el uso sin conexión |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Iconos |
| `robots.txt` | Pide a los buscadores que no indexen la app |
| `LICENSE` | Todos los derechos reservados |

## Publicarla en GitHub Pages

1. Crea un repositorio y sube todos los archivos a la raíz.
2. En **Settings → Pages**, elige la rama `main` y la carpeta `/ (root)`.
3. Abre la dirección que te da GitHub en Chrome para Android y usa **Instalar aplicación**.

Para probarla en local hace falta un servidor (por ejemplo `python3 -m http.server`), porque el service worker no funciona con `file://`. Sin él, la app funciona igual, pero sin instalación.

## Historial de versiones

- **1.7.1** — Aviso de copyright (© 2026 Toni, todos los derechos reservados) en la app, el README y un archivo `LICENSE`; la app pide a los buscadores que no la indexen (`noindex` y `robots.txt`).
- **1.7** — Pestaña «Ajustes» común a Básico y Completo: materiales (una sola fuente para los dos modos), «Mis mancuernas» (barra, discos y fijas: la app calcula los pesos que puedes montar) y «Mis datos» (exportar, importar y borrar). En Básico, los botones − y + de kg saltan entre tus pesos disponibles y el aviso de subir sugiere el siguiente peso real (al llegar al máximo propone otra forma de progresar). Aviso en Básico si faltan silla o mancuernas en Ajustes. Los materiales dejan de estar en el panel de «Mi rutina» (los límites siguen ahí) y la copia de datos sale del Historial.
- **1.6** — Básico: botón «Deshacer la última serie» (en el descanso), pistas tras cada serie con peso (menos de 8: baja; más de 15: sube) y aviso de «serie de prueba» la primera vez, valoración «Fácil / Bien / Muy duro» al terminar (ajusta el aviso de subir) y pestaña con progreso: gráfica por ejercicio y racha de semanas.
- **1.5** — Modo Básico (selector «Básico / Completo»): sesión fija de 6 ejercicios a 3 rondas por series y repeticiones, plancha por tiempo, registro de fecha/repeticiones/kg con lo de la última vez y aviso de subir, historial, y exportar/importar una copia de los datos (también en Ajustes de Completo). El modo Completo y tus datos guardados no cambian.
- **1.4** — Materiales nuevos: banco de ejercicios, barra con bandas que se pisan (tipo Corength/Decathlon, 15 kg) y stepper de pedales. 12 ejercicios nuevos (press, remo, puente de glúteos, subida y flexiones con banco; sentadilla, press, remo, curl y peso muerto rumano con la barra; stepper constante y por intervalos). Los ejercicios con silla ahora también valen con el banco. Ya son 75 ejercicios.
- **1.3** — «Plantilla» y «Objetivo» se unen en un solo selector «Tipo de sesión»: Mixto, Fuerza y Cardio (se rellenan enteras) o Cuerpo completo, Piernas y core, Tren superior y Cardio y core (dejan huecos por grupo). Ya no desaparece ningún ajuste.
- **1.2** — Pantalla principal más clara: los ajustes quedan plegados en una línea de resumen con «Cambiar» (se abren solos la primera vez). Catálogo con filtro «Para» (Principal, Calentamiento, Vuelta a la calma) y botones «Añadir» en cada bloque de la rutina que abren el catálogo ya filtrado.
- **1.1.1** — «Vaciar» y «Borrar todos mis datos» (y «Salir de la sesión») usan un aviso propio de la app, porque las ventanas de confirmación del navegador pueden estar bloqueadas.
- **1.1** — Rediseño: «Mi rutina» unifica generador y evaluador (una rutina guardada en el móvil, editable, con nota en vivo y botón «Autorrellenar»); plantillas con huecos (cuerpo completo, piernas y core, tren superior, cardio y core); nueva pestaña «Catálogo» con los 75 ejercicios (animación, descripción, filtros, búsqueda, favoritos y descartados); rondas ajustables.
- **1.0.3** — Elevación de talones: brazos corregidos (codos hacia atrás, manos en la cadera).
- **1.0.2** — Elevación de talones corregida (talón claramente levantado), «Material y límites» se mantiene abierto al cambiar ajustes y nueva opción de sesión con o sin sonido (sin sonido sigue vibrando).
- **1.0.1** — Ilustraciones rehechas con más fotogramas (posiciones y movimientos reales de cada ejercicio) y descripciones reescritas con la posición inicial, el movimiento y los errores a evitar.
- **1.0** — Primera versión: generador de rutinas, evaluador, modo en ejecución, ejercicios de fuerza y cardio en casa, memoria mínima, aviso médico e instalación sin conexión.

Al cambiar de versión, actualiza `CACHE` en `sw.js` y el número en `index.html` (`VERSION`).

## Licencia

© 2026 Toni. Todos los derechos reservados. Ver `LICENSE`. El código se puede ver, pero no copiar, modificar ni reutilizar sin permiso por escrito.
