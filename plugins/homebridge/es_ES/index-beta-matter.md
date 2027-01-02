---
layout: default
lang: es_ES
title: Complemento Homebridge
description: Documentación del complemento Homebridge
---

>**Si quiere integrar en Jeedom dispositivos HomeKit de la red, este no es el complemento adecuado: en ese caso, use [#plugin-hkControl](https://nebzhb.github.io/jeedom_docs/plugins/hkControl/fr_FR/){:target="_blank" rel="noopener"}.**

Presentación de Homebridge
=======================

*El complemento Homebridge* es un demonio que permite interactuar con un sistema domótico mediante el asistente de voz Siri en iOS. HomeKit se introdujo con iOS 8, pero es realmente operativo desde iOS 10 gracias a la app Casa.

![homekit-logo](../images/homekit-logo.jpg)

El complemento Homebridge de Jeedom permite, por tanto, exponer dispositivos Jeedom que se verán como accesorios compatibles con el protocolo *HomeKit*.

También puede exponerlos en *Matter*, el estándar común de Apple, Google, Amazon y Samsung: sus dispositivos Jeedom se controlan entonces también desde **Google Home**, **Amazon Alexa**, **Samsung SmartThings** o cualquier otra app compatible. Véase [Añadir Jeedom a Matter](#añadir-jeedom-a-matter).

>Homebridge no cuenta con soporte oficial de Apple. Apple puede bloquear este protocolo en cualquier momento.

¿Qué se puede hacer con Homebridge?
---------------------------------

![schemaHomebrdige](https://market.jeedom.com/filestore/market/plugin/images/homebridge_screenshot1.png)

Homebridge se puede usar con una app compatible con HomeKit (Casa o Eve) o con el asistente de voz Siri.

Desde iOS 10, la app Casa (incluida de serie en iOS) permite controlar dispositivos compatibles con HomeKit. También existe la app Eve, que muestra muchos más tipos genéricos y gráficos para algunos de ellos (si la opción está marcada en la configuración del complemento)

![cuisine-homekit](../images/cuisine-01.png) ![cuisine-homekit](../images/salon-01.png) ![cuisine-homekit](../images/salle-de-bain-01.png)

Los dispositivos se pueden clasificar por habitación. También se pueden poner accesorios como favoritos en la página de inicio. Una página específica muestra el estado de todos los accesorios.

![piece-homekit](../images/piece-homekit.jpg) ![piece-homekit](../images/accueil-01.png) ![etat](../images/etat.png)

Se admiten muchos accesorios.

![garage-homekit](../images/acchb.png)

Siri también puede interactuar: responde a preguntas y ejecuta acciones.  

![siri-01](../images/siri-01.jpg) ![siri-02](../images/siri-02.jpg)

El complemento admite los escenarios. Se pueden ejecutar directamente desde la app Casa de Apple.

HomeKit tiene la ventaja de poder usarse fuera de casa. Única condición: hay que disponer de una central de accesorios.
El Apple TV y el HomePod pueden servir de central (el iPad ya no, desde la nueva arquitectura HomeKit de 16.2). Para ello deben estar conectados a la misma cuenta de iCloud.
>Para un funcionamiento óptimo, se recomienda usar un Apple TV o un HomePod como central. Al estar conectados a la corriente, son mucho más fiables.

>HomeKit es el nombre oficial del protocolo desarrollado por Apple. Homebridge es su equivalente de código abierto, desarrollado por nfarina, que amplió el proyecto HAP-NodeJS, el motor de Homebridge.

Instalación y activación del complemento Homebridge
==============================================

El complemento Homebridge debe instalarse desde el Market de Jeedom.

![pluginHB](../images/pluginHB.png) ![pluginHB](../images/pluginHB2.png)

Una vez instalado el complemento, basta con activarlo haciendo clic en "Activar".

![activationHB](../images/activationHB.png)

Instalación de las dependencias
----------------------------

Jeedom instala las dependencias automáticamente en un plazo de 5 minutos. También se reinstalan al actualizar el complemento si es necesario.

![installationDep](../images/installationDep.png)

*El tiempo de instalación de las dependencias puede variar según el hardware utilizado.*

Una vez instaladas las dependencias, el demonio se inicia (en un plazo de 5 minutos). Si el estado no es "OK", haga clic en "(Re)Iniciar".

>**Jeedom en un contenedor Docker**: el contenedor debe estar en red *host*; de lo contrario, la app Casa no encuentra el puente (para Matter, también sirve una red *macvlan* con IPv6 activado). Si el contenedor no ejecuta systemd, el complemento inicia y vigila Homebridge por sí mismo (así como D-Bus y avahi): no hay nada que configurar.

![demon-homebridge](../images/demon-homebridge.png)

Actualización manual de las dependencias
------------------------------------

Para actualizar manualmente las dependencias, haga clic en "Reiniciar".

![dependances-homebridge](../images/dependances-homebridge.png)

Archivos LOG
------------

Los archivos de registro permiten analizar paso a paso la actividad interna del proceso y sus interacciones con su entorno.

Estos archivos pueden ser necesarios si el complemento no funciona bien.

![log](../images/log.png)

* Homebridge: guarda todas las comunicaciones con el demonio Homebridge.

* Homebridge_daemon: guarda las acciones de Homebridge (por ejemplo, si un accesorio se envía a Homebridge pero no aparece en la app Casa, hay que mirar aquí).

* Homebridge_dep: guarda todos los pasos de la instalación de las dependencias (si el demonio se niega a iniciarse, por ejemplo, un vistazo puede ayudar).

* Homebridge_start: contiene el registro de la creación de los dispositivos en HomeKit; puede indicarle por qué un dispositivo no aparece, o aparece mal, en HomeKit

* Homebridge_historique: guarda, de un inicio del demonio a otro, la fecha de lo que ha cambiado y puede afectar a Homebridge. Ayuda a entender por qué un accesorio ha salido de su habitación o ya no funciona como antes. También se muestra en DebugInfo, lo más reciente primero.
  * Accesorios añadidos, retirados o recreados en Casa, con el motivo (desmarcado, desactivado, nombre cambiado…).
  * Tipos genéricos, ajustes de los comandos (inversión, mínimo, máximo…) y ajustes de la ventana de la habitación (garaje, calidad del aire, botones, modos…).
  * Configuración del complemento (sin los códigos ni las contraseñas) y versiones instaladas.
  * Es solo informativo: las habitaciones y las automatizaciones las guarda Apple, el complemento no puede restaurarlas. Los valores de los comandos no están aquí, están en el historial de Jeedom.

* DebugInfo: no es realmente un registro, sino información de depuración que puede ayudar a diagnosticar su problema. Para obtenerla, ponga los registros del demonio en "Debug" o "Info" y actualice la ventana (F5). Junto a "Configuración", en el complemento Homebridge, aparece el icono DebugInfo. Basta con hacer clic en él.
  * Arriba, un resumen recoge el estado del banner de la página de configuración (problemas, versiones, número de accesorios).
  * Cada categoría se despliega con un clic y tiene su propio botón de copia; las más lentas (Avahi, caché Homebridge…) se rellenan unos segundos después de abrir.
  * El campo *Filtrar dispositivos* (nombre o ID) solo conserva el dispositivo en cuestión, sus comandos, su habitación y su accesorio en la caché Homebridge.
  * La *Cache Homebridge* está resumida (una línea por accesorio); filtre para ver un accesorio entero, o use *Descargar* para obtener el archivo completo.
  * *Copiar para el foro* prepara un mensaje listo para pegar en el foro, con una categoría por bloque desplegable; con un filtro, solo se copian los datos del dispositivo filtrado.
  * Las contraseñas, los tokens, las claves y el PIN están ocultos, y los códigos de emparejamiento (última sección) nunca se copian para el foro.

![ExempleDebugInfo](../images/debugInfo.png)

Configuración del complemento Homebridge
=================================

Creación del puente Homebridge
--------------------------

Para crear el puente Homebridge, vaya a la sección "Gestión" y haga clic en "Configuración".

![gestion](../images/gestion.png)

La página de configuración está organizada en secciones: el banner de estado arriba y después **Emparejamiento**, **Opciones**, **Herramientas** y **Solución de problemas** (plegada; haga clic en su título para abrirla).

![page-configuration](../images/hb2-matter-page-configuration.png)

### Banner de estado

En la parte superior de la página, el banner indica si Homebridge puede funcionar. Su color sigue el problema más grave:

* verde, *Todo está en orden*;
* naranja, *Por comprobar*;
* rojo, *Problema* (o *Problemas* si hay varios).

Todos los problemas encontrados se enumeran debajo, del más grave al menos grave, con un icono rojo o naranja. Cuando es posible, un botón permite corregirlos directamente (*Reiniciar el demonio*, *Reiniciar avahi*). Si el demonio está parado, inícielo con el botón del recuadro **Demonio** de Jeedom, justo encima. El banner comprueba, entre otras cosas:

* la dirección interna de Jeedom (no válida o en https) y que Jeedom responde a Homebridge (IP de la lista blanca);
* que el demonio está en marcha, que no se reinicia en bucle y que Homebridge no se cuelga;
* que homebridge-jeedom responde, y en cuánto tiempo;
* el **número de accesorios** del puente: HomeKit acepta 149 como máximo; por encima, el puente se rechaza;
* los **cambios aún no aplicados** (opciones, plataformas, dispositivos, tipos genéricos, habitaciones, dispositivos enviados o no a Homebridge…): reinicie el demonio para aplicarlos;
* que avahi y D-Bus están en marcha: sin ellos, el puente no se anuncia en la red y la app Casa no lo encuentra;
* los errores de la última hora en los registros homebridge y homebridge_daemon, y el posible fallo de la última instalación de las dependencias (registro homebridge_dep);
* que Config-UI-X responde;
* para **Matter**: IPv6 activo en la interfaz de red de Jeedom, red del contenedor Docker, centrales (HomePod, Apple TV) accesibles por IPv6, hora del sistema sincronizada y puente Matter iniciado (véase [La red](#la-red));
* las nuevas dependencias disponibles, GMP, la memoria;
* a título informativo: la depuración integrada de Homebridge, el terminal de Config-UI-X o el registro del complemento en debug que se hayan dejado activos.

Bajo los mensajes, unas etiquetas resumen el estado (pase el ratón por encima para ver el detalle):

* la dirección por la que Homebridge llega a Jeedom (127.0.0.1, en la misma máquina), el tiempo de respuesta de homebridge-jeedom y el número de accesorios del puente con un indicador (verde, naranja al acercarse a 149, rojo por encima);
* las versiones de Homebridge, Config-UI-X, Node.js (el integrado en Homebridge) y homebridge-jeedom, esta última en naranja cuando hay una nueva versión disponible.

La información simple (registro en debug, terminal Config-UI-X activo…) aparece en etiquetas azules a la derecha del título.

El banner y el estado de emparejamiento se actualizan solos cada 5 segundos (los controles más pesados, cada minuto): tras una corrección o un emparejamiento desde el iPhone, no hace falta refrescar la página.

Estos controles también figuran en la página **Salud** de Jeedom (líneas *Acceso interno a Jeedom*, *Accesorios en el puente HomeKit* y *Control de Homebridge*, sin la información simple) y en la información de depuración (página de información del complemento y mensaje preparado por el botón *Comunidad*).

### Emparejamiento

Para crear el puente, basta con darle un nombre y un código "PIN". El puente Matter se crea al mismo tiempo, con sus propios códigos.

![homekit-non-appaire](../images/hb2-homekit-non-appaire.png)

* *Nombre Homebridge*: permite dar nombre al puente Homebridge (HomeKit y Matter). Debe ser único en la red.


>Cambiar el nombre Homebridge puede obligar a quitar y volver a añadir el puente en la app Casa (habitaciones, escenas y automatizaciones por rehacer), y lo mismo en sus aplicaciones Matter: si el puente ya está emparejado, una confirmación lo recuerda al modificar el nombre.

* El bloque **HomeKit** muestra el *PIN Homebridge* y el *Código QR* del puente: cualquiera de los dos se escanea con el iPhone desde la app Casa (+ > Añadir accesorio).

* *PIN Homebridge*: permite personalizar el código PIN de Homebridge (formato XXX-XX-XXX). No es necesario modificarlo, no añade ninguna seguridad.

* Junto al título HomeKit, una etiqueta indica si el puente ya está añadido en la app Casa: verde *Emparejado* o gris *Aún no está emparejado*. Una vez emparejado, aparece un recordatorio bajo el PIN y el código QR: las cámaras, plataformas y accesorios adicionales se añaden con el PIN, no con el código QR.

![homekit-appaire](../images/hb2-homekit-appaire.png)

* El bloque **Matter**, al lado, muestra el *Código de emparejamiento manual* y el *Código QR* del puente Matter, que se usan en Google Home, Amazon Alexa, Samsung SmartThings… Estos códigos los crea Homebridge y no se pueden modificar. La etiqueta indica si el puente ya está emparejado y con cuántos controladores, y unos distintivos bajo los códigos muestran cuáles. Véase [Añadir Jeedom a Matter](#añadir-jeedom-a-matter).

![matter-appaire](../images/hb2-matter-appaire.png)


>Para HomeKit, Apple no acepta los siguientes PIN: 000-00-000, 111-11-111 -> 999-99-999, 123-45-678, 876-54-321. Si lo cambia, habrá que reconfigurar las apps HomeKit.

### Opciones

* *Interfaz(es) Homebridge*: se muestra si Jeedom tiene varias interfaces de red (o si ya se marcó alguna), una por línea con su dirección IP: interfaz o interfaces en las que escucha Homebridge. Si no selecciona ninguna, Homebridge decide por usted. Si selecciona varias, cuidado con los bucles. Una interfaz marcada que ya no existe se muestra en rojo (*ausente*) para poder desmarcarla.

* *Enviar los nuevos dispositivos Jeedom a Homebridge por defecto*: si desmarca esta casilla, cualquier dispositivo nuevo añadido a Jeedom no se añadirá a Homebridge en el próximo reinicio del demonio. Habrá que marcar manualmente la casilla delante del nombre del dispositivo (véase el capítulo siguiente). Marcada por defecto para mantener el comportamiento anterior.

* *Activar los gráficos en Eve*: permite recoger los datos para usarlos en Eve como gráficos. (Sin soporte) Funciona para: temperatura, humedad, presión, luminosidad, calidad del aire, movimiento, puerta/ventana, luz, interruptor, escenario, potencia y termostato. Un equipo con varios sensores muestra todos sus gráficos. Los gráficos se desarrollaron mediante ingeniería inversa de los componentes de Elgato Eve y puede haber incoherencias. Los datos de los gráficos son los recogidos mientras el demonio Homebridge está en marcha, por lo que puede faltar información. Los gráficos son meramente informativos.

* *Activar la depuración integrada de Homebridge y sus complementos*: muy detallado, solo debe activarse para un diagnóstico. Activa el modo de depuración completo de Homebridge y de los demás complementos (modo DEBUG=* de Homebridge, es necesario reiniciar el demonio). Está separado del nivel de registro del complemento para que el registro siga siendo legible, incluso en debug.

* *Mostrar los registros internos de Matter*: añade al registro homebridge_daemon los mensajes internos del motor Matter de Homebridge (líneas `[Matter/...]`). Muy detallado, solo debe activarse para un diagnóstico. Desmarcado, solo se muestran sus errores. Es necesario reiniciar el demonio.

* *Activar Terminal en Config-UI-X*: da acceso a un terminal (shell) desde la interfaz Config-UI-X. Riesgo de seguridad: márquelo solo si lo necesita.

### Herramientas

* *Abrir Config-UI-X*: abre la interfaz homebridge-config-ui-x (preinstalada y configurada) en una pestaña nueva, tras un mensaje que recuerda qué se conserva y qué no. Los cambios hechos en esta interfaz se aplican en el próximo reinicio de Homebridge, salvo:
  * el puente Homebridge (nombre, PIN, Matter…): se modifica en la página de configuración del complemento;
  * el complemento homebridge-jeedom, gestionado por el complemento Jeedom;
  * el propio complemento Config-UI-X;
  * la actualización de Homebridge, muy desaconsejada (instala un segundo Homebridge en su sistema): relance más bien las dependencias del complemento, que lo dejarán todo en orden si ya lo ha hecho;
  * si usa el complemento hkControl, los puentes de los dispositivos expuestos mediante Homebridge (plataforma HkControl): se recrean en cada reinicio, modifíquelos en hkControl (*Exposer via Homebridge*).

  Config-UI-X solo es accesible desde su red local (puerto 33221). Si no ve la interfaz, pruebe con http://suIP:33221/

> **IMPORTANTE**: la interfaz Config-UI-X siempre pide iniciar sesión (se ha eliminado la opción para desactivar la autenticación: esta interfaz es accesible desde toda su red y permite modificar Homebridge). Si nunca ha iniciado sesión, los valores por defecto son: usuario admin y contraseña admin. **Cambie esta contraseña** en Config-UI-X, menú de tres puntos arriba a la derecha > Cuentas de usuario. Si ya había iniciado sesión antes, su cookie sigue siendo válida mientras no cierre la sesión.

* *Complementos para Homebridge*: permite instalar y gestionar otros complementos de Homebridge (módulos npm homebridge-xxx). Lea la documentación de cada complemento antes de añadirlo. La ventana muestra las versiones de Node.js y de Homebridge utilizadas y, después:
  * *Instalar un complemento*: escriba su nombre (`xxx`, `homebridge-xxx` o `@autor/homebridge-xxx`) y pulse *Buscar*. Una ficha indica su última versión, su descripción, enlaces a su página npm y a su GitHub, y si declara ser compatible con su Node.js y su Homebridge. Haga clic después en *Instalar*;
  * *Complementos instalados*: una tarjeta por complemento, con su versión, sus enlaces npm / GitHub, su descripción y el botón *Desinstalar*. Las actualizaciones se comprueban automáticamente al abrir («comprobación…» junto a la versión, npm es lento): el borde de la tarjeta pasa a verde si el complemento está al día y a naranja si hay una nueva versión, y el botón *Actualizar* solo aparece en ese caso. *Buscar actualizaciones* repite la comprobación;
  * *Configurar* (en los complementos que ofrecen un formulario, la mayoría): abre la página Plugins de Config-UI-X, donde el complemento se configura con un formulario, más sencillo que pegar JSON (solo en la red local). Tras instalar un complemento de este tipo, la ventana propone directamente abrir Config-UI-X; una vez configurado, reinicie el demonio. Sigue siendo posible pegar su configuración en *Plataformas y accesorios*;
  * durante una instalación, actualización o desinstalación, un recuadro «Instalación de …» lo indica: no cierre la ventana, puede tardar varios minutos;
  * al desinstalar, si una plataforma o un accesorio adicional usa este complemento, la confirmación lo indica y propone eliminar también su configuración (sin su complemento, Homebridge la ignora o se niega a iniciarse);
  * abajo, en pequeño: los complementos gestionados por el complemento Jeedom (homebridge-jeedom, Config-UI-X…), que se actualizan con las dependencias.

  Tras una instalación o desinstalación, la ventana propone reiniciar el demonio.

* *Plataformas y accesorios*: abre una ventana con dos pestañas, *Plataformas* y *Accesorios*. Cada configuración (facilitada en la documentación de su complemento: homebridge-camera-ffmpeg o homebridge-nest para una plataforma, homebridge-freemote para un accesorio, por ejemplo) está en su propio bloque:
  * el título del bloque recoge su nombre, con el complemento que lo gestiona cuando se reconoce («probable» si solo se deduce por el nombre);
  * cada bloque se comprueba mientras se escribe: JSON no válido, matriz `"platforms"` pegada entera en lugar del objeto que contiene, plataforma pegada en la pestaña Accesorios (o al revés)…;
  * *Dar formato* vuelve a sangrar el JSON, la flecha pliega o despliega el bloque y la papelera lo elimina;
  * *Añadir una plataforma* (o *un accesorio*) crea un nuevo bloque vacío;
  * si el complemento ofrece un formulario, el botón *Configurar en Config-UI-X* del bloque lo abre: suele ser más sencillo. Lo que se guarda en Config-UI-X se recupera aquí al reiniciar el demonio.

  *Guardar* guarda las dos pestañas (imposible mientras haya un bloque con error) y propone reiniciar el demonio.

>Estas dos herramientas son funciones avanzadas, sin soporte: se pide una confirmación antes de abrirlas.

* *Importar cámaras* (solo se muestra si alguno de estos complementos está instalado): importa automáticamente las cámaras en las plataformas adicionales (BETA, por comprobar):
  * *Del complemento Camera*: la cámara debe tener relleno el campo "URL de flujo";
  * *Del complemento Hikvision*;
  * *De Synology Surveillance Station*.

>La importación puede crear un duplicado si ya había incluido su cámara antes; una vez importada, una cámara ya no se modifica con esta importación (gracias al "serialNumber").

>Reservado a usuarios expertos. No habrá ningún soporte para estas configuraciones de complementos adicionales e importaciones.

### Solución de problemas

Los botones de reparación no se ven de entrada: la sección está plegada al final de la página; **haga clic en *Solución de problemas* para desplegarla** y mostrar los botones (véase la parte inferior de la captura de la página de configuración, al principio de este capítulo).

* *Reparar*: recrea el puente HomeKit: nuevo identificador, nuevo nombre («Jeedom Repaired xx»), caché de accesorios borrada. El PIN no cambia. El puente Matter también se recrea, con un nuevo código QR. Una confirmación explica lo que va a ocurrir.


>Quite primero el puente de la app Casa (Ajustes de la casa > Puentes), y el puente Matter de cada aplicación en la que esté añadido. Tras la reparación, añádalo de nuevo (código QR o PIN) y vuelva a colocar sus accesorios en sus habitaciones: hay que rehacer las escenas y automatizaciones HomeKit que los usaban.

>**Conserve el nuevo nombre del puente** dado por la reparación, no vuelva a poner el antiguo en *Nombre Homebridge*. En la red, el puente se anuncia por su nombre (Bonjour/mDNS) y el iPhone guarda un tiempo ese anuncio en memoria. Si el nuevo puente retoma el nombre antiguo, la app Casa puede confundirlo con el anterior: falla al añadirlo o no lo encuentra. Un nombre nuevo obliga a todos los dispositivos a tomar el nuevo anuncio. Después puede renombrar el puente en la app Casa sin riesgo: no cambia nada en la red.

* *Reparar y reinstalar*: repara como *Reparar* (nuevo identificador, nuevo nombre que hay que conservar, caché eliminada) y después reinstala por completo Homebridge y sus dependencias.

>Hágalo solo por consejo de un miembro del foro, y hay que quitar el puente de la app "Casa".

* *Reinstalar*: reinstala por completo Homebridge SIN tocar el puente (se conservan los identificadores y la caché).

>Hágalo solo por consejo de un miembro del foro

* *Reparar Matter*: recrea solo el puente Matter (caché Matter borrada, nuevo código QR). El puente HomeKit no se toca. El demonio se reinicia en un plazo de 5 minutos, o reinícielo a mano.

>Quite primero el puente Matter de cada aplicación en la que esté añadido (Google Home, Alexa, Casa…) y, en el iPhone, en Ajustes > General > Accesorios Matter. Después, añádalo de nuevo con el nuevo código QR.


Una vez rellenados correctamente los campos *Nombre Homebridge* y *PIN Homebridge*, la configuración se termina haciendo clic en **Guardar**. El demonio se reinicia.


>Se genera automáticamente un código QR. Facilita la integración del puente Jeedom en HomeKit. Véase el apartado "Añadir Jeedom a HomeKit".

Añadir accesorios y escenarios a Homebridge
------------------------------------

Los dispositivos deben añadirse manualmente: haga clic en una habitación en la página del complemento.

En cada habitación, la página indica el número de dispositivos y escenarios **enviados** a Homebridge, no el número total de la habitación. Lo que está desactivado en Jeedom no se envía, así que no se cuenta. Una habitación deshabilitada está en gris y no envía nada, ni dispositivos ni escenarios. Los filtros situados encima de las habitaciones muestran solo las que están por comprobar, habilitadas o deshabilitadas.

Las insignias de una habitación indican cuántos dispositivos están afectados en el último inicio del demonio: en **rojo** los que tienen errores, en **naranja** los que están por comprobar. El detalle está en la habitación. Mientras el demonio se inicia, se muestra un aviso junto al título y las insignias aparecen al final.

El botón a la derecha de la búsqueda cambia a la vista de lista: una línea por habitación, con la misma información en columnas.

En la parte superior de la ventana, el interruptor **Habitación enviada a Homebridge** debe estar activado. Al lado, un resumen indica el número de dispositivos, los enviados a Homebridge, los que tienen avisos y los que no tienen tipo genérico. El campo de búsqueda (nombre del dispositivo, apodo o nombre de un comando) y el filtro (*Todos*, *Enviados*, *No enviados*, *Con alertas*, *Sin tipo genérico*) ayudan a orientarse en una habitación grande.

Cada dispositivo tiene su tarjeta. Plegada, muestra lo esencial:

* el interruptor **Enviar a Homebridge** (vale para HomeKit y para Matter);
* las familias de los tipos genéricos elegidos (Iluminación, Persiana, Enchufe…) y el número de comandos que tienen un tipo genérico;
* los avisos de Homebridge en el último inicio del demonio, por ejemplo « Pas de type générique "Info/Lumière Etat" » (estos mensajes están en francés: aquí falta el tipo genérico Info/Estado de Luz): la tarjeta pasa entonces a naranja (a rojo si hay un error). Al pasar el ratón por el distintivo de avisos se ve la fecha de ese inicio. Si ha modificado el dispositivo desde entonces, reinicie el demonio para comprobar que el aviso ha desaparecido.

El borde de la tarjeta es verde si el dispositivo se envía, naranja si tiene avisos, rojo si tiene un error, gris si no tiene ningún tipo genérico y azul si lo gestiona hkControl o procede de reverseHomebridge. Mientras una tarjeta tenga cambios sin guardar, todo su marco es naranja. Las familias, el número de comandos con tipo y la mención *No enviado* siguen sus elecciones sin esperar a que guarde.

El menú **⋮** de la tarjeta permite **renombrar el dispositivo en Casa** (apodo: el nombre se puede editar directamente en la cabecera de la tarjeta, Intro para validar, Esc para cancelar; también se puede hacer clic en el apodo que aparece junto al nombre), abrir el dispositivo en Jeedom o copiar su información de depuración. Si el dispositivo ya está en Casa con el nombre antiguo, se elimina y se vuelve a crear: aparecerá en la habitación donde está el puente. Ocurre lo mismo si se renombra el dispositivo en Jeedom y no tiene apodo. En ese caso, el banner de la parte superior de la configuración del complemento lo indica antes de reiniciar el demonio (basta con poner el nombre antiguo como apodo para conservar el accesorio tal cual), y el registro de creación lo menciona al iniciar.

Los escenarios están en la parte inferior de la ventana, cada uno con su interruptor. En Casa se convierten en interruptores: al activarlo, se lanza el escenario; al desactivarlo, se detiene (si seguía en marcha). El interruptor permanece activado mientras el escenario se ejecuta. Cada escenario cuenta como un accesorio (149 como máximo por puente). En Matter aparecen como enchufes.

El botón **Guardar** está siempre visible en la parte inferior de la ventana, con el número de cambios pendientes. Si cierra la ventana con cambios sin guardar, una confirmación se lo recuerda. Después de guardar, el botón **Reiniciar el demonio** aplica sus cambios: la ventana se recarga sola una vez iniciado Homebridge, con los avisos de este nuevo inicio.

>Si ha hecho cambios, como cambiar el tipo genérico, modificar un parámetro o añadir un accesorio, es imprescindible reiniciar el demonio para que Homebridge los tenga en cuenta.

Configuración de los tipos genéricos
=================================

Generalidades
----------

Al hacer clic en la tarjeta de un dispositivo, aparecen sus comandos con su valor actual y su tipo genérico, que se usa para la comunicación entre su Jeedom y Homebridge. Para un comando de acción vinculado a un estado (campo *Valor* de la acción en Jeedom), la columna del valor muestra el nombre de ese estado, precedido de una pequeña cadena.

El menú de tipos genéricos propone en **Recomendaciones** los que corresponden al comando (info o acción, binario, numérico…) dentro de las familias ya elegidas en el dispositivo, con su familia como etiqueta. Después vienen todos los tipos ordenados por familia, con las del dispositivo en primer lugar; en cada familia, los que corresponden al comando están al principio y los demás aparecen en gris (pero se pueden elegir). Escriba unas letras para buscar un tipo. Los tipos propios de Homebridge llevan la etiqueta *Homebridge*.

Si un comando de acción está vinculado a su estado (campo *Valor* de la acción en Jeedom) y sus tipos genéricos no son de la misma familia (una acción *Interruptor* sobre un estado *Enchufe*, por ejemplo), aparece un consejo debajo de la tabla. Cada acción solo se compara con su propio estado: un relé múltiple con una luz y un enchufe sigue siendo coherente.

Si un dispositivo tiene varios *Interruptor Estado*, cada acción *Interruptor Botón On/Off* debe tener su estado en el campo *Valor*: así sabe Homebridge qué interruptor controla (el orden de los comandos no importa). Una acción sin estado vinculado muestra «Ningún estado vinculado» en naranja y un consejo lo recuerda debajo de la tabla.

Algunos tipos genéricos tienen ajustes adicionales (modos de alarma o de termostato, estados de un portón o de un garaje, umbrales de calidad del aire, botones de un interruptor programable, iluminación adaptativa): aparecen debajo de la tabla en cuanto se elige el tipo en cuestión.

La mayoría de los tipos genéricos ya están rellenados. En algunos casos será necesaria una configuración manual (para el complemento Virtual o si el desarrollador del complemento no los ha rellenado).

Estos son los tipos genéricos disponibles:

Iluminación
----------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:---------:|-------------|
|Info/Estado de Luz|`SÍ`|Binario<br/>0 = Apagado<br/>1 = Encendido<br/>o, si un solo comando da el estado y el brillo, el brillo:<br/>0-100 o 0-99 o 0-255<br/>(según el máx. de Action/Control deslizante de luz)<br/>0 = Apagado<br/>distinto de 0 = Encendido|
|Info/Brillo de la luz|`NO`|Brillo<br/>0-100 o 0-99 o 0-255<br/>(según el máx. de Action/Control deslizante de luz)<br/>Con Info/Estado de Luz en el comando binario|
|Action/Control deslizante de luz|`Si es regulable`|Ref. a Info/Brillo de la luz<br/>(o Info/Estado de Luz si un solo comando da el estado y el brillo)|
|Action/Botón de Encendido de luz|`SÍ`|Ref. a Info/Estado de Luz|
|Action/Botón de Apagado de luz|`SÍ`|Ref. a Info/Estado de Luz|
|Info/Color de la luz|`NO`|Formato #RRGGBB|
|Action/Color de la luz|`Si Info/Color de la luz`|Ref. a Info/Color de la luz|
|Info/Color de temperatura de luz|`NO`|Mired (<=500) o Kelvin (>500)|
|Action/Color de temperatura de luz|`Si Info/Color de temperatura de luz`|Ref. a<br/>- Info/Color de temperatura de luz<br/>Mín. y máx. obligatorios|
|Action/Luz Conmutada|`NO se usa`|N/A|
|Action/Modo de luz|`NO se usa`|N/A|

`(Véanse los ejemplos en 9.1 para la explicación)`

Enchufes
----------

|Tipo genérico  | Obligatorio | Valores posibles |
|----------------|:-----------:|------------|
|Info/Estado de Enchufe|`SÍ`|0 = Apagado<br/>1 = Encendido|
|Action/Encendido de Enchufe|`SÍ`|Ref. a Info/Estado de Enchufe|
|Action/Apagado de Enchufe|`SÍ`|Ref. a Info/Estado de Enchufe|
|Info/Enchufe en uso|`NO`|0 = Sin usar<br/>1 = En uso<br/>Si no existe: se deduce de Info/Potencía Electrica (> 1 W)|
|Action/Enchufe Regulable|`NO se usa`|N/A|

Ventilador
----------

|Tipo genérico  | Obligatorio | Valores posibles |
|----------------|:-----------:|------------|
|Info/Ventilador Estado|`SÍ`|0 = Apagado<br/>1 = Encendido<br/>o porcentaje si tiene velocidad|
|Action/Ventilador Botón On|`SÍ`|Ref. a Info/Ventilador Estado|
|Action/Ventilador Botón Off|`SÍ`|Ref. a Info/Ventilador Estado|
|Action/Ventilador Velocidad Rotación|`NO`|0-100<br/>Ref. a Info/Ventilador Estado|

Válvulas
----------

|Tipo genérico  | Obligatorio | Valores posibles |
|----------------|:-----------:|------------|
|Info/Grifo Estado|`SÍ`|0 = Apagado<br/>1 = Encendido|
|Action/Grifo Botón On|`SÍ`|Ref. a Info/Grifo Estado|
|Action/Grifo Botón Off|`SÍ`|Ref. a Info/Grifo Estado|

|Tipo genérico  | Obligatorio | Valores posibles |
|----------------|:-----------:|------------|
|Info/Riego Estado|`SÍ`|0 = Apagado<br/>1 = Encendido|
|Action/Riego Botón On|`SÍ`|Ref. a Info/Riego Estado|
|Action/Riego Botón Off|`SÍ`|Ref. a Info/Riego Estado|

|Tipo genérico  | Obligatorio | Valores posibles |
|----------------|:-----------:|------------|
|Info/Válvula genérica Estado|`SÍ`|0 = Apagado<br/>1 = Encendido|
|Action/Válvula genérica Botón On|`SÍ`|Ref. a Info/Válvula genérica Estado|
|Action/Válvula genérica Botón Off|`SÍ`|Ref. a Info/Válvula genérica Estado|
|Action/Válvula genérica Duración|`NO`|0-3600 segundos|
|Info/Válvula genérica Tiempo restante|`NO`|0-3600 segundos|

Interruptores
----------

|Tipo genérico  | Obligatorio | Valores posibles |
|----------------|:-----------:|------------|
|Info/Interruptor Estado|`SÍ`|0 = Apagado<br/>1 = Encendido|
|Action/Interruptor Botón On|`SÍ`|Ref. a Info/Interruptor Estado|
|Action/Interruptor Botón Off|`SÍ`|Ref. a Info/Interruptor Estado|

Botón pulsador
----------

|Tipo genérico  | Obligatorio | Valores posibles |
|----------------|:-----------:|------------|
|Action/Botón de presión|`NO`|tipo = "Por defecto" en Jeedom|

Persianas
--------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Persiana Estado|`NO, pero un solo estado`|Si es binario:<br/>0 = Cerrado<br/>1 = Abierto<br/>Si es binario invertido:<br/>1 = Cerrado<br/>0 = Abierto<br/>Si es numérico:<br/>mín. del control deslizante (si no, 0) = Cerrado <br/>máx. del control deslizante (si no, 100) = Abierto|
|Info/Persiana Estado Cierre|`NO, pero un solo estado`|Si es binario:<br/>1 = Cerrado<br/>0 = Abierto<br/>Si es binario invertido:<br/>0 = Cerrado<br/>1 = Abierto<br/>Si es numérico:<br/>mín. del control deslizante (si no, 0) = Abierto<br/>máx. del control deslizante (si no, 100) = Cerrado|
|Action/Botón de Subir Persiana|`Si hay Bajar`|Sin estado -> interruptor<br/>Con estado: ref. a Info/Persiana Estado|
|Action/Botón de Bajar Persiana|`Si hay Subir`|Sin estado -> interruptor<br/>Con estado: ref. a Info/Persiana Estado|
|Action/Botón de Parar Persiana|`NO`|Sin estado -> interruptor<br/>Con estado: botón de parada, solo se usa en Matter|
|Action/Regulador de Persiana|`Si está solo`|Ref. a Info/Persiana Estado|
|Info/Persiana Estado Inclinación Horizontal|`NO`|Ángulo 0->90°|
|Action/Persiana Slider Inclinación Horizontal|`Si hay estado de inclinación H`|Ángulo 0->90°<br/>modificable con el mín.-máx. del control deslizante|
|Info/Persiana Estado Inclinación Vertical|`NO`|Ángulo 0->90°|
|Action/Persiana Slider Inclinación Vertical|`Si hay estado de inclinación V`|Ángulo 0->90°<br/>modificable con el mín.-máx. del control deslizante|

Persianas venecianas (BSO)
----------

Aún no compatibles (pero posible con Persianas normales y las inclinaciones)

Ventanas motorizadas
-------------------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Estado ventana motorizada|`SÍ`|0 = Cerrado<br/>100 = Abierto|
|Action/Subir ventana motorizada|`Si hay Bajar`|Ref. a Info/Estado ventana motorizada|
|Action/Bajar ventana motorizada|`Si hay Subir`|Ref. a Info/Estado ventana motorizada|
|Action/Ventana motorizada Slider|`Si está solo`|Ref. a Info/Estado ventana motorizada|

Calefacción por hilo piloto
---------------------

Use el complemento Thermostat.

Cerraduras
--------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Estado de Cerradura|`SÍ`|0 = No asegurada (desbloqueada)<br/>1 = Asegurada (bloqueada)|
|Action/Abrir Cerradura|`SÍ`|Ref. a Info/Estado de Cerradura|
|Action/Cerrar Cerradura|`NO`|Ref. a Info/Estado de Cerradura|

Alarma
------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Estado de Alarma|`SÍ`|1 = Disparada<br/>(prioritario sobre el estado activado y los modos)|
|Info/Estado de Alarma Activada|`SÍ`|0 = Desarmada<br/>(prioritario sobre los modos)|
|Info/Modo de Alarma|`SÍ, si está asociado a un modo HomeKit`<br/>`NO en caso contrario`|Exactamente el nombre de un Action/Modo de Alarma<br/> que se asocia a Noche, Presente o Ausente|
|Action/Alarma Armada|`SÍ`|Arma la alarma|
|Action/Alarma Desarmada|`SÍ`|Desarma la alarma|
|Action/Modo de Alarma|`NO`|Modo que se asocia a un modo HomeKit (máx. 3)|

Sirenas
-------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Estado de Sirena|`SÍ`|Distinto de 1 = No suena<br/>1 = Suena|

Timbre
-------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Estado del timbre|`SÍ`|Distinto de 1 = No suena<br/>1 = Suena|

> El timbre aparece como "No compatible" en Casa, es normal. Si tiene HomePod, estos sonarán cuando se active. Si tiene varios, puede elegir cuáles suenan en la app Casa, en el HomePod: "Sonido del timbre" o en "Ajustes de la casa" > "Cámaras y timbres" > "Timbre" > "Sonido del timbre".

> En Matter, el timbre es un botón de pulsación simple que se puede usar en las automatizaciones.

Termostatos
-------------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Estado del termostato (BINARIO)|`NO`|0 = Apagado<br/>1 = En marcha (calienta o enfría según el modo)<br/>Solo se usa sin el estado (HUMANOS)|
|Info/Estado del termostato (HUMANOS)|`NO`|'heat' o 'chauffage'<br/>'cool' o 'climatisation'<br/>otro valor ('off', 'arrêté'…) = apagado<br/>Sin estado (HUMANOS) ni (BINARIO), el estado mostrado se deduce del modo|
|Info/Modo termostato|`SÍ, si está asociado a un modo HomeKit`|'Off' o 'Arret' = OFF<br/>'Aucun' o 'Thermostat' = AUTO<br/>Exactamente el nombre de un Action/Modo termostato<br/> que se asocia a HEAT o COOL|
|Action/Modo termostato|`NO`|Modo que se asocia a un modo HomeKit: Calefacción, Refrigeración, Apagado y Auto (véase la personalización de los modos en la configuración del dispositivo)|
|Info/Termostato de temperatura exterior|`NO se usa`|N/A|
|Info/Temperatura Ambiente del Termostato|`NO`|-50 → 100|
|Info/Temperatura de Consigna del Termostato|`SÍ`|10 → 38|
|Action/Temperatura de Consigna del Termostato|`SÍ`|10 → 38<br/>(o el mín./máx. del comando de acción si están definidos)|
|Info/Termostato de bloqueo|`NO`|0 = No bloqueado<br/>1 = Bloqueado|
|Action/Termostato de bloqueo|`SÍ, si hay Info/Bloqueo`|N/A|
|Action/Desbloquear termostato|`SÍ, si hay Info/Bloqueo`|N/A|

Termostatos HC
-------------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Estado Termostato HC (BINARIO)|`NO`|0 = Apagado<br/>1 = Encendido<br/>Sin él, el estado encendido / apagado se deduce del modo (Apagado o no)|
|Info/Estado Termostato HC (HUMANO)|`NO`|'heat' o 'chauffage'<br/>'cool' o 'climatisation'<br/>otro valor = en reposo<br/>Sin él, el estado mostrado (calienta / enfría) se deduce del modo|
|Info/Modo Termostato HC|`SÍ, si está asociado a un modo HomeKit`|'Aucun' o 'Thermostat' = AUTO<br/>Exactamente el nombre de un Action/Modo Termostato HC<br/> que se asocia a HEAT o COOL|
|Action/Modo Termostato HC|`NO`|Modo que se asocia a un modo HomeKit: Calefacción, Refrigeración, Apagado y Auto (véase la personalización de los modos en la configuración del dispositivo)|
|Info/Termostato HC Temperatura ambiente|`NO`|-50 → 100|
|Info/Termostato HC consigna Calor|`SÍ`|10 → 38|
|Info/Termostato HC consigna Frío|`SÍ`|10 → 38|
|Action/Termostato HC consigna Calor|`SÍ`|10 → 38<br/>(o el mín./máx. del comando de acción si están definidos)|
|Action/Termostato HC consigna Frío|`SÍ`|10 → 38<br/>(o el mín./máx. del comando de acción si están definidos)|
|Info/Bloqueo del termostato HC|`NO`|0 = No bloqueado<br/>1 = Bloqueado|
|Action/Bloqueo del termostato HC|`SÍ, si hay Info/Bloqueo`|N/A|
|Action/Desbloqueo del termostato HC|`SÍ, si hay Info/Bloqueo`|N/A|

Portones o garajes
--------------------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Estado del portal (apertura)<br/>Info/Estado del garaje (apertura)<br/>(mismo tratamiento)|`SÍ`|0 = Cerrado<br/>252 = Cerrándose<br/>253 = Parado<br/>254 = Abriéndose<br/>255 = Abierto<br/>(configurable como número o texto)|
|Action/Conmutación de Cierre de Puerta de Garaje|`Si está solo`|Ref. a Info/Estado del portal (apertura)<br/>o<br/>Ref. a Info/Estado del garaje (apertura)|
|Action/Apertura de Puerta de Garaje|`Si no hay Toggle`|Ref. a Info/Estado del portal (apertura)<br/>o<br/>Ref. a Info/Estado del garaje (apertura)|
|Action/Cierre de Puerta de Garaje|`Si no hay Toggle`|Ref. a Info/Estado del portal (apertura)<br/>o<br/>Ref. a Info/Estado del garaje (apertura)|

Con el botón de conmutación, el impulso no se envía si el portón ya está en el estado solicitado (abierto o abriéndose para «Abrir», cerrado o cerrándose para «Cerrar»), según Info/Estado del portal (apertura) o Info/Estado del garaje (apertura). Es útil para los comandos agrupados como «Oye Siri, cierra todos los portones»: un portón ya cerrado no se vuelve a abrir. Si está parado o en un estado desconocido, el impulso se envía como antes.

Altavoces (Eve y Matter)
-----------------------------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Altavoz Silenciar|`NO`|1 = Sin sonido<br/>0 = Con sonido|
|Action/Altavoz Silenciar|`Si no hay Toggle`|Ref. a Info/Altavoz Silenciar|
|Action/Altavoz Quitar silencio|`Si no hay Toggle`|Ref. a Info/Altavoz Silenciar|
|Action/Altavoz Alternar silencio|`Si está solo`|Ref. a Info/Altavoz Silenciar|
|Info/Altavoz Volumen|`SÍ`|%|
|Action/Altavoz Volumen|`SÍ`|Ref. a Info/Altavoz Volumen|

Multimedia (Eve y Matter)
-----------------------------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Volumen|`SÍ`|Igual que Info/Altavoz Volumen|
|Action/Volumen|`SÍ`|Ref. a Info/Volumen<br/>Igual que Action/Altavoz Volumen|

Interruptor programable multivalor
--------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Interruptor programable (multi-valor)|`NO`|Valores correspondientes<br/>(una columna por botón)<br/>Separar con ;|

Interruptores programables binarios
--------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Interruptor programable "binario"<br/>(Doble clic)|`NO`|Número del botón<br/>para agrupar|
|Info/Interruptor programable "binario"<br/>(Clic largo)|`NO`|Número del botón<br/>para agrupar|
|Info/Interruptor programable "binario"<br/>(Clic simple)|`NO`|Número del botón<br/>para agrupar|

Genérico/Medio ambiente/Tiempo
-------------

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Presencia Ocupación|`NO`|0 = Nadie<br/>1 = Alguien|
|Info/Calidad del aire (Indice AQI)|`NO`|índice AQI|
|Info/Calidad del aire (índice personalizado)|`NO`|ppb o µg/m3<br/>Los umbrales (Excelente, Bueno, Medio, Inferior, Malo) se ajustan debajo de los comandos del dispositivo. El comando puede ser numérico o un texto que contenga un número (como lo crea a veces MQTTDiscovery)|
|Info/Calidad del aire (PM2.5)|`NO`|µg/m3 (0 → 1000)<br/>Con Info/Calidad del aire (Indice AQI) en el dispositivo: se muestra junto con el índice<br/>Sin índice: la calidad del aire se calcula a partir del PM2.5 según el índice europeo (EAQI), con umbrales fijos de 5, 15, 50 y 90 µg/m3 (de Excelente a Mala)|
|Info/Alarma CO|`NO`|0 = CO normal<br/>1 = CO anormal<br/>(los comandos binarios que tenían el tipo CO pasaron a Alarma CO al actualizar el complemento)|
|Info/CO (ppm)|`NO`|Nivel de CO en ppm (0 → 100 en HomeKit)<br/>Sin Info/Alarma CO en el dispositivo: alarma a partir de 50 ppm|
|Info/Luminosidad|`NO`|0 → 100000 lux|
|Info/Presencia|`NO`|0 = Sin movimiento<br/>1 = Movimiento|
|Info/Humedad|`NO`|%|
|Info/CO2 (ppm)|`NO`|PPM|
|Info/Tiempo Índice UV|`NO`|Genérico (solo Eve)|
|Info/Radiación UV|`NO`|Índice UV (solo Eve)|
|Info/Tiempo Lluvia|`NO`|0 = Sin lluvia<br/>1 = Lluvia<br/>(solo Eve)|
|Info/Tiempo Nieve|`NO`|0 = Sin nieve<br/>1 = Nieve<br/>(solo Eve)|
|Info/Tiempo Visibilidad|`NO`|Genérico (solo Eve)|
|Info/Potencía Electrica|`NO`|Vatios (Eve y Matter), se acepta un valor negativo (inyección solar)<br/><br/>*debe añadirse a un dispositivo existente*<br/>*No como único comando de un dispositivo*|
|Info/Consumo de Energia|`NO`|kWh (Eve y Matter)<br/><br/>*debe añadirse a un dispositivo existente*<br/>*No como único comando de un dispositivo*|
|Info/La producción de electricidad|`NO`|kWh (solo Matter)<br/><br/>*debe añadirse a un dispositivo existente*<br/>*No como único comando de un dispositivo*|
|Info/Temperatura|`NO`|-270 → 100 °C (límites de HomeKit)|
|Info/Batería|`NO`|%|
|Info/Carga de la batería|`NO`|0 = NO<br/>Distinto de 0 = SÍ<br/>No presente = No recargable|
|Info/Detección de humo|`NO`|0 = Sin humo<br/>1 = Humo detectado|
|Info/Inundación<br/>Info/Fuga de agua|`NO`|0 = Sin fuga detectada<br/>1 = Fuga detectada|
|Info/Puerta<br/>Info/Ventana<br/>(mismo tratamiento)|`NO`|**Si no está invertido:**<br/>0 = Sin contacto (abierto)<br/>1 = Contacto (cerrado)<br/>**Si está invertido:**<br/>0 = Contacto (cerrado)<br/>1 = Sin contacto (abierto)|
|Info/Sabotaje|`NO`|**Si no está invertido:**<br/>1 = Sin sabotaje<br/>0 = Sabotaje<br/>**Si está invertido:**<br/>0 = Sin sabotaje<br/>1 = Sabotaje<br/><br/>*debe añadirse a un dispositivo existente*<br/>*No como único comando de un dispositivo*|
|Info/Choque|`NO`|Genérico (solo Eve)|
|Info/Presión|`NO`|Genérico (solo Eve)|
|Info/Sonido (dB)|`NO`|Genérico (solo Eve)|
|Info/Lluvia (mm/h)|`NO`|Genérico (solo Eve)|
|Info/Lluvia (acumulación)|`NO`|Genérico (solo Eve)|
|Info/Viento (dirección)|`NO`|Genérico (solo Eve)|
|Info/Viento (velocidad)|`NO`|Genérico (solo Eve)|
|Info/Genérico|`NO`|Valor < 64 caracteres<br/>con o sin unidad indicada<br/>(solo Eve)|
|Action/Genérico|`NO`|Tipo "Por defecto"<br/>únicamente<br/><br/>Como un botón pulsador|

Estados de los dispositivos
----------
Estos tipos genéricos se añaden a un dispositivo, no pueden estar solos en un dispositivo.

|Tipo genérico  | Obligatorio | Valores posibles |
|---------------|:----------------:|----------------|
|Info/Estado Activo|`NO`|0 = inactivo<br/>1 = activo|
|Info/Conectividad en línea|`NO`|0 = sin conexión<br/>1 = en línea|
|Info/Estado Defectuoso|`NO`|0 = no<br/>1 = sí|

*Hay ejemplos de configuración al final de la documentación*

Para validar, vaya a la configuración del complemento y reinicie el demonio Homebridge haciendo clic en "(Re)Iniciar".

![demon-homebridge](../images/demon-homebridge.png)

Añadir Jeedom a HomeKit
===========================

En la App Store hay varias aplicaciones compatibles con HomeKit. Esta documentación se basa en la app "Casa" de Apple.

![app-domicile](../images/app-domicile.jpg)

El puente se puede incluir manualmente, introduciendo o escaneando el código PIN y seleccionando el puente, o automáticamente escaneando el código QR.

Añadir el puente con el código QR
-------------------------

Para añadir el puente a HomeKit, basta con escanear el código QR del bloque **HomeKit** con la app "Cámara". Aparece una notificación en la parte superior de la pantalla. Tóquela y el puente se incluye automáticamente en HomeKit.

![qr-code](../images/qr-code.png)
![qr-code1](../images/qr-code1.png)
![qr-code21](../images/qr-code21.png)

>Como se explica más arriba en la documentación, Homebridge no está reconocido oficialmente por Apple. Un mensaje indica que el accesorio no está certificado; hay que validar la inclusión tocando "Añadir de todos modos".

El puente ya está integrado en HomeKit.

Añadir el puente manualmente
-------------------

Para incluir Jeedom en HomeKit, abra la app "Casa" y toque "Añadir accesorio".

![home-1](../images/home-1.jpg)


>En el ejemplo, la casa se llama "Test". Su nombre se puede cambiar en los ajustes de la aplicación.

Hay que escanear el código PIN y seleccionar el puente que se quiere incluir. El puente Jeedom se integrará en HomeKit

![home-2](../images/home-2.jpg)
![home-3](../images/home-3.jpg)
![home-4](../images/home-4.png)


>El código PIN también se puede introducir manualmente tocando "¿No tienes un código o no puedes escanearlo?"

>Las plataformas y accesorios adicionales deben incluirse manualmente (no con el código QR)

>No es posible incluir el puente Jeedom en varios dispositivos iOS. Para usar Homebridge en varios dispositivos iOS, basta con compartir la casa siguiendo este procedimiento:

![partage](../images/partage.png)

Organizar los accesorios en HomeKit
====================================

Los accesorios deben organizarse correctamente en HomeKit. Habrá que crear habitaciones para colocarlos en ellas.


>Las habitaciones de Jeedom no se importan en Homebridge. No se debe a Jeedom, sino a la gestión de habitaciones de Apple.

El primer accesorio que hay que "colocar" es el puente Jeedom. Seleccione la habitación donde estará. Si no existe, habrá que crearla tocando "Crear" y definir después el nombre de la nueva habitación. También se le puede asignar un fondo de pantalla propio. Para terminar de crear la habitación, toque "Guardar".

![home-5](../images/home-5.jpg)
![home-05](../images/home-05.jpg)
![home-051](../images/home-051.jpg)

Ahora solo queda colocar todos los accesorios en las distintas habitaciones.

![home-052](../images/home-052.jpg)


>La función "Incluir en Favoritos" permite mostrar el accesorio en la página principal de la aplicación

![home-053](../images/home-053.jpg)

**Los accesorios deben "colocarse" uno a uno. Si hay muchos, esta parte llevará tiempo**.

La documentación completa de la app "Casa" de Apple está disponible en: [https://support.apple.com/es-es/HT204893](https://support.apple.com/es-es/HT204893){:target="_blank" rel="noopener"}.

Añadir Jeedom a Matter
===========================

Matter es un estándar de hogar conectado común a Apple, Google, Amazon, Samsung y otros. Además del puente HomeKit, el complemento crea un **puente Matter** que contiene sus dispositivos Jeedom: puede controlarlos desde Google Home, Amazon Alexa, Samsung SmartThings, Home Assistant o cualquier otra app compatible con Matter. Todo pasa por su red local.

>Homebridge no tiene la certificación Matter. Al añadir el puente, las aplicaciones avisan de que el accesorio no está certificado: es normal.

¿HomeKit o Matter?
-------------------

* **En la app Casa (iPhone, iPad, Mac), conserve HomeKit**: muestra más tipos de dispositivos (alarma, garajes, portones, válvulas, cámaras…).
* **Para Google Home, Amazon Alexa, Samsung SmartThings y los demás, use Matter.**

Los dos puentes funcionan al mismo tiempo, con los mismos dispositivos.

>No añada los dos puentes en la app Casa: cada dispositivo aparecería dos veces.

Qué hace falta
-------------

* **Dependencias actualizadas**: Homebridge 2.5.1 o posterior. La versión se muestra en el banner de estado.
* **IPv6 en su red local**: véase *La red*, justo después.
* **Un hub Matter**, de la misma marca que la aplicación:

|Aplicación|Central de accesorios|
|---------------|----------------|
|Apple Home (Casa)|HomePod, HomePod mini o Apple TV 4K<br/>Desde iOS 18, el puente se puede añadir sin central, pero hace falta una para controlar desde fuera de casa|
|Google Home|Dispositivo Google que actúa como hub Matter: altavoz o pantalla Nest, Google TV Streamer…|
|Amazon Alexa|Echo compatible con Matter|
|Samsung SmartThings|Hub SmartThings compatible con Matter|

>Thread no es necesario: solo concierne a pequeños dispositivos inalámbricos, no al puente de Jeedom.

La red
---------

Matter funciona únicamente por **IPv6**, en su red local. No hace falta una conexión a Internet con IPv6: basta con la dirección local que cada aparato se asigna a sí mismo (empieza por `fe80::`).

* Jeedom, los hubs y el teléfono deben estar en la **misma red**. Las VLAN, las redes de invitados y el enrutamiento entre redes **no son compatibles**.
* En su router: IPv6 activado en la red local, aislamiento Wi-Fi desactivado, multicast (mDNS) sin filtrar.
* Si hay un cortafuegos en Jeedom, deje pasar mDNS (puerto UDP 5353) y Matter (puerto UDP 5540; si ya estaba ocupado, el registro *homebridge* indica el puerto utilizado).
* **Jeedom en un contenedor Docker**: red *host*, o *macvlan* con IPv6 activado. En red *bridge*, Matter no puede funcionar.

El banner de estado de la página de configuración comprueba estos puntos e indica qué hacer:

|Mensaje del banner|Qué hacer|
|---------------|----------------|
|IPv6 desactivado o sin dirección fe80::|Active IPv6 en la interfaz de red indicada. Si se desactivó al instalar Jeedom (opción de algunos scripts para Proxmox), el banner da el comando que hay que copiar y ejecutar|
|Docker en red «bridge»|Pase el contenedor a red *host* (o *macvlan*, con IPv6 activado)|
|Sus centrales responden por IPv4 pero no por IPv6|Sus HomePod o Apple TV están ahí, pero su red bloquea IPv6 entre ellos y Jeedom: compruebe el router (IPv6 local, aislamiento Wi-Fi, multicast), el cortafuegos de Jeedom y que todo esté en la misma red|
|La hora del sistema no está sincronizada|Ajuste la hora de Jeedom (NTP): con una hora incorrecta, el emparejamiento puede fallar|
|El puente Matter no se ha iniciado|Mire los errores del registro *homebridge_daemon* y reinicie el demonio|

Añadir el puente
---------------

Los códigos están en la configuración del complemento, sección *Emparejamiento*, bloque **Matter**. Escanee el *código QR* o escriba el *código de emparejamiento manual*: el resultado es el mismo.

![matter-non-appaire](../images/hb2-matter-non-appaire.png)

>El código QR de HomeKit y el de Matter son distintos: tome el del bloque **Matter**.

>El puente acepta su primer emparejamiento durante las 48 horas siguientes al inicio del demonio. Pasado ese plazo, reinicie el demonio.

### Google Home

Google solo acepta un puente no certificado si está declarado en un proyecto a su nombre. Se hace una sola vez, **con la misma cuenta de Google que la app Google Home**:

1. Abra la [Google Home Developer Console](https://console.home.google.com/projects){:target="_blank" rel="noopener"} y cree un proyecto.
2. Añada una integración *Matter* y elija un tipo de dispositivo (*Bridge* si aparece).
3. En *Vendor ID*, elija *Test VID* y luego `0xFFF1`. En *Product ID*, ponga `0x8001`.
4. Guarde. No hay nada que publicar.

Después, en la app Google Home: *Dispositivos* > *Añadir* > *Dispositivo compatible con Matter*, y escanee el código QR.

### Amazon Alexa

En la app Alexa: *Dispositivos* > *+* > *Añadir dispositivo* > *Matter*, y escanee el código QR.

### Samsung SmartThings

En la app SmartThings: *+* > *Añadir dispositivo*, y escanee el código QR.

### Apple Home (Casa)

Hágalo solo si no usa el puente HomeKit en Casa (si no, todo aparecerá duplicado):

1. *+* > *Añadir accesorio*, y escanee el código QR del bloque **Matter**.
2. Confirme que desea añadir el accesorio no certificado.
3. Coloque los accesorios en sus habitaciones.

>En Casa, el puente se llama «Matter Accessory» y no como en el complemento: la app no recoge ese nombre. Los accesorios sí conservan el suyo.

Añadir una segunda aplicación
--------------------------------

Un mismo puente Matter puede estar en varias aplicaciones a la vez. Pero **el código QR y el código del complemento solo sirven para la primera**. Para las siguientes, una aplicación ya emparejada es la que da un nuevo código:

* **Casa**: en los ajustes del puente, active el modo de enlace;
* **Alexa**: en los ajustes del dispositivo, *Otros asistentes y aplicaciones* > *Añadir otro*;
* **Google Home, SmartThings**: en los ajustes del dispositivo, la opción de compartir Matter.

Introduzca este código en la nueva aplicación sin esperar: solo es válido durante unos minutos.

>En Casa, un puente ya añadido por otra app del iPhone se encuentra en *Añadir accesorio* > *Más opciones*.

Debajo de los códigos, el bloque **Matter** muestra las aplicaciones que han añadido el puente, con el nombre que le han dado:

![matter-appaire](../images/hb2-matter-appaire.png)

>*iOS (compartir)* lo añade automáticamente el iPhone o el iPad al emparejar, para poder compartir el puente con otras aplicaciones. Cuenta en el número de controladores, pero no es un aparato más. *Controlador no certificado* corresponde a un programa de domótica (Gladys, un complemento…).

Dispositivos enviados a Matter
-----------------------------

No hay nada más que configurar: un dispositivo *enviado a Homebridge* va a HomeKit **y** a Matter, con los mismos tipos genéricos y los mismos ajustes.

Cada aplicación muestra los tipos que conoce:

|En Jeedom|Apple Home (Casa)|Google Home|Amazon Alexa|Samsung SmartThings|
|---------------|:------:|:------:|:------:|:------:|
|Luces|✔|✔|✔|✔|
|Enchufes, interruptores, escenarios|✔|✔|✔|✔|
|Modos, botones pulsadores, persianas sin estado|✔|✔|✔|✔|
|Persianas|✔|✔|✔ (4)|✔|
|Cerraduras|✔|Parcial (1)|✔|✔|
|Termostatos|✔|✔|✔|✔|
|Ventiladores|✔|✔|✔|Parcial|
|Temperatura, humedad, luminosidad, tiempo|✔|✔|✔|✔|
|Puerta, ventana, movimiento, presencia|✔|✔|✔|✔|
|Humo, CO|✔|✔|✔|✔|
|Fuga de agua, inundación|✔|✖|✔|✔|
|Calidad del aire, CO2, PM2.5|✔|✔|✔ (4)|✔|
|Interruptores programables, timbres|✔|✖|✔|✔|
|Garajes, portones, ventanas motorizadas|✖|Parcial (2)|✖|✔|
|Altavoces|✖|✔|✖|✔|
|Grifos, riego, válvulas|✖|✖|✖|✔|
|Potencia, consumo, producción|Parcial (3)|Sin verificar|✖|Sin verificar|

(1) Google Home no permite desbloquear una cerradura Matter sin código PIN.<br/>
(2) Solo en la app de Android.<br/>
(3) A partir de iOS 27, y la potencia solo en los enchufes. En la sección Energía, los dispositivos de un puente solo cuentan en el total.<br/>
(4) Amazon no menciona ni la inclinación de las persianas ni el CO2.

>Situación en diciembre de 2026, según la documentación de las aplicaciones ([Google](https://developers.home.google.com/matter/supported-devices){:target="_blank" rel="noopener"}, [Amazon](https://developer.amazon.com/docs/alexaplus/smarthome/supported-matter-device-categories.html){:target="_blank" rel="noopener"}) y los comentarios de la comunidad. Estas listas evolucionan con las actualizaciones de las aplicaciones: un dispositivo ausente hoy puede aparecer más adelante, sin cambiar nada en Jeedom.

**Lo que no se envía a Matter**: la alarma, las sirenas, la imagen de las cámaras, la presión, el ruido, los UV, el viento, la lluvia, los golpes, el sabotaje y los tipos genéricos «Info/Genérico». Siguen disponibles en HomeKit.

Detalle por tipo de dispositivo
----------------------------

* **Luces**: encendido simple sin *Action/Control deslizante de luz*, regulable con él. El color y la temperatura de color se añaden si el dispositivo tiene la info **y** la acción. Una luz de color sin acción de temperatura de color ofrece igualmente los blancos: se envían en forma de color.
* **Escenarios**: un enchufe por escenario, como los interruptores de HomeKit.
* **Persianas**: posición, sentido del movimiento e inclinación de las lamas (solo una en Matter: la horizontal si el dispositivo tiene las dos). El botón de parada usa *Action/Botón de Parar Persiana*; sin este comando, no hace nada.
* **Persianas sin estado**: un enchufe por botón (Subir, Bajar, Stop) que se apaga solo.
* **Cerraduras**: bloquear y desbloquear. Sin *Action/Cerrar Cerradura*, la aplicación rechaza el bloqueo y no se envía nada.
* **Ventiladores**: apagado, bajo (33 %), medio (66 %), alto (100 %), y la velocidad en % con *Action/Ventilador Velocidad Rotación*.
* **Garajes, portones, ventanas motorizadas**: abrir y cerrar. La parada se rechaza (Jeedom no tiene un tipo genérico para ello) y una ventana no se puede enviar a un porcentaje. Con un botón de conmutación, el impulso no se envía si ya está en el estado solicitado.
* **Grifos, riego, válvulas**: abrir y cerrar. La duración solicitada por la aplicación se envía a *Action/Válvula genérica Duración* si existe.
* **Termostatos**: la consigna y los modos Calefacción y Apagado, además de Climatizador si está configurado en la personalización de los modos del complemento. No hay modo Auto, porque Matter le exige dos consignas: el modo Auto o manual de Jeedom se muestra como Calefacción (o Climatizador, si el termostato está enfriando). Calefacción activa el modo Calefacción configurado o, en su defecto, el modo Auto. Un modo sin comando se rechaza.
* **Termostatos HC**: las dos consignas y los modos elegidos en la personalización de los modos del complemento. Un modo sin comando se rechaza, y Auto no se ofrece si está oculto. Matter exige una consigna de refrigeración al menos igual a la de calefacción.
* **CO**: la alarma, y el nivel en ppm si el dispositivo lo tiene. Un detector de humo y de CO da dos accesorios.
* **Calidad del aire**: la calidad, con los mismos umbrales que en HomeKit, más el nivel de CO2 (ppm) o de PM2.5 (µg/m³) si el dispositivo lo tiene.
* **Interruptores programables y timbres**: un solo accesorio por dispositivo, con un botón por número. En las automatizaciones solo se ofrecen las pulsaciones configuradas (simple, doble, larga). Un timbre es un botón de pulsación simple.
* **Botones pulsadores y Acción/Genérico**: un enchufe que se apaga solo.
* **Modos**: un enchufe por modo, encendido cuando es el modo actual. Al apagarlo se vuelve al modo anterior.
* **Altavoces**: volumen, y quitar o volver a poner el sonido.
* **Potencia, consumo y producción**: se añaden al accesorio cuando el dispositivo solo tiene una cosa que controlar (enchufe, luz, persiana…). Si no (contador, trifásico…), tienen su propio accesorio. *Info/La producción de electricidad* solo existe en Matter. Un consumo sin potencia no se sigue en Matter.
* **Batería**: el nivel y la carga se añaden a cada accesorio del dispositivo.
* **Tiempo**: temperatura y humedad.

>Tras un comando, la aplicación muestra enseguida el estado solicitado. Si el dispositivo no ha respondido, su estado real vuelve unos segundos después (20 segundos para una cerradura).

Nombre, habitación y cambios
---------------------------

* **Nombre**: el del dispositivo, o su apodo. Matter lo limita a 32 caracteres, y una letra acentuada cuenta doble: un nombre demasiado largo se corta.
* **Habitación**: las habitaciones de Jeedom no se transmiten, hay que colocar los accesorios en cada aplicación. Para orientarse, la habitación y el nombre en Jeedom se indican en el *fabricante* del accesorio.
* **Identificar**: si la aplicación propone identificar un accesorio, su nombre se escribe en el registro *homebridge_daemon* y se muestra en la página de configuración del complemento si está abierta.
* **Reinicio del demonio**: los accesorios recuperan el estado actual de Jeedom.
* **Dispositivo eliminado, desactivado o desmarcado**: también desaparece de Matter en el siguiente reinicio.
* **Potencia, consumo o batería añadidos a un dispositivo ya presente en Matter**: no aparecen solos, y el registro lo indica. Desmarque el dispositivo, reinicie el demonio, vuelva a marcarlo y reinicie de nuevo. Habrá que volver a colocarlo en su habitación.
* **Número de accesorios**: el límite de 149 del puente HomeKit sigue siendo el mismo, porque los dos puentes comparten los mismos dispositivos.

Quitar o recrear el puente Matter
---------------------------------

Para dejar de usar una aplicación, elimine simplemente el puente en ella. Si ya no está en ninguna aplicación, reinicie el demonio: el código QR del complemento puede volver a usarse. Con Casa puede quedar un rastro: elimínelo también en los Ajustes del iPhone > General > Accesorios Matter (o *Matter* > *Accesorios* según la versión de iOS).

Para empezar de cero, use el botón *Reparar Matter* de la sección *Solución de problemas*: se crea un nuevo puente, con un nuevo código QR. El puente HomeKit no se toca. Quite primero el puente antiguo de **todas** las aplicaciones.

Instalar complementos para Homebridge
=====================================

>Atención: reservado a usuarios avanzados que entiendan inglés.

A veces los tipos genéricos no bastan para integrar su dispositivo, porque su comportamiento no es **genérico** sino realmente **específico**, o porque no existe ningún complemento en Jeedom para integrarlo. En esos casos, puede recurrir a un "*complemento para Homebridge*".

>**Atención al vocabulario**: como habrá visto, es fácil liarse con la palabra complemento... ¿de qué complemento hablamos? ¿Para Jeedom? ¿Para Homebridge? Por eso se han elegido estas denominaciones:

* ***Complemento para Homebridge***: módulo que se añade a Homebridge para conectarse a su dispositivo.
* ***Complemento Homebridge***: el complemento de Jeedom que se llama Homebridge, instalado en Jeedom desde el Market.
* ***Complemento Jeedom xxx***: un complemento xxx instalado en Jeedom desde el Market (u otra fuente)

En efecto, el software Homebridge se diseñó de forma modular y se le pueden añadir módulos (complementos) que se conectan directamente a sus dispositivos (un ejemplo es el *complemento para Homebridge* llamado homebridge-camera-ffmpeg, ya incluido en las dependencias, que permite importar las cámaras del *complemento Jeedom Camera*). Otro ejemplo son los complementos
y homebridge-alexa (también preinstalados), que son un poco distintos de los demás; puede consultar el [Tutorial de homebridge-gsh en la Comunidad (en francés)](https://community.jeedom.com/t/tuto-homebridge-et-google-smart-home/13855){:target="_blank" rel="noopener"} y el [Tutorial de homebridge-alexa en la Comunidad (en francés)](https://community.jeedom.com/t/homebridge-et-homebridge-alexa-question-sur-les-noms/66104/15){:target="_blank" rel="noopener"}.

![schema partiel](../images/partialSchema.png)

>Algunos *complementos para Homebridge* también ofrecen Matter: se indica en su documentación. Sus dispositivos pueden tener entonces su propio código QR Matter.

Primer método (desde la configuración del complemento)
----------------

>Este método se puede usar tanto en casa (en local) como a distancia, porque utiliza la interfaz habitual de Jeedom.

Para añadir un *complemento para Homebridge*, primero hay que encontrar el que le convenga... Para ello, busque en esta lista: [http://www.homebridge.io](http://www.homebridge.io){:target="_blank" rel="noopener"} y luego en "Find a plugin" (¡¡hay cientos!!). Quizá encuentre varios: compárelos y fíjese en los que se han actualizado recientemente, los que siguen activos y los que tienen las funciones que desea.
![findAPlugin.png](../images/findAPlugin.png)

Cuando haya encontrado el que le conviene, vaya a la configuración del *complemento Homebridge* y haga clic en el botón "*Complementos para Homebridge*". ![bouton-plugins](../images/hb2-bouton-plugins.png)

Escriba el nombre del complemento (con o sin el homebridge- inicial, o @autor/homebridge-xxx para un complemento publicado con el nombre de su autor), haga clic en "Buscar", compruebe en la ficha que declara ser compatible con su instalación y haga clic en "Instalar".

![fenetre-plugins](../images/hb2-fenetre-plugins.png)

Primer paso hecho ;-) En la página de GitHub del *complemento para Homebridge* que ha encontrado seguramente se indica un comando del tipo npm install ... **¡no lo ejecute!** Este primer paso ya lo ha hecho por usted :-) (algunos indican también cómo instalar Homebridge; como imaginará, eso también está hecho...)

![noNPM](../images/noNPM.png)

Segundo paso: hay que indicar la configuración del *complemento para Homebridge*... En su GitHub, la mayoría de los complementos indican una estructura JSON de configuración. Si el complemento ofrece un formulario en Config-UI-X (botón *Configurar* en *Complementos para Homebridge*), es lo más sencillo, desde su red local. Si no, hay que copiarla en un nuevo bloque de la pestaña **Plataformas** o **Accesorios** (botón *Plataformas y accesorios* de la configuración del complemento Homebridge, y luego *Añadir una plataforma* o *Añadir un accesorio*).

![bouton-plateformes](../images/hb2-bouton-plateformes.png)

![fenetre-plateformes](../images/hb2-fenetre-plateformes.png)

Puede que el *complemento para Homebridge* no sea una plataforma sino un accesorio

![thisIsAccessory](../images/thisIsAccessory.png)![thisIsPlatform](../images/thisIsPlatform.png)

En ese caso, hay que añadirlo en los **Accesorios adicionales**

>Atención: hay que copiar únicamente el objeto platform (un objeto empieza por { y termina en }), no toda la matriz platforms (¡¡con s!!). (Lo mismo con accessories y accessory)

![onlyPlatform](../images/onlyPlatform.png)![onlyAccessory](../images/onlyAccessory.png)

>Cada plataforma (o accesorio) tiene su propio bloque: para añadir otra, haga clic en *Añadir una plataforma*, ya no hay que poner ningún separador.

>Atención: el formato JSON es bastante difícil de escribir; copie bien las " y las , al final de las líneas, etc. Cada bloque se comprueba mientras se escribe e indica el error.

![bloc-erreur](../images/hb2-bloc-erreur.png)

Una vez copiada, hay que adaptarla a su sistema... cambiar usuarios/contraseñas, claves, IP, etc. (no puedo ayudarle con esta parte... cada *complemento para Homebridge* tiene su propia especificidad... hay que leer bien las instrucciones en el GitHub del complemento en cuestión...).

Cuando esté hecho, puede guardar y reiniciar el demonio... y rezar ;-) No, en realidad hay que mirar el registro homebridge_daemon, que le indicará si hay errores (normalmente las líneas empiezan con el nombre del complemento entre corchetes...).

![logEx](../images/logEx.png)

Si hay errores, suele ser un problema de contraseña, de clave o de IP... compruebe sus datos y el GitHub para ver cómo obtenerlos. Si sigue sin resolverlo, puede publicar un mensaje en la Comunidad con la etiqueta **#plugin-homebridge** para que yo vea si todo me parece coherente... si lo es, muy probablemente le remita al GitHub del *complemento para Homebridge* en cuestión para que les pregunte (en inglés...). **(Comprenderá que no puedo dar soporte a cientos de complementos desarrollados por mucha gente en todo el mundo...)**

Si todo va bien, ¡ya ha configurado su *complemento para Homebridge*! Que lo disfrute ;-)

Segundo método (desde la interfaz Config-UI-X)
--------------------------------------------------------

>Este método solo se puede usar desde casa (en local), porque esta interfaz utiliza un puerto distinto al de Jeedom (33221) y, por defecto, no será accesible (con el DNS de Jeedom, por ejemplo) sin redirección de puerto (¡desaconsejado!) o un proxy inverso (ya mejor :))

Hace poco se añadió la interfaz **Config-UI-X** al *complemento Homebridge*; se accede a ella con el siguiente botón:

![bouton-configuix](../images/hb2-bouton-configuix.png)

El complemento también se puede instalar desde la pestaña "Plugins" de esta interfaz; busque en la barra superior:

![cuixPlugins](../images/cuix-plugins.png)

Y haga clic en "instalar".

![pluginEx](../images/pluginEx.png)

Una vez instalado el *complemento para Homebridge*, o bien no incluye Ajustes (en ese caso, haga clic en "Abrir el editor de config" y consulte en el primer método las reglas de escritura en el archivo de configuración JSON (salvo el \|, claro))

![manualPlugin](../images/manualPlugin.png)

o bien incluye un botón "Ajustes" para ayudarle a configurarlo (por desgracia en inglés, aún no se puede traducir):

![pluginExOK](../images/pluginExOK.png)

Cuando haya terminado la configuración, haga clic en Guardar en la parte inferior de esta ventana.

![enregistrer](../images/enregistrer.png)

Ahora solo tiene que reiniciar el demonio para que se aplique la nueva configuración; puede hacerlo en Jeedom o en la interfaz con el botón de encendido arriba a la derecha

![imagen](https://user-images.githubusercontent.com/28622481/211325734-f348d49f-da65-4e16-a79d-2898fa191ba0.png)



Solución de problemas
=================

Soporte
-------
**Por favor, use el foro, cree *un* tema por petición y lea los demás temas si se parecen al suyo (los creados después de la publicación de este complemento, es lógico :-))**

Punto importante si es multienchufe/multirrelé
------------------------------------------

>¡¡Las referencias al estado en las acciones son imprescindibles si tiene un dispositivo con varios estados similares (multienchufe, multirrelé)!! Si no, no es posible vincular el estado con sus acciones.

Para un "virtual":

![RefEtat](../images/reference-etat.png)

Para un accesorio físico (Dimmer 2 de Fibaro, por ejemplo):

![Dimmer](../images/ref2.png)

Preguntas frecuentes
----

**-> ¡El puente Homebridge no aparece en la app Casa!**

>Compruebe que el estado del demonio Homebridge sea OK.

![demon-homebridge.png](../images/demon-homebridge.png)

>Para incluir su Jeedom en HomeKit con una app compatible (por ejemplo, Casa o Eve), compruebe que su dispositivo iOS está conectado a la misma red que su Jeedom. (No puede haber **ningún enrutamiento** entre Jeedom y su dispositivo iOS)

![page-configuration](../images/hb2-matter-page-configuration.png)

**-> ¡El demonio Homebridge no quiere iniciarse!**

>Compruebe que tiene la última versión de las dependencias. En caso de duda, puede reinstalarlas haciendo clic en "Reiniciar". Si la reinstalación de las dependencias no funciona o indica un error en el registro de las dependencias, despliegue la sección *Solución de problemas* en la parte inferior de la página de configuración del complemento y haga clic en *Reparar y reinstalar*.

![dependances-homebridge](../images/dependances-homebridge.png)

**-> ¡Mi dispositivo no aparece en Homebridge!**

>Compruebe que la casilla "Enviar a Homebridge" está marcada en la configuración de la habitación del complemento Homebridge.

**-> ¡La casilla "Enviar a Homebridge" está marcada, pero mi dispositivo sigue sin aparecer!**

>Compruebe en la configuración de su dispositivo que está activado y en una habitación.

<br/>

>Compruebe que los tipos genéricos están bien configurados. Cada dispositivo enviado a Homebridge debe tener al menos un tipo genérico "Estado".

![ypegelumi](../images/ypegelumi.png)

>Mire el dispositivo en la ventana de su habitación. Si está en rojo, un error impidió crearlo al iniciar el demonio: se indica en su tarjeta. Si ya estaba en Casa, permanece allí «Sin respuesta», con su habitación y sus automatizaciones, hasta que se corrija. Los demás dispositivos no se ven afectados.

**-> ¡Mi Homebridge no ejecuta los comandos!**

>Hay que tener el complemento actualizado. Compruebe el tipo genérico del comando.

**-> ¡Recibo el estado de un dispositivo, pero no puedo controlarlo!**

>Compruebe que los tipos genéricos están bien configurados. Debe haber coherencia entre los tipos. Si tiene el tipo "Info/Estado de Luz", compruebe que las acciones son de tipo "Action/Botón de Encendido de luz", etc. Véase también la referencia al estado (el punto importante de más arriba)

**-> El mensaje "Sin respuesta" aparece en la app Casa o Eve en varios dispositivos**

![sans-reponse](../images/sans-reponse.png)

1. Reinicie su iPhone, iPad o Mac (el que indica "Sin respuesta"). Si no se resuelve, pase al punto siguiente.
2. Si tiene centrales HomeKit (iPad (si usa la antigua arquitectura HomeKit)/Apple TV/HomePod), ¡reinícielas todas!
3. Si no tiene ninguna central HomeKit (iPad (si usa la antigua arquitectura HomeKit)/Apple TV/HomePod), compruebe que está conectado a la misma red que su Jeedom. (El protocolo HomeKit no admite el enrutamiento)
4. Si no se resuelve, reinicie su router.
5. Si no se resuelve, compruebe que el demonio está activado. Si no lo está, reinícielo. Compruebe que no hay ningún error en el registro.
6. Si no se resuelve, lance una reparación: botón *Reparar* de la sección *Solución de problemas* (que hay que desplegar) en la parte inferior de la configuración del complemento (hay que quitar el puente de Casa).
7. Si no se resuelve, tiene un problema de red: asegúrese de que el multicast/multicast DNS/mDNS está activado en todo el trayecto entre Jeedom, su iPhone/iPad/... y su central HomeKit (iPad (si usa la antigua arquitectura HomeKit)/Apple TV/HomePod). No se admite ningún enrutamiento entre estos tres equipos. Pruebe también el parámetro IGMP Snooping: si está activado, desactívelo y viceversa (pero mantenga la coherencia entre sus equipos).

**-> Falla al añadir el puente Matter o no se encuentra el puente**

1. Mire el banner de estado del complemento: comprueba IPv6, Docker, la hora del sistema y el inicio del puente.
2. Compruebe que el teléfono, el hub y Jeedom están en la misma red (sin VLAN, sin red de invitados, sin VPN activa en el teléfono).
3. Compruebe que escanea el código QR del bloque **Matter**, no el de HomeKit.
4. ¿El puente ya está en otra aplicación? El código del complemento solo sirve para la primera: véase *Añadir una segunda aplicación*.
5. ¿El demonio lleva más de dos días en marcha sin que se haya añadido el puente? Reinícielo: el puente solo acepta un primer emparejamiento durante las 48 horas siguientes a su inicio.
6. Con Google Home, compruebe el proyecto en la Google Home Developer Console: misma cuenta de Google, *Vendor ID* `0xFFF1` y *Product ID* `0x8001`.
7. Como último recurso, *Reparar Matter* en la sección *Solución de problemas*, y añada el puente con el nuevo código QR.

**-> Un dispositivo está en HomeKit pero no en mi aplicación Matter**

>Quizá la aplicación no conozca este tipo de dispositivo: véase la tabla del capítulo *Dispositivos enviados a Matter*. Si el tipo es compatible, compruebe en el registro homebridge_daemon que no hay ningún error al crear el accesorio.

**-> Mis dispositivos aparecen dos veces en Casa**

>Se han añadido en Casa los dos puentes, HomeKit y Matter. Quite uno de los dos (conserve preferiblemente HomeKit).

**-> Un comando falla o el estado vuelve atrás**

>Mire el registro homebridge_daemon: si el comando no existe en Jeedom, indica « rien n'est envoyé » (no se envía nada) y el tipo genérico que falta.

>Los registros contienen mucha información; el próximo capítulo le explica cómo analizarlos.

Interpretación de los registros de Homebridge
-----------------------------------

<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 1 (111)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ Accessoire visible, pas coché pour Homebridge
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ KO : Accessoire Ignoré
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>El accesorio 1 es visible, pero la casilla "Enviado a Homebridge" no está marcada. Por tanto, el accesorio no se añadirá a Homebridge.

<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 2 (222)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ Nouvel accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ OK : Ajout de l'accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>
o
<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 2 (222)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ OK :  Mise à jour de l'accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>El accesorio 2 es visible y la casilla "Enviado a Homebridge" está marcada. Por tanto, el accesorio se añadirá a Homebridge.

<pre><code>----
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 3 (333)
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Info/Prise Etat"
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] │ Accessoire sans Type Générique
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] │ KO : Accessoire Ignoré
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>El accesorio 3 es visible y la casilla "Enviado a Homebridge" está marcada. Pero no hay ningún tipo genérico "Estado" (o no es visible). Por tanto, el accesorio no se integrará en Homebridge. Para corregirlo, añada el tipo genérico "Info/Estado de Enchufe" al accesorio (o marque la casilla "visible").

<pre><code>----

[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 4 (444)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Info/Lumière Etat" ou "Info/Lumière Couleur"
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Action/Prise Bouton On" ou reférence à l'état non définie sur la commande On
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] │ Nouvel accessoire (Accessoire 4)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] │ OK : Ajout de l'accessoire (Accessoire 4)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>Hay una incoherencia entre los tipos genéricos. Los tipos "acción" no corresponden al tipo "info". Para corregirlo, modifique los tipos genéricos del accesorio manteniendo la coherencia entre los tipos acción e info.

<pre><code>----
HAP Warning: Characteristic E863F129-079E-48FF-8F27-9C2605A29F52 not in required or optional characteristics for service 00000080-0000-1000-8000-0026BB765291. Adding anyway.
----</code></pre>

>Este aviso se puede ignorar.

<pre><code>----
sh: 1: homebridge: not found
----</code></pre>

>Las dependencias de Homebridge no están instaladas o faltan archivos. Haga clic en "Reiniciar"

![dependances-homebridge](../images/dependances-homebridge.png)

<pre><code>----
[12/25/2026, 4:10:00 AM] [Jeedom] [INFO] [Commande de Matter] Nom:Volet salon(d1383075-0a3a-4bd7-bc78-4d8510e04a62):40%
[12/25/2026, 4:10:01 AM] [Jeedom] [INFO] [Commande envoyée à Matter] Cause de modif: "Etat" (1796) Envoi position:40% dans Volet salon
----</code></pre>

>La primera línea es una petición procedente de una aplicación Matter. La segunda es un estado de Jeedom enviado a Matter, con el comando de Jeedom que lo ha provocado y su ID.

<pre><code>----
[12/25/2026, 4:10:00 AM] [Jeedom] [INFO] [Matter] Lampe bureau : état remis à jour (onOff, levelControl)
----</code></pre>

>El estado de la lámpara había cambiado mientras el demonio estaba parado: se corrigió al iniciar.


Ejemplos de configuración
=========================

Iluminación
-------

Tipo de accesorio: Dimmer 2 de Fibaro (Z-Wave)

![lumiere](../images/lumiere.png)

Tipo de accesorio: Doble contacto de Nodon (EnOcean)

![lumiere-2](../images/lumiere-2.png)

Si se usan los dos contactos, copie los tipos genéricos de On-1 a On-2, de Off-1 a Off-2 y de Etat-1 a Etat-2.

**Ejemplo de luz simple con 3 comandos: info de estado binario (0 o 1)/botón encender/botón apagar:**

|Tipo genérico|A qué comando aplicarlo|
|--------------|-----------------------------|
|Info/Estado de Luz|Al comando info que indica el estado binario de la luz<br/>0 = Apagado<br/> 1 = Encendido|  
|Action/Botón de Encendido de luz|Al comando que enciende la luz|
|Action/Botón de Apagado de luz|Al comando que apaga la luz|

<br/>
**Ejemplo de luz regulable (estado y brillo separados):**

|Tipo genérico|A qué comando aplicarlo|
|--------------|-----------------------------|
|Info/Estado de Luz|Al comando info que indica el estado binario de la luz<br/>0 = Apagado<br/> 1 = Encendido<br/>**¡Este tipo genérico DEBE usarse; si no, su dispositivo no se considerará una luz!**|
|Info/Brillo de la luz|Al comando info que indica el valor del brillo|
|Action/Control deslizante de luz|Al comando de acción que varía el brillo|
|Action/Botón de Encendido de luz|Al comando que enciende la luz|
|Action/Botón de Apagado de luz|Al comando que apaga la luz|

<br/>
**Ejemplo de luz regulable, con un solo comando que da el estado y el brillo:**

|Tipo genérico|A qué comando aplicarlo|
|--------------|-----------------------------|
|Info/Estado de Luz|Al comando info que indica el valor del brillo, que también indica si está encendida:<br/>0 = Apagado<br/> distinto de 0 = Encendido<br/>**¡Este tipo genérico DEBE usarse; si no, su dispositivo no se considerará una luz!**|
|Action/Control deslizante de luz|Al comando de acción que varía el brillo|
|Action/Botón de Encendido de luz|Al comando que enciende la luz|
|Action/Botón de Apagado de luz|Al comando que apaga la luz|

Temperatura e higrometría
---------------------------

Tipo de accesorio: Sonda Oregon (RFXCOM) y Xiaomi Aqara

![temperature](../images/temperature.png)

Detector de apertura
----------------------

Tipo de accesorio: Detector Fibaro (Z-Wave)

### Ventana #

![fenetre](../images/fenetre.png)

Si se usa un sensor de temperatura, ponga "Info/Temperatura" en el comando Temperatura.

### Puerta #

![porte](../images/porte.png)

Si se usa un sensor de temperatura, ponga "Info/Temperatura" en el comando Temperatura.

Detector de fugas
------------------

Tipo de accesorio: Detector Fibaro (Z-Wave)

![fuite](../images/fuite.png)

Detector de humo
--------------------

Tipo de accesorio: Detector Fibaro (Z-Wave)

![fumee](../images/fumee.png)

Persianas enrollables
----------------- 

Tipo de accesorio: Fibaro FGR-222 (Z-Wave)

![volet](../images/volet.png)

Puerta de garaje
-----------------

Tipo de accesorio: Aeotec - Controlador de puerta de garaje (GEN5) (Z-Wave)

![garage](../images/garage.png)

Interruptor programable
-----------------------

### Interruptor programable multivalor #

Tipo de accesorio: NODON Interruptor de pared Z-Wave Plus

![bouton](../images/bouton.png)

La tabla anterior indica los valores que devuelve el interruptor para cada tipo de pulsación. Hay que copiar esos valores en los parámetros del complemento.

![tg-inter](../images/tg-inter.png)

Este es el resultado en la app Casa:

![inter01](../images/inter01.png)
![inter02](../images/inter02.png)

Tipo de accesorio: Botón simple Click Xiaomi Aqara

![bouton-xiaomi](../images/bouton-xiaomi.png)

### Interruptor programable binario #

Este tipo genérico tiene 3 opciones (clic simple, clic largo y doble clic). El accesorio debe tener un comando info por tipo genérico. Este comando debe ser binario.

Tipo de accesorio: NODON Interruptor de pared EnOcean

El interruptor EnOcean de NODON tiene 4 informaciones (bt1, bt2, bt3 y bt4). Cada una es de tipo binario:

![enocean](../images/enocean.png)

Estos son los parámetros de este accesorio:

![tg-bouton02](../images/tg-bouton02.png)

Homebridge creará 1 accesorio con 4 botones:

![bt01](../images/bt01.png)

Tipo de accesorio: EDISIO interruptor de 4 botones:

Este accesorio tiene 2 acciones por botón, pero con 2 ID binarios distintos (1 ID por acción).

![edisio](../images/edisio.png)

Estos son los parámetros de este accesorio:

![edisio02](../images/edisio02.png)

Homebridge creará 1 accesorio con 4 botones y 2 acciones por botón:

![edisio03](../images/edisio03.png)

Botón pulsador
------------------------------------------------

Este tipo genérico lo usan los accesorios que no necesitan retorno de estado. El botón pulsador es el ejemplo perfecto.
En este ejemplo, una simple pulsación del botón lanza un script (con el complemento Script).

El botón pulsador se creará con el complemento Virtual.

![BP](../images/bp.png)

Estos son los parámetros de este accesorio:

![TGBP](../images/tgbp.png)

En la app Casa, el botón pulsador se representa como un interruptor. Al tocarlo se lanza el script y el interruptor vuelve a OFF (0) solo.

>Los comandos de cámara (acercar, alejar, arriba, abajo, izquierda, derecha, preajustes) y los Acción/Genérico (de tipo "Por defecto") se crean automáticamente como botones pulsadores.

Virtual
--------

Tipo de accesorio: Interruptor biestable con el complemento Virtual

![virtuel](../images/virtuel.png)

![virtuel-tg](../images/virtuel-tg.png)

Cámara
------

Homebridge admite las cámaras.

![camera2.](../images/camera2.png)

Al tocar la captura de la cámara deseada, ¡se muestra a pantalla completa y en directo!

![camera3](../images/camera3.png)

Según la configuración del hardware, la calidad de la transmisión puede variar. Por ejemplo, en un NUC gen7 core i7, ¡es casi en directo! La latencia es muy baja.

### Notificación con foto #
Las cámaras pueden mostrar una notificación cuando un sensor de presencia detecta un movimiento.

![notif](../images/notif.jpg)

**Antes de iOS 13**: la cámara y el sensor tenían que estar configurados en la misma habitación y las notificaciones del sensor debían estar activadas.

**Desde iOS 13**: el sensor de movimiento debe formar parte del mismo dispositivo. Para sortear este problema, hay que:
1. Añadir *"motion":true,* en el **JSON de su cámara** como en el ejemplo (esto creará un detector de movimiento y un interruptor "virtuales" en su cámara. Al accionar el interruptor, se activa el detector integrado en la cámara).
2. Crear una **automatización** en Casa que active el interruptor de la cámara cuando se active su detector de movimiento de Jeedom.
3. **Activar las notificaciones** en la cámara (rueda dentada > Notificaciones).
4. Haga que se active su detector de movimiento de Jeedom: recibirá una notificación

<pre><code>
{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Salon",
	 "motion":true,
         "videoConfig":{
            [...]
         }
      }
   ]
}
</code></pre>

> Más información (en inglés) aquí: [Wiki Homebridge-Camera-FFMPEG](https://sunoo.github.io/homebridge-camera-ffmpeg/automation/switch.html)

### Ejemplos de configuración #

Las cámaras descritas a continuación se han probado, por lo que funcionan en Homebridge.

Las cámaras se integran con el botón rojo "Plataforma Homebridge adicional".

![plateforme-hb](../images/plateforme-hb.png)

Después bastará con añadir las cámaras configuradas desde el menú "Casa" de la app "Casa": toque el botón "+" y luego "Añadir accesorio". Escanee el código PIN Homebridge del complemento y seleccione la cámara que quiere añadir (atención: no hay que escanear el código QR, o aparecerá el mensaje "Accesorio ya añadido" y no será posible añadirla).

>Desde homebridge-camera-ffmpeg > 2.0.0, las cámaras se añaden automáticamente: ¡ya no hace falta añadirlas manualmente!

### Foscam C1 #

>Esta cámara da problemas por un tamaño de píxel no conforme, por lo que es casi imposible hacerla funcionar correctamente: ¡no se recomienda!

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Salon",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:554/videoMain",
            "stillImageSource":"-i http://192.168.1.121:88/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30,
            "vcodec": "h264"
         }
      }
   ]
}</code></pre>

Sustituya xxx.xxx.xxx.xxx por la dirección IP de la cámara, login por el usuario de la cámara y password por la contraseña de la cámara.

### Foscam C1 V2 #

>Esta cámara da problemas por un tamaño de píxel no conforme, por lo que es casi imposible hacerla funcionar correctamente: ¡no se recomienda!

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Su nombre",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:Portrtsp/videoMain",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:Port/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30
         }
      }
   ]
}</code></pre>

Sustituya xxx.xxx.xxx.xxx por la dirección IP de la cámara, login por el usuario de la cámara y password por la contraseña de la cámara.

### Foscam FI9821P #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"su nombre",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:Port/videoMain",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:Port/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30
         }
      }
   ]
}</code></pre>

Sustituya xxx.xxx.xxx.xxx por la dirección IP de la cámara, login por el usuario de la cámara y password por la contraseña de la cámara.

### Foscam FI9803 V3 #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Su nombre",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:Portrtsp/videoMain",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:Port/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30
         }
      }
   ]
}</code></pre>

### wanscam rtsp HW0043 #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Arrière",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:554/1",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx/web/tmpfs/snap.jpg",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30,
            "vcodec": "h264"
         }
      }
   ]
}</code></pre>

Sustituya xxx.xxx.xxx.xxx por la dirección IP de la cámara, login por el usuario de la cámara y password por la contraseña de la cámara.

### Dlink DCS-5020L #

<pre><code>{
  "platform": "Camera-ffmpeg",
  "cameras": [
	{
	  "name": "Camera Cellier",
	  "videoConfig": {
		"source": "-f mjpeg -i http://login:password@xxx.xxx.xxx.xxx/mjpeg.cgi",
		"stillImageSource": "-f mjpeg -i http://login:password@xxx.xxx.xxx.xxx/image/jpeg.cgi",
		"maxStreams": 2,
		"maxWidth": 640,
		"maxHeight": 480,
		"maxFPS": 30,
            "vcodec": "h264"
	  }
	}
  ]
}
</code></pre>

Sustituya xxx.xxx.xxx.xxx por la dirección IP de la cámara, login por el usuario de la cámara y password por la contraseña de la cámara.

### DCS-932L #

<pre><code> {
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera Garage1",
         "videoConfig":{
            "source":"-i http://login:password@xxx.xxx.xxx.xxx:port/video.cgi",
 "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:port/image.jpg",
           "maxStreams":5,
     "maxWidth": 1280,
      	"maxHeight": 720,
"vcodec": "h264_omx",
            "maxFPS":30
         }
      }
   ] 
} 
</code></pre>

Sustituya xxx.xxx.xxx.xxx por la dirección IP de la cámara, login por el usuario de la cámara y password por la contraseña de la cámara. Gracias a gui59169 por la integración de esta cámara.

###  Synology Surveillance Station #

<pre><code> {
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Salon",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:554/Sms=CAMID.unicast",
            "stillImageSource":"-rtsp_transport tcp -i rtsp://login:password@IP:554/Sms=CAMID.unicast -updatefirst",
            "maxStreams":2,
            "maxWidth":2688,
            "maxHeight":1520,
            "maxFPS":20,
            "vcodec": "h264"
         }
      }
   ]
}
</code></pre>

Sustituya xxx.xxx.xxx.xxx por la dirección IP de la cámara, login por el usuario de la cámara y password por la contraseña de la cámara. Gracias a mguyard por la integración de esta cámara.

En Surveillance Station, haga clic derecho en la cámara y elija "Share streaming Path"

### Netatmo Welcome #

Esta cámara será oficialmente compatible con HomeKit a lo largo de 2018.
No obstante, es posible integrarla en Homebridge.

<pre><code>{
  "platform": "Camera-ffmpeg",
  "cameras": [
		{
		"name": "Camera Name",
	  "videoConfig": {
			"source": "-i http://xxx.xxx.xxx.xxx/Local_Access_Key/live/files/high/index.m3u8",
			"stillImageSource": "-i http://xxx.xxx.xxx.xxx/Local_Access_Key/live/snapshot_720.jpg",
		"maxStreams": 2,
     "maxWidth": 1280,
      	"maxHeight": 720,
			"maxFPS": 30
			}
		}
	]
}</code></pre>


Sustituya xxx.xxx.xxx.xxx por la dirección IP de la cámara y Local_Access_Key -> véase en el complemento Camera la URL de captura /Local_Access_Key/live/snapshot_720.jpg.

![camera](../images/camera.png)

### Configurar varias cámaras (o plataformas) #

Para configurar varias plataformas, basta con poner cada configuración en su propio bloque (*Añadir una plataforma*).
Para configurar varias cámaras, hay que ponerlas en la matriz "**cameras**" separadas por una coma (o, para simplificar, en una nueva platform: "Camera-ffmpeg"; se fusionarán automáticamente).

<pre><code>{
  "platform": "Camera-ffmpeg",
  "cameras": [
	{
	  "name": "Cellier 1",
	  "videoConfig": {
		"source": "-f mjpeg -i http://login:password@adresseIP/mjpeg.cgi",
		"stillImageSource": "-f mjpeg -i http://login:password@adresseIP/image/jpeg.cgi",
		"maxStreams": 2,
		"maxWidth": 640,
		"maxHeight": 480,
		"maxFPS": 30,
            "vcodec": "h264"
	  }
	},{
	  "name": "Salon 1",
	  "videoConfig": {
		"source": "-i http://adresseip/xxxxxxx/live/files/high/index.m3u8",
		"stillImageSource": "-i http://adresseIP/xxxxxx/live/snapshot_720.jpg",
		"maxStreams": 2,
     "maxWidth": 1280,
      	"maxHeight": 720,
			"maxFPS": 30
	  }
	}
  ]
}</code></pre>

Y, en otro bloque:

<pre><code>{
    "platform": "Alexa",
    "name": "Alexa",
    "username": "....",
    "password": "...."
}</code></pre>

**Esto también vale para cualquier otra plataforma, como el termostato NEST, Alexa o Google Smart Home, por ejemplo.**

### Migración de las cámaras a homebridge-camera-ffmpeg > 2.0.0 #

Desde la última versión del complemento homebridge-camera-ffmpeg, las cámaras aparecen automáticamente en Casa sin tener que añadirlas manualmente. No obstante, si ya las había añadido manualmente, tendrá duplicados. Este es el procedimiento para detectar la cámara antigua y eliminarla de Casa:

![ProcedureMigrationCameras](../images/migrationCameras.png)

(este procedimiento también aparece en la configuración de Homebridge si el demonio está en marcha y aún no ha hecho clic en "J'ai fait ces modifications, merci!")


Estación meteorológica NETATMO
---------------------

Tipos de accesorio: Módulo interior, módulo exterior y módulo interior adicional.

### Módulo interior #

![netatmo-1](../images/netatmo-1.png)

### Módulo exterior #

![netatmo-2](../images/netatmo-2.png)

### Módulo interior adicional #

![netatmo-3](../images/netatmo-3.png)

Representación gráfica en Casa:

![netatmo-4](../images/netatmo-4.png)

Representación gráfica en Eve con las curvas:

![netatmo-5](../images/netatmo-5.png)

Tipo genérico Info/Genérico
---------------------

El tipo genérico "Info/Genérico" permite mostrar en Homebridge cualquier valor "info" de cualquier tipo. **En este capítulo se describen algunos ejemplos.**

**La información que se envía a Homebridge no debe superar los 64 caracteres.**

>**Solo la app Elgato Eve es compatible con este tipo genérico. Los dispositivos que usan este tipo genérico no aparecerán en la app Casa de Apple.**

>**Las interacciones con Siri y las automatizaciones no son posibles con este tipo genérico**

>**No es posible cambiar el nombre del accesorio**


![custom-2](../images/custom-2.png)


### Uso con el complemento Vigilance Météo #

![custom-7](../images/custom-7.png)

![custom-6](../images/custom-6.png)

Complementos específicos
===================

Complemento "Thermostat"
---------------------

>Para configurar el complemento "Thermostat", consulte su documentación en: (https://doc.jeedom.com/es_ES/plugins/wellness/thermostat/).

### Configuración #

Hay que configurar los modos "Calefacción", "Refrigeración", "Apagado" y "Auto": asigne un modo del complemento "Thermostat" a cada modo de HomeKit.

Para "Apagado", se propone automáticamente el comando cuyo nombre significa parada (Off, Arrêt, Éteint, Stop…); se puede elegir otro. Sin comando para "Apagado", "Apagado" en Casa no hace nada (se escribe un aviso en el registro).

>Estos ajustes también valen para Matter: solo se aceptan los modos configurados. En Matter, el modo Auto solo existe para los termostatos HC.

La línea "Auto" ofrece tres opciones:
* **Reenviar la consigna** (por defecto): "Auto" en Casa vuelve a enviar la consigna actual, lo que devuelve el complemento Thermostat al modo "Aucun" (ninguno) (véase **E** más abajo).
* **Ocultar**: "Auto" ya no aparece en Casa (útil para un aire acondicionado sin modo automático).
* **Un comando de modo**: "Auto" en Casa ejecuta ese comando (por ejemplo, el modo Auto de un aire acondicionado). Un comando llamado Auto, Automatique… se propone automáticamente.

![thermostat](../images/thermostat.png)


### Presentación #

![thermostat1](../images/thermostat1.png)

* **A**: Temperatura objetivo o consigna: temperatura enviada al complemento Thermostat (pasa a modo Auto en Casa y Eve / modo "Aucun" en el widget Thermostat)
* **B**: Temperatura ambiente: temperatura de referencia para el complemento Thermostat.
* **C**: Comando de modificación de la consigna A: aumentar o disminuir la temperatura con el control deslizante. Esto también modifica el modo de calefacción E, que pasa a AUCUN en el dashboard de Jeedom.
* **D**: Estado del termostato devuelto por el complemento Thermostat: Parado (o Desactivado o Apagado) (círculo verde en Casa) / Calefacción (círculo naranja en Casa) / Climatización (círculo azul en Casa).

* **E**: Modo Auto (en Casa o Eve): por defecto, corresponde al modo "Aucun" en Jeedom, en el que el complemento Thermostat decide qué hacer según la temperatura que se le envía. Este modo permite ajustar una temperatura objetivo con el control deslizante C. También puede ejecutar un comando u ocultarse (línea "Auto" de la configuración del termostato en el complemento Homebridge)

* **F**: Modo Clima / Enfriar: modo personalizado asociado manualmente en la configuración del termostato en el complemento Homebridge. Permite lanzar el modo asociado en el complemento Thermostat. (Vuelve al modo AUTO si se indica una temperatura objetivo)

* **G**: Modo Calefacción / Calentar: modo personalizado asociado manualmente en la configuración del termostato en el complemento Homebridge. Permite lanzar el modo asociado en el complemento Thermostat. (Vuelve al modo AUTO si se indica una temperatura objetivo)

* **H**: Apagado / Off: permite apagar el termostato (comando elegido en la línea "Apagado" de la configuración del termostato en el complemento Homebridge).
* **I**: Bloqueo/Protección infantil (solo en Eve): permite bloquear el termostato. (modificado)

### Uso #

Al tocar "CALOR" o "Calentar", se activa el modo asociado del termostato. Lo mismo con "FRÍO" o "Enfriar".

Complemento "Alarme" (alarma)
---------------

>La función de alarma en Homebridge solo es compatible (por ahora) con el complemento Jeedom "Alarme". Para configurar el complemento "Alarme", consulte su documentación en: https://jeedom.github.io/plugin-alarm/fr_FR/.

**Este modo funciona con la app Casa de Apple y con la de Elgato Eve.**

### Configuración #

En HomeKit, la función de alarma tiene 4 modos: "Desactivada", "Noche", "Fuera de casa" y "Domicilio".

![alarme](../images/alarme.png)
![alarmeeve](../images/alarmeeve.png)

El modo "Desactivada" inhibe todos los modos de alarma del complemento "Alarme". Se ejecutan las acciones de la pestaña "Désactivation OK" (según el modo del que se sale).

![inhibe](../images/inhibe.png)

Los otros 3 modos se definen en la configuración del complemento Homebridge.


![configalarme](../images/configalarme.png)


>El "Modo Jeedom" corresponde a los modos del complemento "Alarme".

![modealarme](../images/modealarme.png)

Basta con asignar el "Modo Jeedom" al modo Homebridge elegido.

### Uso #

Basta con tocar el icono "Alarma" en la app Casa.

![iconealarme](../images/iconealarme.png)

Y seleccionar el modo.

![selmodealarme](../images/selmodealarme.png)

La alarma está activada.

En el dashboard:

![alarmeactive](../images/alarmeactive.png)

En la app Casa:

![alarmeactive2](../images/alarmeactive2.png)

Para desactivarla, basta con seleccionar "Desactivada". Se ejecutarán las acciones definidas en la parte "Désactivation OK" del complemento "Alarme".

![desactivationok](../images/desactivationok.png)

Si se dispara la alarma, aparece una notificación en el teléfono.

![alarmedeclanchee](../images/alarmedeclanchee.png)
![reinitialiseralarme](../images/reinitialiseralarme.png)

Para desarmarla, toque el icono "Alarma" y seleccione "Desactivada".


Se ejecutarán las acciones definidas en la parte "Réinitialisation" del complemento "Alarme".

![reinitialisation](../images/reinitialisation.png)


Complemento "Météo" (tiempo)
---------------

El complemento del tiempo es compatible con las apps Casa y Eve. Sin embargo, Casa (y Matter) solo muestra la temperatura y la humedad. En Eve está disponible toda la información.

![config-meteo](../images/config-meteo.png)

Para activar el complemento del tiempo, basta con marcar la casilla "Enviar a Homebridge". La configuración se hace sola.

![meteo-eve](../images/meteo-eve.png)
![meteo-home](../images/meteo-home.png)

Complemento "Mode"
---------------------

El complemento Mode lo configura automáticamente el complemento.
![mode](../images/mode.png)

En la app Casa, los modos se representan con interruptores (enchufes en Matter).

![modehk](../images/modehk.png)

Para activar un modo, basta con poner en ON el interruptor del modo deseado. El interruptor del modo anterior pasa automáticamente a OFF. Al poner un modo activo en OFF, el modo anterior vuelve a ON.

Los modos funcionan con Siri. En el ejemplo anterior, los nombres de los modos son los siguientes:

* **1**: Je suis présent (Estoy en casa).
* **2**: Je suis absent (Estoy fuera).
* **3**: Nuit (Noche).

El complemento añade automáticamente la palabra "mode" delante. Los interruptores quedan así:
* **1**: Mode je suis présent.
* **2**: Mode je suis absent.
* **3**: Mode nuit.

Si el nombre original del modo ya contiene la palabra "mode" (o "modo" en español), no se añade.

Para activar el modo "je suis absent", hay que pedírselo a Siri (aquí en francés): "Dis Siri, Active le mode je suis absent".

![modesiri](../images/modesiri.png)

>Algunos modos no funcionan con Siri, como un modo Noche o un modo Día. Si pide a Siri que active el modo noche, activará Night Shift. Puede sortearlo pidiéndolo de forma explícita: "Oye Siri, activa el interruptor Modo Noche", o asociando el interruptor a la escena "Buenas noches".


Registro de cambios
=========
[Ver aquí](changelog)
