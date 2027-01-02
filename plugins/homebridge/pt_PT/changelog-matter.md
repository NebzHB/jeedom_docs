---
layout: default
lang: pt_PT
title: Plugin Homebridge - Changelog Matter
description: Changelog da parte Matter do plugin Homebridge
---

Changelog Matter
================

Em beta
----------

**Novidade: Matter**

- Os seus equipamentos Jeedom podem agora ser controlados também a partir do **Google Home**, da **Amazon Alexa**, do **Samsung SmartThings** e de qualquer aplicação compatível com **Matter**, além do HomeKit. Nada a reconfigurar: são os mesmos equipamentos, os mesmos tipos genéricos e as mesmas definições. Tudo está explicado na documentação (capítulo *Adicionar o Jeedom ao Matter*).
- O HomeKit não muda. Na app Casa, mantenha a ponte HomeKit e não adicione também a ponte Matter: cada equipamento ficaria em duplicado.
- O Matter exige IPv6 na sua rede local e um hub compatível (HomePod, Apple TV, Google Nest, Echo, hub SmartThings…).

**Equipamentos disponíveis em Matter:**

- **Luzes**: ligar/desligar, regulador, temperatura de cor e cor.
- **Tomadas, interruptores e cenários.**
- **Estores**: posição, paragem e inclinação das lâminas. Os estores sem estado têm um botão por ação.
- **Fechaduras**: trancar e destrancar.
- **Termóstatos**: a temperatura desejada e os modos aquecer, arrefecer e desligado. Os termóstatos HC têm ainda as suas duas temperaturas desejadas e o modo Auto.
- **Ventoinhas**: ligar, desligar e velocidade.
- **Garagens, portões e janelas motorizadas**: abrir e fechar.
- **Torneiras, rega e válvulas**: abrir e fechar, com a duração.
- **Sensores**: temperatura, humidade, luminosidade, porta e janela, movimento, presença, fumo, CO, fuga de água, qualidade do ar, CO2, PM2.5, temperatura e humidade da meteorologia.
- **Interruptores programáveis e campainhas**: pressões simples, dupla e longa, utilizáveis nas automatizações. Um comando à distância é um único acessório com todos os seus botões.
- **Botões de pressão e modos**: em forma de tomadas.
- **Colunas**: volume e som cortado.
- **Potência, consumo e produção elétrica**, em todos os equipamentos. A produção só existe em Matter.
- **Bateria**: nível e carga, em cada acessório do equipamento.
- Cada aplicação mostra os tipos que conhece: por exemplo, a Casa ainda não mostra as garagens, as válvulas nem as colunas em Matter. Uma tabela na documentação faz o ponto da situação.

**Página de configuração do plugin:**

- Novo bloco **Matter** ao lado do HomeKit: código QR, código de emparelhamento manual e lista das aplicações que adicionaram a ponte. Depois de adicionada a ponte, lembra como adicionar outra aplicação.
- O banner de estado verifica o que o Matter precisa: IPv6, rede do contentor Docker, hubs acessíveis, hora do sistema e arranque da ponte. Indica o que fazer, com um comando a copiar quando o IPv6 foi desativado na instalação.
- Novo botão *Reparar o Matter* em *Resolução de problemas*: recria a ponte Matter sem tocar no HomeKit. *Reparar* recria as duas.
- Nova opção *Mostrar os registos internos do Matter*, desmarcada por predefinição para manter um registo legível.
- Identificar um acessório a partir de uma aplicação Matter mostra o seu nome na página de configuração, como no HomeKit.

**A saber:**

- O Homebridge não tem certificação Matter: as aplicações mostram um aviso ao adicionar a ponte, é normal.
- O **Google Home** exige ainda que se declare a ponte num projeto em seu nome na Google, uma única vez: os passos estão na documentação.
- O código QR do plugin serve para a primeira aplicação. Para as seguintes, partilhe a ponte a partir da primeira.
- Se adicionar uma potência, um consumo ou uma bateria a um equipamento já em Matter, é preciso desmarcá-lo e voltar a marcá-lo para que apareça (o registo indica-o).

Histórico do desenvolvimento
===========================

Detalhe por data, para memória. Os números são os das PR (**HJ**: homebridge-jeedom, **PL**: plugin Jeedom).

25-12-2026
----------

- Estores: posição, paragem, inclinação (HJ #377).
- Fechaduras (HJ #379).
- Ventoinhas (HJ #380).
- Garagens, portões e janelas motorizadas (HJ #381).
- Torneiras, rega e válvulas (HJ #382).
- Monóxido de carbono. Os detetores de fumo indicam também porque toca o alarme (HJ #383).
- Qualidade do ar, CO2 e PM2.5 (HJ #384).
- Interruptores programáveis e campainhas (HJ #386).
- Botões de pressão e estores sem estado (HJ #387).
- Modos (HJ #388).
- Potência, consumo e produção em todos os equipamentos, e já não apenas nas tomadas (HJ #389).
- Termóstatos HC (HJ #390).
- Termóstatos com uma única temperatura desejada (HJ #394).
- Temperatura e humidade da meteorologia (HJ #391).
- Colunas (HJ #392).
- Banner de estado: verificação da rede Docker e dos hubs em IPv6, comando a copiar para reativar o IPv6 (PL #400).
- Bloco Matter: lembrete, depois de adicionada a ponte, de que as aplicações seguintes se adicionam a partir da primeira (PL #403).

20-12-2026
----------

- Identificar um acessório já não provoca duas notificações quando a identificação termina mais cedo (HJ #375).

15-12-2026
----------

- DebugInfo: os códigos de emparelhamento Matter estão numa secção à parte, nunca copiada para o fórum (PL #338, #341).

14-12-2026
----------

- Lista das aplicações que adicionaram a ponte, com o seu nome (PL #331, #333).

13-12-2026
----------

- Página de configuração: bloco Matter ao lado do HomeKit, com o código de emparelhamento manual e o estado de emparelhamento atualizado sozinho (PL #297, #299, #301, #307).
- Banner de estado: verificação do IPv6, da hora do sistema e do arranque da ponte Matter (PL #318).
- Botões de resolução de problemas: a confirmação explica o que acontece à ponte Matter (PL #309).
- Mudar o nome da ponte pede uma confirmação se já estiver emparelhada em Matter (PL #318).

08-12-2026
----------

- Correção de erros no arranque com os nomes longos que contêm acentos (HJ #364).

29-11-2026
----------

- Compatibilidade com o Homebridge 2.5.1: o comando «alternar» (Google, Alexa, SmartThings…) chega ao Jeedom, e um regulador mantido premido também (HJ #360).
- Uma medida adicionada após a criação de um acessório já não enche o registo de erros: uma única mensagem explica como obtê-la (HJ #361).

03-11-2026
----------

- Após um reinício do daemon, os acessórios retomam o estado atual do Jeedom em vez do estado do arranque anterior (HJ #344).

01-11-2026
----------

- Passagem para o Homebridge 2.5.0, necessário para as cores e os termóstatos (PL #272, HJ #343).

30-10-2026
----------

- Luzes: ligar/desligar, regulador, temperatura de cor e cor (HJ #329, #330, #331).
- Luzes: é mostrada a cor certa quando uma lâmpada devolve ao mesmo tempo a cor e a temperatura de cor (HJ #332, #333).
- Tomadas: alternar já não envia dois comandos (HJ #328).
- Identificar um acessório escreve o seu nome no registo e mostra-o na página de configuração (HJ #337, #338, PL #267).
- Opção para mostrar ou não os registos internos do Matter (PL #265).

22-10-2026
----------

- Código de emparelhamento mostrado ao passar o rato pelo código QR Matter (PL #249).

21-10-2026
----------

- Bateria: nível, alerta de nível baixo e carga (HJ #309).
- Produção elétrica (HJ #316).
- Tomadas múltiplas: potência e consumo associados à tomada certa (PL #247).
- Um equipamento removido, desativado ou desmarcado desaparece também do Matter (HJ #312, #314).
- Luminosidade: são aceites os valores muito baixos ou muito altos (HJ #310).

Início de outubro de 2026
----------

- 05-10: código QR Matter e botão *Reparar o Matter* na página de configuração do plugin.
- 02-10: sensores de temperatura, humidade, luminosidade, porta e janela, movimento, presença, fumo e fuga de água.
- 01-10: cenários.

30-09-2026
----------

- Primeira versão: tomadas e interruptores (HJ #303).
