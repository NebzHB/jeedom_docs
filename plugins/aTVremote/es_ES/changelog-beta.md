---
layout: default
lang: es_ES
title: Complemento aTVRemote - Registro de cambios (beta)
description: Registro de cambios de la versión beta del complemento aTVRemote
---
Si no se indica nada, probablemente se trate de una pequeña actualización ortográfica o para la compatibilidad con Jeedom V4.x

# Registro de cambios

## 22-12-2026 - beta
- Home Cinema de un Apple TV: ya no se pierde mientras el Apple TV recibe música por AirPlay desde un iPhone o un Mac. Antes, sus HomePod volvían a aparecer durante la reproducción (widgets, salidas de audio, volumen)

## 18-12-2026 - beta
- Anuncios de homepTalk: al finalizar un anuncio, solo se reanuda la música (o el vídeo) real que se estaba reproduciendo anteriormente. Un anuncio o un sonido que se estuviera reproduciendo justo antes (por ejemplo, enviado por otro Jeedom o una notificación de unos segundos) ya no hace que se reanude la música del HomePod
- Varios Jeedom en el mismo HomePod: un anuncio interrumpido por el sonido de otro Jeedom (o de un iPhone, un Mac…) se reproduce desde el principio en cuanto el HomePod queda libre, durante un máximo de 30 segundos. Lo que se estaba reproduciendo antes del anuncio se reanuda una vez que el otro ha terminado, sin interrumpirlo. Una emisora de radio interrumpida por un anuncio de otro Jeedom se reanuda a continuación
- Los sonidos reproducidos por el complemento (anuncios, emisoras de radio) llevan el nombre del Jeedom, por ejemplo, «Jeedom Casa de vacaciones»: este nombre aparece en el widget cuando es otro Jeedom el que reproduce el sonido.
- Los anuncios de homepTalk se suceden en un mismo HomePod: se reproducen directamente uno tras otro, y la emisora de radio o la música anterior no se reanudan hasta que haya terminado el último (ya no hay fragmentos de radio ni esperas entre dos anuncios).

## 16-12-2026 - beta
- Un dispositivo apagado, desconectado o que se reinicia (actualización de un HomePod o un Apple TV…) ya no se da por perdido si no se detecta de inmediato: el complemento se vuelve a conectar automáticamente en cuanto vuelve a la red. Antes había que reiniciar el demonio

## 13-12-2026 - beta
- Notificaciones de homepTalk enviadas una tras otra: la segunda ya no vuelve a reproducir al finalizar una canción que estaba en pausa
- Demonio: prioridad ligeramente menor en el equipo (nice 10 en lugar de 19), para mantener la capacidad de respuesta cuando Jeedom está en funcionamiento (comandos, avisos)
- Traducciones actualizadas (inglés, alemán, español, italiano, portugués)

## 08-12-2026 - beta
- Seguridad: el demonio ya solo acepta solicitudes de Jeedom, en el mismo equipo (127.0.0.1) y con la clave API del complemento. Antes, cualquier dispositivo de la red podía controlarlo (ejecutar un comando en tu Apple TV y HomePod, un aviso, un emparejamiento o detenerlo).
- Si se regenera la clave API del complemento en Jeedom, reinicia el demonio (aparecerá un mensaje al respecto en el registro).

## 06-12-2026 - beta
- Carátulas: la música transmitida mediante AirPlay desde la app Música de un iPhone, un iPad o un Mac muestra ahora su carátula (el HomePod no la muestra: Apple la obtiene en función de la canción), en lugar de la imagen predeterminada al cabo de unos veinte segundos

## 02-12-2026 - beta
Radios por Internet (HomePod):
- Configuración del complemento: nueva sección **Radios**, para crear **tu lista de emisoras** buscándolas en el directorio gratuito Radio Browser, por país (primero las francófonas, luego por idioma y, por último, todas las demás) y por nombre, y ordenarlas a tu gusto (arrastrar y soltar). Cada emisora se **comprueba sin reproducirla** al añadirla: se comprueba que el flujo responda, que el formato sea MP3, OGG o FLAC (no AAC) y que los datos lleguen correctamente. Las direcciones, los nombres y los logotipos se actualizan cada noche.
- Se ha sustituido la lista automática de las emisoras de radio más escuchadas por país de la versión beta anterior: la lista queda vacía tras la actualización y hay que configurarla en los ajustes
- Nuevo comando **Radio** (lista de opciones) para los escenarios; también admite el nombre de una emisora
- Widget del HomePod: botón **Radios** en la parte superior derecha de la carátula (el botón *i* pasa a la parte inferior izquierda), con la lista de emisoras y sus logotipos, una función de búsqueda, la emisora actual destacada y un botón para detenerla
- Mientras se escucha la radio, su logotipo se convierte en la imagen de portada del widget
- Una reproducción iniciada con `stream_file` (comando personalizado o radio) ya no se interrumpe al cabo de 10 segundos por «falta de respuesta del dispositivo»: sigue reproduciéndose hasta que se pulse el **botón de parada**, se seleccione otra emisora de radio o se reproduzca otro sonido en el dispositivo.
- Ya es posible cambiar de emisora mientras otra está sonando (antes: «error del dispositivo»)
- El nombre de la emisora de radio aparece en el dispositivo y en el widget, en lugar de «Streaming with pyatv»
- **Pausa** apaga la radio, igual que «Stop» (el HomePod no tiene botón de «Stop»)
- Mientras se escucha una emisora, **Siguiente** / **Anterior** permiten pasar a la emisora siguiente / anterior de la lista
- Búsqueda de emisoras: una emisora disponible en MP3 ya no muestra sus otras transmisiones en AAC; una emisora que solo está disponible en AAC aparece una vez, en gris
- El panel «Radios» de los widgets muestra correctamente «Mis radios» sin necesidad de recargar la página
- Búsqueda de emisoras en todas las emisoras del país, sin tener en cuenta mayúsculas, acentos, espacios ni guiones, también por estilo o región; el resto de la lista se carga al desplazarse (sin botón «Más emisoras»)
- Emisoras de radio solo en los HomePod: se han eliminado el comando **Radio** y el botón **Emisoras de radio** de los Apple TV (cuando se enviaba a un Apple TV que se conectaba a un HomePod, la radio se ponía en pausa).
- La radio solo se reproduce en el HomePod al que se envía (ni en el resto de un grupo multiroom, ni en el otro HomePod de un par estéreo): mientras se reproduce la radio, el panel **Salidas** se bloquea y no se aceptan los controles de salida.
- Si un HomePod rechaza la primera conexión de audio (par estéreo, modo de espera), se vuelve a intentar una vez
- Cuando se apaga la radio, vuelve a aparecer la portada anterior (el logotipo permanecía hasta la siguiente canción)
- Cambiar de emisora mientras se inicia otra ya no provoca el error «Problema de comunicación con el demonio».
- La animación de reproducción del widget permanece visible mientras suena la radio, incluso cuando el HomePod no muestra su estado
- El logotipo de la emisora de radio aparece en cuanto el HomePod empieza a reproducirla (antes: 5 segundos después)

Anuncios de homepTalk:
- Con el complemento **homepTalk**, los avisos del HomePod se transmiten a través de aTVremote sin necesidad de configurar nada: son más rápidos, y la música, la radio, el sonido del Apple TV o la película del Home Cinema se reanudan después con el mismo volumen
- Durante un anuncio: tipo de medio **Anuncio**, y el icono de homepTalk en la carátula
- Con Edge-TTS, la voz de homepTalk se reproduce a medida que se genera: el mensaje comienza en uno o dos segundos, incluso si se trata de un texto largo
- Sistema estéreo y cine en casa: el anuncio se refiere a un solo HomePod (el que lidera el sistema, o el que hace las veces de radio; un HomePod situado en la parte delantera del sistema de cine en casa)
- Anuncio en varios HomePods: un HomePod que tarda en ajustar el volumen ya no retrasa su anuncio con respecto a los demás

Multiroom:
- **Pares estéreo** de HomePod: el par aparece como una única salida; sus dos HomePod siguen marcados juntos en los paneles **Salidas** (antes: la casilla se desmarcaba), y al eliminar uno se elimina el par
- Un altavoz que aparece en la salida justo después de añadirlo (algo frecuente con un par) se añade una vez más
- Widget del HomePod: una **cadena** en la esquina inferior derecha indica que hay un HomePod en modo estéreo, y el otro HomePod aparece en una burbuja informativa
- Cualquier par creado o eliminado en la app «Hogar» se ve al instante, y los dos widgets de un par muestran la misma canción
- La **dirección IP** que aparece en el dispositivo se adapta a los cambios de la red, y el complemento se vuelve a conectar inmediatamente cuando un dispositivo cambia de dirección
- Nueva dependencia: **reinicia las dependencias** tras la actualización (el demonio no se inicia mientras estén incompletas)
- Un Apple TV o un HomePod compatible, detectado en la red pero aún no añadido, aparece **una vez** en el centro de mensajes («Se ha detectado un nuevo dispositivo… Inicia un escaneo en el complemento para añadirlo»). No se añade automáticamente.

Cine en casa:
- Los HomePods del **Home Cinema** de un Apple TV se detectan automáticamente y se supervisan en tiempo real cuando se producen cambios en la app «Hogar». Se ha eliminado la opción que había que marcar en el Apple TV.
- Los HomePod, como **salida de audio predeterminada** de un Apple TV sin sistema de cine en casa (Apple TV HD…), se tratan como si fueran un sistema de cine en casa (widgets ocultos, volumen del Apple TV, «Reproducción a través de»), en cuanto el Apple TV entra en modo de suspensión.

Correcciones en el sistema multiroom:
- Volumen de un par de altavoces estéreo supervisado en el panel «Salidas» y el volumen medio de un Apple TV conectado a ellos
- «Reproducción a través de» un HomePod como salida predeterminada de un Apple TV: solo cuando realmente reproduce su sonido
- Panel «Salidas de un HomePod en pareja»: el otro HomePod de la pareja sigue marcado; no se puede eliminar por separado
- Apple TV con una salida predeterminada: la línea «Salida predeterminada» y «Configurar salidas» ya no restablecen el sonido del televisor
- Los paneles de salidas y radios se actualizan tras una actualización del complemento, sin necesidad de recargar la página

Widgets de Apple TV:
- Título, luego artista, luego álbum, igual que en el widget del HomePod; ya no se muestra el género musical
- Tipo de contenido en francés: el comando **Type Media** ahora toma los valores «Música», «Vídeo» o «TV» (antes: «Music», «Video», «TV»); **adapta esto en tus escenarios** que comprueban este valor

Rapidez:
- Los comandos se envían más rápido: la comprobación de que el demonio está en marcha, que se realiza antes de cada comando, ahora es prácticamente instantánea

Fundas:
- La carátula también se muestra cuando aparece después de la canción (Spotify u otra aplicación enviada desde un teléfono mediante AirPlay)
- Spotify reproducido desde un móvil: se muestra la carátula de la canción (obtenida de Spotify cuando el dispositivo no la proporciona)
- Enlace **Abrir en Spotify** en los widgets para una canción de Spotify, en lugar del enlace de Apple Music
- El enlace **Abrir en Apple Music** abre la tienda del país seleccionado en la configuración del complemento; por defecto, Francia (antes: siempre la tienda estadounidense).
- Anuncios de Spotify: imagen predeterminada inmediata (antes: unos veinte segundos de espera)

Imágenes:
- Página de dispositivos: los HomePod de 2.ª generación (HomePod 2 y HomePod mini 2) aparecen con un «2» en la imagen (las mismas imágenes que en homepTalk), y los Apple TV muestran su modelo debajo del logotipo (3, HD, 4K, 4K (2.ª gen.), 4K (3.ª gen.), 4K (4.ª gen.)). Los HomePod 2 ya añadidos se reconocen al actualizar el complemento.
- Icono del complemento: un HomePod y un HomePod mini junto al Apple TV

Página de salud:
- Ordenar y buscar por columna
- Modelo compatible con la versión del sistema («HomePod mini 2 (26.1)», «Apple TV 4K (3.ª generación) (26.1)»)
- ID del equipo al pasar el cursor por encima de su nombre

Página de equipos:
- Botón **Comunidad** para abrir una solicitud de ayuda en el foro

## 29-11-2026 - beta
Nuevo demonio en Python, que a partir de ahora es el único demonio del complemento (reinicia las dependencias tras la actualización):
- Un único programa que mantiene la conexión con cada dispositivo: mucho menos consumo de memoria y del procesador. Mediciones realizadas en una instalación de 13 dispositivos:

| | Nuevo demonio | Antiguo demonio | Ganancia |
|---|---|---|---|
| Procesos | 1 | 29 | |
| Memoria | ≈ 103 MB | ≈ 1,9 a 2 GB | ≈ 19 veces menos |
| Procesador en lectura | 0,34 % | 2,40 % | ≈ 7 veces menos |
| Procesador en reposo | 0,36 % | 1,92 % | ≈ 5 veces menos |

- Dependencias más ligeras y de instalación más rápida; los archivos del antiguo demonio se eliminan al actualizar y sus procesos se detienen
- Configuración simplificada del complemento: ya no hay que elegir el demonio ni hay botón de reparación
- Apple TV 3: reproducción en curso reanudada por el demonio, sin necesidad de iniciar un nuevo programa cada vez
- Volumen, estado de espera y funciones disponibles recibidas en tiempo real: Jeedom ya no consulta los dispositivos cada minuto
- El demonio recupera la carátula en cuanto cambia la canción, una por dispositivo
- El volumen del HomePod se puede ajustar incluso cuando no está reproduciendo nada
- Errores reales en los comandos: notificación si una función no está disponible con la fuente actual (p. ej., reproducción aleatoria con Apple Music en el HomePod), error si el dispositivo no responde
- Detección de dispositivos por parte del demonio
- Emparejamiento de Apple TV desde Jeedom con una guía paso a paso (también en el móvil, con el teclado numérico activado por defecto); ya no hace falta usar SSH; un solo botón y un estado global «Emparejado / Por emparejar»; el Apple TV se activa y se muestra una vez emparejado
- Detección de dispositivos Apple TV demasiado recientes para pyatv, incluido el nuevo Apple TV 4K (4.ª generación) de 2026 (sistema operativo desconocido y sin comandos creados anteriormente)
- Notificación al hacer clic en un botón cuando el demonio está detenido
- Apple TV: se muestra un error cuando no se puede iniciar una aplicación (aplicación descargada o no instalada), en lugar de no hacer nada
- Las claves de emparejamiento se eliminan junto con el equipo
- En el Apple TV, las aplicaciones para emparejar se llaman «Jeedom AirPlay» y «Jeedom Companion» (en lugar de dos «Jeedom»).
- Apple TV: las claves de emparejamiento se cargan siempre al conectarse (antes, un Apple TV que aún no se había detectado o un Apple TV HD podían conectarse sin ellas, de ahí el mensaje «app_list no compatible» y el modo de espera desconocido), y la lista de aplicaciones se envía cada vez que se conecta
- **Debian 12 como mínimo**

Widgets de Apple TV, con las mismas mejoras que el widget del HomePod y mucho más:
- El título, el artista y el álbum se ajustan en CSS cuando son demasiado largos (también funciona en Safari)
- Animación de carga tras pulsar «Anterior» o «Siguiente» o cuando el dispositivo se está cargando, e indicación de cuándo se ha detenido el demonio
- La posición avanza en tiempo real durante la reproducción
- Las opciones «Aleatorio» y «Repetición» aparecen en gris cuando la fuente no las admite (2 novedades: «Aleatorio» y «Repetición» también disponibles en Apple TV 4 y posteriores)
- Textos traducidos, widget que se puede manejar con el teclado y con un lector de pantalla
- Widget con la altura de dos widgets de HomePod; el álbum se muestra debajo del título; indicador de progreso debajo de la carátula (posición y tiempo restante al pasar el cursor o al tocarlo, además de en la línea que se desplaza)
- Se ha eliminado el panel de información (no mostraba nada más que el widget): el botón «i» se convierte en el icono de Apple «Abrir en Apple Music», que aparece cuando la canción procede de Apple Music (nueva información: identificador de iTunes en los Apple TV 4 y posteriores)
- Panel de aplicaciones rediseñado: desciende desde la parte superior hasta situarse por encima de los botones Menú / Inicio (todos los botones permanecen visibles), es opaco, muestra la aplicación activa, una lista de inicio legible y un botón «Actualizar la lista».
- Iconos en SVG, nítidos en pantallas Retina

Las ventanas emergentes de los widgets del HomePod y el Apple TV son menos intrusivas: ya no aparecen ventanas emergentes en los botones más evidentes; las que quedan (modelo, reproducción aleatoria/repetición no disponibles, estado de reproducción, posición, Apple Music) son las discretas del navegador.
Multiroom:
- Novedades sobre **salidas de audio** (HomePod, Apple TV 4 y más) y **reproducción a través de** (HomePod): qué dispositivos emiten el sonido y de dónde proviene el sonido de un HomePod
- Widget del HomePod: «Reproducción a través de…» en el panel de información
- El Apple TV envía el sonido a los HomePod: los botones + y - y el regulador ajustan el volumen de estos HomePod (ni siquiera por separado, sino al mismo nivel); el volumen que se muestra es su media (antes, los botones + y - no hacían nada).
- Cine en casa (Apple TV 4K de 4.ª generación): nueva configuración **Cine en casa** en el Apple TV, para activar los HomePod; estos recogen el volumen y muestran «Reproducción a través de» cuando reproducen el sonido.
- Volumen al iniciar el demonio: se muestra por error un valor superior a 50 en un Apple TV, ni 0 en los HomePod de un sistema de cine en casa
- Panel **Salidas** en los widgets de Apple TV y HomePod: selecciona los HomePod que reproducirán el sonido (casilla de selección) y ajusta el volumen de cada uno; controles **Añadir una salida**, **Eliminar una salida**, **Definir las salidas** y **Volumen de una salida** para los escenarios
- Un HomePod que recibe el sonido de otro dispositivo configura la salida de dicho dispositivo desde su panel «Salidas»; el propio HomePod y el sistema de cine en casa permanecen siempre en la salida; los HomePods de un sistema de cine en casa están reservados para su Apple TV
- Configuración de Home Cinema: solo se guarda si se marcan los 4 HomePod (o ninguno); sus widgets quedan ocultos y la casilla «Visible» permanece bloqueada mientras formen parte de ella

Widgets:
- Indicador de progreso del HomePod: posición al pasar el cursor, actualizada en tiempo real
- Paneles de información (HomePod) y aplicaciones (Apple TV): ya no hay rebote al abrirlos; el panel de información solo se cierra con la cruz (texto seleccionable)
- El cursor solo se sitúa sobre los elementos en los que se puede hacer clic; ya no hay barra de desplazamiento en el panel de información de Firefox
- Los caracteres especiales (apóstrofo, etc.) se muestran correctamente en los títulos; el volumen del Apple TV aparece centrado entre + y -

- Documentación actualizada

## 27-11-2026 - beta
Se ha trabajado mucho en los widgets, sobre todo en el del HomePod:
- Móvil: el widget móvil vuelve a ser el mismo que el del Dashboard (ya no mostraba nada)
- Fondo difuminado limpio en iPhone/iPad: ya no hay bordes nítidos al cargar ni al cambiar de canción
- Safari ya no almacena en caché el estilo de los widgets tras una actualización
- Pantalla táctil: ya no se queda el botón «atascado» en gris tras pulsarlo; los botones «Anterior» y «Siguiente» permanecen en gris hasta que se cambia de canción
- Nuevo panel de información (botón «i»): portada difuminada de fondo, título / artista / álbum en una sola línea con desplazamiento si es demasiado largo (la opción de desplazamiento ahora también funciona en Safari)
- Junto a la carátula: animación de carga tras pulsar «Anterior» o «Siguiente» o cuando el dispositivo se está cargando (20 s como máximo), e indicación de cuándo se ha detenido el demonio
- Barra de progreso debajo de la carátula y en el panel de información (al pasar el cursor por encima: posición, duración, porcentaje y tiempo restante)
- Iconos en SVG, nítidos en pantallas Retina
- Textos del widget traducidos (inglés, alemán, español, italiano, portugués) y widget que se puede utilizar con el teclado y con un lector de pantalla
- Las opciones «Aleatorio» y «Repetición» aparecen en gris cuando la fuente no las admite (por ejemplo, Apple Music reproducido directamente en el HomePod), con dos nuevos datos: «Aleatorio disponible» / «Repetición disponible»
- Enlace «Abrir en Apple Music» en el panel de información cuando la canción procede de Apple Music (nueva información: ID de iTunes)
- Tema negro por defecto si el tema configurado ya no existe
- Limpieza: se han eliminado plantillas antiguas para móviles, imágenes y código en desuso
- Actualización de las traducciones y de la dependencia de Axios

## 11-11-2026
- Eliminación de las imágenes de las copias de seguridad, lo que supone un ahorro de espacio considerable

## 30-10-2026
- Ha habido muchas actualizaciones desde 2024, pero la de hoy permite compatibilidad con los nuevos HomePods Mini 2 que han salido hoy al mercado e incluso admite sus nuevos colores :)

## 05-11-2024
- Actualización de la biblioteca pyatv

## 06-10-2024
- Forzar la reinstalación del venv para solucionar el problema «chacha»
- Se ha eliminado una advertencia en PHP 8

## 12-09-2024
- Migración a NodeJS 20

## 10-09-2024 - beta
- Actualización para permitir las actualizaciones en Debian > 12.0

## 29-08-2024 - beta
- Jeedom 4.4 Obligatorio
- Debian 11: obligatorio

## 12-08-2024 - beta
- Traducciones y actualización de las traducciones al inglés, alemán, español, italiano y portugués

## 03-07-2024 - beta
- exclusión de venv para la copia de seguridad
- Se ha añadido en el Market que Debian Buster (10) ya no es compatible

## 05-04-2024 - beta
- Corrección para la versión 4.4 del widget

## 14-09-2023 - beta
- ATENCIÓN: ACTUALIZACIÓN DE NODEJS 18 prevista para el 30 de septiembre: no realices esta actualización antes de esa fecha si tienes otros complementos de NodeJS. Está previsto que todos los complementos se actualicen el 30 de septiembre, pero si actualizas antes, corres el riesgo de que dejen de funcionar hasta entonces.

## 02-06-2023 - beta
- Añadir la actualización de wheel antes de instalar el complemento
- Omisiones en los registros de cambios anteriores: nueva versión de la biblioteca para la gestión del volumen en tiempo real

## 03-02-2023 - beta
- Se ha añadido compatibilidad con el HomePod 2 :)

## 16-08-2022 - beta

- 321 actualizaciones, demasiadas para enumerarlas aquí; es una versión beta, así que ya sabes...

## 08-07-2022 - beta
- Actualización importante (sí, ya sé que ha pasado mucho tiempo) :)
- Solo compatible con Apple TV 4 y versiones posteriores (ya no tengo la versión 3, así que no puedo comprobarlo, ¡y tampoco es una prioridad!).
- Compatible únicamente con Jeedom 4.2 y versiones posteriores
- Compatible únicamente con Debian Buster y versiones posteriores (10+)
- ¡TIENES que eliminar tus Apple TV actuales y volver a configurarlos!
- Es NECESARIO reinstalar tus dependencias
- El modo de funcionamiento ha cambiado; hay que realizar dos emparejamientos (solo uno si es un Apple TV 3) del Apple TV a través de SSH (uno para AirPlay y otro para comandos avanzados, como el apagado completo y no una combinación de teclas, además de la posibilidad de iniciar determinadas aplicaciones más adelante) (el comando que hay que introducir se puede ver en el dispositivo; cópialo y pégalo en SSH; a continuación, aparecerá un código en tu Apple TV; introdúcelo en la línea de comandos y, después, copia la cadena larga que aparece tras «You may now use these credentials:» y pégala en el dispositivo; por último, guarda los cambios).
- **No hace falta que nos digáis si esto o aquello funciona o no. Ya sabemos todo lo que no funciona. Pero esta versión solo sirve para que podáis disponer de un mínimo «imprescindible»**
- En aTV4 y más: creación de los comandos «Abrir la app xxxxx», que permiten abrir las apps en cuestión en el Apple TV (¡es obligatorio emparejar el dispositivo complementario!)

## 01-06-2022 - beta
- utiliza Node.js 16

## 21 de mayo de 2020 - beta
¡¡Proyecto totalmente renovado!!
- ¡Nuevo widget! (Gracias a @Wators)
- Demonstración en tiempo casi real en aTV4+
- Panel (Gracias a @Wators)
- Un montón de pequeñas novedades por aquí y por allá, y estabilización del conjunto (gracias a @Wators)

Errores conocidos:
- La función «Repeat» presenta problemas; si está desactivada, la reproducción se detiene.
- Los estados de repetición no se corresponden con los estados reales (desfase).

## 19 de abril de 2020 - beta

- Revisita con @Wators


## 23 de agosto de 2018 - beta

- Inicialización

