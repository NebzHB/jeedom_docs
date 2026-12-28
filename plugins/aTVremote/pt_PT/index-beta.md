---
layout: default
lang: pt_PT
title: Plugin aTVRemote (beta)
description: Documentação da versão beta do plugin aTVRemote
---

Este plugin permite monitorizar e controlar a partir do Jeedom as suas **Apple TV** e os seus **HomePod**: o que está a ser reproduzido (título, artista, capa, progresso), reproduzir/pausar/anterior/seguinte, volume, reprodução aleatória, repetição, **rádios online** nos HomePods e, no caso da Apple TV, o comando à distância, a colocação em modo de espera e o arranque de aplicações.

Baseia-se na biblioteca [pyatv](https://pyatv.dev/) (protocolos AirPlay e Companion).

Dispositivos compatíveis
========================

| Aparelho | Modelos |
|---|---|
| Apple TV | Apple TV 3 (funcionalidades limitadas), Apple TV HD, Apple TV 4K (1.ª a 4.ª geração, incluindo a de 2026) |
| HomePod | HomePod (1.ª e 2.ª geração), HomePod mini, HomePod mini 2 (todas as cores) |

Os modelos demasiado recentes para o pyatv (que, nesse caso, apenas fornece o identificador da Apple, por exemplo, `AppleTV18,1`) são, mesmo assim, reconhecidos.

Requisitos prévios
=========

- **Jeedom 4.4**, no mínimo, e **Debian 12**, no mínimo.
- Não suportado: Debian 11 e versões anteriores, Docker, Jeedom Mini+, Raspberry Pi 1 e 2, Raspberry Zero (armv6), sistemas de 32 bits (i386).
- O dispositivo deve estar **na mesma rede que o Jeedom** (sem encaminhamento: é detetado pelo Bonjour / mDNS).
- Recomenda-se utilizar um **endereço IP fixo** para as suas Apple TV e HomePod (reserva DHCP). Se o endereço mudar, o plugin acompanha-o automaticamente e volta a ligar-se ao novo endereço.
- Um dispositivo desligado ou que reinicie (atualização…) é reconectado automaticamente assim que voltar à rede, sem necessidade de reiniciar o daemon.
- Um dispositivo compatível (Apple TV 3 e versões posteriores, HomePod) detetado na rede, mas que ainda não foi adicionado, é notificado uma vez no centro de mensagens: adicione-o através da pesquisa de dispositivos do plugin.
- Na Apple TV: **Definições > AirPlay e HomeKit > AirPlay: Sim**, e **Permitir acesso: «Todos» ou «Qualquer pessoa na mesma rede»**.

O que não é possível
-------------------------

- O botão «Micro» (Siri) do comando à distância.
- Na Apple TV 3: modo de suspensão, toques prolongados, verificar se está em modo de suspensão. As informações de reprodução só são repetidas se a reprodução tiver sido iniciada a partir do Jeedom (caso contrário, consultar o dispositivo faria com que saísse do modo de suspensão). Dica: ative o modo de suspensão automático.
- O aleatório e a repetição só podem ser utilizados se a fonte os aceitar (ver a secção «Aleatório e repetição»).

Configuração do plugin
=======================

Após a instalação, ative o plugin e, em seguida, inicie as **dependências**. O Jeedom reinicia-as automaticamente caso falte alguma; reinicie-as também após uma atualização, quando o registo de alterações assim o indicar (nova versão do pyatv, por exemplo).

Demónio
-----

O plugin utiliza um daemon em Python, que mantém uma ligação com cada dispositivo:
- o estado (leitura, volume, modo de espera, funções disponíveis) é recebido **em tempo real**, sem que o Jeedom precise de consultar os dispositivos;
- a **capa** é recuperada assim que a faixa muda. Quando o dispositivo não a fornece, é procurada noutro local: no Spotify, no caso de uma faixa do Spotify; na Apple, no caso de uma faixa do Apple Music transmitida via AirPlay a partir da aplicação Música de um iPhone, iPad ou Mac. Um ficheiro pessoal transmitido via AirPlay mantém a imagem predefinida;
- cada comando devolve o seu **resultado verdadeiro** (ver a secção «Notificações»);
- poucos recursos: um único processo, cerca de 72 MB por dispositivo e mais alguns MB por dispositivo (cerca de 100 MB para 13 dispositivos), e menos de meio por cento do processador. Funciona com uma prioridade ligeiramente reduzida: dá prioridade ao Jeedom, mantendo-se reativo mesmo quando o computador está sobrecarregado.

O seu registo é o **aTVremote_daemon**. Ao iniciar, indica a data do seu ficheiro e a versão do pyatv, seguindo-se «Ligado com sucesso!» para cada dispositivo.

Personalização do widget
--------------------------

**Modo de rolagem dos campos Título, Artista e Álbum**: *Alternado* (o texto alterna entre os campos) ou *Rolagem* (o texto rola em loop) quando é demasiado longo para o widget. Também funciona no Safari (iPhone, iPad, Mac).

**País da loja Apple Music**: país da loja aberta através do link da Apple Music nos widgets (França por predefinição).

Rádios
------

Pode criar a sua lista de estações de rádio, disponíveis no comando **Rádio** e no painel **Estações de rádio** dos widgets do HomePod, selecionando-as no diretório aberto [Radio Browser](https://www.radio-browser.info/):

- **As minhas rádios**: as suas rádios, pela ordem em que são apresentadas. Altere a ordem arrastando uma rádio (pela alça à esquerda) ou utilizando as setas, e elimine-as com a cruz. A lista é **guardada imediatamente**, sem necessidade de clicar no botão «Guardar».
- **Adicionar estações de rádio**: escolha um país (o seu é sugerido em primeiro lugar, seguido dos países francófonos, hispanofones, anglófonos, germanófonos, italófonos, lusófonos e todos os outros, ou «Todos os países») e introduza o nome de uma estação de rádio, se necessário. São apresentadas todas as rádios do país, começando pelas mais ouvidas: o resto é carregado à medida que se percorre a lista. A pesquisa não tem em conta maiúsculas, acentos, espaços nem hífens («franceinter», «France-Inter» ou «FRANCE INTER» encontram «France Inter»); a pesquisa procura primeiro no nome e, em seguida, no estilo e na região da estação de rádio («rock», «bruxelles»). Uma estação de rádio disponível num formato legível não exibe os seus outros fluxos em AAC. Uma estação de rádio num formato que o plugin não lê (AAC…) aparece a cinzento.
- **+** adiciona a rádio depois de a ter **testado sem a reproduzir**: o Jeedom lê alguns segundos do fluxo e verifica se este responde, se é efetivamente **MP3, OGG ou FLAC** (algumas rádios anunciadas como MP3 no diretório transmitem, na realidade, AAC) e se os dados estão a chegar. O teste demora entre 2 a 4 segundos. Se falhar, o motivo é apresentado (fluxo em AAC, erro, página web em vez de um fluxo, fluxo bloqueado…) e o botão passa a ser **Adicionar na mesma**.

Todas as noites, o plugin volta a ler no diretório o endereço, o nome e o logótipo das suas estações de rádio (uma estação que mude de endereço continua a funcionar). Uma estação de rádio que já não conste do diretório, ou que esteja sinalizada como avariada, mantém as suas informações.

Adicionar equipamentos
=====================

Inicie uma **detecção** a partir da página do plugin (Plugins > Multimédia > aTV Remote). Cada dispositivo detetado é adicionado **desativado e invisível**: abra-o, ative-o, torne-o visível, coloque-o numa divisão e guarde. Uma Apple TV é ativada e tornada visível automaticamente assim que o emparelhamento estiver concluído (ver abaixo). Uma nova deteção atualiza os equipamentos existentes (IP, modelo, versão do SO).

Os HomePods são designados por «… (AirPlay)».

Separador «Equipamento»
-----------------

- **Nome**, **Objeto pai**, **Ativar**, **Visível**: tal como em qualquer equipamento Jeedom.
- **Dispositivo, Versão, SO, Versão do SO**: detetados automaticamente.
- **IP**, **MAC**: endereço do dispositivo (apenas para leitura).
- **Cor** (HomePod de 1.ª geração, HomePod mini e mini 2): cor do HomePod no widget. HomePod: preto, branco; HomePod mini: preto, branco, vermelho, amarelo, azul; HomePod mini 2: preto, branco, verde, rosa, azul.
- **Volume + / Volume -** (Apple TV): comandos Jeedom a utilizar para ajustar o volume da televisão (através de um equipamento de infravermelhos, Harmony…), quando a Apple TV não consegue fazê-lo por si própria.
- **Emparelhamento** (Apple TV): ver abaixo.

**HomePods associados a uma Apple TV**: não é necessário efetuar qualquer configuração no Jeedom, o plugin reconhece-os automaticamente e acompanha em tempo real as alterações efetuadas na aplicação «Casa».

- **Cinema em casa** (Apple TV 4K de 4.ª geração): os HomePods configurados para o modo «Cinema em casa» da Apple TV.
- **Saída de áudio predefinida**: os HomePods (ou o par estéreo) selecionados como altifalantes predefinidos de uma Apple TV sem sistema de cinema em casa. São reconhecidos quando a Apple TV entra em modo de suspensão (por isso, uma transmissão pontual via AirPlay a partir da Apple TV não os associa).

Em ambos os casos, os respetivos widgets ficam ocultos (o da Apple TV substitui-os), assumem o volume da Apple TV e exibem «Reprodução através de» quando reproduzem o som desta. Se forem removidos da Apple TV na aplicação «Casa» ou se a Apple TV for eliminada do Jeedom, recuperam a visibilidade que tinham anteriormente.

Num HomePod do sistema de cinema em casa, a opção **Visível** está bloqueada:

![A caixa «Visível» está bloqueada num HomePod do sistema de cinema em casa](../images/homepod-home-cinema-visible.png)

Emparelhamento de Apple TVs
======================

As Apple TV requerem um emparelhamento, a realizar uma única vez, para autorizar o Jeedom:

- **AirPlay**: comando à distância, reprodução, estado, capa;
- **Companion** (Apple TV 4 e versões posteriores): abrir aplicações, ligar/desligar, teclado.

Os HomePods não precisam de emparelhamento.

A linha **Emparelhamento** do equipamento indica o estado geral: **Emparelhado** apenas se todos os protocolos solicitados pela Apple TV estiverem emparelhados; caso contrário, **A emparelhar**, com o detalhe (por exemplo, «AirPlay ✓ · Companion ✗»).

1. Ligue a televisão e a Apple TV (não em modo de espera) e fique em frente ao ecrã.
2. Clique em **Emparelhar**: o assistente explica os passos e apresenta a lista de protocolos a emparelhar.
3. Para cada protocolo, a Apple TV apresenta um **código de 4 dígitos**: introduza-o no Jeedom (no telemóvel, o teclado numérico abre-se e o código é validado após o 4.º dígito).
4. As chaves são registadas e a ligação é reiniciada automaticamente, sem ser necessário reiniciar o daemon. Se a Apple TV ainda estiver desativada (logo após a deteção), é ativada e torna-se visível.

![Assistente de emparelhamento, etapa AirPlay](../images/appairage-airplay.png)
![Assistente de emparelhamento, etapa Companion](../images/appairage-companion.png)

Se o código não for apresentado: verifique se a televisão está a reconhecer a Apple TV e as definições do AirPlay da Apple TV (consulte a secção «Pré-requisitos»). O código permanece válido durante cerca de 3 minutos; o botão **Novo código** permite solicitar um novo código. Quando tudo estiver emparelhado, o botão passa a ser **Repetir emparelhamento**.

**Desemparelhar**: elimine o equipamento no Jeedom (as suas chaves de emparelhamento são eliminadas juntamente com ele) e, em seguida, na Apple TV, em **Definições > Controlos remotos e dispositivos > App Remote e dispositivos**, selecione «Jeedom AirPlay» e, depois, **Esquecer este dispositivo**, e faça o mesmo para «Jeedom Companion » («Jeedom» para um emparelhamento efetuado antes desta versão).

O widget do HomePod
=================

![Widget do HomePod em reprodução](../images/homepod-widget.png)
![Painel de informações do widget do HomePod, com «Reprodução através de»](../images/homepod-info.png)

- **Capa** da faixa sobre um fundo desfocado. É mantida quando a reprodução pára (a reprodução reinicia esta faixa).
- **Barra de progresso** por baixo da capa; ao passar o cursor por cima: posição, duração, percentagem e tempo restante.
- **Indicador** ao lado da capa: equalizador durante a reprodução, animação de carregamento após «anterior»/«seguinte» ou quando o dispositivo está a carregar (máximo de 20 s) e indicação quando a aplicação está parada.
- **Anterior / Seguinte** permanecem a cinzento até que a faixa mude.
- **Volume**: cursor circular e botões + / -.
- **Painel de Informações** (botão *i*, no canto inferior esquerdo da capa): pasta grande, título, artista e álbum (deslocamento se for demasiado longo), progresso, um link **Abrir no Apple Music** quando a faixa provém do Apple Music, ou **Abrir no Spotify** quando provém do Spotify (nada para uma rádio ou outro fluxo AirPlay), e «Reprodução através de…» quando o HomePod recebe o som de uma Apple TV ou de outro HomePod. Fecha-se com a cruz ou com a tecla Esc (os textos continuam selecionáveis para serem copiados).
- **Painel de Saídas** (botão no canto superior esquerdo da capa): consulte «Saídas de áudio (multiroom)» abaixo.
- **Painel de rádios** (botão de opção no canto superior direito da pasta): ver «Rádios na Internet» abaixo.
- Pode ser utilizado **com o teclado e com um leitor de ecrã**; textos traduzidos para inglês, alemão, espanhol, italiano e português.
- O mesmo widget no painel de controlo e no telemóvel; no ecrã tátil, os botões já não ficam «pressionados».

O widget da Apple TV
==================

![Widget da Apple TV em reprodução](../images/atv-widget.png)
![Painel de aplicações da Apple TV](../images/atv-apps.png)

- Com a altura de **dois widgets do HomePod** empilhados um sobre o outro, para ficarem alinhados com eles no Painel.
- **Capa** da faixa sobre um fundo desfocado, com o **comando à distância** por cima (setas ao passar o cursor, seleção no centro). No canto inferior direito da capa, o **ícone da Apple** abre a faixa no Apple Music (apenas para faixas do Apple Music, não para filmes ou séries), e o **ícone do Spotify** abre-a no Spotify, no caso de uma faixa do Spotify.
- Por baixo da capa: uma **barra de progresso** que avança durante a reprodução (ao passar o cursor ou ao tocar: posição, duração e tempo restante), seguida do título, do artista e do álbum (deslocamento se for demasiado longo) e do tipo de ficheiro multimédia.
- **Indicador**: equalizador durante a reprodução, animação de carregamento após «anterior»/«seguinte» ou quando o dispositivo está a carregar (máximo de 20 s) e indicação quando o demónio está parado.
- Botões Menu, Início, Reprodução, Anterior/Seguinte (desativados até à mudança de faixa no ecrã tátil), Canal +/-, Volume +/-.
- Quando a Apple TV envia o som para os **HomePods** (saída de áudio predefinida ou AirPlay a partir do Centro de Controlo ou da aplicação Música), o volume corresponde ao desses HomePods: os botões + e - aumentam ou diminuem o volume de cada HomePod na mesma proporção, o **Regulador de Volume** ajusta-os todos para o mesmo nível e o volume apresentado é a média entre eles. No modo **Home Cinema** (Apple TV 4K de 4.ª geração, configurado na aplicação Casa), o volume da Apple TV é o dos seus HomePods; se for adicionado outro HomePod, o Home Cinema conta como mais um altifalante na média. Consulte também a configuração **Home Cinema** da Apple TV.
- No canto superior esquerdo da capa: botão do painel **Saídas**, ver «Saídas de áudio (multiroom)» abaixo.
- Na parte superior: ligar/colocar em modo de espera, a aplicação em execução e o botão do painel **Apps**: aplicação em execução, lista para iniciar uma aplicação, botão **Atualizar a lista** (é necessário emparelhar com o Companion). O painel desce até à parte superior do widget (todos os botões permanecem visíveis) e fecha-se após o início de uma aplicação ou ao premir a tecla Esc.
- Pode ser utilizado **com o teclado** e com um leitor de ecrã; textos traduzidos.
- Na Apple TV 3: sem modo de suspensão, canais, abertura de aplicações, ligação ao Apple Music nem reprodução aleatória/repetição, mas sim um botão «Atualizar».

Rádios na Internet
=========

Os HomePods podem reproduzir uma rádio online, transmitida pelo serviço de streaming através do AirPlay. As rádios não estão disponíveis na Apple TV: quando transmitida para uma Apple TV que, por sua vez, a reproduz nos HomePods, a rádio fica em pausa (o som do AirPlay retransmitido pela Apple TV não acompanha).

- **Painel de Rádios** do widget HomePod (botão de rádio no canto superior direito da capa): as suas rádios, selecionadas na configuração do plugin, na sua ordem, com os respetivos logótipos e um campo de pesquisa quando a lista é extensa. Um toque inicia a rádio. A rádio em reprodução é destacada, com um botão para a parar. O painel fecha-se com a cruz ou com a tecla Esc.
- Durante a reprodução, o **logótipo da rádio** passa a ser a imagem de capa do widget, e o seu nome é apresentado no widget tal como no HomePod. Quando a rádio pára, a imagem de capa anterior volta a aparecer e o widget retoma a reprodução do que está a ser transmitido pelo HomePod.
- A rádio só toca **no HomePod para o qual é enviada**: nem nos outros HomePods de um grupo multiroom, nem no outro HomePod de um par estéreo (os HomePods não retransmitem esse som para os outros altifalantes). Durante a reprodução da rádio, o painel **Saídas** fica bloqueado e os comandos de saída são recusados, para não exibir colunas que pareceriam estar a tocar sem estarem, na verdade, a transmitir nada.
- Durante a reprodução de uma das suas estações de rádio, os botões **Seguinte** e **Anterior** permitem passar para a estação seguinte ou anterior da lista (depois da última, volta-se à primeira), tanto a partir do widget como de um cenário.
- A rádio reproduz **sem limite de tempo**. Pára com **Pausa** ou **Botão Stop**, o botão do painel «Rádios», outra rádio ou quando o aparelho estiver a reproduzir outra coisa (AirPlay a partir do iPhone, Siri…). **Reprodução** envia então um simples comando de reprodução ao aparelho, que decide o que reproduzir a seguir.
- Num cenário: comando **Rádio**, selecionando a estação na lista. Também é possível indicar o **nome** de uma estação.
- Um endereço de stream que não conste da lista é iniciado com o **Comando Personalizado**: `stream_file=https://icecast.radiofrance.fr/franceinter-midfi.mp3`. Se o endereço for de uma rádio da lista, o respetivo logótipo também é apresentado.

Os logótipos são descarregados uma vez pelo Jeedom e apresentados a partir do Jeedom (sem necessidade de aceder a sites de terceiros cada vez que são exibidos). Um rádio sem logótipo apresenta um ícone de rádio.

Anúncios com o homepTalk
=======================

Com o plugin **homepTalk**, as suas notificações no HomePod (comando **Fala**, sons) passam automaticamente pelo aTVremote quando este está instalado e o seu daemon está a funcionar. Não é necessário fazer qualquer configuração.

- **Mais rápidas**: o anúncio é enviado 1 a 3 segundos após a ação.
- Durante a transmissão, o widget apresenta **Anúncio** como tipo de conteúdo, o texto anunciado como título e o **ícone do homepTalk** como capa.
- Após o aviso, o volume volta ao normal e **o que estava a ser reproduzido recomeça**: música, rádio, som transmitido por uma Apple TV, filme no sistema de cinema em casa. Um HomePod que fazia parte de um grupo multiroom é reintegrado nesse grupo.
- **Par estéreo**: o anúncio sai do HomePod que lidera o par. **Cinema em casa**: sai de um HomePod à frente, e o seu volume aplica-se a todo o sistema de cinema em casa durante o anúncio; o filme é pausado e depois retoma a reprodução.
- **Vários anúncios consecutivos** são reproduzidos um após o outro, e o que estava a ser reproduzido antes do primeiro volta a ser reproduzido após o último (uma música em pausa permanece em pausa).
- **Vários Jeedom nos mesmos HomePods**: um anúncio interrompido por outro Jeedom (ou por um iPhone, um Mac…) é reproduzido novamente desde o início assim que o HomePod fica livre, durante um máximo de 30 segundos. Quando é outro Jeedom que está a reproduzir, o seu nome aparece no widget: dê um nome diferente a cada um (**Definições → Sistema → Configuração**, «Nome do seu Jeedom»).
- **Pausa** ou **Botão Stop** interrompem o anúncio.
- Anúncio sobre o único HomePod que controla um sistema multiroom enquanto reproduz música do Apple Music: a música pode passar para outra faixa.

Aleatoriedade e repetição
=======================

Só podem ser utilizados se a fonte os aceitar. Por exemplo, o Apple Music reproduzido diretamente num HomePod não os aceita: o HomePod responde «ok», mas não altera nada. O plugin verifica novamente as funções disponíveis após cada mudança de faixa ou de aplicação e **desativa** os botões quando estes estão indisponíveis (continuam a poder ser clicados: um clique verifica novamente).

Notificações
=============

- Um comando indisponível para a fonte atual (botão a cinzento) apresenta uma **notificação** no Painel de Controlo, sem qualquer erro no registo; um erro real (dispositivo que recusa, ausência de resposta, parâmetro inválido) é um erro do comando, também visível no centro de mensagens e no registo dos cenários.
- Um comando lançado enquanto o serviço está **parado** apresenta a mensagem «serviço aTVremote parado, comando não enviado».

Separador «Comandos»
================

Nem todos os comandos são apresentados por predefinição: pode renomeá-los, optar por mostrá-los ou não e reorganizá-los.

Informações
-----

- **Estado**: estado visível: A reproduzir, Em pausa, Parado, A carregar, Avanço/Retrocesso rápido, Inativo, Sem conteúdo multimédia.
- **Reprodução em curso**: binário, 1 se o aparelho estiver a reproduzir.
- **Fora do modo de espera** (Apple TV 4 e versões posteriores): binário, 1 se a Apple TV estiver ligada.
- **Título**, **Artista**, **Álbum**, **Género**, **Tipo de mídia**: informações sobre a reprodução em curso, se disponíveis. **Tipo de mídia** pode ser «Música», «Vídeo», «TV» ou «Anúncio».
- **Posição**: posição e duração, por exemplo, `5s/03:50 (2%)`.
- **URL da imagem da capa**: caminho para a capa.
- **Repetição** / **Repetição Humana**, **Aleatória** / **Aleatória Humana**: estado dos modos.
- **App Active**: identificador da aplicação que está a ser executada (por exemplo, `com.apple.Music`).
- **Informação sobre o volume**: volume de 0 a 100.
- **Hash** (oculto): identificador da faixa.
- Ocultas, utilizadas pelo widget e utilizáveis num cenário:
  - **Reprodução aleatória disponível**, **Repetição disponível** (HomePod, Apple TV 4 e versões posteriores): 1, se a fonte atual as suportar;
  - **ID do iTunes** (HomePod, Apple TV 4 e seguintes): ID da faixa na iTunes Store (`-` para outras fontes);
  - **Saídas de áudio** (HomePod, Apple TV 4 e outras): dispositivos que reproduzem o som deste aparelho, separados por vírgulas, com os respetivos nomes no Jeedom (por exemplo, `Sala TV, Sala (AirPlay), Sala (2) (AirPlay)`);
  - **Reprodução através de** (HomePod): nome da Apple TV ou do HomePod que está a enviar o som para este HomePod; deixar em branco caso não exista;
  - **Saídas de áudio (detalhes)** (HomePod, Apple TV 4 e outros): estado do painel «Saídas» em JSON (dispositivo controlado, saídas possíveis, saídas atuais com o respetivo volume).

Estas duas informações são criadas quando o equipamento é guardado (a atualização do plugin faz isso para todos). A ligação entre uma saída de áudio e um equipamento Jeedom é feita através do identificador de saída do aparelho, registado no momento da sua ligação: um aparelho que ainda não esteja ligado aparece com o nome atribuído pela Apple TV.

Saídas de áudio (multiroom)
-------------------------

O painel **Saídas** dos widgets da Apple TV (4 e versões posteriores) e do HomePod seleciona os HomePods que reproduzem o som do dispositivo, tal como o seletor AirPlay do iPhone:

- uma linha para o próprio dispositivo (**Televisão (HDMI)** para uma Apple TV, **Cinema em Casa** ou **Saída por predefinição** para uma Apple TV com HomePods associados, ou o nome do HomePod), seguida de uma linha por cada HomePod reconhecido pelo Jeedom;
- a caixa de seleção adiciona ou remove a coluna da saída; o cursor regula o seu volume quando a coluna faz parte da saída;
- um HomePod permanece sempre na sua própria saída (a sua linha está sempre marcada, apenas o volume é ajustável); no caso de uma Apple TV, a última saída não pode ser removida;
- o painel acompanha as alterações efetuadas noutros locais (iPhone, comando à distância, cenário);
- **par estéreo** de HomePod: funciona como uma única coluna; os dois HomePods são selecionados ou desmarcados em conjunto, e adicionar ou remover um deles adiciona ou remove o par. Um par recusa frequentemente a primeira tentativa de adição: o plugin volta a tentar uma vez. O widget de um HomePod num par apresenta uma **corrente** no canto inferior direito, com o outro HomePod do par numa bolha de informação, e ambos os widgets reproduzem a mesma música. Um par criado ou desfeito na aplicação Casa é visível imediatamente;
- Um HomePod que recebe o som de outro dispositivo («Reprodução através de…») não pode criar o seu próprio grupo: o seu painel apresenta e regula a saída desse dispositivo (por exemplo, «Apple TV de teste · Televisão (HDMI)» no topo), tal como no iPhone. O mesmo se aplica aos seus comandos de saída.

![Painel «Saídas» de uma Apple TV: dois HomePods assinalados com o respetivo volume](../images/atv-sorties.png)
![Painel «Saídas» de uma Apple TV com «Home Cinema»: a linha «Home Cinema» está sempre assinalada](../images/atv-sorties-home-cinema.png)

Os HomePods associados a uma Apple TV (Home Cinema, saída de áudio predefinida) não são apresentados separadamente: fazem parte da linha **Home Cinema** ou **Saída predefinida**, que está sempre marcada. Também não podem ser removidos através dos comandos de cenário. Estão reservados à respetiva Apple TV: o Home Cinema funciona apenas como um único destino, pelo que os seus HomePods não aparecem nos painéis de Saídas nem nos comandos de outros dispositivos. Um HomePod aparece nas listas assim que o plugin se ligar a ele pela primeira vez. As mesmas ações estão disponíveis nos comandos para os cenários (ver «Multiroom nos cenários» abaixo).

Ações
-------

- **Atualizar**: atualiza o estado do dispositivo.
- **Botão Reproduzir**, **Botão Pausa**, **Botão Parar**, **Botão Anterior**, **Botão Seguinte**.
- **Botão Aleatório ON/OFF**, **Botão Repetição de tudo/faixa/OFF**.
- **Botão de volume + / -**, **Regulador de volume** (HomePod).
- Apple TV 4 e versões posteriores:
  - **Botão On/Off**: sair do modo de espera, entrar no modo de espera;
  - **Botão Para cima / Para baixo / Esquerda / Direita / Seleção**, **Botão Menu**, **Botão Home**: comando à distância;
  - **Botão «Canal para cima/para baixo»**;
  - **Atualização das funcionalidades «Lista de aplicações»** e **«Abrir aplicação»**: lista das aplicações instaladas e abertura de uma delas (é necessário emparelhar com a aplicação Companion).
- **Rádio** (HomePod, oculta): inicia uma estação de rádio da lista; consulte «Rádios na Internet».
- Saídas de áudio (HomePod, Apple TV 4 e outras), ocultas, para os cenários:
  - **Adicionar uma saída** / **Remover uma saída**: selecionar o HomePod na lista;
  - **Definir as saídas**: nomes dos equipamentos separados por vírgulas (por exemplo, `Sala de estar TV, Cozinha (Airplay)`), incluindo o próprio nome do aparelho, caso este deva continuar a reproduzir;
  - **Volume de uma saída**: `equipamento:volume` (por exemplo, `Cozinha (Airplay):30`).
- **Comando personalizado** (oculto): envia um ou mais comandos Python brutos, separados por `|` (por exemplo, `features`, `set_volume=30|volume` ou `stream_file=<endereço de um fluxo>` para uma rádio na Internet).

Multiroom nos cenários
----------------------------

Os comandos de saídas estão ocultos no widget, mas estão disponíveis nos cenários, tal como todos os comandos ocultos. São executados no dispositivo que emite o som (a Apple TV ou o HomePod que está a reproduzir); quando executados num HomePod que recebe o som de outro dispositivo («Reprodução através de…»), atuam na saída desse dispositivo, tal como o seu painel «Saídas».

Uma coluna é designada pelo **nome do seu equipamento** no Jeedom (sem o objeto: `Cozinha (Airplay)`, e não `[Cozinha][Cozinha (Airplay)]`, sem distinção entre maiúsculas e minúsculas) ou pelo seu identificador de equipamento. O próprio nome do aparelho designa a sua saída: a televisão (HDMI) no caso de uma Apple TV, ou o seu sistema de cinema em casa, caso exista.

Exemplos, com uma Apple TV «Sala de estar» e HomePods «Cozinha (AirPlay)», «Quarto (AirPlay)», «Escritório (AirPlay)»:

- **Enviar também a música para a cozinha**: ação `#[Sala][Sala de TV][Adicionar uma saída]#`, selecionar `Cozinha (Airplay)` na lista.
- **Remover**: ação `#[Sala][Sala de TV][Remover uma saída]#`, selecionar `Cozinha (Airplay)`.
- **Definir todo o grupo de uma só vez**: ação `#[Sala][Sala de TV][Definir saídas]#` com a mensagem `Sala de TV, Cozinha (AirPlay), Quarto (AirPlay)` (a televisão e dois HomePods). Sem `Sala de TV`, a televisão deixa de reproduzir e apenas os HomePods indicados reproduzem: `Cozinha (AirPlay), Quarto (AirPlay)`. As colunas que não constam da lista são removidas, exceto aquelas que permanecem sempre na saída (o HomePod que está a reproduzir, o sistema de cinema em casa de uma Apple TV).
- **Ajustar o volume de um único altifalante do grupo**: ação `#[Sala][Sala de TV][Volume de uma saída]#` com a mensagem `Cozinha (Airplay):25`. O **Regulador de Volume** da Apple TV, por sua vez, ajusta todos os altifalantes para o mesmo nível, e **Volume + / -** aumenta ou diminui o volume de todos em igual medida.
- **Agrupar dois HomePods sem Apple TV**: a música sai do HomePod que está a reproduzir; ação `#[Escritório][Escritório (AirPlay)][Adicionar uma saída]#`, selecionar `Quarto (AirPlay)`. O HomePod que está a reproduzir permanece sempre na sua própria saída.

Para saber de onde vem o som, numa determinada situação:

- `#[Sala][Sala de TV][Saídas de áudio]# corresponde a "/Cozinha/"`: a cozinha faz parte da saída da Apple TV;
- `#[Cozinha][Cozinha (AirPlay)][Reprodução através de]# == "Sala de estar TV"`: o HomePod da cozinha reproduz o som da Apple TV (ficando em silêncio quando reproduz o seu próprio som).

Estas duas informações também funcionam como gatilhos: um cenário iniciado nas **Saídas de áudio** reage às alterações efetuadas a partir do Jeedom, do iPhone ou do comando remoto.

Em caso de problema, o comando é interrompido com uma mensagem no cenário: altifalante desconhecido (nome mal escrito ou HomePod nunca ligado pelo serviço de fundo), HomePod do sistema de cinema em casa de uma Apple TV (só funciona com ela) ou saída que não pode ser removida (o próprio HomePod, o sistema de cinema em casa).

Perguntas frequentes
===

**O serviço não arranca ou não é transmitida qualquer informação.**
Reinicie os serviços, reinicie o daemon no modo de depuração e consulte o registo do **aTVremote_daemon**. A linha de arranque indica a data do ficheiro e a versão do pyatv; em seguida, cada dispositivo deve apresentar a mensagem «Ligado com sucesso!».

**As opções «Aleatório» e «Repetição» não têm qualquer efeito.**
A fonte não os aceita (por exemplo, o Apple Music reproduzido diretamente no HomePod): os botões aparecem a cinzento. Consulte a secção «Aleatório e repetição».

**A minha Apple TV mais recente aparece com um sistema operativo desconhecido ou sem comandos.**
Reinicie uma deteção após a atualização do plugin: os modelos demasiado recentes para o pyatv são agora reconhecidos.

**Não há nenhuma rádio na lista.**
Procure-a pelo nome em **Adicionar rádios**, no seu país (a pesquisa abrange todas as rádios) ou com «Todos os países». Se estiver a cinzento ou se o teste indicar AAC, significa que transmite apenas nesse formato, que o plugin não suporta. Se souber a morada de um fluxo MP3, inicie-a com o **Comando Personalizado** (`stream_file=…`).

**O rádio desliga-se sozinho.**
Outro som tomou o lugar no HomePod (AirPlay a partir de um iPhone, Siri, Apple Music ou uma Apple TV que tenha este HomePod como saída de áudio e o reproduza), ou a transmissão da rádio foi interrompida: o registo **aTVremote_daemon** indica «Transmissão interrompida» com o motivo.

**A opção «Abrir aplicação» não faz nada ou apresenta um erro.**
O arranque requer o emparelhamento com o Companion. Se a aplicação estiver **descarregada** (configuração do tvOS «Descarregar aplicações não utilizadas») ou não estiver instalada, a Apple TV recusa-se a abri-la: o comando apresenta então um erro. Reinstale a aplicação a partir da Apple TV e tente novamente.
