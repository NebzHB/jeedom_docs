---
layout: default
lang: es_ES
title: Plugin Mérite - Registro de cambios
description: Registro de cambios del complemento Mérite (deserve)
---
Si no se indica nada, probablemente se trate de una pequeña actualización ortográfica o para la compatibilidad con Jeedom V4.x

# Registro de cambios

## 28-12-2026
- Se ha añadido un cron de incremento o decremento con condición.

## Estado inicial
- Ejecución de las acciones de mérito (objetivo alcanzado) y de demérito (objetivo perdido), en orden, con una condición opcional por evento
- Copia de seguridad de los eventos y rediseño de la presentación de los dispositivos
- Opción «Reinicio» por equipo, sin ejecutar las acciones de demérito
- *Es merecedor* se recalcula cuando cambia el objetivo
- Selector de palabras clave de escenario para las acciones (mensaje, variable, escenario…)
- Nuevos comandos «Porcentaje del objetivo» y «Falta»
- Niveles configurables en porcentaje del objetivo
- Puntos regulares: suma o resta de puntos según un cron, con una condición opcional
- Limpieza del código y versión mínima de Jeedom 4.3
