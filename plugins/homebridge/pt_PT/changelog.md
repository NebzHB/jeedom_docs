---
layout: default
lang: pt_PT
title: Plugin Homebridge - Changelog
description: Changelog do plugin Homebridge
---
Se nada for indicado, trata-se provavelmente de uma pequena atualização de ortografia, tradução, segurança, pacote Homebridge, biblioteca ou compatibilidade com o Jeedom V4

Registo de alterações
=========

Em beta
----------

**Novidades:**

- Divisões na vista em lista: uma linha por divisão, com o número de equipamentos e cenários enviados, os equipamentos com erros ou a verificar, e filtros (a verificar, ativadas, desativadas).
- Divisões na vista em cartões: o número de equipamentos e cenários enviados está escrito por extenso, os distintivos indicam quantos equipamentos têm erros ou estão por verificar, e as divisões desativadas estão a cinzento. Os filtros estão nas duas vistas.
- Gráficos no Eve: já estão estáveis, a opção já não está em alpha.
- Gráficos no Eve: um equipamento com vários sensores (movimento e luminosidade, porta e temperatura, interruptor e potência...) mostra todos os seus gráficos, e já não apenas o do primeiro sensor.
- Gráficos no Eve: as portas e janelas mostram quanto tempo estiveram abertas e fechadas no total.
- Gráficos no Eve: as luzes, os interruptores e os cenários mostram há quanto tempo estão ligados ou, se estiverem desligados, a sua última utilização.
- Gráficos no Eve: os termóstatos simples mostram quando estão em funcionamento. O Eve chama-lhe «posição da válvula»: 100 % em funcionamento, 0 % parado.

**Correções:**

- Divisões na vista em lista: os avisos e os erros do último arranque voltam a estar visíveis.
- O número de equipamentos e cenários enviados, por divisão, já não conta os que estão desativados no Jeedom.
- **Cenários: os de uma divisão desativada para o Homebridge deixam de ser enviados**, tal como os equipamentos. Desaparecem, por isso, da Casa, juntamente com as suas automatizações. Para os manter, ative a divisão antes da atualização.
- A bateria de um equipamento offline mantém na Casa o seu último nível conhecido, em vez de mostrar 0 %.
- Gráficos no Eve: o consumo é mais preciso, e um valor em falta, negativo ou muito elevado já não dá uma medida falsa.
- Gráficos no Eve: a última abertura e o número de aberturas de uma porta ou janela já não mudam quando o sensor volta a enviar o mesmo estado. Uma data errada já guardada é corrigida se o Jeedom souber a correta, mas não o número de aberturas.
- Gráficos no Eve: o histórico pode ser lido assim que o Homebridge arranca. Por vezes era preciso esperar 10 minutos.
- Gráficos no Eve: mudar o nome de um equipamento já não faz perder o seu histórico, e dois equipamentos com o mesmo nome têm cada um o seu. Se vários dos seus equipamentos tiverem o mesmo nome, o histórico deles estava misturado: recomeça do zero.
- O registo já não se enche de avisos «Configured Name» no arranque para os botões, as campainhas e os modos.
- O Homebridge utiliza cerca de 100 MB de memória a menos, e os gráficos no Eve escrevem no disco com muito menos frequência. As dependências devem ser reinstaladas após a atualização do plugin.

28-12-2026
----------

**Novidades:**

- Em cada arranque, um histórico guarda o que mudou e pode afetar o Homebridge: acessórios adicionados, retirados ou recriados na Casa, tipos genéricos, definições, configuração e versões. Está no DebugInfo e no registo *homebridge_historique*.
- Atualização do Homebridge (2.6.0): as dependências devem ser reinstaladas depois de atualizar o plugin.

**Correções:**

- Um equipamento que provoca um erro no arranque já não impede os outros de funcionar. É deixado de lado e o seu erro aparece a vermelho na janela da sua divisão. Se já estava na Casa, fica lá «Sem resposta» até à correção: mantém a sua divisão e as suas automatizações.
- Estores com um estado binário (aberto / fechado): a Casa volta a acompanhar a posição quando o estore é movido a partir do Jeedom.
- Interruptores programáveis: os cliques duplos e longos já não são confundidos com cliques simples. Um botão «Multi-Valor» nunca configurado usa os valores predefinidos (0 simples, 1 duplo, 2 longo).
- Campainha: já não toca uma segunda vez quando o seu estado volta a 0.
- Válvulas: a duração definida na Casa é agora enviada para o Jeedom (*Action/Válvula genérica Tempo*).
- Altifalantes: o silêncio segue o estado do Jeedom, e silenciar já não atua sobre o volume quando existe um comando para isso.
- Termóstatos HC: quando um cenário define as duas temperaturas ao mesmo tempo, o Jeedom recebe agora ambas.
- Lâmpadas: quando um cenário define o brilho e a temperatura da cor ao mesmo tempo, o Jeedom recebe agora ambos. O mesmo se aplica às duas inclinações de um estore.
- Lâmpadas: depois de ajustar o brilho na Casa, as alterações feitas a seguir a partir do Jeedom voltam a chegar à Casa. Bastava uma única lâmpada com iluminação adaptativa para as bloquear em todas.
- O aviso «Nome alterado» já não aparece por engano quando um cenário tem o mesmo número que um equipamento cujo nome mudou.

**Idiomas:**

- A documentação e o changelog existem agora em inglês, alemão, espanhol, italiano e português, e abrem na língua do Jeedom.
- Traduções do plugin corrigidas nestas cinco línguas. Em italiano, a página de configuração e a janela das divisões voltam a funcionar.

23-12-2026
----------

- Página Estado do Jeedom: um simples aviso (acessórios perto do limite, alterações por aplicar…) já não põe o plugin em NOK. Só os verdadeiros problemas o fazem (daemon parado, mais de 149 acessórios, falha das dependências…).
- Depois de guardar uma divisão, o plugin já não pede para reiniciar o daemon por causa de um equipamento sem pseudónimo.
- O plugin já não pede para reiniciar o daemon quando só mudou o valor de um comando (uma hora do nascer do sol, por exemplo).
- Registo do plugin em debug: os detalhes da sincronização já não se repetem cada vez que o Homebridge volta a ler um equipamento.

22-12-2026
----------

**Segurança:**

- **IMPORTANTE**: a autenticação da interface Config-UI-X está agora sempre ativa (a opção para a desativar foi removida). Se a tinha desativado, a interface pede para iniciar sessão: por predefinição admin / admin, se nunca criou uma conta. **Altere esta palavra-passe** (Config-UI-X > menu de três pontos no canto superior direito > Contas de utilizador).
- O pequeno servidor do Homebridge que recebe as definições do Jeedom (nível de registo) só aceita agora os pedidos do Jeedom, na mesma máquina (127.0.0.1) e com a chave API do plugin. Antes, qualquer aparelho da rede podia mudar o nível de registo do Homebridge.
- A chave API usada pelo Homebridge já não aparece no registo quando o Jeedom está inacessível, nem na página de informações do plugin (chaves dos equipamentos hkControl).
- O nome de um plugin a instalar é agora verificado antes de ser passado ao npm.

**Ligação entre o Homebridge e o Jeedom:**

- O Homebridge acede agora ao Jeedom por 127.0.0.1 (mesma máquina) em vez do seu endereço de rede: já não há problema se o endereço IP do Jeedom mudar. Se alterou os IP da lista de permissões do Jeedom (Configurações > Sistema > Configuração > Segurança), verifique se 127.0.0.1 continua lá (é o caso por predefinição).
- Se o Homebridge não conseguir aceder ao Jeedom por 127.0.0.1, o registo explica porquê: 127.0.0.1 ausente da lista de permissões de IP, ou acesso interno do Jeedom em https (não suportado: volte a pô-lo em http).
- Se a chave API do plugin for regenerada no Jeedom, reinicie o daemon (uma mensagem indica-o no registo).

**Página de configuração do plugin:**

- Página reorganizada: estado da ligação no topo, emparelhamento, opções, ferramentas, e as ações de resolução de problemas agrupadas numa secção recolhível.
- Vê-se se a ponte foi adicionada na app Casa, e o estado no topo da página atualiza-se sozinho (já não é preciso recarregar).
- O banner no topo mostra todos os problemas detetados, com um botão para corrigir quando é possível: demasiados acessórios para o HomeKit (149 no máximo), daemon que reinicia em ciclo, alterações ainda não aplicadas (é preciso reiniciar o daemon), avahi parado, erros recentes nos registos… Umas etiquetas resumem o estado (tempo de resposta, número de acessórios com um indicador) e as versões do Homebridge, do Config-UI-X, do Node.js e do homebridge-jeedom.
- Estas verificações aparecem também na página Estado do Jeedom (com uma nova linha «Acesso interno ao Jeedom») e no DebugInfo.
- Equipamento com nome alterado: o banner avisa, antes do reinício do daemon, que o acessório será recriado na Casa (a repor na sua divisão, automatizações a verificar), e propõe pôr o nome antigo como pseudónimo para o evitar. O registo de criação também o assinala.
- Botões de resolução de problemas (Consertar, Reinstalar…): a confirmação explica o que vai acontecer e o que fazer antes e depois. Após uma reparação, mantenha o novo nome da ponte («… Repaired xx»): evita que o iPhone confunda a ponte nova com a antiga.
- Plataformas e acessórios adicionais: um único botão *Plataformas e acessórios* e uma janela com dois separadores, e cada configuração no seu próprio bloco, verificado durante a escrita (já não é preciso separá-las com «&#124;», e um «&#124;» numa palavra-passe ou num endereço já não causa problemas). As suas configurações atuais são retomadas automaticamente.
- Plug-ins para o Homebridge: nova janela. Pesquisa-se um plugin antes de o instalar (versão, descrição, ligações npm e GitHub, compatibilidade com a sua instalação), os plugins instalados são apresentados em fichas com *Atualizar* e *Desinstalar*, e as atualizações disponíveis são verificadas na abertura. Na desinstalação, a configuração que usava o plugin pode ser eliminada ao mesmo tempo. Os plugins que oferecem um formulário são configurados diretamente no Config-UI-X (botão *Configurar*).
- DebugInfo: resumo no topo, categorias expansíveis e coloridas, filtro por equipamento e botão «Copiar para o fórum». As palavras-passe, o PIN e as chaves já não são mostrados.

**Divisões e equipamentos:**

- Janela de uma divisão redesenhada: uma ficha por equipamento com as suas famílias de tipos genéricos e os avisos do último arranque, pesquisa e filtro, e um único botão Guardar, depois *Reiniciar o daemon* para ver os novos avisos.
- Nesta janela, o menu dos tipos genéricos sugere os que correspondem ao comando nas famílias do equipamento, as ações mostram o nome do estado a que estão ligadas, e o pseudónimo altera-se diretamente no cabeçalho da ficha (o alerta de recriação só aparece se o nome for realmente alterado).
- Aparece um conselho quando uma ação e o seu estado não têm tipos da mesma família, ou quando, num equipamento com vários interruptores, uma ação On ou Off não está ligada a nenhum estado (o aviso no arranque também o diz claramente, em vez de «Pas de type générique»).
- Página do plugin: um distintivo vermelho (erro) ou laranja (aviso) nas divisões que têm equipamentos a verificar após o último arranque do daemon. Na janela de uma divisão, os equipamentos com erro aparecem a vermelho.
- Correção: ao abrir uma segunda divisão no plugin, a sua janela de configuração deixava de funcionar corretamente (erro JavaScript).

**Acessórios:**

- Potência elétrica (Eve): uma potência negativa (injeção solar) ou acima de 65 kW é agora mostrada corretamente. O nível sonoro (dB) já não está limitado a 255.
- Identificar um acessório já não provoca duas notificações quando a identificação termina mais cedo.
- Termóstato: os modos Desligado e Auto propostos automaticamente na janela da divisão são aplicados mesmo sem guardar.
- Alarme e termóstato: um modo deixado em «Nenhum» (em casa, noite, arrefecimento…) já não é assinalado como aviso, simplesmente não é proposto na Casa.
- Qualidade do ar (índice personalizável): os limiares também são tidos em conta quando o comando é um texto que contém um número, e o aviso no arranque explica melhor o que falta.

**Instalação:**

- Se o pacote Homebridge já tiver sido atualizado manualmente para uma versão mais recente, a instalação das dependências mantém-no em vez de falhar.
- Jeedom num contentor Docker sem systemd (nomeadamente NAS): as dependências voltam a instalar-se e o daemon arranca, para e mostra o seu estado corretamente.

19-12-2026
----------

- Atualização do pacote Homebridge para 2.0.30

04-12-2026
----------
- Atualização do Homebridge (2.5.1): correções de estabilidade.
- Atualização do pacote Homebridge (2.0.28): NodeJS 26.14 (usado apenas pelo Homebridge) e interface Homebridge (Config-UI-X 5.30.2). O pacote já não apaga a lista dos plugins Homebridge se o seu ficheiro estiver danificado (corte de corrente durante uma atualização, por exemplo).

17-11-2026 (Apenas as dependências)
-------
- **Portões / garagens com botão de alternância**: já não há impulso quando o portão já está no estado pedido. Por exemplo, «E aí Siri, fecha todos os portões» já não abre um portão que está fechado.

15-11-2026
----------
- Atualização do Config-ui-x através do pacote apt homebridge

13-11-2026
----------
- Atualização do pacote apt homebridge (que atualiza o NodeJS usado pelo Homebridge)
- removida a mensagem de erro na atualização do nodejs

10-11-2026
----------
- **Termóstatos**: nova linha «Auto» na personalização dos modos: reenviar a temperatura desejada (como antes, por predefinição), ocultar Auto na Casa, ou executar um comando (por exemplo, o modo Auto de um ar condicionado, também usado pela Siri para «liga o ar condicionado»).
- **Termóstatos**: nova linha «Desligado» na personalização dos modos (termóstato e termóstato HC) para escolher o comando de paragem. É proposto automaticamente pelo nome (Arrêt, Éteint, Stop, Off…, com ou sem acentos e maiúsculas). Nada muda para os termóstatos já configurados: se «Desligado» não fazia nada na Casa, volte a abrir a personalização e guarde.
- **Termóstatos**: aparece um aviso no registo homebridge quando nenhum comando de paragem está configurado («Desligado» na Casa não faz então nada).
- **Termóstatos**: a Casa mostra agora se o termóstato aquece ou arrefece mesmo sem comando «Etat (HUMAIN)» (deduzido do estado e do modo).
- **Termóstatos HC**: a Casa mostra agora se o termóstato está ligado e se aquece ou arrefece (o mosaico ficava em «Desligado»).
- **Termóstatos HC**: correção dos modos aquecer, arrefecer e desligado, que não faziam nada.
- **Termóstatos HC**: ligar a partir da Casa num modo (ex.: Aquecimento a partir de Desligado) já não passa para outro modo (Climatização) alguns segundos depois.
- **Termóstatos**: a Casa mostrava «Auto» quando o modo do termóstato tinha o nome do comando de paragem (ex.: «Éteint») ou um nome com acentos: agora é mostrado o modo correto.
- **Termóstatos**: o mosaico já não passa brevemente por «Auto» numa mudança de modo (caso dos termóstatos virtuais).
- **Identificar**: identificar um acessório a partir da Casa (ou durante a sua adição) mostra uma notificação com o seu nome na página de configuração do plugin.
- A página de configuração do plugin é reservada aos administradores.
- Atualização do Homebridge (2.5.0).
- Atualização do pacote Homebridge (2.0.24).
- Atualização do pacote NodeJS para a versão 26 (usado apenas pelo Homebridge).
- Atualização da biblioteca axios.

30-10-2026
----------
- **Luzes**: migração automática (uma única vez, na atualização) para o funcionamento Info/Estado da Luz binário + Info/Intensidade da luz: o antigo Info/Lumière Etat (Binaire) passa a Info/Estado da Luz e o antigo Info/Lumière Etat numérico passa a Info/Intensidade da luz. Os equipamentos com um Info/Lumière Etat binário e outro numérico (que apareciam como duas luzes) também são migrados. Os equipamentos com várias luzes não são migrados. O detalhe está no registo homebridge.
- **CO**: novo tipo genérico «Alarme CO (Homebridge)» para os detetores binários (0 = normal, 1 = CO detetado). O tipo genérico «CO (ppm)» do core é agora lido como um nível em ppm (mostrado na Casa), com um alarme a partir de 50 ppm se o equipamento não tiver alarme CO. Os comandos binários que tinham o tipo CO passaram automaticamente a alarme CO na atualização.
- **Tomadas múltiplas**: a potência, o consumo e o indicador «em utilização» são agora associados a cada tomada (pela ordem dos comandos), se houver tantos como tomadas.
- **Luzes múltiplas**: a luminosidade, a cor e a temperatura de cor (e os seus comandos) são agora associadas a cada luz (pela ordem dos comandos), se houver tantas como luzes.
- Novo tipo genérico «**Qualidade do ar (PM2.5) (Homebridge)**», mostrado com o índice de qualidade do ar. Sem índice no equipamento, a qualidade do ar é calculada a partir do PM2.5 (norma europeia).
- **Luzes**: correção da cor e da temperatura de cor mostradas quando o equipamento tem várias.
- **Luzes**: correção de uma temperatura de cor inválida quando o valor está vazio ou é 0.
- **Luzes**: sem mínimo/máximo na ação de temperatura de cor, é usado o intervalo predefinido do HomeKit.
- **Configuração do plugin**: a escolha continua visível quando há uma interface guardada (mesmo que só reste uma), uma interface marcada mas ausente é assinalada e ignorada, pré-seleção corrigida (IP interno exato).
- **DebugInfo**: mostra a interface (ou interfaces) usada(s) pelo Homebridge.
- **Verificação da memória**: agora também funciona em contentor (LXC, Docker), e já não há erro «dmesg» no registo http.error.
- Melhoria dos gráficos Eve.
- Refatorização e simplificação do código.
- Atualização da biblioteca express.
- Atualização do pacote Homebridge (2.0.22).
- **Equipamentos divididos** (tomadas, luzes e relés múltiplos…): nome «Equipamento - Comando» (em vez de «/», não permitido no HomeKit) e o pseudónimo é tido em conta.

> Os equipamentos divididos (tomadas, luzes e relés múltiplos) mudam de nome («Equipamento - Comando» em vez de «Equipamento / Comando»). Voltam por isso à divisão predefinida da Casa: é preciso recolocá-los e verificar as automatizações que os usam.

22-10-2026
----------
- atualização do NodeJS para 24.22.1

28-09-2026
----------
- Novo tipo genérico «DOORBELL_STATE» «Estado da campainha (Homebridge)» que se aplica a um comando info do tipo binário. Quando esta info passa a 1 (cabe-lhe voltar a pô-la a 0 no Jeedom, se necessário), gera um evento do tipo campainha no HomeKit => a configurar na app Casa. Pode fazer tocar os HomePods da casa e receberá uma notificação do tipo «Alguém tocou à porta» na divisão onde pôs o equipamento (que aparecerá como «Não suportado» na Casa, mas é normal). Isto resolve o atraso no início dos sons desde o AirPlay 2 para o plugin homePTalk, se o usar como campainha!
- Correção quando foi posto o tipo genérico Energia e não Consumo
- Correção da tolerância nos tipos genéricos Estores/Estores invertidos e Janelas motorizadas para 1%
- Correção de um currentValue esquecido no tipo genérico «Janelas motorizadas» e de um estado em tempo real nos Estores
- Correção das unidades no tipo genérico Visibilidade
- Correção da desativação do HTTPS apenas para o plugin homebridge-jeedom e não para os outros plugins para o Homebridge
- Correção da dupla atribuição desnecessária dos serviços, arranque mais rápido do daemon

27-09-2026
----------
- Correção da exclusão da cópia de segurança (cerca de 80 MB a menos no seu tamanho)

25-09-2026
----------
- Atualização do pacote Homebridge

16-09-2026
----------
- Correção do videoProcessor se tivesse um configurado

11-09-2026
--------
- **Requer Jeedom 4.6 e Debian 12**
- Passagem para o Homebridge 2.4.0 (versão fixa) em modo APT
- Passagem para o modo Serviço (hb-service)
- Passagem para o Homebridge-Config-UI-X 5.28.0 (latest)
- Uso de um NodeJS e NPM separados dos do Jeedom: NodeJS 24
- O NodeJS do core já não é reinstalado ao usar "Reinstalar" ou "Reparação e reinstalação"
- Instalação automática do homebridge-camera-ffmpeg v4 se não houver câmaras; se tiver câmaras, é proposta uma migração (necessária para o Homebridge 2).
- Removida uma antiga migração do homebridge-camera-ffmpeg que ainda podia aparecer às vezes...
- Passagem para o advertiser AVAHI em vez de Bonjour-HAP.
- Melhor gestão dos plugins com scope @repo/homebridge-exemplo (mas ainda não podem ser instalados/desinstalados em "Gerir os plugins para o Homebridge", só no Config-ui-x)
- Verificação de que o homebridge-jeedom está presente antes de iniciar o daemon, para evitar que todos os equipamentos voltem à divisão predefinida se não estiver.
- Atualização das bibliotecas clipboard.js e de geração do código QR.
- Removidos os binários do homebridge e os plugins da cópia de segurança do Jeedom (mas mantêm-se as configurações)

> Se tinha plugins adicionais no homebridge, as suas configurações são mantidas na migração, **MAS** se não indicaram que são compatíveis com o Homebridge 2, tem de os reinstalar (com o Config-UI-X ou em "Gerir os plugins para o homebridge"); é possível que voltem à divisão predefinida ou que não funcionem... Se indicaram a sua compatibilidade com o Homebridge 2, o plugin migra-os por si.

> AINDA NÃO É ACONSELHADO ATIVAR O MATTER NO CONFIG-UI-X!!! (teria apenas a ponte em Matter, por enquanto sem acessórios Jeedom...)

21-08-2026
----------
> Esta é a última versão compatível com Debian 11 (sem suporte a partir de 30-08-2026) e Jeedom < 4.6
- Adicionadas as colunas "Tipo do comando", "Mín./Máx. do comando" e "Exemplo de valor" ao lado da atribuição dos tipos genéricos, para perceber melhor que valor o comando info fornece e encontrar o tipo genérico adequado.
- Subida do nodejs para 22 e do homebridge para 1.11.2

31-10-2025
----------
- Atualização Homebridge 1.11.1
- Em caso de reparação, o novo nome já não contém "_", desaconselhado nos últimos iOS
- Limpeza dos registos para retirar o que diz respeito à interface config-ui-x em modo muito detalhado
- Preparativos diversos para o Homebridge v2

15-07-2025
----------
- Forçado o homebridge-config-ui-x na versão 4.80.0, porque a versão 5.0.0 parece falhar sem uma mensagem de erro clara

07-04-2025 (apenas dependências)
----------
- Correção de um problema do ExpressJS 5. (Breaking change, changing "query parser" to "extended")
- Correção de uma falha quando uma cor não é uma cadeia de caracteres (tipo genérico errado)

24-03-2025
----------
- Removida a análise de gpu_mem em /boot/config.txt para os RPi 4+
- Correção em preparação para o Homebridge V2

26-02-2025
----------
- Removido o alerta sobre o jsonRPC estar ativado ou não no Jeedom, uma vez que esta chave já não existe (sem incidência no resto do plugin)

21-02-2025
----------
- Homebridge 1.9.0
- Homebridge-camera-ffmpeg em v4 SE aceitou a janela que se abre na configuração do homebridge (e fez portanto o necessário no JSON e na Casa) (alteração da fonte de instalação)
- Melhores traduções

27-01-2025
----------
- Nova versão urgente. O Homebridge-camera-ffmpeg lançou esta noite uma versão 4 que força as câmaras a ficarem em modo "unbridged" (ou seja, é preciso adicionar as câmaras manualmente, uma a uma, à Casa).
- Esta versão mantém a versão 3.1.4 do Homebridge-camera-ffmpeg enquanto não aceitar a janela que se abre na configuração do homebridge (e fizer portanto o necessário no JSON e na Casa)

22-11-2024 - Apenas dependências
----------
- Correção do tipo genérico "Fuga de água" para funcionar como "Inundação"

06-11-2024
----------
- Homebridge 1.8.5: nenhuma alteração relevante

25-09-2024
----------
- Removido o OMX por estar obsoleto, só resta o V4L (em RPi)
- Correção de um erro que impedia a atualização da lista dos plugins para o homebridge instalados quando há uma atualização do npm pendente

24-09-2024
--------
- Mais informações sobre o sistema ao usar o ícone "Comunidade"
- Se não for encontrado um utilizador adequado para o homebridge, é criado um
- Atualização das traduções
- Adicionados entre () no plugin os outros plugins que podem usar os mesmos tipos genéricos (por ex. Jeemate, FreeboxOS, etc.)
- Instalação do ffmpeg-for-homebridge separadamente do homebridge-camera-ffmpeg (senão, estranhamente, não instala a sua versão especial do ffmpeg?!)
- Uso forçado do ffmpeg-for-homebridge como videoProcessor do homebridge-camera-ffmpeg

12-09-2024
-------------
- Migração para o NodeJS 20

10/11-09-2024
----------
- Atualização para permitir atualizações no Debian > 12.0

29-08-2024
----------
- Correção de uma falha com o plugin Weather (Météo)
- Jeedom 4.4 Obrigatório
- Debian 11 obrigatório

27-08-2024
----------
- Possibilidade de recusar o suporte escrevendo "AucunSupport" no campo mágico escondido no fundo da configuração do plugin (permite relançar as dependências em Debian 10)
- **MAS ATENÇÃO: A PARTIR DO FIM DE SETEMBRO, O JEEDOM VAI PASSAR PARA NODEJS 20, QUE NÃO FUNCIONA EM DEBIAN 10, POR ISSO FICARÁ BLOQUEADO NA MESMA: MIGRE!**

12-08-2024
-------
- Correção no nível Warning para ser mostrado a cores no Jeedom 4.4
- Alinhamento dos níveis de registo para o registo de criação (homebridge_start)
- Se uma luz não tiver ação ON/OFF mas apenas um regulador de luminosidade, o ON/OFF no HomeKit passa a pôr a luminosidade a 0 ou no máximo.
- Correções para compatibilidade com HAP-NodeJS v1 e Homebridge v2
- Atualização Homebridge 1.8.4
- Traduções e atualização das traduções em inglês, alemão, espanhol, italiano e português

04-07-2024
----------
- Correção de divisão vazia com apenas um alarme em Debian 12 PHP 8
  
03-07-2024
----------
- Homebridge 1.8.3
- Nenhuma outra alteração, apenas uma atualização para indicar no market que o Debian 10 Buster já não é suportado.

12-06-2024
----------
- Mostra um aviso se ainda estiver em Debian 10 Buster: a partir de 1 de julho de 2024, o seu sistema deixa de ser suportado e já não poderá recorrer ao suporte para este plugin. Atualize para Debian 11.
- Adicionado no DebugInfo um alerta se houver problemas de memória no seu sistema.
- Adicionado na configuração do plugin um alerta se houver problemas de memória no seu sistema.

28-05-2024
----------
- A instalação das dependências em buster deixa de ser forçada após 30 de junho de 2024 (fim do suporte do buster). Assim o daemon pode continuar a funcionar tal como está, sem forçar as dependências se houver atualizações de bibliotecas. A partir dessa data, o buster deixa de ser suportado pelo plugin, mas deverá continuar a funcionar tal como está graças a esta alteração. Exceto em novas instalações em buster, mas isso não deverá acontecer.
- Correção do envio das informações para a comunidade ao clicar no ícone: as informações de depuração estão agora entre ''' para serem mostradas como código.

20-05-2024
----------
- Homebridge 1.8.2
- Melhor gestão das conversões de valores para os estores 0-99 e 0-255.
- Melhor paragem do daemon.

14-04-2024
----------
- Melhor gestão da versão do NodeJS e do NPM e da vigilância das dependências para estas versões.
- Atualização do NPM se necessário.
- Correção de um erro de registo no comando restore do plugin.
- Mudança de site para a geração do código QR: a Google encerrou o seu serviço.

11-03-2024
----------
- Botão Reinstalar na configuração do plugin: melhor desinstalação antes de reinstalar.
- Alerta de incompatibilidade com Debian Stretch (9) na instalação. Pede para atualizar (já é altura!).

18-02-2024
----------
- Alteração dos parâmetros das dependências.
- Correção da paragem do daemon, que podia não esperar que este estivesse parado

15-02-2024
----------
- Alteração da chamada ao script das dependências: os argumentos têm agora um nome e já não dependem da sua ordem. Não implica nenhuma mudança para a maioria dos utilizadores.

14-02-2024
-------
- Refatorização do código e otimizações diversas.
- Uso do axios em vez do request, que está obsoleto.
- Homebridge 1.7.0 (sem alterações).
- Suporte do plugin Boiler.
- Removida a coloração, o Core 4.4 trata disso.
- Correção dos valores de ações com vírgula que deixavam de passar (termóstato, etc.).
- Melhoria dos registos em caso de erro.
- Já não é preciso reiniciar o daemon ao mudar o nível de registo na configuração do plugin, a informação é enviada diretamente ao daemon.
- 5 minutos após o cron Daily do Jeedom, verifica-se se regenerou a chave do administrador; se for o caso, o daemon é reiniciado para evitar os "Vous n'êtes pas autorisé à effectuer cette action" (Não está autorizado a efetuar esta ação).
- Neste contexto, mudança na seleção do administrador para fazer as chamadas ao Core:
	- Se existir um administrador que marcou a caixa "Não regenerar a chave", usa-se esse administrador. (Precisamente para evitar esses reinícios do daemon de 3 em 3 meses).
	- Se existir um administrador local, usa-se esse administrador.
	- Senão, usa-se um administrador que tenha apenas a API ativada (como antes).
	- Se não houver nenhum administrador, aparece uma mensagem clara no registo.
- O daemon escuta numa porta aleatória exceto em Docker (8582) **a abrir se o seu Docker for externo ao Jeedom**!
- Criação de uma fila de processamento para enviar as ações ao Jeedom: são enviadas uma a uma, de forma sequencial e cronológica. Evita que o Jeedom sature quando se diz "E aí Siri, apaga todas as luzes" ou se lança uma grande cena, por exemplo.
- Melhoria da gestão dos Estores e Janelas motorizadas.
- Ícone Comunidade para o Jeedom 4.4.
- Melhor vigilância do processo homebridge.
- Melhor paragem do processo homebridge.
- Melhor gestão das interfaces ao restaurar o Jeedom num sistema diferente.
- Melhor vigilância das dependências e verificação de mais parâmetros para determinar que estão OK.
- Mais informações na página Estado do Jeedom.
- Melhoria da geração dos comandos e eqLogic a enviar ao plugin: arranque do daemon mais rápido.
- Dependências forçadas em IPv4

>Problema conhecido: os tipos genéricos "Interruptor programável (multivalor)" e "Interruptor programável binário" continuam problemáticos.

05-01-2024
----------
- Exigido no mínimo NodeJS 18.15 em previsão do Homebridge 1.7.0 (dependências relançadas se não for o caso)
- mqtt retirado das dependências: não é preciso e é carregado por outra dependência.

31-10-2023
----------
- Apenas dependências: alteração para não falhar se o plugin não estiver a correr no jeedom.

30-09-2023
--------
- NodeJS 18

23-08-2023
----------
- Recuo nas inversões binárias porque não é muito claro que valores devem ser mostrados (o widget core presence parece invertido em relação ao widget core default)

22-08-2023
--------
- Removida a migração sendToApp -> sendToHomebridge (antiga migração que já não é necessária)
- A inversão binária é tida em conta em *Presença Ocupação (Homebridge)* e em *Presença* (antes não parecia necessário, mas algumas pessoas com IPX têm este caso...)

17-07-2023
----------
- Homebridge 1.6.1 para todos (não só para quem relança as dependências)

05-05-2023 - Apenas dependências
----------
- Homebridge 1.6.1 (nenhuma alteração (atualização para quem usa o homebridge sem jeedom + para os programadores de plugins (não afetado)))
- Melhor comparação dos modos de alarme (em minúsculas)
- Mudança de nome dos detetores de movimento múltiplos num mesmo equipamento: usa-se o nome do comando no Jeedom (para reenviar melhor o Aqara FP2, por ex.)

21-04-2023
----------

- Melhor comparação dos ficheiros de configuração para saber se a alteração vem do config-ui-x ou do jeedom (alguns sistemas acrescentam um carácter especial no fim do ficheiro e não tratam as / da mesma forma)

03-04-2023
----------

- Pequena correção de erros ajax no Jeedom 4.4

24-02-2023
------

- **Grande novidade**: as plataformas e os acessórios podem ser alterados diretamente no config-ui-x sem os copiar depois para as plataformas e acessórios adicionais, como era recomendado antes! ATENÇÃO: não é possível alterar a ponte nem a plataforma homebridge-jeedom ou homebridge-config-ui-x!!! apenas os adicionais (plataformas e acessórios).
- Novo registo homebridge_start com o início do registo homebridge_daemon (a criação dos equipamentos), mesmo que o jeedom tenha apagado o início do registo.
- Correção de uma mensagem de erro nos registos sem qualquer consequência (nos nomes dos modos, etc.).
- Adicionado o número de equipamentos e cenários marcados para "Enviar para Homebridge" por divisão diretamente na lista das divisões.
- A interface config-ui-x está agora na mesma língua que o navegador, já não forçada em francês.
- Alteração da importação das câmaras do plugin Surveillance Station (Synology) porque o plugin foi modificado

01-01-2023
----------------

- Suporte do tipo genérico "Info/Intensidade da luz" e atualização da documentação + exemplos de luzes
- Correção de um erro quando não há pilha de erro
- Gestão das portas de garagem vindas do hkControl
- Aumento do tempo limite de instalação das dependências para 60 min
- Plugin Diagral_eOne: com o acordo de @mguyard, removida a configuração dos modos porque o plugin dele já o faz e não é preciso alterá-la
- Correção da ativação dos Interruptores programáveis na interface do plugin.
- Correção para iOS 16+: quando havia vários interruptores num mesmo equipamento (plugin Mode, Subir/Descer/Stop em alguns estores, gravação de câmara, interruptores múltiplos no mesmo equipamento, etc.), desde o iOS 16 ficavam com o nome do equipamento e não com o do comando de estado do interruptor, porque a Apple tinha mudado um comportamento. Agora uso ConfiguredName, que permite mudar esse nome diretamente! Em contrapartida, substitui o nome que possa ter posto!
- Ocultado o aviso dos hubs HomeKit, porque já não são anunciados na rede se se tiver migrado para a nova arquitetura HomeKit no iOS 16.2
- Homebridge 1.6.0

**Erro conhecido**

- O tipo genérico "Info/Interruptores programáveis (multivalor)" -*apenas se usar botões múltiplos!*- (se houver ; nos valores) tem problemas, aparentemente desde o iOS 16.2. Estou à procura de uma solução.

24-08-2022
----------------

- Memorização da versão anterior em cada atualização, para os utilizadores que dizem "desde a última atualização" sem saber exatamente de que versão vêm (mostrada no início do registo das dependências)
- Melhor vigilância do daemon


03-08-2022
----------------

- Autenticação ativada por predefinição no homebridge-config-ui-x (porque mudaram isso e a tornaram obrigatória)
- Removida a configuração automática das luzes no zigbee2mqtt em previsão de uma próxima alteração do daemon
- Zigbee2mqtt: removido o tipo genérico temperatura nos device_temperature (não faz sentido...)


27-07-2022
----------------

- Homebridge 1.5.0
- Após a restauração de uma cópia de segurança do jeedom, verifica-se se a lista das interfaces de rede mudou (restauração noutro sistema). Se os nomes das interfaces mudaram, são retirados da seleção. Se não restar nenhuma interface escolhida, a escolha é reposta.
- Adicionado um botão reinstalar para reinstalar apenas o Homebridge e o NodeJS (sem reparar e, portanto, mantendo o existente).
- Excluído o plugin "conso" porque os seus equipamentos têm mais de 100 comandos e o homebridge não gosta disso.
- Adicionada no DebugInfo a compatibilidade com v4l2m2m (codec de vídeo para Raspberry que substitui o omx)
- Revisão das frases de alerta nas reparações, reparar e reinstalar, e reinstalar. Melhor gestão do "loading" durante a reparação e atualização do novo nome do homebridge por refresh.
- Eliminação das configurações do plugin se for removido do jeedom
- Adicionado um botão para exportar o DebugInfo de um único equipamento ao lado do seu nome quando o registo está no nível Debug ou Info
- Melhor daemon_stop
- A instalação das dependências para sem continuar o resto em certos erros (vê-se mais depressa o erro em vez de continuar para nada)

01-06-2022
--------------------

- Ignora os equipamentos do plugin mobile, que podem causar problemas
- Correções ortográficas
- homebridge 1.4.1
- No Raspberry Pi, suporte do codec h264_v4l2m2m, que promete melhor desempenho; sobretudo, o omx está obsoleto (e não é compatível com 64 bits). (é preciso reimportar a câmara ou alterar o vcodec na plataforma.)
- Mais detalhes durante a instalação das dependências entre 70 e 80%
- Correção em caso de termóstato com temperatura negativa
- Usa NodeJS 16

14-04-2022
-------------------------------

**Novas funcionalidades:**

- Tradução completa em ES (gracias @Bull)
- Migração dos comandos custom diretamente para a configuração dos equipamentos (grande alteração!!)
- Migração dos tipos genéricos homebridge diretamente para o tipo do comando (melhor para os jeedom >4.2.5; nos outros, o tipo genérico pode aparecer vazio no ecrã do comando no core)
- Em teste: se o jeedom estiver em https na rede local (antes: não suportado, agora: continua não aconselhado), o daemon ignora os eventuais problemas de certificado (e mostra um warning)
- Gestão de "Meteorologia Chuva (homebridge)", "Meteorologia Neve (homebridge)" e "Meteorologia Temperatura mín." apenas no Eve!
- Novo tipo genérico "Qualidade do ar (índice personalizável)(homebridge)" para definir os patamares de qualidade do ar. DEVE usar a unidade µg/m3 ou ppb.
- Os parâmetros dos alarmes, dos termóstatos, da qualidade do ar (índice personalizável), dos botões programáveis e das garagens/portões aparecem agora de forma dinâmica ao escolher o tipo genérico! já não é preciso recarregar a janela!
- Em modo Debug: os equipamentos desativados aparecem riscados a vermelho na configuração das divisões (com um alerta a dizer que não serão enviados para o homebridge)
- As divisões desativadas são mostradas a vermelho
- Mostrada a ligação para a configuração do equipamento (numa nova janela)
- Removido o nome da divisão antes do equipamento (era redundante) e equipamentos ordenados por nome nas divisões
- Divisões mostradas como na 4.2, com cores e modo tabela
- Simplificação do código

>**Atenção:** por predefinição, uma nova divisão já não é enviada diretamente para o Homebridge, é preciso marcá-la (a sua escolha anterior é normalmente mantida)

**Correções:**

- Não mostrar a interface docker na escolha das interfaces em que o homebridge envia/escuta.
- Correção para as lâmpadas Zigbee2MQTT do plugin ZigbeeLinker. (tipos genéricos "Info/Lumière Etat (Binaire)" no comando Etat e "Lumière Etat" no comando Luminosité (valor))
- Correção: se for feita uma reparação num sistema sem nome, a ponte é na mesma chamada Jeedom_...
- Gestão e correções dos tipos genéricos para o plugin MeteoFull.
- Alterações cosméticas e de alinhamento.

11-04-2022
----------
- Não mudou absolutamente nada, só voltei a clicar sem querer em "publicar no market"...

20-03-2022
----------
- Correção da migração das divisões que nunca foram guardadas como adicionadas automaticamente ao homebridge. (para quem ainda não tinha migrado; os outros têm de voltar a marcar as suas divisões)

28-02-2022
----------
- Correção para o Jeedom 4.2.13 (forçar a ativação da API)

16-02-2022
----------
- Versão do Jeedom 4.0 MÍNIMO!!! o plugin numa V3 já não receberá atualizações e deixa de ser suportado!

**Novas funcionalidades:**

- Iluminação adaptativa (nas lâmpadas que gerem a temperatura de cor): em teste por enquanto (funcionalidade em beta para verificar se todos os casos são tidos em conta, deem-me a vossa opinião!), teste integrado se a lâmpada tiver os comandos certos, dois casos:
	- ou a lâmpada acende quando a temperatura de cor é alterada: é preciso retirar a iluminação adaptativa sempre que se apaga a lâmpada, senão ela acende-se sozinha!
	- ou a lâmpada não acende quando a temperatura de cor é alterada: situação ideal! pode-se manter a iluminação adaptativa em permanência!
- Teste integrado para ver em que caso está a lâmpada! este teste altera a temperatura de cor e verifica depois se a lâmpada acendeu.
- Colocação em cache da lista dos hubs HomeKit, porque é obrigatório ter **pelo menos um** para usar a iluminação adaptativa.
- "Ativar a divisão" é agora independente da app móvel: uma divisão ativada no homebridge só o está para o homebridge!
- O tipo genérico "Action/Botão Trancar Fechadura" já não é obrigatório para as fechaduras (para os trincos elétricos, por exemplo)
- Agora é possível usar vários tipos "Interruptores" normais num mesmo equipamento! (a referência ao estado nos comandos é obrigatória, ver documentação, resolução de problemas > Ponto importante)
- Os estados definidos para uma porta de garagem/portão podem agora ser uma cadeia de caracteres.
- Se um estado de garagem/portão tiver um valor não definido nos valores configuráveis, o estado será "Parado durante a abertura". (Para gerir as garagens com percentagem de abertura)
- Homebridge 1.4.0
- Regresso ao "latest" do homebridge-gsh em vez da 2.2.0 (que já era a última, mas assim obtém-se a próxima versão nova)
- Adicionadas traduções en_US (100% traduzido), pt_PT (100% traduzido, obrigado @BLRPERES!), es_ES (56% traduzido) e de_DE (40% traduzido)

**Correções:**

- Melhor gestão no caso de um alarme sem modos.
- Correção para o plugin de meteorologia: havia tipos genéricos em duplicado no plugin oficial.
- Correção do estado dos termóstatos se for usado es_ES, pt_PT ou de_DE
- Correção cosmética da apresentação dos plugins para o homebridge instalados na 4.2
- Correção cosmética da apresentação dos alertas JSON das plataformas e acessórios adicionais na 4.2
- Correção de um warning no registo do daemon quando se mostravam todos os registos
- Correção dos gráficos Eve se o serial do equipamento contivesse uma "/" (jMQTT ou zigbee2mqtt, por ex.): os gráficos não apareciam (se lhe aconteceu, desmarque/reinicie o daemon/volte a marcar e reinicie o daemon)
- Correção para os plugins de alarme (oficial + verisure + diagralOne) quando se passava de Desativado para um modo diferente do escolhido anteriormente.


10-02-2022
----------

- Congelamento da versão do plugin para o Jeedom V3 na estável de 17-12-2021. A V3 já não terá atualizações do plugin. Fim do suporte para a V3. Se recebeu esta atualização, ainda está em V3: atualize para V4 no mínimo o mais depressa possível!

17-12-2021
----------

- Se um estore não tiver estado e apenas os botões Subir e/ou Descer e/ou Stop, são criados interruptores para esses botões.
- Correção de imagens na 4.2 + copiar e colar no debugInfo
- Compatibilidade GenType com a 4.2
- O tipo genérico "Fuga de água" passa a ser como o tipo genérico "Inundação" (é um duplicado, mas enfim...)
- Adicionado o modo 0 se não for encontrado nenhum modo para o alarme (a Casa comporta-se melhor em caso de uso não normal dos tipos genéricos de alarme)
- Não devolver nenhum valor para o alarme se ALARM_ENABLE_STATE = 1 (a Casa comporta-se melhor em caso de uso não normal dos tipos genéricos de alarme)
- O estado do estore pode agora ser binário (e o estado de fecho também), e nesse caso o invertBinary também é suportado.

08-12-2021
----------
- Homebridge 1.3.8
- Homebridge-gsh 2.2.0
- adicionado --allow-releaseinfo-change ao apt update para evitar erros se o debian mudar de release

16-09-2021
----------
- Homebridge-gsh 2.1.0

18-08-2021
----------
- Compatibilidade com Debian 11 (uso de node em vez de nodejs)

17-08-2021
----------
- Homebridge 1.3.4 (usando 'bonjour-hap' em vez de 'ciao' enquanto o 'ciao' não estiver afinado)
- Suporte de um novo tipo genérico específico do homebridge "Info/Estore Estado Fecho (homebridge)" que gere os estores com percentagem de fecho (100% = fechado / 0% = aberto) em vez de abertura
- Código QR mostrado mais depressa (colocação em cache)
- Simplificação do código se jeedom >3.2.1 (o que será sempre o caso, uma vez que o plugin requer 3.3.24)
- Gestão de várias interfaces de rede: se for o caso (além de tun), a configuração do plugin permite selecionar a interface na qual publicar o mDNS do homebridge (atenção aos ciclos!!! só deve ser usado se o sistema fizer a ponte entre duas redes!!!)
- Correção de um pequeno erro de apresentação dos termóstatos na configuração dos modos
- Melhor apresentação em caso de erro do código PIN no plugin
- Aumento do prazo de 3 para 7 segundos na verificação do github

16-03-2021
----------
- Correção para accessories vazio

20-02-2021
----------
- Correção da validação JSON em caso de plataformas e acessórios vazios
- Desativação da correção ortográfica nas textarea das plataformas e acessórios
- Mudança do modo de instalação do plugin homebridge-jeedom para ser compatível com o npm 7
- Bloquear o homebridge na 1.1.7 enquanto a 1.3.x não for testada em beta

08-02-2021
-----------
- Correção para voltar a Sem tipo genérico se o tipo genérico for um tipo (homebridge) no safari.
- Validador JSON nas plataformas e acessórios adicionais (obrigatório para guardar).
- Mensagem no config.json para evitar que os utilizadores o alterem diretamente e que seja substituído.
- Ocultar o "heartbeat" na configuração do plugin, porque não faz sentido por não haver eqLogic.
- Correção: um termóstato com apenas uma temperatura desejada (info+ação) mantém-se ativado

20-01-2021
-------------
- Atualização homebridge 1.1.7
- Novos tipos genéricos para gerir a inclinação dos estores, horizontal ou vertical. (um estado e uma ação)
	- Estore Estado Inclinação Horizontal (Homebridge)
	- Estore Slider Inclinação Horizontal (Homebridge)
	- Estore Estado Inclinação Vertical (Homebridge)
	- Estore Slider Inclinação Vertical (Homebridge)
- "scheduledBackupDisable" no config-ui-x: o jeedom trata da cópia de segurança, não é preciso.
- Melhor correção para os problemas de prefix do NodeJS.
- Correção de um problema com a ordem dos comandos nos Estores e Janelas automáticos.
- Adicionado o HomePod mini à lista dos hubs HomeKit reconhecidos.
- Correção de uma mensagem de erro se o google não responder na criação do código QR.
- O Homebridge já não recebe os eventos do jeedom dos comandos de equipamentos não enviados para o homebridge.
- Melhor indicação da utilidade do equipamento câmara na sua divisão. O JSON já não é mostrado aí (usar a importação).
- Melhoria do DebugInfo para a cache.
- Correção se o consumo total (elétrico) estiver em Wh -> converter para kWh e se a potência estiver em kW -> converter para W
- Correção da cor das luzes: deverá ser muito mais precisa (e já não vermelha quando era branca)
- Gestão da autenticação do Config-UI-X: depois de ativada na configuração do homebridge, pode alterá-la em Config-UI-X > três pontos no canto superior direito > Gestão de utilizadores. É possível que o seu cookie continue válido; termine a sessão do Config-UI-X (menu de três pontos) para verificar.
- Adicionado (?) na configuração, além do tooltip, para dar mais informações sobre algumas funções.
- Melhor paragem do daemon, mais respeitosa, para dar tempo ao homebridge de escrever a sua cache se o sistema for demasiado lento.

18-01-2021
----------
- Mensagem de erro no registo "homebridge" quando adiciona uma plataforma adicional com um JSON inválido.
- A plataforma é adicionada apesar do erro de JSON inválido -> falha do daemon, mas pelo menos terá uma mensagem de erro.
- Verificação de que o NodeJS está instalado para dependances_info.

07-01-2021
----------
- Nova imagem no market
- Ícone sem o nome do plugin (nova norma)

23-12-2020
----------
- Correção da descrição (multilingue) e das capturas no market

23&24-11-2020
-------------
- Correção do npm prefix apenas se o npm existir na máquina

16&17-11-2020
----------
- Atualização da documentação em vários pontos
- Correções ortográficas.
- Atualização da instalação do nodejs 12.19.0 em arm6l (Mini+, raspberry 1, 2 ou 0). não suportado, mas best effort.
- Correção de problemas de prefix na sua instalação (devidos a outro plugin ou a uma manipulação manual)
- Registo de comando vazio como erro (falha ao clicar em Testar no comando de outro plugin) no registo "homebridge"
- Bloqueio da instalação em i386 32 bits buster.

06&07-11-2020
-------------
- Fusão automática de várias plataformas camera-ffmpeg numa única plataforma com várias câmaras.
- Adicionada a possibilidade de não integrar automaticamente um equipamento no homebridge por predefinição (ver configuração do plugin).
- Importação através de um botão das câmaras do plugin camera (**se tiverem um "URL do fluxo"**; verifique depois a importação nas plataformas adicionais! **Não altere depois o serialNumber, senão na próxima importação terá um duplicado**).
- Importação através de um botão das câmaras do plugin Hikvision.
- Importação através de um botão das câmaras do plugin Synology Surveillance Station.
- A instalação das dependências corrige automaticamente certos erros do Linux no gestor de pacotes.
- Separação dos registos de depuração nativos do homebridge e dos seus plugins num botão na configuração do plugin. Assim o registo é mais simples e legível para os utilizadores, mesmo em modo debug, e o suporte é mais simples com registos mais concisos.
- Instalação do homebridge-config-ui-x através das dependências + botão para lhe aceder. (instalar/desinstalar/atualizar plugins + reiniciar o homebridge + ver se os acessórios funcionam (prático para quem usa homebridge-alexa ou homebridge-gsh e não tem um iDevice)!)

>**_ATENÇÃO_: qualquer alteração à configuração feita nesta interface não será (ainda) tida em conta, por enquanto é apenas para teste!**

- Removida a possibilidade de migrar do **homebridge do plugin mobile** para o **homebridge independente** (a separação ocorreu há 3 anos)
- Fim oficial do suporte para Debian 8 Jessie.
- Atualização do Homebridge para 1.1.6 e do HAP-NodeJS para 0.7.9 (as versões seguintes dão problemas a algumas pessoas...)
- Atualização do homebridge-alexa para a última versão
- Atualização do homebridge-camera-ffmpeg para a última versão (ffmpeg integrado que suporta áudio com codec nativo)
- Instalação do homebridge-config-ui-x na última versão
- Instalação do homebridge-gsh na última versão

>**_ATENÇÃO_: desde a versão 2.0.0 do homebridge-camera-ffmpeg, as câmaras fazem parte da ponte Jeedom!!! Após o reinício do daemon nesta atualização, terá as câmaras em duplicado na Casa: terá de eliminar a antiga e manter a que está ligada à ponte Jeedom. Para ver a diferença, toque na roda dentada da câmara: por baixo de "Incluir nos favoritos" verá "Ponte >"**

![Exemple](https://raw.githubusercontent.com/NebzHB/jeedom_docs/master/plugins/homebridge/images/exemple.jpg){:width="300px"}
**Exemplo de câmara a MANTER na migração!**

- Para o ajudar a fazer esta alteração, aparece uma pequena ajuda na configuração do plugin na primeira vez SE o daemon estiver iniciado e SE tiver câmaras e SE ainda não a tiver validado.

![ProcedureMigrationCameras](../images/migrationCameras.png){:height="300px"}

>**_ATENÇÃO_: se tiver problemas de fluxo após a migração, mude o nome da câmara nas plataformas adicionais e reinicie o daemon**



30-07-2020
----------
- Preparação do jeedom para o upgrade (isto não quer dizer que chegue a 1 de agosto ;) ainda há coisas a depurar)

11&12-05-2020
-------------
- Preparação do suporte do FFMPEG integrado se homebridge-camera-ffmpeg >= 0.1.17 (se não indicado em videoProcessor na plataforma adicional)
- Adicionado audio:true, se for o caso, na proposta de configuração da câmara na divisão.
- Alteração das prioridades da configuração personalizada para alarme e termóstato (pré-configuração nos plugins de alarme).
- Os modos voltam a ser mostrados para verisure, para permitir aos utilizadores reconfigurar a pré-configuração.
- **_ATENÇÃO_: após 30-06-2020, o plugin deixa de ser compatível com Debian Jessie (8). Já é um pouco o caso atualmente, mas para quem não atualiza há muito tempo era possível que o plugin funcionasse...**

> https://community.jeedom.com/t/homebridge-et-tous-mes-plugins-utilisant-nodejs-fin-de-support-de-debian-8-jessie-le-30-juin/26999

- **_ATENÇÃO_: os sistemas x86 de 32 bits já não são suportados há algum tempo no NodeJS12, pelo que a instalação das dependências se torna impossível nesse caso, com uma mensagem clara.**

27&28-04-2020
-------------
- Contornado um problema do repo jeedom

19-04-2020
-------------
- Correção das estimativas de framerate e tamanho das câmaras na proposta de JSON mostrada
- Correção se não houver URL de captura de imagem mas apenas um fluxo rtsp das câmaras na proposta de JSON mostrada
- Correção da deteção de RPi para propor OMX como codec das câmaras na proposta de JSON mostrada
- Predefinição dos modos de alarme e termóstato para os plugins de terceiros (Verisure, por exemplo)
- Correção da instalação das dependências em sistemas antigos e smart

30-03-2020
-------------

- Correção do branch no DebugInfo
- Correção das cores laranja nos select para Janelas motorizadas + CO
- Mudança do tipo de letra dos registos para monospaced
- Novo sistema de registo das dependências, mais claro: vê-se logo se há um problema ou não


13-02-2020
-------------

- Uso do método de filtragem (através da cache homebridge::event) dos eventos do core (event::changes) para deixar de receber os eventos de comandos sem tipo genérico (menos carga de processamento e registos mais simples, sobretudo para quem tem blea e unifi ou qualquer plugin que faça muitas atualizações)
- Mostrado o branch nas dependências
- Linha de informação do sistema no início da instalação das dependências
- correção do "copiar tudo" no debugInfo

28-01-2020
-------------

- Registos mais claros no daemon
- Arquitetura no DebugInfo
- Mostradas informações de depuração no início da instalação das dependências
- Verificação de que o npm existe antes de instalar/desinstalar um plugin para o homebridge

17-01-2020
-------------

- Correção de um erro se $eqLogicToSave estiver vazio
- Mostrados todos os tipos genéricos (mesmo Alarme, Câmara, Modo, Meteorologia, etc.)
- Mostrada a configuração dos modos de alarme mesmo sem plugin de alarme (é preciso recarregar depois de definir Action/Modo do alarme e guardar)
- Reclassificação do tipo genérico "Qualidade do ar (Índice AQI) (Homebridge)" em Ambiente
- Os tipos genéricos específicos do Homebridge voltam a estar a laranja (funcionava na V3) na V4

09-01-2020
-------------

- Correção do erro 500 na instalação de um plugin para o homebridge
- Arranque do daemon em Insecure se houver configuração para google-smarthome (como a alexa)

02-01-2020
-------------

- Melhor cálculo da resolução da câmara (menos 0) para o JSON da câmara e "UNKNOWN PLEASE SEE CAM DOCUMENTATION" se não for possível encontrar a informação.
- Instalação do nodejs v12 também em i686 32 bits. (revertido a 03-01-2020)
- Correção de um erro do core se object_id = -1.
- Adicionada a etiqueta V4 no info.json para aparecer no market.
- Instalação melhorada (remoção do package-lock.json e reposição das permissões www-data:www-data na pasta node_modules).
- Desativação do avahi no arranque do sistema apenas no smart (por causa do erro em que arranca em 1970) e já não nos outros sistemas.
- Plataformas adicionais: se um campo de uma plataforma contiver | no seu valor, não funciona (por causa do separador de plataformas); contorna-se deixando a possibilidade de pôr [pipe] no campo. Nesse caso, funciona! (para o homebridge-nest).
- Correção para as luzes que usam Info/Lumière Etat (binaire) e Info/Lumière Etat e o caso particular em que Info/Lumière Etat (binaire) está depois de Info/Lumière Etat na ordem dos comandos
- Correção para os botões de pressão (o interruptor volta automaticamente a desligado depois de ser ligado)
- Adicionados os tipos genéricos Info/Válvula genérica Tempo e Info/Válvula genérica Tempo Restante para as válvulas no Eve


30-12-2019
-------------

- Nenhuma alteração, versão para igualar uma mudança de linha com a beta


10-12-2019
-------------

- solução alternativa para uma alteração do plugin mode

15-10-2019
-------------

- atualizações de compatibilidade V4 (design)

09-09-2019
-------------

- versão mínima do jeedom: 3.3.24 (para compatibilidade com V4)

06-09-2019
-------------

- correção para i386 (i686) 32 bits (instala a versão 8)

v1.4.9 (28&29-08-2019) (e os dias seguintes...)
-------------

- mudança do limite para 149 dispositivos
- deteção do hub HomeKit + alerta se não houver nenhum (para indicar que o acesso à distância é impossível)
- compatibilidade com buster e nodejs12 (+ no smart)


v1.4.8 (22&23-03-2019) + (29&30-03-2019)
-------------

- BugFix: retirar um tipo genérico (homebridge)
- BugFix: --allow-unauthenticated para o pacote não assinado em repo.jeedom no smart

v1.4.7 (28&29-01-2019)
-------------

- Adicionado o tipo genérico CO (monóxido de carbono)
- Melhor remoção do homebridge-alexa global para não haver conflito com o existente
- Atualização do Homebridge para 0.4.46


v1.4.6 (09&10-01-2019)
-------------

- Mudança da documentação para uma documentação centralizada
- Correções na documentação

v1.4.5 (23&24-11-2018)
-------------

- Removido o tipo Humidade para o novo elemento do plugin Thermostat (inútil porque é uma ligação para outro elemento)
- Correção de um erro no tipo genérico Info/Carregamento da bateria
- Adicionado um detetor de CO2 no acessório de qualidade do ar para CO2, que dispara a >=1400ppm
- Deteção de Raspberry e das condições para usar h264_omx se houver uma câmara
- Correção de um erro no tipo genérico Info/Genérico do tipo Outro: agora aparece no Eve (para UPSAPC)
- Correção Nuki: o trinco já não é obrigatoriamente um interruptor + correção do estado
- Correção dos limiares de CO2 para corresponder à Netatmo
- Gestão do tipo genérico info/Ruído (dB) + avaliação do ruído (com base nos limiares da Netatmo)
- Correção de um erro de instalação das dependências em arquiteturas antigas (arm6l)
- Atualização do Homebridge para 0.4.45

v1.4.4 (18&19-10-2018)
-------------

- Novos tipos:
	- Sirene (configurada como um alarme sem modo)
	- Janela motorizada
- Ocultados os modos de termóstato ou alarme não configurados.
- Melhor integração do Jeelink para alarme e termóstato.
- Configuração automática da fechadura Nuki

v1.4.3 (05&06-09-2018)
-------------

- Novos tipos de válvulas:
	- Torneira
	- Rega
	- Válvula genérica (aparece como uma torneira na Casa, mas diferente no Eve)
- Novo tipo Ventilador (On/Off ou com um regulador de velocidade em percentagem)
- Melhor apresentação dos Info/Genérico
- Adicionado www-data ao grupo video (acesso à aceleração por hardware)
- Possibilidade de forçar o videoProcessor das câmaras (ffmpeg ou avconv)
- Pequena interface para gerir os módulos npm homebridge-* instalados no sistema (exceto Alexa e camera-ffmpeg, que já estão instalados)
- Atualização da documentação + traduções em inglês (no dia seguinte) + traduções em espanhol (gracias a Bull!)
- Possibilidade de mudar o nome de um acessório diretamente no Jeedom (pseudónimo)
- Alterações cosméticas nas divisões do plugin; a caixa "Enviar para Homebridge" está antes do nome do equipamento.

v1.4.2 (02&03-07-2018)
-------------

- Instalação das dependências mais rápida.

- Atualização da versão do Homebridge, menos compilação, já não há caracteres especiais no início dos registos

- Correção do reconhecimento do docker com os últimos Core (Docker -> docker)

- preparação para a configuração automática de câmaras com base no plugin camera, configuração mostrada.

- preparação para a gestão das listas para os termóstatos

- homebridge-alexa pré-instalado, só falta adicionar a configuração nas plataformas adicionais.

- integração do plugin Mode: criação de um interruptor por modo (são mutuamente exclusivos). Permite: "E aí Siri, ativa o modo férias". Se se desativar um interruptor ativo, é executada a ação jeedom "Mode Précédent" (modo anterior).

v1.4.1 (24&25-04-2018)
-------------

- Plugins de meteorologia, Darksky e METAR parcialmente compatíveis (temperatura e humidade na Casa) (mais informações no Elgato Eve! (pressão, velocidade e direção do vento, índice UV, etc.))

- Compatibilidade Smart em Stretch

- Tipo genérico CO2 com gráfico de qualidade do ar no Eve

- Correção de um erro se o Jeedom devolver "" num comando info do tipo numérico.

- Atualização para compatibilidade com o Jeedom Core 3.2.x

> Atenção: a atualização deve ser feita DEPOIS da atualização para o Jeedom Core 3.2.x para que os dados existentes sejam migrados para o novo sistema de tipos genéricos do Core.

v1.4.0 (22&23-03-2018)
-------------

- Documentação no novo formato + atualização por @BPhoque

- Melhor código de geração do código QR (em php).

- Mudança de vários textos na configuração do plugin.

- Novo tipo específico homebridge: "Ocupação", ligeiramente diferente de "movimento" na Casa e no Eve; é mais claro para mostrar, por exemplo, uma presença (em vez de um movimento).

- Novo tipo específico homebridge: "Online", que permite pôr o componente em "Sem resposta" na Casa se tiver o valor 0.

- Novo tipo específico homebridge: "Botão de pressão", que é na verdade um interruptor que se desliga sozinho. Permite associar qualquer comando de ação do tipo "outro".

- Suporte do tipo genérico Ação/Genérico apenas para os comandos de ação do tipo "Predefinido". (Como um botão de pressão).

- Suporte dos comandos de câmara como botão de pressão (Cima, Baixo, Esquerda, Direita, Aproximar, Afastar, Preset) e da gravação como interruptor.

- Melhor gestão do tipo Coluna (se não houver Mute).

- Gestão automática da fechadura TheKeys.

- Separação dos tipos "Tomada" e "Interruptor".

- As tomadas no Jeedom são agora verdadeiras tomadas no Homebridge.

- Os cenários do Jeedom são adicionados como interruptores no Homebridge (se selecionados na configuração).

- Componente "Pressão" alterado para aparecer melhor no Eve.

- Os interruptores programáveis fazem a sua estreia no HomeKit.

    - Interruptor programável (multivalor) (Homebridge):
        - Trata-se de um interruptor com um comando do tipo info que conterá vários valores em função do tipo de clique efetuado. ("click", "double_click", "long_click"

    - Interruptor programável binário (Clique simples) (Homebridge):
        - Trata-se de um interruptor em que o comando do tipo info é binário e corresponde a um clique simples no botão.
    - Interruptor programável binário (Clique duplo) (Homebridge):
        - Trata-se de um interruptor em que o comando do tipo info é binário e corresponde a um clique duplo no botão.
    - Interruptor programável binário (Clique longo) (Homebridge):
        - Trata-se de um interruptor em que o comando do tipo info é binário e corresponde a um clique longo no botão.
 
- Compatibilidade (Alpha) com Docker: (continua sem suporte), mas foram feitas algumas alterações para facilitar o uso do plugin no Docker oficial do Jeedom em modo de rede "Host".

- Gráficos na app Eve (suporte Alpha). Funciona para os seguintes tipos:

    - Temperatura (cada ponto de dados é uma média dos 10 min anteriores)
    - Humidade (cada ponto de dados é uma média dos 10 min anteriores)
    - Pressão (cada ponto de dados é uma média dos 10 min anteriores)
    - Porta ou Janela
    - Movimento
    - Potência elétrica (cada ponto de dados é uma média dos 10 min anteriores)

> É um suporte Alpha, só porque é divertido :) Os gráficos foram desenvolvidos por engenharia inversa dos componentes Elgato Eve e pode haver incoerências. Os dados dos gráficos são os recolhidos enquanto o daemon Homebridge está a funcionar, pelo que podem faltar algumas informações. Os gráficos são apenas informativos. À parte os três primeiros tipos, que podem estar no mesmo equipamento, os outros não podem ser combinados (é preciso seguir os produtos Elgato).

> Para que os gráficos apareçam são precisos dados e, se não vir nada na primeira vez, feche completamente a app Eve e volte a abri-la para que atualize os componentes.

v1.3.5 (12-12-2017)
------------------
- Já não é preciso selecionar o utilizador
- Já não é preciso que as ações refiram o estado a que estão ligadas, exceto em tomadas ou relés múltiplos (são divididos)
- Código QR para configurar a ponte (atenção: para as câmaras e plataformas adicionais é ainda preciso ler o PIN)
- Configuração mais bonita
- Mostrar um erro se o endereço interno estiver em https
- Atualização do Homebridge para 0.4.32 e do HAP-Nodejs para 0.4.36

v1.3.4 (29-11-2017)
-------------------
- Reescrita do modo de funcionamento dos termóstatos, mais lógico :)
- Acessório adicional para instalar os plugins Homebridge que só publicam um acessório
- Atualização da documentação.
- Correções de erros

v1.3.3 (13-11-2017)
-------------------
- Alteração da documentação
- Gestão das ações Abrir e Fechar para as portas de garagem.
- O DebugInfo mostra agora o registo de criação dos acessórios (se ainda não tiver sido truncado)

v1.3.2 (09, 10 e 12-11-2017)
---------------------
- Ficheiro fundido para a documentação
- Corrigido outro erro na inversão
- Corrigido o erro da Siri "Abre todos os estores da sala"
- Melhor reparação e reinstalação
- Documentação corrigida

v1.3.1 (31-10-2017)
---------------
- Erro invertBinary na presença sem inversão
- Atualização da documentação
- Compatibilidade com a fechadura Nuki

v1.3 (30-10-2017)
------------------
- Plugin separado do plugin App Mobile.
- Recuperação da configuração do plugin App Mobile se estiver instalado.
- Melhor reparação e instalação mais completa para evitar problemas diversos.
- Documentação completamente reescrita e adaptada por @bphoque, quase 60 páginas A4!!!
- Tipo "Info/Genérico" suportado para as infos Jeedom do tipo Numérico, Binário e Outro, apenas na app Eve (ainda não disponível na "Casa").

>Não alterar este tipo no Jeedom enquanto o Homebridge estiver a funcionar

- Os tipos genéricos "Info/Choque", "Info/Vento (direção)", "Info/Vento (velocidade)", "Info/Chuva (mm/h)", "Info/Chuva (acumulação)", "Info/Pressão" e "Info/Som (dB)" são tratados como "Info/Genérico" e mostrados no Eve.
- Luzes: funcionamento corrigido para certos plugins (ver anúncio no fórum)
> Se tinha uma ponte Philips Hue v1, tem agora acesso ao HomeKit.
- Alarme: os modos podem ser associados aos modos impostos pelo HomeKit: Ausente, Noite, Presente, Desativado. Funciona em consulta E em ação.
- Termóstato: (funciona melhor no Eve): a temperatura desejada funciona e os modos podem ser associados aos modos impostos pelo HomeKit: Aquecer, Arrefecer. Como a regulação é feita no Jeedom, o modo auto não serve para nada no HomeKit. O estado está num campo genérico (visível no Eve) (esta forma permite associar os modos e ter uma funcionalidade adicional em vez de mostrar simplesmente que o aquecimento aquece). O bloqueio também aparece no Eve.
- Novo design do plugin, simplificação: já não é preciso escolher os plugins a enviar para o Homebridge, a escolha é agora por equipamento.
- Janela "DebugInfo" (com nível de registo "info" ou "debug") para dar elementos importantes da sua configuração em caso de pedido de ajuda no fórum (a pedido).
- Os equipamentos invisíveis são adicionados ao Homebridge desde que "Enviar para Homebridge" esteja marcado.
- Temporização dos cursores das luzes, dos estores e dos volumes; senão todos os valores são enviados para o Jeedom. Agora só o são quando o cursor na Casa não se mexe há 500 ms.
- Tipo genérico oficial Sabotagem suportado (binário).
- Possibilidade de personalizar os estados das portas de garagem (Aberta (255), A abrir (254), Parada (253), A fechar (252), Fechada (0)) com outros valores.
- Os tipos específicos do Homebridge: tenho agora a possibilidade de criar tipos específicos para o Homebridge; não fazem parte do core (como os tipos genéricos), mas completam-nos. É, no entanto, preciso defini-los manualmente no plugin (os tipos genéricos continuam a ser os principais, estes tipos são um acréscimo para os tipos genéricos que não existem).
- Novos tipos específicos do Homebridge:
    - Estado Defeituoso (binário: 0:não/ 1:sim -> pode ser associado a um binário que represente, por exemplo, um nó morto no Z-Wave).
    - Estado Ativo (binário: 0:não/ 1:sim -> pode ser associado ao estado "online" de uma Xiaomi Yeelight, por exemplo).
- Colunas: deverá funcionar automaticamente com o plugin Sonos, por exemplo (a testar); os tipos são:
    - Info/Altifalante Silenciar (binário)
    - Info/Altifalante Volume (percentagem)
    - Action/Altifalante Silenciar
    - Action/Altifalante Repor som
    - Action/Altifalante Alternar silêncio (ou Toggle ou Mute/Unmute, ambas as escolhas são possíveis separadamente)
    - Action/Altifalante Volume (tipicamente um cursor)

>Info/Altifalante Silenciar é obrigatório; é estranho, mas é uma exigência do HomeKit.

v1.2.1
--------
- Bugfix: sensores de Janelas
- Bugfix: estores Somfy
- Bugfix: consumo elétrico que falha em componentes Z-Wave
- Bugfix: estado de carga para dispositivos com bateria

v1.2.0
-------
- Versão estável

v1.1.4
----
- Bugfix: unregister Accessories se houver um erro
- Atualização do Homebridge e do HAP-NodeJS
- Bugfix: Temperature isNaN -> 0
- pré-suporte de Sabotagem
- Bugfix: impedir que um valor Null ou Undefined seja enviado para o HomeKit
    
v1.1.2
----
- Suporte básico de alarme: é precisa uma configuração no plugin para associar os modos NOITE, AUSENTE, PRESENTE a ALARM_SET_MODE do Jeedom
    
v1.1.1
--------
- Bugfix: restauração dos valores em cache no reinício
- Bugfix: limites dos valores do detetor de luz

v1.1.0
--------
- Suporte das Plataformas Homebridge em modo perito (Câmaras, outros...)
- Documentação do código
- Congelamento das funcionalidades, depuração a fazer em vista de uma versão estável

v1.0.27
---------
- Simplificada a adição/remoção de serviços
- Começada a resolução dos problemas de LightBulbs, mas não terminada

v1.0.26
----------
- Gestão da percentagem de bateria através do tipo genérico "BATTERY"
- Se < 20%, ativa-se um flag "LowBattery" no HomeKit para mostrar na Casa/Eve/...
- Gestão de "a carregar" definida como "não recarregável" por enquanto, porque é preciso ver como se gere isso no Jeedom

v1.0.25
--------
- Limpeza e simplificação do código
- Melhor gestão dos serviços em caso de alteração dos mesmos (alteração dos tipos genéricos)

v1.0.24
----------
- Otimização (os ciclos são interrompidos quando se encontra o elemento, mais rápido em grandes instalações)

v1.0.23
--------
- se um estore estiver aberto a 95%, mostrar 100% na Casa (desgaste mecânico, recalibração)

v1.0.22
--------
- Preparação das Campainhas em previsão do suporte no HomeKit pela Apple

v1.0.21
----------
- Corrigida a gestão das Fechaduras, funcionam
*!!! se usar um iPad como hub HomeKit, lembre-se de desativar a Siri para evitar que alguém grite "Siri, abre a porta da entrada" pela caixa do correio (já aconteceu!) !!!*

v1.0.20
-------
- Registos mais claros e mais detalhados na criação das Characteristics

v1.0.19
---------
- Suporte para as portas de garagem/barreiras. Usar apenas BARRIER_STATE ou GARAGE_STATE (mesmo tratamento, estados 255,254,253,252,0) e GB_TOGGLE

v1.0.18
--------
- Combinados os tipos OPENING e OPENING_WINDOW porque são um mesmo tipo no Homebridge.
- Adicionados o Model (nome do tipo do eqLogic) e o Serial Number (id do objeto + id lógico) no Homebridge.

v1.0.17
--------
- O nível de depuração do plugin App Mobile é tido em conta (é preciso guardar o nível e reiniciar o daemon)
- Simplificação do código (retiradas coisas inúteis como a criação de um servidor http)

v1.0.16
--------
- ativação de um modo debug na plataforma, que ficará ligado ao estado do plugin.
- Mensagens do registo em francês, mais informação, mais clareza e mais detalhes para o ajudar ainda melhor em caso de problema.
- Alteração dos parâmetros de composição dos UUID: apenas o id Jeedom e o nome do dispositivo (antes a divisão do Jeedom era tida em conta).

>Isto significa que, ao instalar esta versão, os seus dispositivos na Casa vão desaparecer e reaparecer na divisão predefinida (e estragar as suas cenas e automatizações).

    - Ponto positivo: agora pode mudar os dispositivos de divisão no Jeedom sem os perder na Casa. Infelizmente, não mudam na Casa (não implementado no Homebridge).
    - por enquanto mantive o nome do dispositivo no identificador, porque mudar o nome de um dispositivo no Jeedom estragaria tudo na Casa (por enquanto) de qualquer forma.
- Alteração do intervalo de long polling para otimizar os sistemas com menos mudanças de estado.
- Alteração do modelo de funcionamento. Agora obtém-se o estado dos dispositivos no arranque do plugin e atualiza-se em tempo real a cada mudança no Jeedom ou na Casa. Menos pedidos à API do Jeedom, tempos de resposta mais curtos na Casa.
- Adicionada uma limpeza no fim da adição ao Homebridge dos dispositivos presentes no Jeedom: tudo o que não foi adicionado/alterado é eliminado do Homebridge (se tornou invisível um dispositivo ou o eliminou no Jeedom, por exemplo).
- Removido o botão Regenerar o ficheiro de configuração: já não é preciso; ao guardar a configuração, o ficheiro é regenerado automaticamente e o daemon reiniciado.
- Removido o botão Apagar a cache: já não é preciso, a eliminação individual dos dispositivos é gerida.

>Se, apesar de tudo, tiver um problema com um dispositivo: desmarque "Enviar para Homebridge" | reinicie o daemon | volte a marcar "Enviar para Homebridge" | reinicie o daemon: será recriado de forma limpa (e na divisão predefinida da Casa).

- Adicionados avisos e mensagens de atenção quando se aproxima do número fatídico de 100 acessórios enviados para o Homebridge (o HomeKit não suporta mais de 100 acessórios).
- No arranque do daemon, verifica-se se avahi-daemon e dbus estão a funcionar; se não, são iniciados.
- Na instalação das dependências, avahi-daemon e dbus passam a enabled se não o estiverem.
- Correções diversas, simplificações e otimizações.
    

