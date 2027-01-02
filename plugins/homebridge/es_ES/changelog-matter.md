---
layout: default
lang: es_ES
title: Complemento Homebridge - Changelog Matter
description: Changelog de la parte Matter del complemento Homebridge
---

Changelog Matter
================

En beta
----------

**Nuevo: Matter**

- Sus dispositivos Jeedom se controlan ahora también desde **Google Home**, **Amazon Alexa**, **Samsung SmartThings** y cualquier app compatible con **Matter**, además de HomeKit. No hay nada que reconfigurar: son los mismos dispositivos, los mismos tipos genéricos y los mismos ajustes. Todo está explicado en la documentación (capítulo *Añadir Jeedom a Matter*).
- HomeKit no cambia. En la app Casa, conserve el puente HomeKit y no añada además el puente Matter: cada dispositivo aparecería duplicado.
- Matter necesita IPv6 en su red local y un hub compatible (HomePod, Apple TV, Google Nest, Echo, hub SmartThings…).

**Dispositivos disponibles en Matter:**

- **Luces**: encendido, regulador, temperatura de color y color.
- **Enchufes, interruptores y escenarios.**
- **Persianas**: posición, parada e inclinación de las lamas. Las persianas sin estado tienen un botón por acción.
- **Cerraduras**: bloquear y desbloquear.
- **Termostatos**: la consigna y los modos Calefacción, Climatizador y Apagado. Los termostatos HC tienen además sus dos consignas y el modo Auto.
- **Ventiladores**: encendido, apagado y velocidad.
- **Garajes, portones y ventanas motorizadas**: abrir y cerrar.
- **Grifos, riego y válvulas**: abrir y cerrar, con la duración.
- **Sensores**: temperatura, humedad, luminosidad, puerta y ventana, movimiento, presencia, humo, CO, fuga de agua, calidad del aire, CO2, PM2.5, temperatura y humedad del tiempo.
- **Interruptores programables y timbres**: pulsaciones simple, doble y larga, utilizables en las automatizaciones. Un mando a distancia es un solo accesorio con todos sus botones.
- **Botones pulsadores y modos**: en forma de enchufes.
- **Altavoces**: volumen y silencio.
- **Potencia, consumo y producción eléctrica**, en todos los dispositivos. La producción solo existe en Matter.
- **Batería**: nivel y carga, en cada accesorio del dispositivo.
- Cada aplicación muestra los tipos que conoce: por ejemplo, Casa aún no muestra los garajes, las válvulas ni los altavoces en Matter. Una tabla de la documentación lo resume.

**Página de configuración del complemento:**

- Nuevo bloque **Matter** junto a HomeKit: código QR, código de emparejamiento manual y lista de las aplicaciones que han añadido el puente. Una vez añadido el puente, recuerda cómo añadir otra aplicación.
- El banner de estado comprueba lo que Matter necesita: IPv6, red del contenedor Docker, hubs accesibles, hora del sistema e inicio del puente. Indica qué hacer, con un comando para copiar cuando IPv6 se desactivó en la instalación.
- Nuevo botón *Reparar Matter* en *Solución de problemas*: recrea el puente Matter sin tocar HomeKit. *Reparar* recrea los dos.
- Nueva opción *Mostrar los registros internos de Matter*, desmarcada por defecto para mantener un registro legible.
- Identificar un accesorio desde una aplicación Matter muestra su nombre en la página de configuración, como con HomeKit.

**A tener en cuenta:**

- Homebridge no tiene la certificación Matter: las aplicaciones muestran un aviso al añadir el puente, es normal.
- **Google Home** pide además declarar el puente en un proyecto a su nombre en Google, una sola vez: los pasos están en la documentación.
- El código QR del complemento sirve para la primera aplicación. Para las siguientes, comparta el puente desde la primera.
- Si añade una potencia, un consumo o una batería a un dispositivo que ya está en Matter, hay que desmarcarlo y volver a marcarlo para que aparezca (el registro lo indica).

Historial del desarrollo
===========================

Detalle por fecha, como recordatorio. Los números son los de las PR (**HJ**: homebridge-jeedom, **PL**: complemento Jeedom).

25-12-2026
----------

- Persianas: posición, parada, inclinación (HJ #377).
- Cerraduras (HJ #379).
- Ventiladores (HJ #380).
- Garajes, portones y ventanas motorizadas (HJ #381).
- Grifos, riego y válvulas (HJ #382).
- Monóxido de carbono. Los detectores de humo indican también por qué suena la alarma (HJ #383).
- Calidad del aire, CO2 y PM2.5 (HJ #384).
- Interruptores programables y timbres (HJ #386).
- Botones pulsadores y persianas sin estado (HJ #387).
- Modos (HJ #388).
- Potencia, consumo y producción en todos los dispositivos, ya no solo en los enchufes (HJ #389).
- Termostatos HC (HJ #390).
- Termostatos con una sola consigna (HJ #394).
- Temperatura y humedad del tiempo (HJ #391).
- Altavoces (HJ #392).
- Banner de estado: control de la red Docker y de los hubs por IPv6, comando para copiar y reactivar IPv6 (PL #400).
- Bloque Matter: recordatorio, una vez añadido el puente, de que las aplicaciones siguientes se añaden desde la primera (PL #403).

20-12-2026
----------

- Identificar un accesorio ya no provoca dos notificaciones cuando la identificación se detiene antes (HJ #375).

15-12-2026
----------

- DebugInfo: los códigos de emparejamiento Matter están en una sección aparte, que nunca se copia para el foro (PL #338, #341).

14-12-2026
----------

- Lista de las aplicaciones que han añadido el puente, con su nombre (PL #331, #333).

13-12-2026
----------

- Página de configuración: bloque Matter junto a HomeKit, con el código de emparejamiento manual y el estado de emparejamiento actualizado solo (PL #297, #299, #301, #307).
- Banner de estado: control de IPv6, de la hora del sistema y del inicio del puente Matter (PL #318).
- Botones de solución de problemas: la confirmación explica qué ocurre con el puente Matter (PL #309).
- Cambiar el nombre del puente pide una confirmación si ya está emparejado en Matter (PL #318).

08-12-2026
----------

- Corrección de errores al iniciar con nombres largos que contienen acentos (HJ #364).

29-11-2026
----------

- Compatibilidad con Homebridge 2.5.1: el comando «alternar» (Google, Alexa, SmartThings…) llega bien a Jeedom, y un regulador mantenido pulsado también (HJ #360).
- Una medida añadida después de crear un accesorio ya no llena el registro de errores: un solo mensaje explica cómo obtenerla (HJ #361).

03-11-2026
----------

- Tras reiniciar el demonio, los accesorios recuperan el estado actual de Jeedom en lugar del estado del inicio anterior (HJ #344).

01-11-2026
----------

- Paso a Homebridge 2.5.0, necesario para los colores y los termostatos (PL #272, HJ #343).

30-10-2026
----------

- Luces: encendido, regulador, temperatura de color y color (HJ #329, #330, #331).
- Luces: se muestra el color correcto cuando una bombilla devuelve a la vez su color y su temperatura de color (HJ #332, #333).
- Enchufes: alternar ya no envía dos comandos (HJ #328).
- Identificar un accesorio escribe su nombre en el registro y lo muestra en la página de configuración (HJ #337, #338, PL #267).
- Opción para mostrar o no los registros internos de Matter (PL #265).

22-10-2026
----------

- Código de emparejamiento visible al pasar el ratón por el código QR Matter (PL #249).

21-10-2026
----------

- Batería: nivel, alerta de nivel bajo y carga (HJ #309).
- Producción eléctrica (HJ #316).
- Multienchufes: potencia y consumo asociados al enchufe correcto (PL #247).
- Un dispositivo eliminado, desactivado o desmarcado desaparece también de Matter (HJ #312, #314).
- Luminosidad: se aceptan los valores muy bajos o muy altos (HJ #310).

Principios de octubre de 2026
----------

- 05-10: código QR Matter y botón *Reparar Matter* en la página de configuración del complemento.
- 02-10: sensores de temperatura, humedad, luminosidad, puerta y ventana, movimiento, presencia, humo y fuga de agua.
- 01-10: escenarios.

30-09-2026
----------

- Primera versión: enchufes e interruptores (HJ #303).
