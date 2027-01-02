---
layout: default
lang: es_ES
title: Complemento Homebridge - Changelog
description: Changelog del complemento Homebridge
---
Si no se indica nada, probablemente se trate de una pequeña actualización de ortografía, traducción, seguridad, paquete Homebridge, biblioteca o compatibilidad con Jeedom V4

Registro de cambios
=========

En beta
----------

**Novedades:**

- Habitaciones en vista de lista: una línea por habitación, con el número de dispositivos y escenarios enviados, los dispositivos con errores o por comprobar, y filtros (por comprobar, habilitadas, deshabilitadas).
- Habitaciones en vista de tarjetas: el número de dispositivos y escenarios enviados aparece escrito, las insignias indican cuántos dispositivos tienen errores o están por comprobar, y las habitaciones deshabilitadas están en gris. Los filtros están en las dos vistas.
- Gráficos en Eve: ya son estables, la opción ya no está en alpha.
- Gráficos en Eve: un equipo con varios sensores (movimiento y luminosidad, puerta y temperatura, interruptor y potencia...) muestra todos sus gráficos, y ya no solo el del primer sensor.
- Gráficos en Eve: las puertas y ventanas muestran cuánto tiempo han estado abiertas y cerradas en total.
- Gráficos en Eve: las luces, los interruptores y los escenarios muestran cuánto tiempo llevan encendidos o, si están apagados, su último uso.
- Gráficos en Eve: los termostatos simples muestran cuándo están en marcha. Eve lo llama «posición de la válvula»: 100 % en marcha, 0 % parado.

**Correcciones:**

- Habitaciones en vista de lista: las advertencias y los errores del último inicio vuelven a verse.
- El número de dispositivos y escenarios enviados, por habitación, ya no cuenta los que están desactivados en Jeedom.
- **Escenarios: los de una habitación deshabilitada para Homebridge ya no se envían**, igual que los dispositivos. Por lo tanto, desaparecen de Casa, junto con sus automatizaciones. Para conservarlos, habilite su habitación antes de actualizar.
- La batería de un dispositivo fuera de línea conserva su último nivel conocido en Casa, en lugar de mostrar 0 %.
- Gráficos en Eve: el consumo es más preciso, y un valor ausente, negativo o muy alto ya no da una medida falsa.
- Gráficos en Eve: la última apertura y el número de aperturas de una puerta o ventana ya no cambian cuando el sensor vuelve a enviar el mismo estado. Una fecha incorrecta ya guardada se corrige si Jeedom conoce la correcta, pero no el número de aperturas.
- Gráficos en Eve: el historial se puede leer en cuanto arranca Homebridge. A veces había que esperar 10 minutos.
- Gráficos en Eve: cambiar el nombre de un equipo ya no hace perder su historial, y dos equipos con el mismo nombre tienen cada uno el suyo. Si varios de sus equipos tienen el mismo nombre, su historial estaba mezclado: vuelve a empezar desde cero.
- El registro ya no se llena de advertencias «Configured Name» al iniciar para los botones, los timbres y los modos.
- Homebridge utiliza unos 100 MB menos de memoria, y los gráficos en Eve escriben en el disco con mucha menos frecuencia. Las dependencias deben reinstalarse después de actualizar el plugin.

28-12-2026
----------

**Novedades:**

- En cada inicio, un historial guarda lo que ha cambiado y puede afectar a Homebridge: accesorios añadidos, retirados o recreados en Casa, tipos genéricos, ajustes, configuración y versiones. Está en DebugInfo y en el registro *homebridge_historique*.
- Actualización de Homebridge (2.6.0): las dependencias deben reinstalarse después de actualizar el complemento.

**Correcciones:**

- Un dispositivo que provoca un error al iniciar ya no impide que los demás funcionen. Se deja de lado y su error se muestra en rojo en la ventana de su habitación. Si ya estaba en Casa, permanece allí «Sin respuesta» hasta que se corrija: conserva su habitación y sus automatizaciones.
- Persianas con un estado binario (abierta / cerrada): Casa vuelve a seguir la posición cuando la persiana se mueve desde Jeedom.
- Interruptores programables: las pulsaciones dobles y largas ya no se toman por pulsaciones simples. Un botón «Multi-valor» nunca configurado usa los valores predeterminados (0 simple, 1 doble, 2 larga).
- Timbre: ya no suena una segunda vez cuando su estado vuelve a 0.
- Válvulas: la duración ajustada en Casa se envía ahora a Jeedom (*Action/Válvula genérica Duración*).
- Altavoces: el silencio sigue el estado de Jeedom, y silenciar ya no actúa sobre el volumen cuando existe un comando para ello.
- Termostatos HC: cuando una escena ajusta las dos consignas a la vez, Jeedom recibe ahora ambas.
- Lámparas: cuando una escena ajusta el brillo y la temperatura de color a la vez, Jeedom recibe ahora ambos. Lo mismo ocurre con las dos inclinaciones de una persiana.
- Lámparas: tras ajustar el brillo en Casa, los cambios hechos después desde Jeedom vuelven a llegar a Casa. Bastaba una sola lámpara con iluminación adaptativa para bloquearlos en todas.
- La advertencia «Nombre cambiado» ya no aparece por error cuando un escenario tiene el mismo número que un dispositivo renombrado.

**Idiomas:**

- La documentación y el changelog existen ahora en inglés, alemán, español, italiano y portugués, y se abren en el idioma de Jeedom.
- Traducciones del complemento corregidas en estos cinco idiomas. En italiano, la página de configuración y la ventana de las habitaciones vuelven a funcionar.

23-12-2026
----------

- Página Salud de Jeedom: un simple aviso (accesorios cerca del límite, cambios por aplicar…) ya no pone el complemento en NOK. Solo lo hacen los problemas reales (demonio parado, más de 149 accesorios, fallo de las dependencias…).
- Tras guardar una habitación, el complemento ya no pide reiniciar el demonio por un dispositivo sin apodo.
- El complemento ya no pide reiniciar el demonio cuando solo ha cambiado el valor de un comando (una hora de salida del sol, por ejemplo).
- Registro del complemento en debug: los detalles de la sincronización ya no se repiten cada vez que Homebridge vuelve a leer un dispositivo.

22-12-2026
----------

**Seguridad:**

- **IMPORTANTE**: la autenticación de la interfaz Config-UI-X está ahora siempre activa (se ha eliminado la opción para desactivarla). Si la había desactivado, la interfaz le pedirá iniciar sesión: por defecto admin / admin si nunca ha creado una cuenta. **Cambie esta contraseña** (Config-UI-X > menú de tres puntos arriba a la derecha > Cuentas de usuario).
- El pequeño servidor de Homebridge que recibe los ajustes de Jeedom (nivel de registro) solo acepta ya las peticiones de Jeedom, en la misma máquina (127.0.0.1) y con la clave API del complemento. Antes, cualquier aparato de la red podía cambiar el nivel de registro de Homebridge.
- La clave API usada por Homebridge ya no aparece en el registro cuando no se puede acceder a Jeedom, ni en la página de información del complemento (claves de los dispositivos hkControl).
- El nombre de un complemento que se va a instalar se comprueba ahora antes de pasarlo a npm.

**Conexión entre Homebridge y Jeedom:**

- Homebridge accede ahora a Jeedom por 127.0.0.1 (misma máquina) en lugar de su dirección de red: ya no hay problema si cambia la dirección IP de Jeedom. Si ha modificado las IP de la lista blanca de Jeedom (Ajustes > Sistema > Configuración > Seguridad), compruebe que 127.0.0.1 sigue figurando en ella (es así por defecto).
- Si Homebridge no consigue acceder a Jeedom por 127.0.0.1, el registro explica por qué: 127.0.0.1 no está en la lista blanca de IP, o el acceso interno de Jeedom está en https (no compatible: vuelva a ponerlo en http).
- Si se regenera la clave API del complemento en Jeedom, reinicie el demonio (un mensaje lo indica en el registro).

**Página de configuración del complemento:**

- Página reorganizada: estado de la conexión arriba, emparejamiento, opciones, herramientas, y las acciones de solución de problemas agrupadas en una sección plegable.
- Se ve si el puente está añadido en la app Casa, y el estado de la parte superior de la página se actualiza solo (ya no hace falta refrescar).
- El banner superior muestra todos los problemas detectados, con un botón para corregirlos cuando es posible: demasiados accesorios para HomeKit (149 como máximo), demonio que se reinicia en bucle, cambios aún no aplicados (hay que reiniciar el demonio), avahi parado, errores recientes en los registros… Unas etiquetas resumen el estado (tiempo de respuesta, número de accesorios con un indicador) y las versiones de Homebridge, Config-UI-X, Node.js y homebridge-jeedom.
- Estos controles también aparecen en la página Salud de Jeedom (con una nueva línea «Acceso interno a Jeedom») y en DebugInfo.
- Dispositivo renombrado: el banner avisa antes de reiniciar el demonio de que el accesorio se volverá a crear en Casa (habrá que colocarlo en su habitación y comprobar las automatizaciones), y propone poner el nombre antiguo como apodo para evitarlo. El registro de creación también lo indica.
- Botones de solución de problemas (Reparar, Reinstalar…): la confirmación explica qué va a ocurrir y qué hacer antes y después. Tras una reparación, conserve el nuevo nombre del puente («… Repaired xx»): evita que el iPhone confunda el puente nuevo con el antiguo.
- Plataformas y accesorios adicionales: un solo botón *Plataformas y accesorios* y una ventana con dos pestañas, y cada configuración en su propio bloque, comprobado mientras se escribe (ya no hace falta separarlas con «&#124;», y un «&#124;» en una contraseña o una dirección ya no da problemas). Sus configuraciones actuales se recuperan automáticamente.
- Complementos para Homebridge: nueva ventana. Se busca un complemento antes de instalarlo (versión, descripción, enlaces npm y GitHub, compatibilidad con su instalación), los complementos instalados se presentan en tarjetas con *Actualizar* y *Desinstalar*, y las actualizaciones disponibles se comprueban al abrir. Al desinstalar, se puede eliminar al mismo tiempo la configuración que usaba el complemento. Los que ofrecen un formulario se configuran directamente en Config-UI-X (botón *Configurar*).
- DebugInfo: resumen arriba, categorías desplegables y con colores, filtro por dispositivo y botón «Copiar para el foro». Ya no se muestran las contraseñas, el PIN ni las claves.

**Habitaciones y dispositivos:**

- Ventana de una habitación rediseñada: una tarjeta por dispositivo con sus familias de tipos genéricos y los avisos del último inicio, búsqueda y filtro, y un solo botón Guardar; después, *Reiniciar el demonio* para ver los nuevos avisos.
- En esta ventana, el menú de tipos genéricos sugiere los que corresponden al comando en las familias del dispositivo, las acciones muestran el nombre del estado al que están vinculadas, y el apodo se modifica directamente en la cabecera de la tarjeta (el aviso de recreación solo aparece si realmente se cambia el nombre).
- Aparece un consejo cuando una acción y su estado no tienen tipos de la misma familia, o cuando, en un dispositivo con varios interruptores, una acción On u Off no está vinculada a ningún estado (el aviso al iniciar también lo dice claramente, en lugar de «Pas de type générique»).
- Página del complemento: un distintivo rojo (error) o naranja (aviso) en las habitaciones que tienen dispositivos por comprobar tras el último inicio del demonio. En la ventana de una habitación, los dispositivos con error aparecen en rojo.
- Corrección: al abrir una segunda habitación en el complemento, su ventana de configuración dejaba de funcionar correctamente (error JavaScript).

**Accesorios:**

- Potencia eléctrica (Eve): una potencia negativa (inyección solar) o superior a 65 kW se muestra ahora correctamente. El nivel sonoro (dB) ya no está limitado a 255.
- Identificar un accesorio ya no provoca dos notificaciones cuando la identificación se detiene antes.
- Termostato: los modos Apagado y Auto propuestos automáticamente en la ventana de la habitación se aplican aunque no se guarde.
- Alarma y termostato: un modo que se deja en «Ninguno» (Domicilio, Noche, Climatizador…) ya no se señala como aviso, simplemente no aparece en Casa.
- Calidad del aire (índice personalizable): los umbrales también se tienen en cuenta cuando el comando es un texto que contiene un número, y el aviso al iniciar explica mejor lo que falta.

**Instalación:**

- Si el paquete Homebridge ya se ha actualizado a mano a una versión más reciente, la instalación de las dependencias lo conserva en lugar de fallar.
- Jeedom en un contenedor Docker sin systemd (en particular NAS): las dependencias se instalan de nuevo y el demonio se inicia, se para y muestra su estado correctamente.

19-12-2026
----------

- Actualización del paquete Homebridge a 2.0.30

04-12-2026
----------
- Actualización de Homebridge (2.5.1): correcciones de estabilidad.
- Actualización del paquete Homebridge (2.0.28): NodeJS 26.14 (usado solo por Homebridge) e interfaz Homebridge (Config-UI-X 5.30.2). El paquete ya no borra la lista de complementos de Homebridge si su archivo está dañado (corte de luz durante una actualización, por ejemplo).

17-11-2026 (Solo las dependencias)
-------
- **Portones / garajes con botón de conmutación**: ya no hay impulso cuando el portón ya está en el estado solicitado. Por ejemplo, «Oye Siri, cierra todos los portones» ya no abre un portón que está cerrado.

15-11-2026
----------
- Actualización de Config-ui-x mediante el paquete apt homebridge

13-11-2026
----------
- Actualización del paquete apt homebridge (que actualiza el NodeJS usado por Homebridge)
- eliminado el mensaje de error al actualizar nodejs

10-11-2026
----------
- **Termostatos**: nueva línea «Auto» en la personalización de los modos: reenviar la consigna (como antes, por defecto), ocultar Auto en Casa o ejecutar un comando (por ejemplo, el modo Auto de un aire acondicionado, que también usa Siri con «enciende el aire»).
- **Termostatos**: nueva línea «Apagado» en la personalización de los modos (termostato y termostato HC) para elegir el comando de parada. Se propone automáticamente según su nombre (Arrêt, Éteint, Stop, Off…, con o sin acentos ni mayúsculas). Nada cambia para los termostatos ya configurados: si «Apagado» no hacía nada en Casa, vuelva a abrir la personalización y guarde.
- **Termostatos**: aparece un aviso en el registro homebridge cuando no hay ningún comando de parada configurado («Apagado» en Casa no hace nada en ese caso).
- **Termostatos**: Casa muestra ahora si el termostato calienta o enfría incluso sin comando «Etat (HUMAIN)» (se deduce del estado y del modo).
- **Termostatos HC**: Casa muestra ahora si el termostato está encendido y si calienta o enfría (el icono se quedaba en «Apagado»).
- **Termostatos HC**: corrección de los modos Calefacción, Climatizador y Apagado, que no hacían nada.
- **Termostatos HC**: encender desde Casa en un modo (p. ej., Calefacción desde Apagado) ya no cambia a otro modo (Climatización) unos segundos después.
- **Termostatos**: Casa mostraba «Auto» cuando el modo del termostato tenía el nombre del comando de parada (p. ej., «Éteint») o un nombre con acentos: ahora se muestra el modo correcto.
- **Termostatos**: el icono ya no pasa brevemente por «Auto» al cambiar de modo (caso de los termostatos virtuales).
- **Identificar**: identificar un accesorio desde Casa (o al añadirlo) muestra una notificación con su nombre en la página de configuración del complemento.
- La página de configuración del complemento está reservada a los administradores.
- Actualización de Homebridge (2.5.0).
- Actualización del paquete Homebridge (2.0.24).
- Actualización del paquete NodeJS a la versión 26 (usado solo por Homebridge).
- Actualización de la biblioteca axios.

30-10-2026
----------
- **Luces**: migración automática (una sola vez, al actualizar) al funcionamiento Info/Estado de Luz binario + Info/Brillo de la luz: el antiguo Info/Lumière Etat (Binaire) pasa a ser Info/Estado de Luz y el antiguo Info/Lumière Etat numérico pasa a ser Info/Brillo de la luz. Los dispositivos con un Info/Lumière Etat binario y otro numérico (que aparecían como dos luces) también se migran. Los dispositivos con varias luces no se migran. El detalle está en el registro homebridge.
- **CO**: nuevo tipo genérico «Alarma CO (Homebridge)» para los detectores binarios (0 = normal, 1 = CO detectado). El tipo genérico «CO (ppm)» del core se lee ahora como un nivel en ppm (se muestra en Casa), con una alarma a partir de 50 ppm si el dispositivo no tiene alarma CO. Los comandos binarios que tenían el tipo CO pasaron automáticamente a alarma CO al actualizar.
- **Multienchufes**: la potencia, el consumo y el indicador «en uso» se asocian ahora a cada enchufe (en el orden de los comandos), si hay tantos como enchufes.
- **Multiluces**: el brillo, el color y la temperatura de color (y sus comandos) se asocian ahora a cada luz (en el orden de los comandos), si hay tantos como luces.
- Nuevo tipo genérico «**Calidad del aire (PM2.5) (Homebridge)**», que se muestra con el índice de calidad del aire. Sin índice en el dispositivo, la calidad del aire se calcula a partir del PM2.5 (norma europea).
- **Luces**: corrección del color y la temperatura de color mostrados cuando el dispositivo tiene varios.
- **Luces**: corrección de una temperatura de color no válida cuando el valor está vacío o es 0.
- **Luces**: sin mínimo/máximo en la acción de temperatura de color, se usa el rango por defecto de HomeKit.
- **Configuración del complemento**: la elección permanece visible cuando hay una interfaz guardada (aunque solo quede una), una interfaz marcada pero ausente se señala y se ignora, preselección corregida (IP interna exacta).
- **DebugInfo**: muestra la interfaz (o interfaces) que usa Homebridge.
- **Comprobación de la memoria**: ahora también funciona en contenedor (LXC, Docker), y ya no hay error «dmesg» en el registro http.error.
- Mejora de los gráficos Eve.
- Refactorización y simplificación del código.
- Actualización de la biblioteca express.
- Actualización del paquete Homebridge (2.0.22).
- **Dispositivos divididos** (multienchufes, multiluces, multirrelés…): nombre «Dispositivo - Comando» (en lugar de «/», no permitido en HomeKit) y se tiene en cuenta el apodo.

> Los dispositivos divididos (multienchufes, multiluces, multirrelés) cambian de nombre («Dispositivo - Comando» en lugar de «Dispositivo / Comando»). Por eso vuelven a la habitación por defecto de Casa: hay que recolocarlos y comprobar las automatizaciones que los usan.

22-10-2026
----------
- actualización de NodeJS a 24.22.1

28-09-2026
----------
- Nuevo tipo genérico «DOORBELL_STATE» «Estado del timbre (Homebridge)», que se aplica a un comando info de tipo binario. Cuando esta info pasa a 1 (usted debe volver a ponerla a 0 en Jeedom si es necesario), genera un evento de tipo timbre en HomeKit => se configura en la app Casa. Puede hacer sonar los HomePod de la casa y recibirá una notificación del tipo «Alguien ha llamado a la puerta» en la habitación donde haya puesto el dispositivo (que aparecerá como «No compatible» en Casa, pero es normal). ¡Esto resuelve el retraso en el inicio de los sonidos desde AirPlay 2 para el complemento homePTalk si lo usa como timbre!
- Corrección cuando se ha puesto el tipo genérico Energía y no Consumo
- Corrección de la tolerancia en los tipos genéricos Persianas/Persianas invertidas y Ventanas motorizadas al 1 %
- Corrección de un currentValue olvidado para el tipo genérico «Ventanas motorizadas» y de un estado en tiempo real en las Persianas
- Corrección de las unidades en el tipo genérico Visibilidad
- Corrección de la desactivación de HTTPS solo para el complemento homebridge-jeedom y no para los demás complementos para Homebridge
- Corrección de la doble asignación innecesaria de servicios, inicio más rápido del demonio

27-09-2026
----------
- Corrección de la exclusión de la copia de seguridad (unos 80 MB menos en su tamaño)

25-09-2026
----------
- Actualización del paquete Homebridge

16-09-2026
----------
- Corrección del videoProcessor si tenía uno configurado

11-09-2026
--------
- **Requiere Jeedom 4.6 y Debian 12**
- Paso a Homebridge 2.4.0 (versión fija) en modo APT
- Paso al modo Servicio (hb-service)
- Paso a Homebridge-Config-UI-X 5.28.0 (latest)
- Uso de un NodeJS y un NPM separados de los de Jeedom: NodeJS 24
- Ya no se reinstala el NodeJS del core al usar "Reinstalar" o "Reparar y reinstalar"
- Instalación automática de homebridge-camera-ffmpeg v4 si no hay cámaras; si las tiene, se propone una migración (necesaria para Homebridge 2).
- Eliminada una antigua migración de homebridge-camera-ffmpeg que aún podía aparecer a veces...
- Paso al advertiser AVAHI en lugar de Bonjour-HAP.
- Mejor gestión de los complementos con scope @repo/homebridge-ejemplo (pero aún no se pueden instalar/desinstalar desde "Gestionar los complementos para Homebridge", solo desde Config-ui-x)
- Comprobación de que homebridge-jeedom está presente antes de iniciar el demonio, para evitar que todos los dispositivos vuelvan a la habitación por defecto si no lo está.
- Actualización de las bibliotecas clipboard.js y de generación del código QR.
- Eliminados los binarios de homebridge y los complementos de la copia de seguridad de Jeedom (pero se conservan las configuraciones)

> Si tenía complementos adicionales en homebridge, durante la migración se conservan sus configuraciones, **PERO** si no han indicado que son compatibles con Homebridge 2, debe reinstalarlos usted mismo (con Config-UI-X o "Gestionar los complementos para homebridge"); es posible que vuelvan a la habitación por defecto o que no funcionen... Si han indicado su compatibilidad con Homebridge 2, el complemento los migrará por usted.

> ¡¡¡AÚN NO SE RECOMIENDA ACTIVAR MATTER EN CONFIG-UI-X!!! (solo tendría el puente en Matter, sin accesorios de Jeedom por ahora...)

21-08-2026
----------
> Esta es la última versión compatible con Debian 11 (sin soporte a partir del 30-08-2026) y Jeedom < 4.6
- Añadidas las columnas "Tipo del comando", "Mín./Máx. del comando" y "Ejemplo de valor" junto a la asignación de los tipos genéricos, para ver mejor qué valor da el comando info y encontrar el tipo genérico adecuado.
- Subida de nodejs a 22 y homebridge a 1.11.2

31-10-2025
----------
- Actualización Homebridge 1.11.1
- En caso de reparación, el nuevo nombre ya no contiene "_", desaconsejado en los últimos iOS
- Limpieza de los registros para quitar lo relativo a la interfaz config-ui-x en modo muy detallado
- Varios preparativos para Homebridge v2

15-07-2025
----------
- Forzar homebridge-config-ui-x a la versión 4.80.0, porque la versión 5.0.0 parece fallar sin un mensaje de error claro

07-04-2025 (solo dependencias)
----------
- Corrección de un problema de ExpressJS 5. (Breaking change, changing "query parser" to "extended")
- Corrección de un fallo cuando un color no es una cadena de caracteres (tipo genérico incorrecto)

24-03-2025
----------
- Eliminado el análisis de gpu_mem en /boot/config.txt para las RPi 4+
- Corrección como preparación para Homebridge V2

26-02-2025
----------
- Eliminada la alerta sobre si jsonRPC está activado o no en Jeedom, ya que esta clave ya no existe (sin incidencia en el resto del complemento)

21-02-2025
----------
- Homebridge 1.9.0
- Homebridge-camera-ffmpeg en v4 SI ha aceptado la ventana que se abre en la configuración de homebridge (y ha hecho lo necesario en el JSON y en Casa) (cambio de la fuente de instalación)
- Mejores traducciones

27-01-2025
----------
- Nueva versión urgente. Homebridge-camera-ffmpeg ha publicado esta noche una versión 4 que obliga a las cámaras a estar en modo "unbridged" (es decir, hay que añadir las cámaras manualmente una por una en Casa).
- Esta versión conserva la versión 3.1.4 de Homebridge-camera-ffmpeg mientras no acepte la ventana que se abre en la configuración de homebridge (y haga lo necesario en el JSON y en Casa)

22-11-2024 - Solo dependencias
----------
- Corrección del tipo genérico "Fuga de agua" para que funcione como "Inundación"

06-11-2024
----------
- Homebridge 1.8.5: ningún cambio destacable

25-09-2024
----------
- Eliminado OMX por estar obsoleto, solo queda V4L (en RPi)
- Corrección de un error que impedía actualizar la lista de complementos para homebridge instalados cuando hay una actualización de npm pendiente

24-09-2024
--------
- Más información sobre el sistema al usar el icono "Comunidad"
- Si no se encuentra un usuario adecuado para homebridge, se crea uno
- Actualización de traducciones
- Añadidos entre () en el complemento los demás complementos que podrían usar los mismos tipos genéricos (por ej. Jeemate, FreeboxOS, etc.)
- Instalación de ffmpeg-for-homebridge por separado de homebridge-camera-ffmpeg (si no, curiosamente, no instala su versión especial de ffmpeg)
- Uso forzado de ffmpeg-for-homebridge como videoProcessor de homebridge-camera-ffmpeg

12-09-2024
-------------
- Migración a NodeJS 20

10/11-09-2024
----------
- Actualización para permitir las actualizaciones en Debian > 12.0

29-08-2024
----------
- Corrección de un fallo con el complemento Weather (Météo)
- Jeedom 4.4 Obligatorio
- Debian 11: obligatorio

27-08-2024
----------
- Posibilidad de renunciar al soporte escribiendo "AucunSupport" en el campo mágico oculto al final de la configuración del complemento (permite relanzar las dependencias en Debian 10)
- **PERO ATENCIÓN: A PARTIR DE FINALES DE SEPTIEMBRE, JEEDOM PASARÁ A NODEJS 20, QUE NO FUNCIONA EN DEBIAN 10, ASÍ QUE ESTARÁ BLOQUEADO DE TODOS MODOS: ¡MIGRE!**

12-08-2024
-------
- Corrección en el nivel Warning para mostrarlo en color en Jeedom 4.4
- Alineación de los niveles de registro para el registro de creación (homebridge_start)
- Si una luz no tiene acción ON/OFF sino solo un regulador de brillo, ahora el ON/OFF de HomeKit pone el brillo a 0 o al máximo.
- Correcciones para ser compatible con HAP-NodeJS v1 y Homebridge v2
- Actualización Homebridge 1.8.4
- Traducciones y actualización de las traducciones al inglés, alemán, español, italiano y portugués

04-07-2024
----------
- Corrección de habitación vacía con solo una alarma en Debian 12 PHP 8
  
03-07-2024
----------
- Homebridge 1.8.3
- Ninguna otra modificación, solo una actualización para indicar en el market que Debian 10 Buster ya no es compatible.

12-06-2024
----------
- Muestra un aviso si sigue en Debian 10 Buster: a partir del 1 de julio de 2024, su sistema dejará de ser compatible y ya no podrá recurrir al soporte para este complemento. Actualice a Debian 11.
- Añadida en DebugInfo una alerta si hay problemas de memoria en su sistema.
- Añadida en la configuración del complemento una alerta si hay problemas de memoria en su sistema.

28-05-2024
----------
- Ya no se fuerza la instalación de las dependencias en buster después del 30 de junio de 2024 (fin del soporte de buster). Así el demonio puede seguir funcionando tal cual sin forzar las dependencias si hay actualizaciones de bibliotecas. A partir de esa fecha, el complemento deja de dar soporte a buster, pero debería seguir funcionando tal cual gracias a este cambio. Salvo en las instalaciones nuevas en buster, aunque eso no debería ocurrir.
- Corrección del envío de la información a la Comunidad al hacer clic en el icono: la información de depuración va ahora entre ''' para mostrarse como código.

20-05-2024
----------
- Homebridge 1.8.2
- Mejor gestión de las conversiones de valores para las persianas 0-99 y 0-255.
- Mejor parada del demonio.

14-04-2024
----------
- Mejor gestión de la versión de NodeJS y NPM y de la vigilancia de las dependencias para estas versiones.
- Actualización de NPM si es necesario.
- Corrección de un error de registro en el comando restore del complemento.
- Cambio de sitio para generar el código QR: Google ha cerrado su servicio.

11-03-2024
----------
- Botón Reinstalar en la configuración del complemento: mejor desinstalación antes de reinstalar.
- Alerta de incompatibilidad con Debian Stretch (9) al instalar. Pide actualizar (¡ya es hora!).

18-02-2024
----------
- Modificación de los parámetros de las dependencias.
- Corrección de la parada del demonio, que podía no esperar a que este se detuviera

15-02-2024
----------
- Modificación de la llamada al script de las dependencias: los argumentos ahora tienen nombre y ya no dependen de su orden. No supone ningún cambio para la mayoría de los usuarios.

14-02-2024
-------
- Refactorización del código y optimizaciones diversas.
- Uso de axios en lugar de request, que está obsoleto.
- Homebridge 1.7.0 (sin cambios).
- Compatibilidad con el complemento Boiler.
- Eliminada la coloración, el Core 4.4 se encargará de ella.
- Corrección de los valores de acciones con coma que ya no pasaban (termostato, etc.).
- Mejora de los registros en caso de error.
- Ya no hace falta reiniciar el demonio al cambiar el nivel de registro en la configuración del complemento, la información se le envía directamente.
- 5 minutos después del cron Daily de Jeedom, se comprueba si ha regenerado la clave del administrador; si es así, se reinicia el demonio para evitar los "Vous n'êtes pas autorisé à effectuer cette action" (No está autorizado a realizar esta acción).
- En este contexto, cambio en la selección del administrador para hacer las llamadas al Core:
	- Si existe un administrador que ha marcado la casilla "No regenerar la clave", se usa ese administrador. (Precisamente para evitar esos reinicios del demonio cada 3 meses).
	- Si existe un administrador local, se usa ese administrador.
	- Si no, se usa un administrador que solo tenga la API activada (como antes).
	- Si no hay ningún administrador, se muestra un mensaje claro en el registro.
- El demonio escucha en un puerto aleatorio salvo en Docker (8582) **¡que hay que abrir si su Docker es externo a Jeedom**!
- Creación de una cola de procesamiento para enviar las acciones a Jeedom: se envían una a una, de forma secuencial y cronológica. Evita que Jeedom se sature al decir "Oye Siri, apaga todas las luces" o al lanzar una escena grande, por ejemplo.
- Mejora de la gestión de las Persianas y Ventanas motorizadas.
- Icono Comunidad para Jeedom 4.4.
- Mejor vigilancia del proceso homebridge.
- Mejor parada del proceso homebridge.
- Mejor gestión de las interfaces al restaurar Jeedom en un sistema diferente.
- Mejor vigilancia de las dependencias y comprobación de más parámetros para determinar que están OK.
- Más información en la página Salud de Jeedom.
- Mejora de la generación de los comandos y eqLogic que se envían al complemento: inicio del demonio más rápido.
- Dependencias forzadas en IPv4

>Problema conocido: los tipos genéricos "Interruptor programable (multivalor)" e "Interruptor programable binario" siguen dando problemas.

05-01-2024
----------
- Se exige NodeJS 18.15 como mínimo en previsión de Homebridge 1.7.0 (se relanzan las dependencias si no es el caso)
- Se quita mqtt de las dependencias: no hace falta y lo carga otra dependencia.

31-10-2023
----------
- Solo dependencias: modificación para que no falle si el complemento no se ejecuta en jeedom.

30-09-2023
--------
- NodeJS 18

23-08-2023
----------
- Marcha atrás con las inversiones binarias porque no está muy claro qué valores deben mostrarse (el widget core presence parece invertido respecto al widget core default)

22-08-2023
--------
- Eliminada la migración sendToApp -> sendToHomebridge (migración antigua que ya no es necesaria)
- Se tiene en cuenta la inversión binaria en *Presencia Ocupación (Homebridge)* y en *Presencia* (antes no parecía necesario, pero algunas personas con IPX tienen el caso...)

17-07-2023
----------
- Homebridge 1.6.1 para todos (no solo para quienes relanzan las dependencias)

05-05-2023 - Solo dependencias
----------
- Homebridge 1.6.1 (ningún cambio (actualización para quienes usan homebridge sin jeedom + para los desarrolladores de complementos (no afectado)))
- Mejor comparación de los modos de alarma (en minúsculas)
- Cambio de nombre de los detectores de movimiento múltiples de un mismo dispositivo: se toma el nombre del comando en Jeedom (para reenviar mejor el Aqara FP2, por ej.)

21-04-2023
----------

- Mejor comparación de los archivos de configuración para saber si el cambio viene de config-ui-x o de jeedom (algunos sistemas añaden un carácter especial al final del archivo y no tratan las / de la misma forma)

03-04-2023
----------

- Pequeña corrección de errores ajax en Jeedom 4.4

24-02-2023
------

- **Gran novedad**: ¡las plataformas y los accesorios se pueden modificar directamente con config-ui-x sin copiarlos después en las plataformas y accesorios adicionales, como se recomendaba antes! ATENCIÓN: ¡¡¡no es posible modificar el puente ni la plataforma homebridge-jeedom o homebridge-config-ui-x!!! solo los adicionales (plataformas y accesorios).
- Nuevo registro homebridge_start con el principio del registro homebridge_daemon (la creación de los dispositivos) aunque jeedom haya eliminado el principio del registro.
- Corrección de un mensaje de error en los registros sin ninguna consecuencia (sobre los nombres de los modos, etc.).
- Añadido el número de dispositivos y escenarios marcados para "Enviado a Homebridge" por habitación directamente en la lista de habitaciones.
- La interfaz config-ui-x está ahora en el mismo idioma que el navegador, ya no forzada en francés.
- Modificación de la importación de cámaras del complemento Surveillance Station (Synology) porque el complemento ha cambiado

01-01-2023
----------------

- Compatibilidad con el tipo genérico "Info/Brillo de la luz" y actualización de la documentación + ejemplos de luces
- Corrección de un error cuando no hay pila de error
- Gestión de las puertas de garaje procedentes de hkControl
- Aumento del tiempo límite de instalación de las dependencias a 60 min
- Complemento Diagral_eOne: con el acuerdo de @mguyard, eliminada la configuración de los modos porque su complemento ya lo hace y no hace falta modificarla
- Corrección de la activación de los Interruptores programables en la interfaz del complemento.
- Corrección para iOS 16+: cuando había varios interruptores en un mismo dispositivo (complemento Mode, Subir/Bajar/Stop en algunas persianas, grabación de cámara, interruptores múltiples en el mismo dispositivo, etc.), desde iOS 16 tomaban el nombre del dispositivo y no el del comando de estado del interruptor, porque Apple había cambiado un comportamiento. ¡Ahora uso ConfiguredName, que permite cambiar ese nombre directamente! Eso sí, ¡sobrescribirá el que usted hubiera puesto!
- Se oculta el aviso de las centrales HomeKit, porque ya no se anuncian en la red si se ha migrado a la nueva arquitectura HomeKit de iOS 16.2
- Homebridge 1.6.0

**Error conocido**

- El tipo genérico "Info/Interruptores programables (multivalor)" -*¡solo si usa botones múltiples!*- (si hay ; en los valores) da problemas, al parecer desde iOS 16.2. Estoy buscando una solución.

24-08-2022
----------------

- Se memoriza la versión anterior en cada actualización, para los usuarios que dicen "desde la última actualización" sin saber exactamente de qué versión vienen (se muestra al principio del registro de las dependencias)
- Mejor vigilancia del demonio


03-08-2022
----------------

- Autenticación activada por defecto en homebridge-config-ui-x (porque lo han cambiado y la han hecho obligatoria)
- Eliminada la configuración automática de las luces en zigbee2mqtt en previsión de un próximo cambio del demonio
- Zigbee2mqtt: se quita el tipo genérico temperatura en los device_temperature (no tiene sentido...)


27-07-2022
----------------

- Homebridge 1.5.0
- Tras restaurar una copia de seguridad de jeedom, se comprueba si ha cambiado la lista de interfaces de red (restauración en otro sistema). Si los nombres de las interfaces han cambiado, se quitan de la selección. Si no queda ninguna interfaz elegida, se reinicia la elección.
- Añadido un botón para reinstalar solo Homebridge y NodeJS (sin reparar y, por tanto, conservando lo existente).
- Se excluye el complemento "conso" porque sus dispositivos tienen más de 100 comandos y a homebridge no le gusta.
- Añadida en DebugInfo la compatibilidad con v4l2m2m (códec de vídeo para Raspberry que sustituye a omx)
- Revisión de las frases de alerta al reparar, reparar y reinstalar, y reinstalar. Mejor gestión del "loading" durante la reparación y actualización del nuevo nombre de homebridge mediante refresco.
- Eliminación de las configuraciones del complemento si se elimina de jeedom
- Añadido un botón para exportar el DebugInfo de un solo dispositivo junto a su nombre cuando el registro está en nivel Debug o Info
- Mejor daemon_stop
- La instalación de las dependencias se detiene sin continuar con el resto ante ciertos errores (así se ve antes el error en lugar de seguir para nada)

01-06-2022
--------------------

- Ignora los dispositivos del complemento mobile, que pueden dar problemas
- Correcciones ortográficas
- homebridge 1.4.1
- En Raspberry Pi, compatibilidad con el códec h264_v4l2m2m, que promete mejor rendimiento; sobre todo, omx está obsoleto (y no es compatible con 64 bits). (hay que volver a importar la cámara o cambiar el vcodec en la plataforma.)
- Más detalles durante la instalación de las dependencias entre el 70 y el 80 %
- Corrección en caso de termostato con temperatura negativa
- Usa NodeJS 16

14-04-2022
-------------------------------

**Nuevas funciones:**

- Traducción completa en ES (gracias @Bull)
- Migración de los comandos custom directamente a la configuración de los dispositivos (¡¡gran cambio!!)
- Migración de los tipos genéricos homebridge directamente al tipo del comando (mejor para los jeedom >4.2.5; en los demás, el tipo genérico puede aparecer vacío en la pantalla del comando del core)
- En prueba: si jeedom está en https en la red local (antes: no compatible, ahora: sigue sin recomendarse), el demonio ignorará los posibles problemas de certificado (y mostrará un warning)
- Gestión de "Tiempo Lluvia (homebridge)", "Tiempo Nieve (homebridge)" y "Tiempo Temperatura mín." ¡solo en Eve!
- Nuevo tipo genérico "Calidad del aire (índice personalizable)(homebridge)" para definir los niveles de calidad del aire. DEBE usar la unidad µg/m3 o ppb.
- Los parámetros de las alarmas, los termostatos, la calidad del aire (índice personalizable), los botones programables y los garajes/portones aparecen ahora de forma dinámica al elegir el tipo genérico. ¡Ya no hace falta recargar la ventana!
- En modo Debug: los dispositivos desactivados aparecen tachados en rojo en la configuración de las habitaciones (con una alerta que indica que no se enviarán a homebridge)
- Las habitaciones desactivadas se muestran en rojo
- Se muestra el enlace a la configuración del dispositivo (en una ventana nueva)
- Eliminado el nombre de la habitación delante del dispositivo (era redundante) y dispositivos ordenados por nombre en las habitaciones
- Habitaciones mostradas como en 4.2, con colores y modo tabla
- Simplificación del código

>**Atención:** por defecto, una habitación nueva ya no se envía directamente a Homebridge, hay que marcarla (su elección anterior normalmente se conserva)

**Correcciones:**

- No mostrar la interfaz docker en la elección de interfaces en las que emite/escucha homebridge.
- Corrección para las lámparas Zigbee2MQTT del complemento ZigbeeLinker. (tipos genéricos "Info/Lumière Etat (Binaire)" en el comando Etat y "Lumière Etat" en el comando Luminosité (valor))
- Corrección: si se hace una reparación en un sistema sin nombre, el puente se llama igualmente Jeedom_...
- Gestión y correcciones de los tipos genéricos para el complemento MeteoFull.
- Cambios cosméticos y de alineación.

11-04-2022
----------
- No ha cambiado absolutamente nada, solo he vuelto a hacer clic sin querer en "publicar en el market"...

20-03-2022
----------
- Corrección de la migración de las habitaciones que nunca se guardaron como añadidas automáticamente a homebridge. (para quienes aún no habían migrado; los demás tienen que volver a marcar sus habitaciones)

28-02-2022
----------
- Corrección para Jeedom 4.2.13 (forzar la activación de la API)

16-02-2022
----------
- ¡¡¡Versión de Jeedom 4.0 MÍNIMO!!! ¡El complemento en una V3 ya no recibirá actualizaciones y deja de tener soporte!

**Nuevas funciones:**

- Iluminación adaptativa (en las bombillas que gestionan la temperatura de color): en prueba por ahora (función en beta para comprobar si se cubren todos los casos, ¡enviadme comentarios!), prueba integrada si la bombilla tiene los comandos adecuados, dos casos:
	- o bien la bombilla se enciende al modificar la temperatura de color: hay que quitar la iluminación adaptativa cada vez que se apaga la bombilla, ¡si no, se encenderá sola!
	- o bien la bombilla no se enciende al modificar la temperatura de color: ¡situación ideal! ¡se puede mantener la iluminación adaptativa permanentemente!
- ¡Prueba integrada para ver en qué caso está la bombilla! Esta prueba modifica la temperatura de color y comprueba después si la bombilla se ha encendido.
- Se guarda en caché la lista de centrales HomeKit, porque es obligatorio tener **al menos una** para usar la iluminación adaptativa.
- "Activar la habitación" es ahora independiente de la app móvil: ¡una habitación activada en homebridge lo está únicamente para homebridge!
- El tipo genérico "Action/Cerrar Cerradura" ya no es obligatorio para las cerraduras (para los abrepuertas, por ejemplo)
- ¡Ahora se pueden usar varios tipos "Interruptores" normales en un mismo dispositivo! (la referencia al estado en los comandos es obligatoria, véase la documentación, solución de problemas > Punto importante)
- Los estados definidos para una puerta de garaje/portón pueden ser ahora una cadena de caracteres.
- Si un estado de garaje/portón tiene un valor no definido en los valores configurables, el estado será "Parado durante la apertura". (Para gestionar los garajes con porcentaje de apertura)
- Homebridge 1.4.0
- De vuelta al "latest" de homebridge-gsh en lugar de la 2.2.0 (que ya era la última, pero así se toma la próxima versión nueva)
- Añadidas traducciones en_US (100 % traducido), pt_PT (100 % traducido, ¡gracias @BLRPERES!), es_ES (56 % traducido) y de_DE (40 % traducido)

**Correcciones:**

- Mejor gestión en el caso de una alarma sin modos.
- Corrección para el complemento del tiempo: había tipos genéricos duplicados en el complemento oficial.
- Corrección del estado de los termostatos si se usa es_ES, pt_PT o de_DE
- Corrección cosmética en la visualización de los complementos para homebridge instalados en 4.2
- Corrección cosmética en la visualización de las alertas JSON de las plataformas y accesorios adicionales en 4.2
- Corrección de un warning en el registro del demonio cuando se mostraban todos los registros
- Corrección de los gráficos Eve cuando el serial del dispositivo contenía un "/" (jMQTT o zigbee2mqtt, por ej.): los gráficos no se mostraban (si le ha ocurrido, desmarque/reinicie el demonio/vuelva a marcar y reinicie el demonio)
- Corrección para los complementos de alarma (oficial + verisure + diagralOne) al pasar de Desactivada a un modo distinto del elegido anteriormente.


10-02-2022
----------

- Congelación de la versión del complemento para Jeedom V3 en la estable del 17-12-2021. La V3 ya no tendrá actualizaciones del complemento. Fin del soporte para la V3. Si ha recibido esta actualización, sigue en V3: ¡pase como mínimo a V4 cuanto antes!

17-12-2021
----------

- Si una persiana no tiene estado y solo los botones Subir y/o Bajar y/o Stop, se crearán interruptores para esos botones.
- Corrección de imágenes en 4.2 + copiar y pegar en debugInfo
- Compatibilidad GenType con 4.2
- El tipo genérico "Fuga de agua" pasa a ser como el tipo genérico "Inundación" (es un duplicado, pero bueno...)
- Añadido el modo 0 si no se ha encontrado ningún modo para la alarma (Casa se comporta mejor en caso de uso no normal de los tipos genéricos de alarma)
- No devolver ningún valor para la alarma si ALARM_ENABLE_STATE = 1 (Casa se comporta mejor en caso de uso no normal de los tipos genéricos de alarma)
- El estado de la persiana puede ser ahora binario (y el estado de cierre también), y en ese caso también se admite invertBinary.

08-12-2021
----------
- Homebridge 1.3.8
- Homebridge-gsh 2.2.0
- añadido --allow-releaseinfo-change a apt update para evitar errores si debian cambia de release

16-09-2021
----------
- Homebridge-gsh 2.1.0

18-08-2021
----------
- Compatibilidad con Debian 11 (uso de node en lugar de nodejs)

17-08-2021
----------
- Homebridge 1.3.4 (usando 'bonjour-hap' en lugar de 'ciao' mientras 'ciao' no esté a punto)
- Compatibilidad con un nuevo tipo genérico específico de homebridge "Info/Persiana Estado Cierre (homebridge)" que gestiona las persianas con porcentaje de cierre (100 % = cerrada / 0 % = abierta) en lugar de apertura
- El código QR aparece más rápido (puesto en caché)
- Simplificación del código si jeedom >3.2.1 (lo que siempre será el caso, ya que el complemento requiere 3.3.24)
- Gestión de varias interfaces de red: si las hay (aparte de tun), la configuración del complemento permite elegir la interfaz en la que se publica el mDNS de homebridge (¡¡¡cuidado con los bucles!!! ¡¡¡solo debe usarse si el sistema hace de puente entre dos redes!!!)
- Corrección de un pequeño error de visualización de los termostatos en la configuración de los modos
- Mejor visualización en caso de error de código PIN en el complemento
- Aumento del plazo de 3 a 7 segundos al comprobar github

16-03-2021
----------
- Corrección para accessories vacío

20-02-2021
----------
- Corrección de la validación JSON en caso de plataformas y accesorios vacíos
- Desactivación de la corrección ortográfica en las textarea de las plataformas y accesorios
- Cambio del modo de instalación del complemento homebridge-jeedom para ser compatible con npm 7
- Bloquear homebridge en 1.1.7 mientras no se haya probado 1.3.x en beta

08-02-2021
-----------
- Corrección para volver a Sin tipo genérico si el tipo genérico es un tipo (homebridge) en safari.
- Validador JSON en las plataformas y accesorios adicionales (obligatorio para guardar).
- Mensaje en config.json para evitar que los usuarios lo modifiquen directamente y se sobrescriba.
- Ocultar el "heartbeat" en la configuración del complemento, porque no tiene sentido al no haber eqLogic.
- Corrección: un termostato con solo una consigna (info+acción) se mantiene activado

20-01-2021
-------------
- Actualización homebridge 1.1.7
- Nuevos tipos genéricos para gestionar la inclinación de las persianas, horizontal o vertical. (un estado y una acción)
	- Persiana Estado Inclinación Horizontal (Homebridge)
	- Persiana Slider Inclinación Horizontal (Homebridge)
	- Persiana Estado Inclinación Vertical (Homebridge)
	- Persiana Slider Inclinación Vertical (Homebridge)
- "scheduledBackupDisable" en config-ui-x: jeedom se encarga de la copia de seguridad, no hace falta.
- Mejor corrección para los problemas de prefix de NodeJS.
- Corrección de un problema con el orden de los comandos en las Persianas y Ventanas automáticas.
- Añadido el HomePod mini a la lista de centrales HomeKit reconocidas.
- Corrección de un mensaje de error si google no responde al crear el código QR.
- Homebridge ya no recibirá los eventos de jeedom de los comandos de dispositivos no enviados a homebridge.
- Mejor indicación de la utilidad del dispositivo cámara en su habitación. Ya no se muestra el JSON en ese lugar (use la importación).
- Mejora de DebugInfo para la caché.
- Corrección si el consumo total (eléctrico) está en Wh -> convertir a kWh, y si la potencia está en kW -> convertir a W
- Corrección del color de las luces: debería ser mucho más preciso (y ya no rojo cuando era blanco)
- Gestión de la autenticación de Config-UI-X: una vez activada en la configuración de homebridge, puede modificarla en Config-UI-X > tres puntos arriba a la derecha > Gestión de usuarios. Es posible que su cookie siga siendo válida; cierre la sesión de Config-UI-X (menú de tres puntos) para comprobarlo.
- Añadido (?) en la configuración, además del tooltip, para dar más información sobre algunas funciones.
- Mejor parada del demonio, más respetuosa, para dar tiempo a homebridge a escribir su caché si el sistema es demasiado lento.

18-01-2021
----------
- Mensaje de error en el registro "homebridge" al añadir una plataforma adicional con un JSON no válido.
- Se añade la plataforma a pesar del error de JSON no válido -> el demonio falla, pero al menos tendrá un mensaje de error.
- Comprobación de que NodeJS está instalado para dependances_info.

07-01-2021
----------
- Nueva imagen en el market
- Icono sin el nombre del complemento (nueva norma)

23-12-2020
----------
- Corrección de la descripción (multilingüe) y de las capturas en el market

23&24-11-2020
-------------
- Corrección del npm prefix solo si npm existe en la máquina

16&17-11-2020
----------
- Actualización de la documentación en varios puntos
- Correcciones ortográficas.
- Actualización de la instalación de nodejs 12.19.0 en arm6l (Mini+, raspberry 1, 2 o 0). sin soporte, pero best effort.
- Corrección de problemas de prefix en su instalación (debidos a otro complemento o a una manipulación manual)
- Registro de comando vacío como error (fallo al hacer clic en Probar en el comando de otro complemento) en el registro "homebridge"
- Bloqueo de la instalación en i386 32 bits buster.

06&07-11-2020
-------------
- Fusión automática de varias plataformas camera-ffmpeg en una sola plataforma con varias cámaras.
- Añadida la posibilidad de no integrar automáticamente un dispositivo en homebridge por defecto (véase la configuración del complemento).
- Importación mediante un botón de las cámaras del complemento camera (**si tienen una "URL de flujo"**; ¡compruebe después la importación en las plataformas adicionales! **No modifique después el serialNumber; si no, en la próxima importación tendrá un duplicado**).
- Importación mediante un botón de las cámaras del complemento Hikvision.
- Importación mediante un botón de las cámaras del complemento Synology Surveillance Station.
- La instalación de las dependencias corrige automáticamente ciertos errores de Linux en el gestor de paquetes.
- Separación de los registros de depuración nativos de homebridge y de sus complementos en un botón de la configuración del complemento. Así el registro es más sencillo y legible para los usuarios incluso en modo debug, y se simplifica el soporte con registros más concisos.
- Instalación de homebridge-config-ui-x mediante las dependencias + botón para acceder a él. (instalar/desinstalar/actualizar complementos + reiniciar homebridge + ver si los accesorios funcionan (¡práctico para quienes usan homebridge-alexa o homebridge-gsh y no tienen iDevice)!)

>**_ATENCIÓN_: los cambios de configuración hechos en esta interfaz no se tendrán (aún) en cuenta, ¡es solo una prueba por ahora!**

- Eliminada la posibilidad de migrar de **homebridge del complemento mobile** a **homebridge independiente** (la separación se hizo hace 3 años)
- Fin oficial del soporte para Debian 8 Jessie.
- Actualización de Homebridge a 1.1.6 y de HAP-NodeJS a 0.7.9 (las versiones siguientes dan problemas a algunos...)
- Actualización de homebridge-alexa a la última versión
- Actualización de homebridge-camera-ffmpeg a la última versión (ffmpeg integrado que admite audio con códec nativo)
- Instalación de homebridge-config-ui-x en su última versión
- Instalación de homebridge-gsh en su última versión

>**_ATENCIÓN_: desde la versión 2.0.0 de homebridge-camera-ffmpeg, ¡¡¡las cámaras forman parte del puente Jeedom!!! Tras el reinicio del demonio en esta actualización, tendrá las cámaras duplicadas en Casa: deberá eliminar la antigua y conservar la que está vinculada al puente Jeedom. Para distinguirlas, toque el engranaje de la cámara: debajo de "Incluir en Favoritos" verá "Puente >"**

![Exemple](https://raw.githubusercontent.com/NebzHB/jeedom_docs/master/plugins/homebridge/images/exemple.jpg){:width="300px"}
**¡Ejemplo de cámara que hay que CONSERVAR en la migración!**

- Para ayudarle a hacer este cambio, la primera vez aparecerá una pequeña ayuda en la configuración del complemento SI el demonio está iniciado, SI tiene cámaras y SI aún no la ha validado.

![ProcedureMigrationCameras](../images/migrationCameras.png){:height="300px"}

>**_ATENCIÓN_: si tiene problemas de flujo tras la migración, cambie el nombre de la cámara en las plataformas adicionales y reinicie el demonio**



30-07-2020
----------
- Preparación de jeedom para el upgrade (esto no significa que vaya a llegar el 1 de agosto ;) quedan cosas por depurar)

11&12-05-2020
-------------
- Preparación de la compatibilidad con el FFMPEG integrado si homebridge-camera-ffmpeg >= 0.1.17 (si no se indica en videoProcessor en la plataforma adicional)
- Añadido audio:true, si es el caso, en la propuesta de configuración de cámara de la habitación.
- Modificación de las prioridades de la configuración personalizada para alarma y termostato (preconfiguración en los complementos de alarma).
- Se vuelven a mostrar los modos para verisure para que los usuarios puedan reconfigurar la preconfiguración.
- **_ATENCIÓN_: después del 30-06-2020, el complemento ya no será compatible con Debian Jessie (8). Ya es en parte así, pero a quienes no han actualizado desde hace tiempo quizá les funcionara...**

> https://community.jeedom.com/t/homebridge-et-tous-mes-plugins-utilisant-nodejs-fin-de-support-de-debian-8-jessie-le-30-juin/26999

- **_ATENCIÓN_: los sistemas x86 de 32 bits ya no son compatibles con NodeJS12 desde hace un tiempo, por lo que la instalación de las dependencias resulta imposible en ese caso, con un mensaje claro.**

27&28-04-2020
-------------
- Solución alternativa a un problema del repo jeedom

19-04-2020
-------------
- Corrección de las estimaciones de framerate y tamaño de las cámaras en la propuesta de JSON mostrada
- Corrección si no hay URL de captura de imagen sino solo un flujo rtsp de las cámaras en la propuesta de JSON mostrada
- Corrección de la detección de RPi para proponer OMX como códec de las cámaras en la propuesta de JSON mostrada
- Preajuste de los modos de alarma y termostato para los complementos de terceros (Verisure, por ejemplo)
- Corrección de la instalación de dependencias en sistemas antiguos y smart

30-03-2020
-------------

- Corrección de la rama en DebugInfo
- Corrección de los colores naranja en los select para Ventanas motorizadas + CO
- Cambio de la fuente de los registros a monospaced
- Nuevo sistema de registro de las dependencias, más claro: se ve enseguida si hay un problema o no


13-02-2020
-------------

- Uso del método de filtrado (mediante la caché homebridge::event) de los eventos del core (event::changes) para no recibir más los eventos de comandos sin tipo genérico (menos carga de procesamiento y registros más sencillos, sobre todo para quienes tienen blea y unifi o cualquier complemento con muchas actualizaciones)
- Se muestra la rama en las dependencias
- Línea de información del sistema al principio de la instalación de las dependencias
- corrección del "copiar todo" en debugInfo

28-01-2020
-------------

- Registros más claros en el demonio
- Arquitectura en DebugInfo
- Se muestra información de depuración al principio de la instalación de las dependencias
- Comprobación de que npm existe antes de instalar/desinstalar un complemento para homebridge

17-01-2020
-------------

- Corrección de un error si $eqLogicToSave está vacío
- Se muestran todos los tipos genéricos (incluso Alarma, Cámara, Modo, Tiempo, etc.)
- Se muestra la configuración de los modos de alarma aunque no haya complemento de alarma (hay que refrescar tras definir Action/Modo de Alarma y guardar)
- Reclasificación del tipo genérico "Calidad del aire (Indice AQI) (Homebridge)" en Medio ambiente
- Los tipos genéricos específicos de Homebridge vuelven a estar en naranja (funcionaba en V3) en la V4

09-01-2020
-------------

- Corrección del error 500 al instalar un complemento para homebridge
- Inicio del demonio en Insecure si hay configuración para google-smarthome (como alexa)

02-01-2020
-------------

- Mejor cálculo de la resolución de la cámara (menos 0) para el JSON de la cámara y "UNKNOWN PLEASE SEE CAM DOCUMENTATION" si no se encuentra la información.
- Instalación de nodejs v12 también en i686 32 bits. (marcha atrás el 03-01-2020)
- Corrección por un error del core si object_id = -1.
- Añadida la etiqueta V4 en info.json para que aparezca en el market.
- Instalación mejorada (eliminación de package-lock.json y restablecimiento de los permisos www-data:www-data en la carpeta node_modules).
- Desactivación de avahi al arrancar el sistema solo en smart (por el error en el que arranca en 1970) y ya no en los demás sistemas.
- Plataformas adicionales: si un campo de una plataforma contiene | en su valor, no funciona (por el separador de plataformas); se sortea dejando la posibilidad de poner [pipe] en el campo. En ese caso, ¡funciona! (para homebridge-nest).
- Corrección para las luces que usan Info/Lumière Etat (binaire) e Info/Lumière Etat y el caso particular en que Info/Lumière Etat (binaire) está después de Info/Lumière Etat en el orden de los comandos
- Corrección para los botones pulsadores (el interruptor vuelve a apagado automáticamente tras encenderse)
- Añadidos los tipos genéricos Info/Válvula genérica Duración e Info/Válvula genérica Tiempo restante para las válvulas en Eve


30-12-2019
-------------

- Ningún cambio, versión para igualar un salto de línea con la beta


10-12-2019
-------------

- solución alternativa por un cambio del complemento mode

15-10-2019
-------------

- actualizaciones de compatibilidad V4 (diseño)

09-09-2019
-------------

- versión mínima de jeedom: 3.3.24 (para compatibilidad con V4)

06-09-2019
-------------

- corrección para i386 (i686) 32 bits (instala la versión 8)

v1.4.9 (28&29-08-2019) (y los días siguientes...)
-------------

- cambio del límite a 149 dispositivos
- detección de la central HomeKit + alerta si no hay ninguna (para indicar que el acceso a distancia es imposible)
- compatibilidad con buster y nodejs12 (+ en smart)


v1.4.8 (22&23-03-2019) + (29&30-03-2019)
-------------

- BugFix: quitar un tipo genérico (homebridge)
- BugFix: --allow-unauthenticated para el paquete no firmado en repo.jeedom en smart

v1.4.7 (28&29-01-2019)
-------------

- Añadido el tipo genérico CO (monóxido de carbono)
- Mejor eliminación del homebridge-alexa global para no tener conflicto con el existente
- Actualización de Homebridge a 0.4.46


v1.4.6 (09&10-01-2019)
-------------

- Traslado de la documentación a una documentación centralizada
- Correcciones en la documentación

v1.4.5 (23&24-11-2018)
-------------

- Eliminado el tipo Humedad para el nuevo elemento del complemento Thermostat (inútil porque enlaza a otro elemento)
- Corrección de un error en el tipo genérico Info/Carga de la batería
- Añadido un detector de CO2 en el accesorio de calidad del aire para CO2, que se activa a >=1400ppm
- Detección de Raspberry y de si se cumplen las condiciones para usar h264_omx cuando hay una cámara
- Corrección de un error en el tipo genérico Info/Genérico de tipo Otro: ahora se muestra en Eve (para UPSAPC)
- Corrección Nuki: el abrepuertas ya no es obligatoriamente un interruptor + corrección del estado
- Corrección de los umbrales de CO2 para ajustarse a Netatmo
- Gestión del tipo genérico info/Ruido (dB) + evaluación del ruido (según los umbrales de Netatmo)
- Corrección de un error de instalación de dependencias en arquitecturas antiguas (arm6l)
- Actualización de Homebridge a 0.4.45

v1.4.4 (18&19-10-2018)
-------------

- Nuevos tipos:
	- Sirena (configurada como una alarma sin modo)
	- Ventana motorizada
- Se ocultan los modos de termostato o alarma no configurados.
- Mejor integración de Jeelink para alarma y termostato.
- Configuración automática de la cerradura Nuki

v1.4.3 (05&06-09-2018)
-------------

- Nuevos tipos de válvulas:
	- Grifo
	- Riego
	- Válvula genérica (aparece como un grifo en Casa, pero distinta en Eve)
- Nuevo tipo Ventilador (On/Off o con un regulador de velocidad en porcentaje)
- Mejor visualización de los Info/Genérico
- Añadido www-data al grupo video (acceso a la aceleración por hardware)
- Posibilidad de forzar el videoProcessor de las cámaras (ffmpeg o avconv)
- Pequeña interfaz para gestionar los módulos npm homebridge-* instalados en el sistema (salvo Alexa y camera-ffmpeg, que ya están instalados)
- Actualización de la documentación + traducciones al inglés (al día siguiente) + traducciones al español (¡gracias a Bull!)
- Posibilidad de cambiar el nombre de un accesorio directamente en Jeedom (apodo)
- Cambios cosméticos en las habitaciones del complemento; la casilla "Enviado a Homebridge" está delante del nombre del dispositivo.

v1.4.2 (02&03-07-2018)
-------------

- Instalación de las dependencias más rápida.

- Actualización de la versión de Homebridge, menos compilación, ya no hay caracteres especiales al principio de los registros

- Corrección del reconocimiento de docker con los últimos Core (Docker -> docker)

- preparación para la configuración automática de cámaras a partir del complemento camera, se muestra la configuración.

- preparación para la gestión de listas en los termostatos

- homebridge-alexa preinstalado: solo queda añadir la configuración en las plataformas adicionales.

- integración del complemento Mode: se crea un interruptor por modo (son mutuamente excluyentes). Permite: "Oye Siri, activa el modo vacaciones". Si se desactiva un interruptor activo, se ejecuta la acción jeedom "Mode Précédent" (modo anterior).

v1.4.1 (24&25-04-2018)
-------------

- Complementos Météo, Darksky y METAR compatibles en parte (temperatura y humedad en Casa) (¡más información en Elgato Eve! (presión, velocidad y dirección del viento, índice UV, etc.))

- Compatibilidad Smart en Stretch

- Tipo genérico CO2 con gráfico de calidad del aire en Eve

- Corrección de un error si Jeedom devuelve "" en un comando info de tipo numérico.

- Actualización para compatibilidad con Jeedom Core 3.2.x

> Atención: la actualización debe hacerse DESPUÉS de actualizar a Jeedom Core 3.2.x para que los datos existentes se migren al nuevo sistema de tipos genéricos del Core.

v1.4.0 (22&23-03-2018)
-------------

- Documentación con el nuevo formato + actualización por @BPhoque

- Mejor código de generación del código QR (en php).

- Cambio de varios textos en la configuración del complemento.

- Nuevo tipo específico homebridge: "Ocupación", ligeramente distinto de "movimiento" en Casa y en Eve; es más claro para mostrar, por ejemplo, una presencia (en lugar de un movimiento).

- Nuevo tipo específico homebridge: "Online", que permite mostrar el componente como "Sin respuesta" en Casa si su valor es 0.

- Nuevo tipo específico homebridge: "Botón pulsador", que en realidad es un interruptor que se apaga solo. Permite asociar cualquier comando de acción de tipo "otro".

- Compatibilidad con el tipo genérico Acción/Genérico solo para los comandos de acción de tipo "Por defecto". (Como un botón pulsador).

- Compatibilidad con los comandos de cámara como botón pulsador (Arriba, Abajo, Izquierda, Derecha, Acercar, Alejar, Preset) y con la grabación como interruptor.

- Mejor gestión del tipo Altavoz (si no hay Mute).

- Gestión automática de la cerradura TheKeys.

- Separación de los tipos "Enchufe" e "Interruptor".

- Los enchufes en Jeedom son ahora verdaderos enchufes en Homebridge.

- Los escenarios de Jeedom se añaden como interruptores en Homebridge (si se seleccionan en la configuración).

- Componente "Presión" modificado para que aparezca mejor en Eve.

- Los interruptores programables hacen su aparición en HomeKit.

    - Interruptor programable (multivalor) (Homebridge):
        - Se trata de un interruptor con un comando de tipo info que contendrá varios valores según el tipo de clic efectuado. ("click", "double_click", "long_click"

    - Interruptor programable binario (Clic simple) (Homebridge):
        - Se trata de un interruptor en el que el comando de tipo info es binario y corresponde a un clic simple en el botón.
    - Interruptor programable binario (Doble clic) (Homebridge):
        - Se trata de un interruptor en el que el comando de tipo info es binario y corresponde a un doble clic en el botón.
    - Interruptor programable binario (Clic largo) (Homebridge):
        - Se trata de un interruptor en el que el comando de tipo info es binario y corresponde a un clic largo en el botón.
 
- Compatibilidad (Alpha) con Docker: (sigue sin haber soporte), pero se han hecho algunos cambios para facilitar el uso del complemento en el Docker oficial de Jeedom en modo de red "Host".

- Gráficos en la app Eve (soporte Alpha). Funciona con los siguientes tipos:

    - Temperatura (cada punto de datos es una media de los 10 min anteriores)
    - Humedad (cada punto de datos es una media de los 10 min anteriores)
    - Presión (cada punto de datos es una media de los 10 min anteriores)
    - Puerta o Ventana
    - Movimiento
    - Potencia eléctrica (cada punto de datos es una media de los 10 min anteriores)

> Es un soporte Alpha, solo porque es divertido :) Los gráficos se desarrollaron mediante ingeniería inversa de los componentes de Elgato Eve y puede haber incoherencias. Los datos de los gráficos son los recogidos mientras el demonio Homebridge está en marcha, por lo que puede faltar información. Los gráficos son meramente informativos. Aparte de los tres primeros tipos, que pueden estar en el mismo dispositivo, los demás no se pueden combinar (hay que ajustarse a los productos Elgato).

> Para que aparezcan los gráficos hacen falta datos; si no ve nada la primera vez, cierre por completo la app Eve y vuelva a abrirla para que refresque los componentes.

v1.3.5 (12-12-2017)
------------------
- Ya no es necesario seleccionar el usuario
- Ya no hace falta que las acciones hagan referencia al estado al que están vinculadas, salvo en multienchufes o multirrelés (se dividen)
- Código QR para configurar el puente (atención: para las cámaras y plataformas adicionales hay que seguir escaneando el PIN)
- Configuración más bonita
- Mostrar un error si la dirección interna está en https
- Actualización de Homebridge a 0.4.32 y HAP-Nodejs a 0.4.36

v1.3.4 (29-11-2017)
-------------------
- Reescritura del funcionamiento de los termostatos, más lógico :)
- Accesorio adicional para instalar los complementos de Homebridge que solo publican un accesorio
- Actualización de la documentación.
- Correcciones de errores

v1.3.3 (13-11-2017)
-------------------
- Modificación de la documentación
- Gestión de las acciones Abrir y Cerrar para las puertas de garaje.
- DebugInfo muestra ahora el registro de creación de accesorios (si aún no se ha truncado)

v1.3.2 (09, 10 y 12-11-2017)
---------------------
- Archivo fusionado para la documentación
- Corregido otro error de inversión
- Corregido el error de Siri "Abre todas las persianas del salón"
- Mejor reparación y reinstalación
- Documentación corregida

v1.3.1 (31-10-2017)
---------------
- Error invertBinary en presencia sin inversión
- Actualización de la documentación
- Compatibilidad con la cerradura Nuki

v1.3 (30-10-2017)
------------------
- Complemento separado del complemento App Mobile.
- Recuperación de la configuración del complemento App Mobile si está instalado.
- Mejor reparación e instalación más completa para evitar problemas diversos.
- Documentación completamente reescrita y adaptada por @bphoque, ¡¡¡casi 60 páginas A4!!!
- Tipo "Info/Genérico" admitido para las infos Jeedom de tipo Numérico, Binario y Otro, solo en la app Eve (aún no disponible en "Casa").

>No modificar este tipo en Jeedom mientras Homebridge está en funcionamiento

- Los tipos genéricos "Info/Golpe", "Info/Viento (dirección)", "Info/Viento (velocidad)", "Info/Lluvia (mm/h)", "Info/Lluvia (acumulación)", "Info/Presión" e "Info/Sonido (dB)" se tratan como "Info/Genérico" y se muestran en Eve.
- Luces: funcionamiento corregido para algunos complementos (véase el anuncio en el foro)
> Si tenía un puente Philips Hue v1, ahora tiene acceso a HomeKit.
- Alarma: los modos se pueden asociar a los modos impuestos por HomeKit: Ausente, Noche, Presente, Desactivada. Funciona en consulta Y en acción.
- Termostato: (funciona mejor en Eve): la temperatura de consigna funciona y los modos se pueden asociar a los modos impuestos por HomeKit: Calor, Frío. Como la regulación se hace en Jeedom, el modo auto no sirve para nada en HomeKit. El estado está en un campo genérico (visible en Eve) (así se pueden asociar los modos y tener una función adicional en lugar de mostrar simplemente que la calefacción calienta). El bloqueo también aparece en Eve.
- Nuevo diseño del complemento, simplificación: ya no hace falta elegir los complementos que se envían a Homebridge, ahora se elige por dispositivo.
- Ventana "DebugInfo" (con nivel de registro "info" o "debug") para dar elementos importantes de su configuración al pedir ayuda en el foro (si se le solicita).
- Los dispositivos invisibles se añaden a Homebridge mientras "Enviado a Homebridge" esté marcado.
- Temporización de los controles deslizantes de luces, persianas y volúmenes; si no, se envían todos los valores a Jeedom. Ahora solo se envían cuando el control en Casa lleva 500 ms sin moverse.
- Tipo genérico oficial Sabotaje admitido (binario).
- Posibilidad de personalizar los estados de las puertas de garaje (Abierta (255), Abriéndose (254), Parada (253), Cerrándose (252), Cerrada (0)) con otros valores.
- Los tipos específicos de Homebridge: ahora puedo crear tipos específicos para Homebridge; no forman parte del core (como los tipos genéricos), pero los complementan. No obstante, hay que definirlos manualmente en el complemento (se siguen usando principalmente los tipos genéricos; estos tipos son un añadido para los tipos genéricos que no existen).
- Nuevos tipos específicos de Homebridge:
    - Estado Defectuoso (binario: 0:no/ 1:sí -> se puede asociar a un binario que represente, por ejemplo, un nodo muerto en Z-Wave).
    - Estado Activo (binario: 0:no/ 1:sí -> se puede asociar al estado "online" de una Xiaomi Yeelight, por ejemplo).
- Altavoces: debería funcionar automáticamente con el complemento Sonos, por ejemplo (por probar); los tipos son:
    - Info/Altavoz Silenciar (binario)
    - Info/Altavoz Volumen (porcentaje)
    - Action/Altavoz Silenciar
    - Action/Altavoz Quitar silencio
    - Action/Altavoz Alternar silencio (o bien Toggle o bien Mute/Unmute, ambas opciones son posibles por separado)
    - Action/Altavoz Volumen (normalmente un control deslizante)

>Info/Altavoz Silenciar es obligatorio; es extraño, pero lo exige HomeKit.

v1.2.1
--------
- Bugfix: sensores de Ventanas
- Bugfix: persianas Somfy
- Bugfix: consumo eléctrico que falla en componentes Z-Wave
- Bugfix: estado de carga para dispositivos con batería

v1.2.0
-------
- Versión estable

v1.1.4
----
- Bugfix: unregister Accessories si hay un error
- Actualización de Homebridge y HAP-NodeJS
- Bugfix: Temperature isNaN -> 0
- compatibilidad preliminar con Sabotaje
- Bugfix: impedir que se envíe a HomeKit un valor Null o Undefined
    
v1.1.2
----
- Compatibilidad básica con alarma: hace falta una configuración en el complemento para asociar los modos NOCHE, AUSENTE, PRESENTE con ALARM_SET_MODE de Jeedom
    
v1.1.1
--------
- Bugfix: restauración de los valores en caché al reiniciar
- Bugfix: límites de los valores del detector de luz

v1.1.0
--------
- Compatibilidad con las Plataformas Homebridge en modo experto (Cámaras, otras...)
- Documentación del código
- Congelación de funciones, depuración pendiente con vistas a una versión estable

v1.0.27
---------
- Simplificada la adición/eliminación de servicios
- Empezado a resolver los problemas de LightBulbs, pero no terminado

v1.0.26
----------
- Gestión del porcentaje de batería con el tipo genérico "BATTERY"
- Si < 20 %, se activa un flag "LowBattery" en HomeKit para mostrarlo en Casa/Eve/...
- Gestión de "cargando" definida como "no recargable" por ahora, porque hay que ver cómo se gestiona en Jeedom

v1.0.25
--------
- Limpieza y simplificación del código
- Mejor gestión de los servicios cuando se modifican (modificación de los tipos genéricos)

v1.0.24
----------
- Optimización (se salen de los bucles al encontrar el elemento, más rápido en instalaciones grandes)

v1.0.23
--------
- si una persiana está abierta al 95 %, mostrar 100 % en Casa (desgaste mecánico, recalibración)

v1.0.22
--------
- Preparación de los Timbres en previsión de su compatibilidad en HomeKit por parte de Apple

v1.0.21
----------
- Corregida la gestión de las Cerraduras, funcionan
*!!! si usa un iPad como central HomeKit, acuérdese de desactivar Siri para evitar que alguien grite "Siri, abre la puerta de entrada" por el buzón (¡ha ocurrido!) !!!*

v1.0.20
-------
- Registros más claros y más detallados sobre la creación de las Characteristics

v1.0.19
---------
- Compatibilidad con las puertas de garaje/barreras. Usar solo BARRIER_STATE o GARAGE_STATE (mismo tratamiento, estados 255,254,253,252,0) y GB_TOGGLE

v1.0.18
--------
- Combinados los tipos OPENING y OPENING_WINDOW porque son un mismo tipo en Homebridge.
- Añadidos el Model (nombre del tipo del eqLogic) y el Serial Number (ID del objeto + ID lógico) en Homebridge.

v1.0.17
--------
- Se tiene en cuenta el nivel de depuración del complemento App Mobile (hay que guardar el nivel y reiniciar el demonio para aplicarlo)
- Simplificación del código (eliminadas cosas inútiles como la creación de un servidor http)

v1.0.16
--------
- activación de un modo debug en la plataforma, que estará vinculado al estado del complemento.
- Traducción al francés de los mensajes del registro, más información, más claridad y más detalles para ayudarle aún mejor en caso de problema.
- Modificación de los parámetros que componen los UUID: solo el ID de Jeedom y el nombre del dispositivo (antes se tenía en cuenta la habitación de Jeedom).

>Esto significa que, al instalar esta versión, sus dispositivos en Casa desaparecerán y volverán a aparecer en la habitación por defecto (y se romperán sus escenas y automatizaciones).

    - Punto positivo: ahora puede cambiar los dispositivos de habitación en Jeedom sin perderlos en Casa. Por desgracia, no cambiarán en Casa (no implementado en Homebridge).
    - por ahora he conservado el nombre del dispositivo en el identificador, porque cambiar el nombre de un dispositivo en Jeedom rompería todo en Casa (por ahora) de todas formas.
- Modificación del intervalo de sondeo largo para optimizar los sistemas con menos cambios de estado.
- Modificación del modelo de funcionamiento. Ahora se toma el estado de los dispositivos al iniciar el complemento y se actualiza en tiempo real con cada cambio en Jeedom o en Casa. Menos peticiones a la API de Jeedom, tiempos de respuesta más cortos en Casa.
- Añadida una limpieza al final de la adición a Homebridge de los dispositivos presentes en Jeedom: todo lo que no se ha añadido/modificado se elimina de Homebridge (si ha hecho invisible un dispositivo o lo ha eliminado en Jeedom, por ejemplo).
- Eliminado el botón Regenerar el archivo de configuración: ya no hace falta; al guardar la configuración, el archivo se regenera automáticamente y se reinicia el daemon.
- Eliminado el botón Borrar la caché: ya no hace falta, se gestiona la eliminación individual de los dispositivos.

>Si a pesar de todo tiene un problema con un dispositivo: desmarque "Enviar a Homebridge" | reinicie el daemon | vuelva a marcar "Enviar a Homebridge" | reinicie el daemon: se volverá a crear limpiamente (y en la habitación por defecto de Casa).

- Añadidos avisos y mensajes de atención al acercarse al fatídico número de 100 accesorios enviados a Homebridge (HomeKit no admite más de 100 accesorios).
- Al iniciar el daemon, se comprueba que avahi-daemon y dbus están en marcha; si no, se inician.
- Al instalar las dependencias, se ponen avahi-daemon y dbus en enabled si no lo están.
- Correcciones diversas, simplificaciones y optimizaciones.
    

