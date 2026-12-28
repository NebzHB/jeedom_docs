---
layout: default
lang: pt_PT
title: Plugin Mérite - Registo de alterações
description: Registo de alterações do plugin Mérite (deserve)
---
Se não for indicado nada, trata-se provavelmente de uma pequena atualização ortográfica ou para compatibilidade com o Jeedom V4.x

# Registo de alterações

## 28-12-2026
- Adicionado um cron de incremento ou decremento com condição.

## Estado inicial
- Execução das ações de mérito (objetivo atingido) e de demérito (objetivo perdido), por ordem, com uma condição opcional por evento
- Arquivo de registos de eventos e reformulação do layout do equipamento
- Opção «Reinício» por equipamento, sem executar as ações de demérito
- *É merecedor* é recalculado quando o objetivo muda
- Seletor de palavras-chave de cenário para as ações (mensagem, variável, cenário…)
- Novos comandos «Percentagem do objetivo» e «Em falta»
- Níveis configuráveis em percentagem do objetivo
- Pontos regulares: adição ou remoção de pontos segundo um cron, com uma condição opcional
- Limpeza do código e versão mínima do Jeedom 4.3
