---
layout: default
lang: es_ES
title: Complemento aTVRemote (beta)
description: Documentación de la versión beta del complemento aTVRemote
---

Este complemento te permite controlar desde Jeedom tus **Apple TV** y tus **HomePod**: lo que se está reproduciendo (título, artista, carátula, progreso), reproducción/pausa/anterior/siguiente, volumen, reproducción aleatoria, repetición, **emisoras de radio por Internet** en los HomePod y, en el caso del Apple TV, el mando a distancia, el modo de suspensión y el inicio de aplicaciones.

Se basa en la biblioteca [pyatv](https://pyatv.dev/) (protocolos AirPlay y Companion).

Dispositivos compatibles
========================

| Dispositivos | Modelos |
|---|---|
| Apple TV | Apple TV 3 (funciones limitadas), Apple TV HD, Apple TV 4K (de la 1.ª a la 4.ª generación, incluida la de 2026) |
| HomePod | HomePod (1.ª y 2.ª generación), HomePod mini, HomePod mini 2 (todos los colores) |

Los modelos demasiado recientes para pyatv (que solo proporciona el identificador de Apple, por ejemplo, `AppleTV18,1`) se reconocen de todos modos.

Requisitos previos
=========

- **Jeedom 4.4** como mínimo y **Debian 12** como mínimo.
- No compatible con: Debian 11 y versiones anteriores, Docker, Jeedom Mini+, Raspberry Pi 1 y 2, Raspberry Zero (armv6) y sistemas de 32 bits (i386).
- El dispositivo debe estar **en la misma red que Jeedom** (sin enrutamiento: se detecta mediante Bonjour / mDNS).
- Se recomienda utilizar una **dirección IP fija** para tus Apple TV y HomePod (reserva DHCP). Si cambia, el complemento la sigue automáticamente y se vuelve a conectar a la nueva dirección.
- Un dispositivo apagado o que se reinicia (por una actualización, etc.) se vuelve a conectar automáticamente en cuanto vuelve a la red, sin necesidad de reiniciar el demonio.
- Si se detecta en la red un dispositivo compatible (Apple TV 3 y posteriores, HomePod) que aún no se ha añadido, aparecerá una notificación en el centro de mensajes: añádelo mediante la búsqueda de dispositivos del complemento.
- En el Apple TV: **Ajustes > AirPlay y HomeKit > AirPlay: Sí**, y **Permitir acceso: «Cualquiera» o «Cualquiera en la misma red»**.

Lo que no es posible
-------------------------

- El botón «Micrófono» (Siri) del mando a distancia.
- En el Apple TV 3: el modo de suspensión, las pulsaciones prolongadas y cómo saber si está en modo de suspensión. La información de reproducción solo se vuelve a leer si la reproducción se ha iniciado desde Jeedom (de lo contrario, consultarla la sacaría del modo de suspensión). Consejo: activa su modo de suspensión automático.
- La aleatoriedad y la repetición solo se pueden utilizar si la fuente las admite (véase la sección «Aleatoriedad y repetición»).

Configuración del complemento
=======================

Tras la instalación, activa el complemento y, a continuación, ejecuta las **dependencias**. Jeedom las vuelve a ejecutar automáticamente si falta alguna; vuelve a ejecutarlas también tras una actualización cuando así lo indique el registro de cambios (una nueva versión de pyatv, por ejemplo).

Demonio
-----

El complemento utiliza un demonio de Python, que mantiene una conexión con cada dispositivo:
- el estado (reproducción, volumen, modo de espera, funciones disponibles) se recibe **en tiempo real**, sin que Jeedom tenga que consultar los dispositivos;
- la **carátula** se recupera en cuanto cambia la canción. Cuando el dispositivo no la proporciona, se busca en otro sitio: en Spotify para una canción de Spotify, en Apple para una canción de Apple Music enviada por AirPlay desde la app Música de un iPhone, un iPad o un Mac. Un archivo personal enviado por AirPlay mantiene la imagen por defecto;
- cada comando devuelve su **resultado real** (véase la sección «Notificaciones»);
- Pocos recursos: un único proceso, unos 72 MB por dispositivo y unos pocos MB más por cada dispositivo adicional (unos 100 MB para 13 dispositivos), y menos del 0,5 % de la CPU. Funciona con una prioridad ligeramente reducida: da prioridad a Jeedom, pero sigue respondiendo con rapidez incluso cuando el equipo está muy cargado.

Su registro es **aTVremote_daemon**. Al iniciarse, muestra la fecha de su archivo y la versión de pyatv, y a continuación «¡Conectado con éxito!» para cada dispositivo.

Personalización del widget
--------------------------

**Modo de desplazamiento de los campos «Título», «Artista» y «Álbum»**: *Alternado* (el texto va y viene) o *Desplazamiento* (el texto se desplaza en bucle) cuando es demasiado largo para el widget. También funciona en Safari (iPhone, iPad, Mac).

**País de la tienda de Apple Music**: país de la tienda que se abre al hacer clic en el enlace de Apple Music de los widgets (Francia por defecto).

Radios
------

Puedes crear tu lista de emisoras, disponibles en el comando **Radio** y en el panel **Emisoras** de los widgets del HomePod, seleccionándolas en el directorio libre [Radio Browser](https://www.radio-browser.info/):

- **Mis emisoras**: tus emisoras, en el orden en que aparecen. Cambia el orden arrastrando una emisora (tirador a la izquierda) o con las flechas, y elimina alguna con la cruz. La lista se **guarda al instante**, sin necesidad de pulsar el botón «Guardar».
- **Añadir emisoras de radio**: elige un país (se muestra primero el tuyo, luego los países francófonos, hispanohablantes, anglófonos, germanófonos, italófonos, lusófonos y todos los demás, o «Todos los países») y escribe el nombre de una emisora si es necesario. Se muestran todas las emisoras del país, empezando por las más escuchadas: el resto se carga al desplazarse por la lista. La búsqueda no distingue entre mayúsculas, acentos, espacios ni guiones («franceinter», «France-Inter» o «FRANCE INTER» dan como resultado «France Inter»); busca primero en el nombre y, a continuación, en el estilo y la región de la emisora («rock», «bruxelles»). Una emisora disponible en un formato compatible no muestra sus otras transmisiones en AAC. Una emisora en un formato que el complemento no lee (AAC…) aparece en gris.
- **+** añade la emisora tras **probarla sin reproducirla**: Jeedom lee unos segundos del flujo y comprueba que responde, que se trata efectivamente de **MP3, OGG o FLAC** (algunas emisoras que figuran como MP3 en el directorio emiten en realidad AAC) y que los datos llegan. La prueba dura entre 2 y 4 segundos. Si falla, se muestra el motivo (flujo en AAC, error, página web en lugar de un flujo, flujo bloqueado…) y el botón cambia a **Añadir de todos modos**.

Cada noche, el complemento vuelve a leer en el directorio la dirección, el nombre y el logotipo de tus emisoras de radio (una emisora que cambie de dirección seguirá funcionando). Una emisora que ya no figure en el directorio, o que se haya marcado como averiada, conserva su información.

Añadir dispositivos
=====================

Inicia una **detección** desde la página del complemento (Complementos > Multimedia > aTV Remote). Cada dispositivo detectado se añade **desactivado e invisible**: ábrelo, actívalo, hazlo visible, colócalo en una habitación y guarda los cambios. Un Apple TV se activa y se hace visible automáticamente una vez finalizado el emparejamiento (véase más abajo). Una nueva detección actualiza los datos de los dispositivos existentes (IP, modelo, versión del sistema operativo).

Los HomePod se denominan «… (AirPlay)».

Pestaña «Equipamiento»
-----------------

- **Nombre**, **Objeto principal**, **Activar**, **Visible**: igual que para cualquier dispositivo de Jeedom.
- **Dispositivo, versión, sistema operativo, versión del sistema operativo**: se detectan automáticamente.
- **IP**, **MAC**: dirección del dispositivo (solo lectura).
- **Color** (HomePod de 1.ª generación, HomePod mini y mini 2): color del HomePod en el widget. HomePod: negro, blanco; HomePod mini: negro, blanco, rojo, amarillo, azul; HomePod mini 2: negro, blanco, verde, rosa, azul.
- **Volumen + / Volumen -** (Apple TV): comandos de Jeedom que se deben utilizar para ajustar el volumen del televisor (a través de un dispositivo de infrarrojos, Harmony…), cuando el Apple TV no puede hacerlo por sí mismo.
- **Emparejamiento** (Apple TV): ver más abajo.

**HomePods vinculados a un Apple TV**: no hay que configurar nada en Jeedom, el complemento los reconoce automáticamente y sigue en tiempo real los cambios realizados en la app «Casa».

- **Home Cinema** (Apple TV 4K de 4.ª generación): los HomePod configurados en el modo Home Cinema del Apple TV.
- **Salida de audio predeterminada**: los HomePod (o el par estéreo) seleccionados como altavoces predeterminados de un Apple TV sin sistema de cine en casa. Se reconocen cuando el Apple TV entra en modo de suspensión (por lo tanto, una transmisión puntual mediante AirPlay desde el Apple TV no los vincula).

En ambos casos, sus widgets quedan ocultos (el del Apple TV los sustituye), adoptan el volumen del Apple TV y muestran «Reproducción a través de» cuando reproducen su sonido. Si se eliminan del Apple TV en la app «Hogar» o se elimina el Apple TV de Jeedom, recuperan la visibilidad que tenían antes.

En un HomePod del sistema de cine en casa, la casilla **Visible** está bloqueada:

![Case Visible bloqueado en un HomePod del sistema de cine en casa](../images/homepod-home-cinema-visible.png)

Emparejamiento de Apple TV
======================

Los Apple TV requieren un emparejamiento, que solo hay que realizar una vez, para autorizar a Jeedom:

- **AirPlay**: mando a distancia, reproducción, estado, carátula;
- **Companion** (Apple TV 4 y posteriores): abrir aplicaciones, encender/apagar, teclado.

Los HomePod no necesitan emparejarse.

La línea **Emparejamiento** del dispositivo indica el estado general: **Emparejado** solo si todos los protocolos solicitados por el Apple TV están emparejados; en caso contrario, **Por emparejar**, con el detalle correspondiente (por ejemplo, «AirPlay ✓ · Companion ✗»).

1. Enciende la tele y el Apple TV (que no estén en modo de espera) y quédate delante de la pantalla.
2. Haz clic en **Emparejar**: el asistente te explica los pasos y te muestra una lista de los protocolos que hay que emparejar.
3. Para cada protocolo, el Apple TV muestra un **código de 4 dígitos**: introdúcelo en Jeedom (en el móvil, se abre el teclado numérico y el código se valida al introducir el cuarto dígito).
4. Las claves se guardan y la conexión se restablece automáticamente, sin necesidad de reiniciar el demonio. Si el Apple TV seguía desactivado (justo después de su detección), se activa y se hace visible.

![Asistente de emparejamiento, paso AirPlay](../images/appairage-airplay.png)
![Asistente de emparejamiento, paso Companion](../images/appairage-companion.png)

Si no aparece el código: comprueba que el televisor detecta correctamente el Apple TV y que los ajustes de AirPlay del Apple TV son correctos (consulta la sección «Requisitos previos»). El código es válido durante unos 3 minutos; el botón **Nuevo código** te permite generar uno nuevo. Cuando todo esté emparejado, el botón pasará a ser **Volver a emparejar**.

**Desemparejar**: elimina el dispositivo en Jeedom (sus claves de emparejamiento se eliminan con él) y, a continuación, en el Apple TV, en **Ajustes > Mandos a distancia y dispositivos > App Remote y dispositivos**, selecciona «Jeedom AirPlay» y, a continuación, **Olvidar este dispositivo**, y haz lo mismo con «Jeedom Companion » («Jeedom» si el emparejamiento se realizó antes de esta versión).

El widget del HomePod
=================

![Widget del HomePod en reproducción](../images/homepod-widget.png)
![Panel de información del widget del HomePod, con «Reproducción a través de»](../images/homepod-info.png)

- **Portada** de la canción sobre un fondo difuminado. Se mantiene visible cuando se detiene la reproducción (la reproducción vuelve a iniciar esta canción).
- **Barra de progreso** debajo de la carátula; al pasar el cursor por encima: posición, duración, porcentaje y tiempo restante.
- **Indicador** junto a la carátula: ecualizador durante la reproducción, animación de carga tras pulsar «Anterior» o «Siguiente» o cuando el dispositivo se está cargando (20 s como máximo), e indicación cuando el demonio está detenido.
- **Anterior / Siguiente** permanecen desactivados hasta que cambie la canción.
- **Volumen**: control deslizante circular y botones + / -.
- **Panel de información** (botón *i*, en la parte inferior izquierda de la portada): carátula grande, título, artista y álbum (se desplaza si es demasiado largo), progreso, un enlace **Abrir en Apple Music** cuando la canción procede de Apple Music, o **Abrir en Spotify** cuando procede de Spotify (nada en el caso de una emisora de radio u otra fuente de AirPlay), y «Reproducción a través de…» cuando el HomePod recibe el sonido de un Apple TV u otro HomePod. Se cierra con la cruz o con la tecla Esc (los textos siguen estando seleccionables para copiarlos).
- **Panel de salidas** (botón situado en la parte superior izquierda de la funda): consulta «Salidas de audio (multiroom)» más abajo.
- **Panel de radios** (botón de radio situado en la parte superior derecha de la funda): véase «Radios por Internet» más abajo.
- Se puede utilizar **con el teclado y con un lector de pantalla**; textos traducidos al inglés, alemán, español, italiano y portugués.
- El mismo widget en el panel de control y en el móvil; en la pantalla táctil, los botones ya no permanecen «pulsados».

El widget de Apple TV
==================

![Widget de Apple TV en reproducción](../images/atv-widget.png)
![Panel de aplicaciones del Apple TV](../images/atv-apps.png)

- Con la altura de **dos widgets de HomePod** uno encima del otro, para alinearlos con ellos en el Dashboard.
- **Portada** de la canción sobre un fondo difuminado, con el **mando a distancia** encima (flechas al pasar el cursor por encima, selección en el centro). En la parte inferior derecha de la portada, el **icono de Apple** abre la canción en Apple Music (solo si se trata de una canción de Apple Music, no de una película o una serie), y el **icono de Spotify** la abre en Spotify si se trata de una canción de Spotify.
- Debajo de la portada: un **indicador de progreso** que avanza durante la reproducción (al pasar el cursor por encima o al tocarlo: posición, duración y tiempo restante), seguido del título, el artista y el álbum (se desplaza si es demasiado largo), y el tipo de archivo multimedia.
- **Indicador**: ecualizador durante la reproducción, animación de carga tras pulsar «Anterior» o «Siguiente» o cuando el dispositivo se está cargando (20 s como máximo), e indicación cuando el demonio está detenido.
- Botones de menú, inicio, reproducción, anterior/siguiente (desactivados hasta que se cambie de canción en la pantalla táctil), canal +/-, volumen +/-.
- Cuando el Apple TV envía el sonido a los **HomePod** (salida de audio predeterminada o AirPlay desde el Centro de control o la app Música), su volumen es el de esos HomePod: al subir o bajar el volumen de cada HomePod en la misma cantidad, el **regulador de volumen** los ajusta a todos al mismo nivel, y el volumen que se muestra es su media. En **Home Cinema** (Apple TV 4K de 4.ª generación, configurado en la app Casa), el volumen del Apple TV es el de sus HomePod; si se añade otro HomePod, el Home Cinema lo cuenta como un altavoz más en la media. Consulta también la configuración de **Home Cinema** del Apple TV.
- En la parte superior izquierda de la funda: botón del panel **Salidas**; consulta «Salidas de audio (multiroom)» más abajo.
- En la parte superior: encender/poner en modo de espera, la aplicación activa y el botón del panel **Apps**: aplicación activa, lista para iniciar una aplicación, botón **Actualizar la lista** (se requiere emparejamiento con Companion). El panel se desplaza hacia la parte superior del widget (todos los botones permanecen visibles) y se cierra tras iniciar una aplicación o pulsando Esc.
- Se puede utilizar **con el teclado** y con un lector de pantalla; textos traducidos.
- En el Apple TV 3: no hay modo de suspensión, canales, inicio de aplicaciones, enlace a Apple Music ni desactivación aleatoria ni repetición, pero sí un botón «Actualizar».

Radios por Internet
=========

Los HomePod pueden reproducir una emisora de radio por Internet, transmitida por el demonio a través de AirPlay Audio. Las emisoras de radio no están disponibles en el Apple TV: si se envía a un Apple TV que a su vez transmite a los HomePod, la emisora se pone en pausa (el sonido de AirPlay retransmitido por el Apple TV no sigue).

- **Panel de radios** del widget HomePod (botón de radio situado en la esquina superior derecha de la carátula): tus emisoras de radio, seleccionadas en la configuración del complemento, ordenadas según tus preferencias, con su logotipo y un campo de búsqueda cuando la lista es larga. Con un toque se inicia la emisora. La emisora que se está reproduciendo aparece destacada, con un botón para detenerla. El panel se cierra con la cruz o con la tecla Esc.
- Durante la reproducción, el **logotipo de la emisora** se convierte en la imagen de portada del widget, y su nombre aparece en el widget igual que en el HomePod. Cuando la emisora deja de reproducirse, vuelve a aparecer la imagen de portada anterior y el widget retoma lo que está reproduciendo el HomePod.
- La radio **solo se reproduce en el HomePod al que se envía**: ni en los demás HomePod de un grupo multiroom, ni en el otro HomePod de un par estéreo (los HomePod no retransmiten este sonido a los demás altavoces). Mientras se escucha la radio, el panel **Salidas** queda bloqueado y no se aceptan los controles de salida, para que no aparezcan altavoces que den la impresión de estar sonando sin emitir nada.
- Mientras se reproduce una de tus emisoras, **Siguiente** y **Anterior** permiten pasar a la siguiente o a la anterior de la lista (una vez pasada la última, se vuelve a la primera), tanto desde el widget como desde un escenario.
- La radio se reproduce **sin límite de tiempo**. Se detiene con **Pausa** o **el botón Stop**, el botón del panel de radios, otra emisora o cuando el dispositivo reproduce otra cosa (AirPlay desde el iPhone, Siri…). A continuación, **Reproducción** envía un simple comando de reproducción al dispositivo, que decide qué volver a reproducir.
- En un escenario: control de **radio**, seleccionando la emisora de la lista. También se le puede indicar el **nombre** de una emisora.
- Una dirección de streaming que no figure en la lista se abre con el **Comando personalizado**: `stream_file=https://icecast.radiofrance.fr/franceinter-midfi.mp3`. Si la dirección corresponde a una emisora de radio de la lista, también se muestra su logotipo.

Jeedom descarga los logotipos una sola vez y los muestra desde Jeedom (sin necesidad de acceder a sitios web de terceros cada vez que se muestran). Una radio sin logotipo muestra un icono de radio.

Anuncios con homepTalk
=======================

Con el complemento **homepTalk**, sus avisos en los HomePod (comando **Habla**, sonidos) pasan automáticamente por aTVremote cuando está instalado y su demonio está en funcionamiento. No hay que configurar nada.

- **Más rápidas**: el anuncio se publica entre 1 y 3 segundos después de la acción.
- Durante el anuncio, el widget muestra **Anuncio** como tipo de contenido, el texto del anuncio como título y el **icono de homepTalk** como portada.
- Tras el aviso, vuelve el volumen y **se reanuda lo que se estaba reproduciendo**: música, radio, sonido enviado desde un Apple TV, película del Home Cinema. Se vuelve a incorporar un HomePod que formaba parte de un grupo multiroom.
- **Pareja estéreo**: el anuncio sale del HomePod que lidera la pareja. **Home Cinema**: sale de un HomePod situado en la parte delantera, y su volumen se aplica a todo el Home Cinema mientras dura el anuncio; la película se pone en pausa y luego se reanuda.
- **Varios anuncios consecutivos** se reproducen uno tras otro, y lo que se estaba reproduciendo antes del primero se reanuda tras el último (la música que estaba en pausa permanece en pausa).
- **Varios Jeedom en los mismos HomePod**: un anuncio interrumpido por otro Jeedom (o por un iPhone, un Mac…) se reproduce de nuevo desde el principio en cuanto el HomePod queda libre, durante un máximo de 30 segundos. Cuando es otro Jeedom el que reproduce, su nombre aparece en el widget: ponga un nombre distinto a cada uno (**Ajustes → Sistema → Configuración**, «Nombre de su Jeedom»).
- **Pausa** o **Botón de parada** detienen el anuncio.
- Anuncio sobre el único HomePod que controla un grupo multiroom mientras se reproduce música de Apple Music: la música puede continuar con otra canción.

Aleatoriedad y repetición
=======================

Solo se pueden utilizar si la fuente las admite. Por ejemplo, Apple Music reproducido directamente en un HomePod no las admite: el HomePod responde «ok», pero no cambia nada. El complemento vuelve a leer las funciones disponibles después de cada cambio de canción o de aplicación, y **desactiva** los botones cuando no están disponibles (siguen siendo clicables: al hacer clic se vuelve a comprobar).

Notificaciones
=============

- Un comando no disponible para la fuente actual (botón desactivado) muestra una **notificación** en el panel de control, sin que aparezca ningún error en el registro; un error real (dispositivo que rechaza el comando, falta de respuesta, parámetro no válido) es un error del comando, visible también en el centro de mensajes y en el registro de escenarios.
- Si se envía un comando cuando el demonio está **detenido**, aparecerá el mensaje «demonio aTVremote detenido, comando no enviado».

Pestaña «Comandos»
================

No todos los controles aparecen de forma predeterminada: puedes renombrarlos, mostrar o ocultar, y reorganizarlos.

Información
-----

- **Estado**: estado visible: Reproducción en curso, En pausa, Detenido, Cargando, Avance/Retroceso rápido, Inactivo, Sin contenido multimedia.
- **Reproducción en curso**: binario, 1 si el dispositivo está reproduciendo.
- **Fuera de modo de suspensión** (Apple TV 4 y posteriores): binario, 1 si el Apple TV está encendido.
- **Título**, **Artista**, **Álbum**, **Género**, **Tipo de medio**: información sobre la reproducción actual, si está disponible. **Tipo de medio** puede ser «Música», «Vídeo», «TV» o «Anuncio».
- **Posición**: posición y duración, por ejemplo, `5 s/03:50 (2 %)`.
- **URL de la carátula**: ruta de acceso a la carátula.
- **Repetición** / **Repetición humana**, **Aleatorio** / **Aleatorio humano**: estado de los modos.
- **App Active**: identificador de la aplicación que se está ejecutando (por ejemplo, `com.apple.Music`).
- **Información sobre el volumen**: volumen de 0 a 100.
- **Hash** (oculto): identificador de la canción.
- Ocultas, utilizadas por el widget y que se pueden usar en escenarios:
  - **Reproducción aleatoria disponible**, **Repetición disponible** (HomePod, Apple TV 4 y posteriores): 1 si la fuente actual las admite;
  - **Identificador de iTunes** (HomePod, Apple TV 4 y posteriores): identificador de la canción en iTunes Store (`-` para otras fuentes);
  - **Salidas de audio** (HomePod, Apple TV 4 y otros): dispositivos que reproducen el sonido de este dispositivo, separados por comas, con su nombre en Jeedom (por ejemplo, `Salón TV, Salón (AirPlay), Salón (2) (AirPlay)`);
  - **Reproducción a través de** (HomePod): nombre del Apple TV o del HomePod que envía el sonido a este HomePod; si no hay ninguno, se deja en blanco;
  - **Salidas de audio (detalle)** (HomePod, Apple TV 4 y más): estado del panel «Salidas» en formato JSON (dispositivo controlado, salidas posibles, salidas actuales con su volumen).

Estos dos datos se crean al guardar el equipo (la actualización del complemento lo hace para todos). La vinculación entre una salida de audio y un equipo de Jeedom se realiza mediante el identificador de salida del dispositivo, que se registra al conectarlo: un dispositivo que aún no está conectado aparece con el nombre que le asigna el Apple TV.

Salidas de audio (multiroom)
-------------------------

El panel **Salidas** de los widgets de Apple TV (4 y posteriores) y HomePod selecciona los HomePod que reproducen el sonido del dispositivo, al igual que el selector de AirPlay del iPhone:

- una línea para el propio dispositivo (**Televisión (HDMI)** para un Apple TV, **Home Cinema** o **Salida por defecto** para un Apple TV con HomePods vinculados, o el nombre del HomePod), y luego una línea por cada HomePod reconocido por Jeedom;
- la casilla añade o elimina el altavoz de la salida; el control deslizante ajusta su volumen cuando forma parte de ella;
- un HomePod siempre permanece en su propia salida (su línea siempre está marcada, solo se ajusta su volumen); en el caso de un Apple TV, la última salida no se puede eliminar;
- el panel se adapta a los cambios realizados en otros dispositivos (iPhone, mando a distancia, escenario);
- **Par estéreo** de HomePod: funciona como un único altavoz; los dos HomePod se marcan o desmarcan juntos, y al añadir o eliminar uno, se añade o elimina la pareja. A menudo, un par rechaza la primera incorporación: el complemento lo vuelve a intentar una vez. El widget de un HomePod que forma parte de un par muestra un **canal** en la esquina inferior derecha, con el otro HomePod del par en una burbuja de información, y ambos widgets reproducen la misma canción. Un par creado o deshecho en la app «Hogar» se ve al instante;
- Un HomePod que recibe el sonido de otro dispositivo («Reproducción a través de…») no puede crear su propio grupo: su panel muestra y ajusta la salida de ese dispositivo (por ejemplo, «Apple TV de prueba · Televisor (HDMI)» en primer lugar), igual que en el iPhone. Lo mismo ocurre con sus controles de salida.

![Panel «Salidas» de un Apple TV: dos HomePod marcados con su volumen](../images/atv-sorties.png)
![Panel «Salidas» de un Apple TV con Home Cinema: la línea «Home Cinema» siempre marcada](../images/atv-sorties-home-cinema.png)

Los HomePod vinculados a un Apple TV (Home Cinema, salida de audio predeterminada) no se ofrecen por separado: forman la línea **Home Cinema** o **Salida predeterminada**, que siempre está marcada. Tampoco se pueden eliminar mediante los comandos de escenario. Están reservados para su Apple TV: el Home Cinema solo funciona como un único destino, por lo que sus HomePods no aparecen en los paneles de salidas ni en los comandos de otros dispositivos. Un HomePod aparece en las listas en cuanto el complemento se ha conectado a él por primera vez. Las mismas acciones están disponibles en los comandos para los escenarios (véase «Multiroom en los escenarios» más abajo).

Acciones
-------

- **Actualizar**: vuelve a leer el estado del dispositivo.
- **Botón de reproducción**, **Botón de pausa**, **Botón de parada**, **Botón de anterior**, **Botón de siguiente**.
- **Botón «Aleatorio» ON/OFF**, **Botón «Repetición de todo/pista/OFF»**.
- **Botón de volumen + / -**, **Control de volumen** (HomePod).
- Apple TV 4 y posteriores:
  - **Botón de encendido/apagado**: salir del modo de espera, entrar en modo de espera;
  - **Botón Arriba / Abajo / Izquierda / Derecha / Seleccionar**, **Botón Menú**, **Botón Inicio**: mando a distancia;
  - **Botón de cambio de canal arriba/abajo**;
  - **Actualización de «Lista de aplicaciones»** y **«Abrir aplicación»**: lista de aplicaciones instaladas y apertura de una de ellas (es necesario emparejar la aplicación Companion).
- **Radio** (HomePod, oculta): reproduce una emisora de radio de la lista; consulta «Radios web».
- Salidas de audio (HomePod, Apple TV 4 y más), ocultas, para los escenarios:
  - **Añadir una salida** / **Eliminar una salida**: selecciona el HomePod de la lista;
  - **Definir las salidas**: nombres de los dispositivos separados por comas (por ejemplo, `Salón TV, Cocina (Airplay)`), incluyendo el nombre del propio dispositivo si debe seguir reproduciendo;
  - **Volumen de una salida**: `equipo:volumen` (por ejemplo, `Cocina (Airplay):30`).
- **Comando personalizado** (oculto): envía uno o varios comandos Pyatv sin procesar, separados por `|` (por ejemplo, `features`, `set_volume=30|volume` o `stream_file=<dirección de una transmisión>` para una radio web).

Multiroom en los escenarios
----------------------------

Los controles de salida están ocultos en el widget, pero están disponibles en los escenarios, al igual que todos los controles ocultos. Se activan en el dispositivo que envía el sonido (el Apple TV o el HomePod que está reproduciendo); si se activan en un HomePod que recibe el sonido de otro dispositivo («Reproducción a través de…»), actúan sobre la salida de ese dispositivo, al igual que su panel «Salidas».

Un altavoz se identifica mediante el **nombre de su dispositivo** en Jeedom (sin el objeto: «Cocina (Airplay)», no «[Cocina][Cocina (Airplay)]», sin distinción entre mayúsculas y minúsculas) o mediante su identificador de dispositivo. El propio nombre del dispositivo designa su salida: el televisor (HDMI) en el caso de un Apple TV, o su sistema de cine en casa, si lo tiene.

Ejemplos, con un Apple TV «Salón TV» y unos HomePod «Cocina (AirPlay)», «Dormitorio (AirPlay)» y «Despacho (AirPlay)»:

- **Enviar también la música a la cocina**: acción `#[Salón][Salón TV][Añadir una salida]#`, selecciona `Cocina (Airplay)` en la lista.
- **Eliminarlo**: acción `#[Salón][Salón TV][Eliminar una salida]#`, selecciona `Cocina (Airplay)`.
- **Configurar todo el grupo de una sola vez**: acción `#[Salón][Salón TV][Definir salidas]#` con el mensaje `Salón TV, Cocina (AirPlay), Dormitorio (AirPlay)` (la tele y dos HomePod). Sin «Salón TV», la televisión deja de reproducir y solo reproducen los HomePod indicados: «Cocina (AirPlay), Dormitorio (AirPlay)». Los altavoces que no aparecen en la lista se retiran, salvo aquellos que siempre permanecen en la salida (el HomePod que está reproduciendo, el Home Cinema de un Apple TV).
- **Ajustar el volumen de un solo altavoz del grupo**: acción `#[Salón][Salón TV][Volumen de una salida]#` con el mensaje `Cocina (Airplay):25`. Por su parte, el **regulador de volumen** del Apple TV ajusta todos sus altavoces al mismo nivel, y **Volumen + / -** los sube o los baja a todos en la misma proporción.
- **Agrupar dos HomePods sin Apple TV**: la música sale del HomePod que está reproduciendo; acción `#[Escritorio][Escritorio (AirPlay)][Añadir salida]#`, selecciona `Dormitorio (AirPlay)`. El HomePod que está reproduciendo siempre permanece en su propia salida.

Para saber de dónde viene el sonido, en una situación determinada:

- `#[Salón][Salón TV][Salidas de audio]# coincide con «/Cocina/»`: la cocina forma parte de la salida del Apple TV;
- `#[Cocina][Cocina (AirPlay)][Reproducción a través de]# == «Salón TV»`: el HomePod de la cocina reproduce el sonido del Apple TV (queda en silencio cuando reproduce su propio sonido).

Estas dos notificaciones también actúan como desencadenantes: un escenario iniciado en **Salidas de audio** reacciona a los cambios realizados desde Jeedom, el iPhone o el mando a distancia.

En caso de problema, el comando se detiene y aparece un mensaje en el escenario: altavoz desconocido (nombre mal escrito o HomePod que nunca se ha conectado mediante el demonio), HomePod del sistema de cine en casa de un Apple TV (solo funciona con él) o salida que no se puede eliminar (el propio HomePod, el sistema de cine en casa).

Preguntas frecuentes
===

**El demonio no se inicia o no se recibe ninguna información.**
Reinicia los servicios, vuelve a iniciar el demonio en modo depuración y consulta el registro de **aTVremote_daemon**. La línea de inicio indica la fecha de su archivo y la versión de pyatv; a continuación, cada dispositivo debe mostrar el mensaje «¡Conectado correctamente!».

**Las opciones «Aleatorio» y «Repetir» no tienen ningún efecto.**
La fuente no los admite (por ejemplo, Apple Music reproducido directamente en el HomePod): los botones aparecen desactivados. Consulta la sección «Reproducción aleatoria y repetición».

**Mi Apple TV reciente aparece con un sistema operativo desconocido o sin controles.**
Vuelve a ejecutar una detección tras actualizar el complemento: ahora se reconocen los modelos demasiado recientes para pyatv.

**No aparece ninguna emisora de radio en la lista.**
Búscala por su nombre en **Añadir emisoras**, por su país (la búsqueda abarca todas las emisoras) o con «Todos los países». Si aparece en gris o si la prueba indica AAC, solo emite en ese formato, que el complemento no reproduce. Si conoces la dirección de un flujo MP3, ejecútalo con el **Comando personalizado** (`stream_file=…`).

**La radio se apaga sola.**
Ha aparecido otro sonido en el HomePod (AirPlay desde un iPhone, Siri, Apple Music o un Apple TV que tiene este HomePod como salida de audio y lo reproduce), o se ha interrumpido la transmisión de la radio: el registro **aTVremote_daemon** indica «Transmisión interrumpida» junto con el motivo.

**«Abrir aplicación» no hace nada o muestra un error.**
Para iniciar la aplicación es necesario emparejarla con Companion. Si la aplicación está **descargada** (ajuste de tvOS «Descargar aplicaciones que no se utilizan») o no está instalada, el Apple TV no permite abrirla: en ese caso, el mando muestra un error. Vuelve a instalar la aplicación desde el Apple TV y vuelve a intentarlo.
