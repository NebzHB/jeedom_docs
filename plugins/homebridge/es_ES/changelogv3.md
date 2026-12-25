---
layout: default
lang: es_ES
title: Complemento Homebridge - Changelog
description: Changelog del complemento Homebridge
---

Registro de cambios
=========

25-02-2022
----------

* Corrección de apt-get update para los sistemas antiguos. Recordatorio: ¡la V3 ya no se actualiza! ¡pase a jeedom v4 como mínimo para disfrutar de las novedades!

10-02-2022
----------

* Congelación de la versión del complemento para Jeedom V3 en la estable del 17-12-2021. La V3 ya no tendrá actualizaciones del complemento. Fin del soporte para la V3. Si ha recibido esta actualización, sigue en V3: ¡pase como mínimo a V4 cuanto antes!

17-12-2021
----------

* Si una persiana no tiene estado y solo los botones Subir y/o Bajar y/o Stop, se crearán interruptores para esos botones.
* Corrección de imágenes en 4.2 + copiar y pegar en debugInfo
* Compatibilidad GenType con 4.2
* El tipo genérico "Fuga de agua" pasa a ser como el tipo genérico "Inundación" (es un duplicado, pero bueno...)
* Añadido el modo 0 si no se ha encontrado ningún modo para la alarma (Casa se comporta mejor en caso de uso no normal de los tipos genéricos de alarma)
* No devolver ningún valor para la alarma si ALARM_ENABLE_STATE = 1 (Casa se comporta mejor en caso de uso no normal de los tipos genéricos de alarma)
* El estado de la persiana puede ser ahora binario (y el estado de cierre también), y en ese caso también se admite invertBinary.

08-12-2021
----------
* Homebridge 1.3.8
* Homebridge-gsh 2.2.0
* añadido --allow-releaseinfo-change a apt update para evitar errores si debian cambia de release

16-09-2021
----------
* Homebridge-gsh 2.1.0

18-08-2021
----------
* Compatibilidad con Debian 11 (uso de node en lugar de nodejs)

17-08-2021
----------
* Homebridge 1.3.4 (usando 'bonjour-hap' en lugar de 'ciao' mientras 'ciao' no esté a punto)
* Compatibilidad con un nuevo tipo genérico específico de homebridge "Info/Persiana Estado Cierre (homebridge)" que gestiona las persianas con porcentaje de cierre (100 % = cerrada / 0 % = abierta) en lugar de apertura
* El código QR aparece más rápido (puesto en caché)
* Simplificación del código si jeedom >3.2.1 (lo que siempre será el caso, ya que el complemento requiere 3.3.24)
* Gestión de varias interfaces de red: si las hay (aparte de tun), la configuración del complemento permite elegir la interfaz en la que se publica el mDNS de homebridge (¡¡¡cuidado con los bucles!!! ¡¡¡solo debe usarse si el sistema hace de puente entre dos redes!!!)
* Corrección de un pequeño error de visualización de los termostatos en la configuración de los modos
* Mejor visualización en caso de error de código PIN en el complemento
* Aumento del plazo de 3 a 7 segundos al comprobar github

16-03-2021
----------
* Corrección para accessories vacío

20-02-2021
----------
* Corrección de la validación JSON en caso de plataformas y accesorios vacíos
* Desactivación de la corrección ortográfica en las textarea de las plataformas y accesorios
* Cambio del modo de instalación del complemento homebridge-jeedom para ser compatible con npm 7
* Bloquear homebridge en 1.1.7 mientras no se haya probado 1.3.x en beta

08-02-2021
-----------
* Corrección para volver a Sin tipo genérico si el tipo genérico es un tipo (homebridge) en safari.
* Validador JSON en las plataformas y accesorios adicionales (obligatorio para guardar).
* Mensaje en config.json para evitar que los usuarios lo modifiquen directamente y se sobrescriba.
* Ocultar el "heartbeat" en la configuración del complemento, porque no tiene sentido al no haber eqLogic.
* Corrección: un termostato con solo una consigna (info+acción) se mantiene activado

20-01-2021
-------------
* Actualización homebridge 1.1.7
* Nuevos tipos genéricos para gestionar la inclinación de las persianas, horizontal o vertical. (un estado y una acción)
	* Persiana Estado Basculación Horizontal (Homebridge)
	* Persiana deslizador Basculación Horizontal (Homebridge)
	* Persiana Estado Basculación VErtical (Homebridge)
	* Persiana deslizador Basculación Vertical (Homebridge)
* "scheduledBackupDisable" en config-ui-x: jeedom se encarga de la copia de seguridad, no hace falta.
* Mejor corrección para los problemas de prefix de NodeJS.
* Corrección de un problema con el orden de los comandos en las Persianas y Ventanas automáticas.
* Añadido el HomePod mini a la lista de centrales HomeKit reconocidas.
* Corrección de un mensaje de error si google no responde al crear el código QR.
* Homebridge ya no recibirá los eventos de jeedom de los comandos de dispositivos no enviados a homebridge.
* Mejor indicación de la utilidad del dispositivo cámara en su habitación. Ya no se muestra el JSON en ese lugar (use la importación).
* Mejora de DebugInfo para la caché.
* Corrección si el consumo total (eléctrico) está en Wh -> convertir a kWh, y si la potencia está en kW -> convertir a W
* Corrección del color de las luces: debería ser mucho más preciso (y ya no rojo cuando era blanco)
* Gestión de la autenticación de Config-UI-X: una vez activada en la configuración de homebridge, puede modificarla en Config-UI-X > tres puntos arriba a la derecha > Gestión de usuarios. Es posible que su cookie siga siendo válida; cierre la sesión de Config-UI-X (menú de tres puntos) para comprobarlo.
* Añadido (?) en la configuración, además del tooltip, para dar más información sobre algunas funciones.
* Mejor parada del demonio, más respetuosa, para dar tiempo a homebridge a escribir su caché si el sistema es demasiado lento.

18-01-2021
----------
* Mensaje de error en el registro "homebridge" al añadir una plataforma adicional con un JSON no válido.
* Se añade la plataforma a pesar del error de JSON no válido -> el demonio falla, pero al menos tendrá un mensaje de error.
* Comprobación de que NodeJS está instalado para dependances_info.

07-01-2021
----------
* Nueva imagen en el market
* Icono sin el nombre del complemento (nueva norma)

23-12-2020
----------
* Corrección de la descripción (multilingüe) y de las capturas en el market

23&24-11-2020
-------------
* Corrección del npm prefix solo si npm existe en la máquina

16&17-11-2020
----------
* Actualización de la documentación en varios puntos
* Correcciones ortográficas.
* Actualización de la instalación de nodejs 12.19.0 en arm6l (Mini+, raspberry 1, 2 o 0). sin soporte, pero best effort.
* Corrección de problemas de prefix en su instalación (debidos a otro complemento o a una manipulación manual)
* Registro de comando vacío como error (fallo al hacer clic en Probar en el comando de otro complemento) en el registro "homebridge"
* Bloqueo de la instalación en i386 32 bits buster.

06&07-11-2020
-------------
* Fusión automática de varias plataformas camera-ffmpeg en una sola plataforma con varias cámaras.
* Añadida la posibilidad de no integrar automáticamente un dispositivo en homebridge por defecto (véase la configuración del complemento).
* Importación mediante un botón de las cámaras del complemento camera (**si tienen una "URL de flujo"**; ¡compruebe después la importación en las plataformas adicionales! **No modifique después el serialNumber; si no, en la próxima importación tendrá un duplicado**).
* Importación mediante un botón de las cámaras del complemento Hikvision.
* Importación mediante un botón de las cámaras del complemento Synology Surveillance Station.
* La instalación de las dependencias corrige automáticamente ciertos errores de Linux en el gestor de paquetes.
* Separación de los registros de depuración nativos de homebridge y de sus complementos en un botón de la configuración del complemento. Así el registro es más sencillo y legible para los usuarios incluso en modo debug, y se simplifica el soporte con registros más concisos.
* Instalación de homebridge-config-ui-x mediante las dependencias + botón para acceder a él. (instalar/desinstalar/actualizar complementos + reiniciar homebridge + ver si los accesorios funcionan (¡práctico para quienes usan homebridge-alexa o homebridge-gsh y no tienen iDevice)!)

>**_ATENCIÓN_: los cambios de configuración hechos en esta interfaz no se tendrán (aún) en cuenta, ¡es solo una prueba por ahora!**

* Eliminada la posibilidad de migrar de **homebridge del complemento mobile** a **homebridge independiente** (la separación se hizo hace 3 años)
* Fin oficial del soporte para Debian 8 Jessie.
* Actualización de Homebridge a 1.1.6 y de HAP-NodeJS a 0.7.9 (las versiones siguientes dan problemas a algunos...)
* Actualización de homebridge-alexa a la última versión
* Actualización de homebridge-camera-ffmpeg a la última versión (ffmpeg integrado que admite audio con códec nativo)
* Instalación de homebridge-config-ui-x en su última versión
* Instalación de homebridge-gsh en su última versión

>**_ATENCIÓN_: desde la versión 2.0.0 de homebridge-camera-ffmpeg, ¡¡¡las cámaras forman parte del puente Jeedom!!! Tras el reinicio del demonio en esta actualización, tendrá las cámaras duplicadas en Casa: deberá eliminar la antigua y conservar la que está vinculada al puente Jeedom. Para distinguirlas, toque el engranaje de la cámara: debajo de "Incluir en Favoritos" verá "Puente >"**

![Exemple](https://raw.githubusercontent.com/NebzHB/jeedom_docs/master/plugins/homebridge/images/exemple.jpg){:width="300px"}
**¡Ejemplo de cámara que hay que CONSERVAR en la migración!**

* Para ayudarle a hacer este cambio, la primera vez aparecerá una pequeña ayuda en la configuración del complemento SI el demonio está iniciado, SI tiene cámaras y SI aún no la ha validado.

![ProcedureMigrationCameras](../images/migrationCameras.png){:height="300px"}

>**_ATENCIÓN_: si tiene problemas de flujo tras la migración, cambie el nombre de la cámara en las plataformas adicionales y reinicie el demonio**



30-07-2020
----------
* Preparación de jeedom para el upgrade (esto no significa que vaya a llegar el 1 de agosto ;) quedan cosas por depurar)

11&12-05-2020
-------------
* Preparación de la compatibilidad con el FFMPEG integrado si homebridge-camera-ffmpeg >= 0.1.17 (si no se indica en videoProcessor en la plataforma adicional)
* Añadido audio:true, si es el caso, en la propuesta de configuración de cámara de la habitación.
* Modificación de las prioridades de la configuración personalizada para alarma y termostato (preconfiguración en los complementos de alarma).
* Se vuelven a mostrar los modos para verisure para que los usuarios puedan reconfigurar la preconfiguración.
* **_ATENCIÓN_: después del 30-06-2020, el complemento ya no será compatible con Debian Jessie (8). Ya es en parte así, pero a quienes no han actualizado desde hace tiempo quizá les funcionara...**

> https://community.jeedom.com/t/homebridge-et-tous-mes-plugins-utilisant-nodejs-fin-de-support-de-debian-8-jessie-le-30-juin/26999

* **_ATENCIÓN_: los sistemas x86 de 32 bits ya no son compatibles con NodeJS12 desde hace un tiempo, por lo que la instalación de las dependencias resulta imposible en ese caso, con un mensaje claro.**

27&28-04-2020
-------------
* Solución alternativa a un problema del repo jeedom

19-04-2020
-------------
* Corrección de las estimaciones de framerate y tamaño de las cámaras en la propuesta de JSON mostrada
* Corrección si no hay URL de captura de imagen sino solo un flujo rtsp de las cámaras en la propuesta de JSON mostrada
* Corrección de la detección de RPi para proponer OMX como códec de las cámaras en la propuesta de JSON mostrada
* Preajuste de los modos de alarma y termostato para los complementos de terceros (Verisure, por ejemplo)
* Corrección de la instalación de dependencias en sistemas antiguos y smart

30-03-2020
-------------

* Corrección de la rama en DebugInfo
* Corrección de los colores naranja en los select para Ventanas motorizadas + CO
* Cambio de la fuente de los registros a monospaced
* Nuevo sistema de registro de las dependencias, más claro: se ve enseguida si hay un problema o no


13-02-2020
-------------

* Uso del método de filtrado (mediante la caché homebridge::event) de los eventos del core (event::changes) para no recibir más los eventos de comandos sin tipo genérico (menos carga de procesamiento y registros más sencillos, sobre todo para quienes tienen blea y unifi o cualquier complemento con muchas actualizaciones)
* Se muestra la rama en las dependencias
* Línea de información del sistema al principio de la instalación de las dependencias
* corrección del "copiar todo" en debugInfo

28-01-2020
-------------

* Registros más claros en el demonio
* Arquitectura en DebugInfo
* Se muestra información de depuración al principio de la instalación de las dependencias
* Comprobación de que npm existe antes de instalar/desinstalar un complemento para homebridge

17-01-2020
-------------

* Corrección de un error si $eqLogicToSave está vacío
* Se muestran todos los tipos genéricos (incluso Alarma, Cámara, Modo, Tiempo, etc.)
* Se muestra la configuración de los modos de alarma aunque no haya complemento de alarma (hay que refrescar tras definir Action/Modo de Alarma y guardar)
* Reclasificación del tipo genérico "Calidad del aire (Indice AQI) (Homebridge)" en Medio ambiente
* Los tipos genéricos específicos de Homebridge vuelven a estar en naranja (funcionaba en V3) en la V4

09-01-2020
-------------

* Corrección del error 500 al instalar un complemento para homebridge
* Inicio del demonio en Insecure si hay configuración para google-smarthome (como alexa)

02-01-2020
-------------

* Mejor cálculo de la resolución de la cámara (menos 0) para el JSON de la cámara y "UNKNOWN PLEASE SEE CAM DOCUMENTATION" si no se encuentra la información.
* Instalación de nodejs v12 también en i686 32 bits. (marcha atrás el 03-01-2020)
* Corrección por un error del core si object_id = -1.
* Añadida la etiqueta V4 en info.json para que aparezca en el market.
* Instalación mejorada (eliminación de package-lock.json y restablecimiento de los permisos www-data:www-data en la carpeta node_modules).
* Desactivación de avahi al arrancar el sistema solo en smart (por el error en el que arranca en 1970) y ya no en los demás sistemas.
* Plataformas adicionales: si un campo de una plataforma contiene | en su valor, no funciona (por el separador de plataformas); se sortea dejando la posibilidad de poner [pipe] en el campo. En ese caso, ¡funciona! (para homebridge-nest).
* Corrección para las luces que usan Info/Lumière Etat (binaire) e Info/Lumière Etat y el caso particular en que Info/Lumière Etat (binaire) está después de Info/Lumière Etat en el orden de los comandos
* Corrección para los botones pulsadores (el interruptor vuelve a apagado automáticamente tras encenderse)
* Añadidos los tipos genéricos Info/Válvula genérica Duración e Info/Válvula genérica Tiempo restante para las válvulas en Eve


30-12-2019
-------------

* Ningún cambio, versión para igualar un salto de línea con la beta


10-12-2019
-------------

* solución alternativa por un cambio del complemento mode

15-10-2019
-------------

* actualizaciones de compatibilidad V4 (diseño)

09-09-2019
-------------

* versión mínima de jeedom: 3.3.24 (para compatibilidad con V4)

06-09-2019
-------------

* corrección para i386 (i686) 32 bits (instala la versión 8)

v1.4.9 (28&29-08-2019) (y los días siguientes...)
-------------

* cambio del límite a 149 dispositivos
* detección de la central HomeKit + alerta si no hay ninguna (para indicar que el acceso a distancia es imposible)
* compatibilidad con buster y nodejs12 (+ en smart)


v1.4.8 (22&23-03-2019) + (29&30-03-2019)
-------------

* BugFix: quitar un tipo genérico (homebridge)
* BugFix: --allow-unauthenticated para el paquete no firmado en repo.jeedom en smart

v1.4.7 (28&29-01-2019)
-------------

* Añadido el tipo genérico CO (monóxido de carbono)
* Mejor eliminación del homebridge-alexa global para no tener conflicto con el existente
* Actualización de Homebridge a 0.4.46


v1.4.6 (09&10-01-2019)
-------------

* Traslado de la documentación a una documentación centralizada
* Correcciones en la documentación

v1.4.5 (23&24-11-2018)
-------------

* Eliminado el tipo Humedad para el nuevo elemento del complemento Thermostat (inútil porque enlaza a otro elemento)
* Corrección de un error en el tipo genérico Info/Carga de la batería
* Añadido un detector de CO2 en el accesorio de calidad del aire para CO2, que se activa a >=1400ppm
* Detección de Raspberry y de si se cumplen las condiciones para usar h264_omx cuando hay una cámara
* Corrección de un error en el tipo genérico Info/Genérico de tipo Otro: ahora se muestra en Eve (para UPSAPC)
* Corrección Nuki: el abrepuertas ya no es obligatoriamente un interruptor + corrección del estado
* Corrección de los umbrales de CO2 para ajustarse a Netatmo
* Gestión del tipo genérico info/Ruido (dB) + evaluación del ruido (según los umbrales de Netatmo)
* Corrección de un error de instalación de dependencias en arquitecturas antiguas (arm6l)
* Actualización de Homebridge a 0.4.45

v1.4.4 (18&19-10-2018)
-------------

* Nuevos tipos:
	* Sirena (configurada como una alarma sin modo)
	* Ventana motorizada
* Se ocultan los modos de termostato o alarma no configurados.
* Mejor integración de Jeelink para alarma y termostato.
* Configuración automática de la cerradura Nuki

v1.4.3 (05&06-09-2018)
-------------

* Nuevos tipos de válvulas:
	* Grifo
	* Riego
	* Válvula genérica (aparece como un grifo en Casa, pero distinta en Eve)
* Nuevo tipo Ventilador (On/Off o con un regulador de velocidad en porcentaje)
* Mejor visualización de los Info/Genérico
* Añadido www-data al grupo video (acceso a la aceleración por hardware)
* Posibilidad de forzar el videoProcessor de las cámaras (ffmpeg o avconv)
* Pequeña interfaz para gestionar los módulos npm homebridge-* instalados en el sistema (salvo Alexa y camera-ffmpeg, que ya están instalados)
* Actualización de la documentación + traducciones al inglés (al día siguiente) + traducciones al español (¡gracias a Bull!)
* Posibilidad de cambiar el nombre de un accesorio directamente en Jeedom (apodo)
* Cambios cosméticos en las habitaciones del complemento; la casilla "Enviado a Homebridge" está delante del nombre del dispositivo.

v1.4.2 (02&03-07-2018)
-------------

* Instalación de las dependencias más rápida.

* Actualización de la versión de Homebridge, menos compilación, ya no hay caracteres especiales al principio de los registros

* Corrección del reconocimiento de docker con los últimos Core (Docker -> docker)

* preparación para la configuración automática de cámaras a partir del complemento camera, se muestra la configuración.

* preparación para la gestión de listas en los termostatos

* homebridge-alexa preinstalado: solo queda añadir la configuración en las plataformas adicionales.

* integración del complemento Mode: se crea un interruptor por modo (son mutuamente excluyentes). Permite: "Oye Siri, activa el modo vacaciones". Si se desactiva un interruptor activo, se ejecuta la acción jeedom "Mode Précédent" (modo anterior).

v1.4.1 (24&25-04-2018)
-------------

* Complementos Météo, Darksky y METAR compatibles en parte (temperatura y humedad en Casa) (¡más información en Elgato Eve! (presión, velocidad y dirección del viento, índice UV, etc.))

* Compatibilidad Smart en Stretch

* Tipo genérico CO2 con gráfico de calidad del aire en Eve

* Corrección de un error si Jeedom devuelve "" en un comando info de tipo numérico.

* Actualización para compatibilidad con Jeedom Core 3.2.x

> Atención: la actualización debe hacerse DESPUÉS de actualizar a Jeedom Core 3.2.x para que los datos existentes se migren al nuevo sistema de tipos genéricos del Core.

v1.4.0 (22&23-03-2018)
-------------

* Documentación con el nuevo formato + actualización por @BPhoque

* Mejor código de generación del código QR (en php).

* Cambio de varios textos en la configuración del complemento.

* Nuevo tipo específico homebridge: "Ocupación", ligeramente distinto de "movimiento" en Casa y en Eve; es más claro para mostrar, por ejemplo, una presencia (en lugar de un movimiento).

* Nuevo tipo específico homebridge: "Online", que permite mostrar el componente como "Sin respuesta" en Casa si su valor es 0.

* Nuevo tipo específico homebridge: "Botón pulsador", que en realidad es un interruptor que se apaga solo. Permite asociar cualquier comando de acción de tipo "otro".

* Compatibilidad con el tipo genérico Acción/Genérico solo para los comandos de acción de tipo "Por defecto". (Como un botón pulsador).

* Compatibilidad con los comandos de cámara como botón pulsador (Arriba, Abajo, Izquierda, Derecha, Acercar, Alejar, Preset) y con la grabación como interruptor.

* Mejor gestión del tipo Altavoz (si no hay Mute).

* Gestión automática de la cerradura TheKeys.

* Separación de los tipos "Enchufe" e "Interruptor".

* Los enchufes en Jeedom son ahora verdaderos enchufes en Homebridge.

* Los escenarios de Jeedom se añaden como interruptores en Homebridge (si se seleccionan en la configuración).

* Componente "Presión" modificado para que aparezca mejor en Eve.

* Los interruptores programables hacen su aparición en HomeKit.

    * Interruptor programable (multivalor) (Homebridge):
        * Se trata de un interruptor con un comando de tipo info que contendrá varios valores según el tipo de clic efectuado. ("click", "double_click", "long_click"

    * Interruptor programable binario (Clic simple) (Homebridge):
        * Se trata de un interruptor en el que el comando de tipo info es binario y corresponde a un clic simple en el botón.
    * Interruptor programable binario (Doble clic) (Homebridge):
        * Se trata de un interruptor en el que el comando de tipo info es binario y corresponde a un doble clic en el botón.
    * Interruptor programable binario (Clic largo) (Homebridge):
        * Se trata de un interruptor en el que el comando de tipo info es binario y corresponde a un clic largo en el botón.
 
* Compatibilidad (Alpha) con Docker: (sigue sin haber soporte), pero se han hecho algunos cambios para facilitar el uso del complemento en el Docker oficial de Jeedom en modo de red "Host".

* Gráficos en la app Eve (soporte Alpha). Funciona con los siguientes tipos:

    * Temperatura (cada punto de datos es una media de los 10 min anteriores)
    * Humedad (cada punto de datos es una media de los 10 min anteriores)
    * Presión (cada punto de datos es una media de los 10 min anteriores)
    * Puerta o Ventana
    * Movimiento
    * Potencia eléctrica (cada punto de datos es una media de los 10 min anteriores)

> Es un soporte Alpha, solo porque es divertido :) Los gráficos se desarrollaron mediante ingeniería inversa de los componentes de Elgato Eve y puede haber incoherencias. Los datos de los gráficos son los recogidos mientras el demonio Homebridge está en marcha, por lo que puede faltar información. Los gráficos son meramente informativos. Aparte de los tres primeros tipos, que pueden estar en el mismo dispositivo, los demás no se pueden combinar (hay que ajustarse a los productos Elgato).

> Para que aparezcan los gráficos hacen falta datos; si no ve nada la primera vez, cierre por completo la app Eve y vuelva a abrirla para que refresque los componentes.

v1.3.5 (12-12-2017)
------------------
* Ya no es necesario seleccionar el usuario
* Ya no hace falta que las acciones hagan referencia al estado al que están vinculadas, salvo en multienchufes o multirrelés (se dividen)
* Código QR para configurar el puente (atención: para las cámaras y plataformas adicionales hay que seguir escaneando el PIN)
* Configuración más bonita
* Mostrar un error si la dirección interna está en https
* Actualización de Homebridge a 0.4.32 y HAP-Nodejs a 0.4.36

v1.3.4 (29-11-2017)
-------------------
* Reescritura del funcionamiento de los termostatos, más lógico :)
* Accesorio adicional para instalar los complementos de Homebridge que solo publican un accesorio
* Actualización de la documentación.
* Correcciones de errores

v1.3.3 (13-11-2017)
-------------------
* Modificación de la documentación
* Gestión de las acciones Abrir y Cerrar para las puertas de garaje.
* DebugInfo muestra ahora el registro de creación de accesorios (si aún no se ha truncado)

v1.3.2 (09, 10 y 12-11-2017)
---------------------
* Archivo fusionado para la documentación
* Corregido otro error de inversión
* Corregido el error de Siri "Abre todas las persianas del salón"
* Mejor reparación y reinstalación
* Documentación corregida

v1.3.1 (31-10-2017)
---------------
* Error invertBinary en presencia sin inversión
* Actualización de la documentación
* Compatibilidad con la cerradura Nuki

v1.3 (30-10-2017)
------------------
* Complemento separado del complemento App Mobile.
* Recuperación de la configuración del complemento App Mobile si está instalado.
* Mejor reparación e instalación más completa para evitar problemas diversos.
* Documentación completamente reescrita y adaptada por @bphoque, ¡¡¡casi 60 páginas A4!!!
* Tipo "Info/Genérico" admitido para las infos Jeedom de tipo Numérico, Binario y Otro, solo en la app Eve (aún no disponible en "Casa").

>No modificar este tipo en Jeedom mientras Homebridge está en funcionamiento

* Los tipos genéricos "Info/Golpe", "Info/Viento (dirección)", "Info/Viento (velocidad)", "Info/Lluvia (mm/h)", "Info/Lluvia (acumulación)", "Info/Presión" e "Info/Sonido (dB)" se tratan como "Info/Genérico" y se muestran en Eve.
* Luces: funcionamiento corregido para algunos complementos (véase el anuncio en el foro)
> Si tenía un puente Philips Hue v1, ahora tiene acceso a HomeKit.
* Alarma: los modos se pueden asociar a los modos impuestos por HomeKit: Ausente, Noche, Presente, Desactivada. Funciona en consulta Y en acción.
* Termostato: (funciona mejor en Eve): la temperatura de consigna funciona y los modos se pueden asociar a los modos impuestos por HomeKit: Calor, Frío. Como la regulación se hace en Jeedom, el modo auto no sirve para nada en HomeKit. El estado está en un campo genérico (visible en Eve) (así se pueden asociar los modos y tener una función adicional en lugar de mostrar simplemente que la calefacción calienta). El bloqueo también aparece en Eve.
* Nuevo diseño del complemento, simplificación: ya no hace falta elegir los complementos que se envían a Homebridge, ahora se elige por dispositivo.
* Ventana "DebugInfo" (con nivel de registro "info" o "debug") para dar elementos importantes de su configuración al pedir ayuda en el foro (si se le solicita).
* Los dispositivos invisibles se añaden a Homebridge mientras "Enviado a Homebridge" esté marcado.
* Temporización de los controles deslizantes de luces, persianas y volúmenes; si no, se envían todos los valores a Jeedom. Ahora solo se envían cuando el control en Casa lleva 500 ms sin moverse.
* Tipo genérico oficial Sabotaje admitido (binario).
* Posibilidad de personalizar los estados de las puertas de garaje (Abierta (255), Abriéndose (254), Parada (253), Cerrándose (252), Cerrada (0)) con otros valores.
* Los tipos específicos de Homebridge: ahora puedo crear tipos específicos para Homebridge; no forman parte del core (como los tipos genéricos), pero los complementan. No obstante, hay que definirlos manualmente en el complemento (se siguen usando principalmente los tipos genéricos; estos tipos son un añadido para los tipos genéricos que no existen).
* Nuevos tipos específicos de Homebridge:
    * Estado Defectuoso (binario: 0:no/ 1:sí -> se puede asociar a un binario que represente, por ejemplo, un nodo muerto en Z-Wave).
    * Estado Activo (binario: 0:no/ 1:sí -> se puede asociar al estado "online" de una Xiaomi Yeelight, por ejemplo).
* Altavoces: debería funcionar automáticamente con el complemento Sonos, por ejemplo (por probar); los tipos son:
    * Info/Silenciar el altavoz (binario)
    * Info/Volumen del altavoz (porcentaje)
    * Action/Silenciar el altavoz
    * Action/Altavoz UnMute
    * Action/Silenciamiento del altavoz (o bien Toggle o bien Mute/Unmute, ambas opciones son posibles por separado)
    * Action/Volumen del altavoz (normalmente un control deslizante)

>Info/Silenciar el altavoz es obligatorio; es extraño, pero lo exige HomeKit.

v1.2.1
--------
* Bugfix: sensores de Ventanas
* Bugfix: persianas Somfy
* Bugfix: consumo eléctrico que falla en componentes Z-Wave
* Bugfix: estado de carga para dispositivos con batería

v1.2.0
-------
* Versión estable

v1.1.4
----
* Bugfix: unregister Accessories si hay un error
* Actualización de Homebridge y HAP-NodeJS
* Bugfix: Temperature isNaN -> 0
* compatibilidad preliminar con Sabotaje
* Bugfix: impedir que se envíe a HomeKit un valor Null o Undefined
    
v1.1.2
----
* Compatibilidad básica con alarma: hace falta una configuración en el complemento para asociar los modos NOCHE, AUSENTE, PRESENTE con ALARM_SET_MODE de Jeedom
    
v1.1.1
--------
* Bugfix: restauración de los valores en caché al reiniciar
* Bugfix: límites de los valores del detector de luz

v1.1.0
--------
* Compatibilidad con las Plataformas Homebridge en modo experto (Cámaras, otras...)
* Documentación del código
* Congelación de funciones, depuración pendiente con vistas a una versión estable

v1.0.27
---------
* Simplificada la adición/eliminación de servicios
* Empezado a resolver los problemas de LightBulbs, pero no terminado

v1.0.26
----------
* Gestión del porcentaje de batería con el tipo genérico "BATTERY"
* Si < 20 %, se activa un flag "LowBattery" en HomeKit para mostrarlo en Casa/Eve/...
* Gestión de "cargando" definida como "no recargable" por ahora, porque hay que ver cómo se gestiona en Jeedom

v1.0.25
--------
* Limpieza y simplificación del código
* Mejor gestión de los servicios cuando se modifican (modificación de los tipos genéricos)

v1.0.24
----------
* Optimización (se salen de los bucles al encontrar el elemento, más rápido en instalaciones grandes)

v1.0.23
--------
* si una persiana está abierta al 95 %, mostrar 100 % en Casa (desgaste mecánico, recalibración)

v1.0.22
--------
* Preparación de los Timbres en previsión de su compatibilidad en HomeKit por parte de Apple

v1.0.21
----------
* Corregida la gestión de las Cerraduras, funcionan
*!!! si usa un iPad como central HomeKit, acuérdese de desactivar Siri para evitar que alguien grite "Siri, abre la puerta de entrada" por el buzón (¡ha ocurrido!) !!!*

v1.0.20
-------
* Registros más claros y más detallados sobre la creación de las Characteristics

v1.0.19
---------
* Compatibilidad con las puertas de garaje/barreras. Usar solo BARRIER_STATE o GARAGE_STATE (mismo tratamiento, estados 255,254,253,252,0) y GB_TOGGLE

v1.0.18
--------
* Combinados los tipos OPENING y OPENING_WINDOW porque son un mismo tipo en Homebridge.
* Añadidos el Model (nombre del tipo del eqLogic) y el Serial Number (ID del objeto + ID lógico) en Homebridge.

v1.0.17
--------
* Se tiene en cuenta el nivel de depuración del complemento App Mobile (hay que guardar el nivel y reiniciar el demonio para aplicarlo)
* Simplificación del código (eliminadas cosas inútiles como la creación de un servidor http)

v1.0.16
--------
* activación de un modo debug en la plataforma, que estará vinculado al estado del complemento.
* Traducción al francés de los mensajes del registro, más información, más claridad y más detalles para ayudarle aún mejor en caso de problema.
* Modificación de los parámetros que componen los UUID: solo el ID de Jeedom y el nombre del dispositivo (antes se tenía en cuenta la habitación de Jeedom).

>Esto significa que, al instalar esta versión, sus dispositivos en Casa desaparecerán y volverán a aparecer en la habitación por defecto (y se romperán sus escenas y automatizaciones).

    * Punto positivo: ahora puede cambiar los dispositivos de habitación en Jeedom sin perderlos en Casa. Por desgracia, no cambiarán en Casa (no implementado en Homebridge).
    * por ahora he conservado el nombre del dispositivo en el identificador, porque cambiar el nombre de un dispositivo en Jeedom rompería todo en Casa (por ahora) de todas formas.
* Modificación del intervalo de sondeo largo para optimizar los sistemas con menos cambios de estado.
* Modificación del modelo de funcionamiento. Ahora se toma el estado de los dispositivos al iniciar el complemento y se actualiza en tiempo real con cada cambio en Jeedom o en Casa. Menos peticiones a la API de Jeedom, tiempos de respuesta más cortos en Casa.
* Añadida una limpieza al final de la adición a Homebridge de los dispositivos presentes en Jeedom: todo lo que no se ha añadido/modificado se elimina de Homebridge (si ha hecho invisible un dispositivo o lo ha eliminado en Jeedom, por ejemplo).
* Eliminado el botón Regenerar el archivo de configuración: ya no hace falta; al guardar la configuración, el archivo se regenera automáticamente y se reinicia el daemon.
* Eliminado el botón Borrar la caché: ya no hace falta, se gestiona la eliminación individual de los dispositivos.

>Si a pesar de todo tiene un problema con un dispositivo: desmarque "Enviado a Homebridge" | reinicie el daemon | vuelva a marcar "Enviado a Homebridge" | reinicie el daemon: se volverá a crear limpiamente (y en la habitación por defecto de Casa).

* Añadidos avisos y mensajes de atención al acercarse al fatídico número de 100 accesorios enviados a Homebridge (HomeKit no admite más de 100 accesorios).
* Al iniciar el daemon, se comprueba que avahi-daemon y dbus están en marcha; si no, se inician.
* Al instalar las dependencias, se ponen avahi-daemon y dbus en enabled si no lo están.
* Correcciones diversas, simplificaciones y optimizaciones.
    

