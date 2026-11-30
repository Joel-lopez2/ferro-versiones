# Ferro

**Un navegador para Windows ligero, privado de serie y con las herramientas que de verdad usas
ya dentro, sin instalar extensiones.**

Ferro está escrito en Rust y usa para dibujar las webs el motor de Edge que ya trae Windows
(WebView2). Por eso abre en un segundo, el programa ocupa unos 2 MB y YouTube, Gmail, GitHub o
tu banco funcionan exactamente igual que en Chrome o Edge.

- [Por qué Ferro](#por-qué-ferro)
- [Instalar](#instalar)
- [Primeros pasos](#primeros-pasos)
- [Todo lo que incluye](#todo-lo-que-incluye)
- [Atajos de teclado](#atajos-de-teclado)
- [Privacidad y seguridad](#privacidad-y-seguridad)
- [Dónde guarda tus datos](#dónde-guarda-tus-datos)

---

## Por qué Ferro

| | Ferro | Un navegador habitual |
| --- | --- | --- |
| **Tamaño** | Programa de ~2 MB: el motor lo comparte con Windows | Cientos de MB con su propio motor |
| **Memoria** | Duerme las pestañas que no usas (con 3 pestañas: de 807 a 414 MB) | Las mantiene todas despiertas salvo ajustes avanzados |
| **Anuncios y rastreadores** | Bloqueados de serie, con EasyList y EasyPrivacy | Hace falta una extensión |
| **Avisos de cookies** | Los rechaza o los oculta solo; nunca acepta por ti | Los aceptas o rechazas tú cada vez |
| **Enlaces con rastreo** | Quita `utm_`, `fbclid`, `gclid`… antes de abrir | Se abren tal cual |
| **Cuenta y telemetría** | No hay cuenta ni datos de uso enviados a nadie | Cuenta del fabricante y telemetría |
| **Herramientas** | Notas, modo lectura con voz, traducir, capturas, vista dividida, recordatorios, volumen por pestaña… | Muchas requieren extensiones |
| **Todo en español** | Interfaz, ayudas y avisos | Depende |

En resumen: lo que necesitas para navegar a diario, rápido y sin que nadie te siga, en un
programa pequeño que se actualiza solo.

---

## Instalar

1. Descarga `ferro.exe` de la [última versión](https://github.com/Joel-lopez2/ferro-versiones/releases/latest).
2. Ponlo en una carpeta tuya (por ejemplo `%LOCALAPPDATA%\Programs\Ferro`) y ábrelo. No necesita
   instalación ni permisos de administrador. Si Windows avisa con SmartScreen, pulsa
   *Más información* → *Ejecutar de todas formas*.

Requisitos: Windows 10 u 11 con WebView2 (ya viene en Windows 11 y en Windows 10 actualizado).

**Actualizaciones**: Ferro mira una vez al día si hay versión nueva. Si la hay, aparece el botón
**Actualizar** arriba a la derecha: la descarga, comprueba que es exactamente la publicada
(huella SHA-256) y se reinicia con tus pestañas. Tras actualizar verás una página con las
novedades.

---

## Primeros pasos

- **Escribe en la barra de direcciones** una web o lo que quieras buscar. Mientras escribes,
  Ferro completa con las webs que más visitas y sugiere de tus marcadores e historial.
- **Atajos de búsqueda**: `yt gatos` busca en YouTube, `w Rust` en Wikipedia, `gh ferro` en
  GitHub. Se añaden o cambian en Personalizar.
- **El menú ⋮** (arriba a la derecha) tiene lo de siempre: pestaña nueva, ventana privada,
  historial, descargas, notas, imprimir, contraseñas y **Ajustes** (también con **Ctrl+,**).
- **Ctrl+K** abre la paleta de comandos: escribe lo que quieras hacer («captura», «notas»,
  «oscuro», «pestañas»…) y pulsa Intro. Es la forma más rápida de descubrir todo lo que hace Ferro.
- **F1** muestra todos los atajos y te deja cambiarlos.
- **Ajustes** (Ctrl+, o el menú ⋮): todo en un sitio. Tu nombre, buscador, fondo, aspecto,
  privacidad y comportamiento, y accesos a contraseñas, permisos, atajos, extensiones, perfiles,
  copia de seguridad y borrar datos.
- **El candado** de la barra de direcciones abre los ajustes de esa web: permisos, sonido,
  ventanas emergentes, JavaScript, modo oscuro y borrar sus datos.

---

## Todo lo que incluye

### Pestañas
- **Arrastra** para ordenarlas. **Clic central** cierra.
- **Clic derecho**: nueva a la derecha, vista dividida, grupos, recargar, duplicar, fijar,
  silenciar, **Recuérdamela**, cerrar las demás o las de la derecha, reabrir la última cerrada.
- **Fijadas**: van a la izquierda, solo con su icono, y vuelven al abrir Ferro.
- **Grupos**: con nombre y color; se pliegan con un clic.
- **Vista previa**: al pasar el ratón por una pestaña se ve una miniatura.
- **Buscar pestañas** (Ctrl+Mayús+A o el botón ⌄): entre las abiertas y las cerradas.
- **Todas las pestañas** (Ctrl+Mayús+G o el botón de cuadritos): miniaturas de todas,
  agrupadas, con botones para **cerrar las repetidas** o las que **llevan 3 días sin usarse**.
- **Pestaña ya abierta**: si escribes una web que ya tienes abierta, Ferro te lleva a ella.
- **Buscar en todas las pestañas** (Ctrl+Mayús+F): escribe una palabra y verás en qué pestañas aparece,
  con un trozo de texto; púlsalo para ir allí con la palabra ya buscada.
- **Avísame si cambia**: clic derecho → *Avísame si cambia* (cada 15 min, hora, 6 h o día). Ferro mira
  esa página y te avisa con una notificación si cambia (precios, entradas, convocatorias…). Las
  vigiladas, con qué cambió, están en Ctrl+Mayús+G. Funciona con páginas públicas (sin iniciar sesión).
- **Recordatorios**: clic derecho → *Recuérdamela* (dentro de 1 hora, esta tarde, mañana o en
  una semana). La pestaña se cierra y vuelve sola a esa hora con un aviso de Windows. Las
  pendientes se ven en Ctrl+Mayús+G.
- **Pestañas verticales**: en Personalizar, las pestañas pasan a una columna a la izquierda.
- **Vista dividida** (doble pantalla en columna): arrastra una pestaña hacia abajo y suéltala en la
  mitad izquierda o derecha de la página, o clic derecho → *Ver junto a la pestaña actual*. Arrastra
  la separación para repartir el ancho.
- **Volumen por pestaña**: pulsa el altavoz de la pestaña para silenciarla o bajarla a 75, 50,
  25 o 10 %. Se recuerda para esa web.
- **Varias ventanas** (Ctrl+N o el menú ⋮): todas con tu mismo perfil, sesiones, marcadores,
  historial y notas. **Arrastra una pestaña** sobre otra ventana de Ferro para llevarla allí, o
  fuera para abrirla en una nueva (también: clic derecho → *Mover a una ventana nueva*). Al cerrar una ventana
  sus pestañas quedan en las cerradas (Ctrl+Mayús+T); si Windows se apaga con varias abiertas,
  vuelven todas.
- **Espacios de trabajo**: el botón de cuadritos de la tira guarda tus pestañas con un nombre
  (Trabajo, Casa…) y cambia entre ellos.
- **Al volver a abrir Ferro** vuelven tus pestañas y grupos. Ctrl+Mayús+T recupera las cerradas,
  incluso tras reiniciar.

### Leer y entender
- **Modo lectura** (F9 o el libro de la barra): solo el texto y las imágenes, con letra
  ajustable y fondo claro u oscuro.
- **Leer en voz alta** (Ctrl+Mayús+U o *Escuchar* en el modo lectura): con las voces de Windows,
  resaltando el párrafo. Pausa, detener y velocidad.
- **Traducir y definir lo que seleccionas**: selecciona una palabra o frase, botón derecho →
  *Traducir al español* o *Definir*. Aparece una tarjeta sin salir de la página.
- **Traducir la página**: si está en otro idioma, aparece un botón en la barra de direcciones.
- **Lista de lectura** (Ctrl+Mayús+D o el marcapáginas de la barra): guarda artículos para luego;
  se abren directamente en modo lectura.
- **Buscar en la página** (Ctrl+F): con el número de coincidencias; F3 y Mayús+F3 saltan.

### Historial
- **Ctrl+H**: por días, con buscador. Filtra por *Hoy*, *Ayer* o *Últimos 7 días*, o solo una web
  (el globo de cada fila). En cada día: *Abrir sus páginas* o *Borrar el día*; en una web, *Borrar
  todo de esa web*.

### Apuntar y guardar
- **Notas** (Ctrl+Mayús+Y): apunta algo mientras navegas. La nota guarda la web y, si tenías
  texto seleccionado, lo cita. Búscalas, edítalas o cópialas desde Ctrl+K → *Mis notas*.
- **Marcadores** (Ctrl+D): con carpetas y subcarpetas, barra de marcadores (Ctrl+Mayús+B) y panel
  (Ctrl+Mayús+O). Importa de Chrome, Edge o Brave (con su historial) o desde un HTML; exporta a HTML.
- **Capturas**: la parte visible (Ctrl+Mayús+S), toda la página (Ctrl+K → *Captura de toda la
  página*) o **un trozo con el ratón** (Ctrl+Mayús+X, que además se copia). Van a Imágenes\Ferro.
- **Imprimir** (Ctrl+P) y **guardar como PDF** (Ctrl+Mayús+P, en Descargas).
- **Enviar al móvil**: el botón del código QR muestra uno con la dirección para abrirla en el teléfono.
- **Descargas** (Ctrl+J): con progreso, pausa, reanudar y cancelar; nunca sobrescribe un archivo.
- **Sincronizar con tus otros equipos** (Ajustes): elige una carpeta que ya se sincronice (OneDrive,
  Google Drive, Dropbox…) y tus marcadores, notas, lista de lectura y ajustes serán los mismos en
  todos tus PCs. Sin cuentas ni servidores; si cambias algo en los dos a la vez, las listas se juntan.
- **Copia de seguridad** (panel Importar o Ctrl+K): guarda en un archivo tus ajustes, atajos,
  marcadores, notas, ajustes por sitio, zoom y lista de lectura, y recupéralos en otro equipo.

### Vídeo y sonido
- **Imagen en imagen**: el botón de la barra saca el vídeo a una ventanita flotante. La
  **rueda del ratón sobre la ventanita** sube o baja su volumen.
- **Pantalla completa** de los vídeos de verdad: ocupa todo el monitor y oculta la barra.
- **Volumen por pestaña** y **silenciar** desde el altavoz de cada pestaña.

### Concentrarte
- **Modo concentración** (botón de la diana): durante 25 min, 50 min o 1 h bloquea las webs que
  distraen (YouTube, redes…; editables en Personalizar). Sigue aunque reinicies.
- **Modo oscuro para todas las webs**: oscurece también las que no tienen versión oscura
  (Personalizar → Aspecto de las webs; se quita en una web desde el candado).
- **Panel lateral**: una web siempre a mano a la derecha (WhatsApp, Spotify…). Arrastra su borde
  para ensancharlo.
- **Gestos del ratón**: con el botón derecho pulsado, ← atrás, → adelante, ↑ pestaña nueva,
  ↓ cerrar, ↓↑ recargar.

### Contraseñas
- Ferro ofrece guardarlas al iniciar sesión y las rellena la próxima vez. Las guarda el motor de
  Windows, cifradas con tu cuenta y solo en este equipo.
- **Ajustes → Contraseñas**: ves qué webs y usuarios tienes guardados. Para **ver o copiar** una,
  Windows te pide tu PIN, huella o cara (vale 5 minutos). Copia también el usuario con un clic.
- Se borran todas desde ahí mismo (pide una segunda pulsación).

### A tu gusto
- **Aspecto de las webs**: como Ferro (de serie; también tiñe los avisos del motor, como el de
  guardar contraseña), como Windows, claro u oscuro.
- **Aspecto de Ferro**: grafito, noche o claro, y color de acento (verdín, azul, ámbar, rosa,
  violeta).
- **Atajos**: todos se cambian con F1.
- **Zoom por web**: se recuerda para cada sitio; púlsalo en la barra para volver al 100 %.
- **Página de inicio** propia: reloj, saludo, buscador, **tu día** (el tiempo de tu ciudad, los
  recordatorios de hoy, tus notas y lo pendiente de leer), tus accesos, lo visto hace poco, el
  resumen de lo bloqueado esta semana y, si quieres, la **foto del día** de fondo.
- **Perfiles**: varios Ferro separados (trabajo, personal…), cada uno con sus datos y su color.
- **Ventana privada** (Ctrl+Mayús+N): no guarda historial ni datos al cerrarla.
- **Extensiones de Chrome** desempaquetadas (bloqueadores y similares), desde el panel.
- **Ahorro de batería**: con el portátil sin enchufe, Ferro duerme antes las pestañas de fondo y
  lo indica con *Ahorro* en la barra.

---

## Atajos de teclado

Todos se pueden cambiar con **F1** (Cambiar → pulsa la nueva combinación). Las de editar texto
(Ctrl+C, V, X, A, Z, Y) no se pueden usar.

**Pestañas y ventanas**

| Atajo | Acción |
| --- | --- |
| Ctrl+T | Nueva pestaña |
| Ctrl+W / Ctrl+Mayús+W / clic central | Cerrar la pestaña |
| Ctrl+Mayús+T | Reabrir la pestaña cerrada (también tras reiniciar) |
| Ctrl+Tab / Ctrl+Mayús+Tab | Pestaña siguiente / anterior |
| Ctrl+Mayús+A | Buscar pestañas (abiertas y cerradas) |
| Ctrl+Mayús+G | Ver todas las pestañas |
| Ctrl+N | Nueva ventana |
| Ctrl+Mayús+N | Ventana privada |
| Ctrl+Mayús+M | Cambiar de perfil |

**Navegar**

| Atajo | Acción |
| --- | --- |
| Ctrl+L / Alt+D | Ir a la barra de direcciones |
| Alt+← / Alt+→ | Atrás / adelante |
| F5 | Recargar |
| Ctrl+K | Paleta de comandos |
| Ctrl+F / F3 / Mayús+F3 | Buscar en la página / siguiente / anterior |
| Ctrl+Mayús+F | Buscar en todas las pestañas abiertas |
| Ctrl + «+» / Ctrl + «−» / Ctrl+0 | Más zoom / menos zoom / 100 % (también Ctrl+rueda) |

**Leer, guardar y apuntar**

| Atajo | Acción |
| --- | --- |
| Ctrl+D | Guardar o quitar de marcadores |
| Ctrl+Mayús+O | Marcadores |
| Ctrl+Mayús+B | Mostrar u ocultar la barra de marcadores |
| Ctrl+H | Historial |
| Ctrl+J | Descargas |
| Ctrl+Mayús+D | Guardar en la lista de lectura |
| F9 | Modo lectura |
| Ctrl+Mayús+U | Leer en voz alta |
| Ctrl+Mayús+Y | Nueva nota (con la web y el texto elegido) |

**Capturas, imprimir y datos**

| Atajo | Acción |
| --- | --- |
| Ctrl+Mayús+S | Captura de la parte visible |
| Ctrl+Mayús+X | Recortar una parte de la página (se guarda y se copia) |
| Ctrl+P / Ctrl+Mayús+P | Imprimir / guardar como PDF |
| Ctrl+Mayús+Supr | Borrar datos de navegación |
| F1 | Ver y cambiar los atajos |
| Ctrl+, | Ajustes de Ferro |

**Ratón**

| Gesto | Acción |
| --- | --- |
| Botón derecho + arrastrar ← / → | Atrás / adelante |
| Botón derecho + arrastrar ↑ / ↓ | Pestaña nueva / cerrar pestaña |
| Botón derecho + ↓↑ | Recargar |
| Rueda sobre la ventanita de vídeo | Volumen del vídeo |
| Doble clic en el hueco de la tira | Maximizar o restaurar la ventana |

---

## Privacidad y seguridad

- **Bloqueo de anuncios y rastreadores** de serie, con una lista propia y las listas públicas
  EasyList y EasyPrivacy (unas 100.000 reglas, renovadas cada 4 días). El escudo de la barra
  cuenta lo bloqueado y lo quita en una web si algo falla.
- **Avisos de cookies**: pulsa *Rechazar*; si no hay botón de rechazar, oculta el aviso.
  Nunca acepta.
- **Enlaces limpios**: quita los parámetros de rastreo antes de abrir una dirección.
- **Protección contra la huella digital**: las webs no pueden reconocer tu equipo por el lienzo (canvas),
  la tarjeta gráfica (WebGL), el audio o el número de núcleos: reciben datos genéricos o con un ruido
  mínimo, distinto en cada web y cada sesión. Se quita en una web desde el candado si algo falla.
- **Señal GPC**: pide a las webs que no vendan ni compartan tus datos.
- **Solo HTTPS**: abre las webs en su versión cifrada; si no la tienen, te avisa y decides tú.
- **Prevención de rastreo estricta** del motor y **SmartScreen** activo contra webs y descargas
  peligrosas.
- **Permisos por web** (cámara, micrófono, ubicación, notificaciones…): Preguntar, Permitir o
  Bloquear, desde el candado.
- **Borrar datos**: de la última hora, día, semana o todo (Ctrl+Mayús+Supr), o solo los de una web.
- **Ninguna web puede manejar Ferro**: los atajos los lee Ferro del teclado y no de la página, y la
  barra de direcciones muestra siempre la dirección real.
- **Sin cuenta y sin telemetría**. Ferro solo se conecta a internet por su cuenta para las listas de
  filtros, para buscar versiones nuevas y, si los activas, para el tiempo (Open-Meteo, solo las
  coordenadas de tu ciudad) y la foto del día (Bing); y cuando tú lo pides, para traducir o definir.
  La sincronización usa tu propia carpeta: Ferro no tiene servidores.
- **Tu resumen de privacidad** en la página de inicio: bloqueos de hoy y de la semana y quién más
  intenta seguirte.

---

## Dónde guarda tus datos

Todo queda en tu equipo, en `%LOCALAPPDATA%\Ferro\perfil` (los otros perfiles, en
`%LOCALAPPDATA%\Ferro\perfiles`). Algunos archivos: `marcadores.json`, `historial.json`,
`inicio.json` (ajustes y atajos), `sesion.json` (pestañas), `notas.json`, `lectura.json`,
`sitios.json` (ajustes por web), `zoom.json`, `recordatorios.json`. Las contraseñas y los
formularios los guarda el motor de Windows, cifrados con tu cuenta.

Para desinstalar basta con borrar `ferro.exe`; tus datos siguen en esa carpeta por si vuelves.

---

Este repositorio solo publica las versiones de Ferro (el ejecutable). Cada versión trae la huella
SHA-256 de `ferro.exe`, que Ferro comprueba antes de actualizarse.
