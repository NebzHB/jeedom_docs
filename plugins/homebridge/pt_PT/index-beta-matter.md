---
layout: default
lang: pt_PT
title: Plugin Homebridge
description: Documentação do plugin Homebridge
---

>**Se pretende integrar no Jeedom os dispositivos HomeKit da rede, este não é o plugin certo: nesse caso, use o [#plugin-hkControl](https://nebzhb.github.io/jeedom_docs/plugins/hkControl/fr_FR/){:target="_blank" rel="noopener"}!!**

Apresentação do Homebridge
=======================

*O plugin Homebridge* é um daemon que permite interagir com um sistema domótico através do assistente de voz Siri no iOS. O HomeKit foi introduzido com o iOS 8, mas só ficou realmente operacional desde o iOS 10, com a app Casa.

![homekit-logo](../images/homekit-logo.jpg)

O plugin Homebridge do Jeedom permite, assim, expor equipamentos Jeedom, que serão vistos como acessórios compatíveis com o protocolo *HomeKit*.

Também os pode expor em *Matter*, a norma comum à Apple, Google, Amazon e Samsung: os seus equipamentos Jeedom passam a poder ser controlados também a partir do **Google Home**, da **Amazon Alexa**, do **Samsung SmartThings** ou de qualquer outra aplicação compatível. Ver [Adicionar o Jeedom ao Matter](#adicionar-o-jeedom-ao-matter).

>O Homebridge não é oficialmente suportado pela Apple. A Apple pode bloquear este protocolo a qualquer momento.

O que se pode fazer com o Homebridge?
---------------------------------

![schemaHomebrdige](https://market.jeedom.com/filestore/market/plugin/images/homebridge_screenshot1.png)

O Homebridge pode ser usado com uma aplicação compatível com HomeKit (Casa ou Eve) ou com o assistente de voz Siri.

Desde o iOS 10, a app Casa (incluída por predefinição no iOS) permite controlar equipamentos compatíveis com HomeKit. Existe também a app Eve, que mostra muitos mais tipos genéricos e gráficos para alguns deles (se a opção estiver marcada na configuração do plugin)

![cuisine-homekit](../images/cuisine-01.png) ![cuisine-homekit](../images/salon-01.png) ![cuisine-homekit](../images/salle-de-bain-01.png)

Os equipamentos podem ser organizados por divisão. Também é possível pôr acessórios nos favoritos da página inicial. Uma página específica mostra o estado de todos os acessórios.

![piece-homekit](../images/piece-homekit.jpg) ![piece-homekit](../images/accueil-01.png) ![etat](../images/etat.png)

São suportados muitos acessórios.

![garage-homekit](../images/acchb.png)

A Siri também pode interagir: responde a perguntas e executa ações.  

![siri-01](../images/siri-01.jpg) ![siri-02](../images/siri-02.jpg)

O plugin suporta os cenários. É possível executá-los diretamente na app Casa da Apple.

O HomeKit tem a vantagem de poder ser usado fora de casa. Única condição: é preciso ter um hub doméstico.
A Apple TV e o HomePod podem servir de hub doméstico (o iPad já não, desde a nova arquitetura HomeKit da 16.2). Para isso, têm de estar ligados à mesma conta iCloud.
>Para um funcionamento ideal, recomenda-se usar uma Apple TV ou um HomePod como hub doméstico. Como estão ligados à corrente, são muito mais fiáveis.

>HomeKit é o nome oficial do protocolo desenvolvido pela Apple. O Homebridge é o seu equivalente de código aberto, desenvolvido por nfarina, que ampliou o projeto HAP-NodeJS, o motor do Homebridge.

Instalação e ativação do plugin Homebridge
==============================================

O plugin Homebridge deve ser instalado a partir do Market do Jeedom.

![pluginHB](../images/pluginHB.png) ![pluginHB](../images/pluginHB2.png)

Depois de instalado, basta ativar o plugin clicando em "Ativar".

![activationHB](../images/activationHB.png)

Instalação das dependências
----------------------------

O Jeedom instala as dependências automaticamente em 5 minutos. Se necessário, também são reinstaladas numa atualização do plugin.

![installationDep](../images/installationDep.png)

*O tempo de instalação das dependências pode variar consoante o hardware utilizado.*

Depois de instaladas as dependências, o daemon arranca (em 5 minutos). Se o estado não for "OK", clique em "(Re)Iniciar".

>**Jeedom num contentor Docker**: o contentor tem de estar em rede *host*, caso contrário a app Casa não encontra a ponte (para o Matter, também serve uma rede *macvlan* com IPv6 ativado). Se o contentor não executar o systemd, o próprio plugin inicia e vigia o Homebridge (bem como o D-Bus e o avahi): não há nada a configurar.

![demon-homebridge](../images/demon-homebridge.png)

Atualização manual das dependências
------------------------------------

Para atualizar manualmente as dependências, clique em "Relançar".

![dependances-homebridge](../images/dependances-homebridge.png)

Ficheiros LOG
------------

Os ficheiros de registo permitem analisar passo a passo a atividade interna do processo e as suas interações com o ambiente.

Estes ficheiros podem ser necessários em caso de mau funcionamento do plugin.

![log](../images/log.png)

* Homebridge: regista todas as comunicações com o daemon Homebridge.

* Homebridge_daemon: regista as ações efetuadas pelo Homebridge (por exemplo, se um acessório é enviado para o Homebridge mas não aparece na app Casa, é aqui que se deve ver).

* Homebridge_dep: regista todas as etapas da instalação das dependências (se o daemon se recusar a arrancar, por exemplo, uma vista de olhos pode ajudar).

* Homebridge_start: contém o registo da criação dos equipamentos no HomeKit; pode indicar porque é que um equipamento não aparece, ou aparece mal, no HomeKit

* Homebridge_historique: guarda, de um arranque do daemon para o outro, a data do que mudou e pode afetar o Homebridge. Ajuda a perceber porque é que um acessório saiu da sua divisão ou já não funciona como antes. Também é mostrado no DebugInfo, do mais recente para o mais antigo.
  * Acessórios adicionados, retirados ou recriados na Casa, com o motivo (desmarcado, desativado, nome alterado…).
  * Tipos genéricos, definições dos comandos (inversão, mínimo, máximo…) e definições da janela da divisão (garagem, qualidade do ar, botões, modos…).
  * Configuração do plugin (sem os códigos nem as palavras-passe) e versões instaladas.
  * É apenas indicativo: as divisões e as automatizações são guardadas pela Apple, o plugin não as pode repor. Os valores dos comandos não estão aqui, estão no histórico do Jeedom.

* DebugInfo: não é propriamente um registo, mas sim informações de depuração que podem ajudar a diagnosticar o seu problema. Para as obter, ponha os registos do daemon em "Debug" ou "Info" e atualize a janela (F5). Ao lado de "Configuração", no plugin Homebridge, aparece o ícone DebugInfo. Basta clicar nele.
  * No topo, um resumo retoma o estado do banner da página de configuração (problemas, versões, número de acessórios).
  * Cada categoria abre-se com um clique e tem o seu próprio botão de cópia; as mais lentas (Avahi, cache Homebridge…) preenchem-se alguns segundos depois da abertura.
  * O campo *Filtrar os equipamentos* (nome ou ID) mantém apenas o equipamento em causa, os seus comandos, a sua divisão e o seu acessório na cache Homebridge.
  * A *Cache Homebridge* está resumida (uma linha por acessório); filtre para ver um acessório inteiro, ou use *Transferir* para obter o ficheiro completo.
  * *Copiar para o fórum* prepara uma mensagem pronta a colar no fórum, uma categoria por bloco expansível; com um filtro, só são copiados os dados do equipamento filtrado.
  * As palavras-passe, os tokens, as chaves e o PIN são ocultados, e os códigos de emparelhamento (última secção) nunca são copiados para o fórum.

![ExempleDebugInfo](../images/debugInfo.png)

Configuração do plugin Homebridge
=================================

Criação da ponte Homebridge
--------------------------

Para criar a ponte Homebridge, vá à secção "Gestão" e clique em "Configuração".

![gestion](../images/gestion.png)

A página de configuração está organizada em secções: o banner de estado no topo e depois **Emparelhamento**, **Opções**, **Ferramentas** e **Resolução de problemas** (recolhida; clique no título para a abrir).

![page-configuration](../images/hb2-matter-page-configuration.png)

### Banner de estado

No topo da página, o banner indica se o Homebridge pode funcionar. A sua cor segue o problema mais grave:

* verde, *Está tudo em ordem*;
* laranja, *A verificar*;
* vermelho, *Problema* (ou *Problemas*, se houver vários).

Todos os problemas encontrados são listados por baixo, do mais grave ao menos grave, com um ícone vermelho ou laranja. Quando é possível, um botão permite corrigir diretamente (*Reiniciar o daemon*, *Reiniciar o avahi*). Se o daemon estiver parado, inicie-o com o botão do quadro **Daemon** do Jeedom, logo acima. O banner verifica, nomeadamente:

* o endereço interno do Jeedom (inválido ou em https) e se o Jeedom responde ao Homebridge (IP da lista de permissões);
* se o daemon está a funcionar, se não reinicia em ciclo e se o Homebridge não falha;
* se o homebridge-jeedom responde, e em quanto tempo;
* o **número de acessórios** da ponte: o HomeKit aceita 149 no máximo; acima disso, a ponte é recusada;
* as **alterações ainda não aplicadas** (opções, plataformas, equipamentos, tipos genéricos, divisões, equipamentos enviados ou não para o Homebridge…): reinicie o daemon para as aplicar;
* se o avahi e o D-Bus estão a funcionar: sem eles, a ponte não é anunciada na rede e a app Casa não a encontra;
* os erros da última hora nos registos homebridge e homebridge_daemon, e a eventual falha da última instalação das dependências (registo homebridge_dep);
* se o Config-UI-X responde;
* para o **Matter**: IPv6 ativo na interface de rede do Jeedom, rede do contentor Docker, hubs (HomePod, Apple TV) acessíveis em IPv6, hora do sistema sincronizada e ponte Matter iniciada (ver [A rede](#a-rede));
* as novas dependências disponíveis, GMP, a memória;
* a título informativo: a depuração integrada do Homebridge, o terminal do Config-UI-X ou o registo do plugin em debug deixados ativos.

Por baixo das mensagens, umas etiquetas resumem o estado (passe o rato por cima para ver o detalhe):

* o endereço pelo qual o Homebridge chega ao Jeedom (127.0.0.1, na mesma máquina), o tempo de resposta do homebridge-jeedom e o número de acessórios da ponte com um indicador (verde, laranja perto de 149, vermelho acima);
* as versões do Homebridge, do Config-UI-X, do Node.js (o integrado no Homebridge) e do homebridge-jeedom, esta última a laranja quando há uma nova versão disponível.

As simples informações (registo em debug, terminal Config-UI-X ativo…) aparecem em etiquetas azuis à direita do título.

O banner e o estado de emparelhamento atualizam-se sozinhos a cada 5 segundos (as verificações mais pesadas, a cada minuto): após uma correção ou um emparelhamento a partir do iPhone, não é preciso atualizar a página.

Estas verificações também aparecem na página **Estado** do Jeedom (linhas *Acesso interno ao Jeedom*, *Acessórios na ponte HomeKit* e *Controlo Homebridge*, sem as simples informações) e nas informações de depuração (página de informações do plugin e mensagem preparada pelo botão *Comunidade*).

### Emparelhamento

Para criar a ponte, basta dar-lhe um nome e um código "PIN". A ponte Matter é criada ao mesmo tempo, com os seus próprios códigos.

![homekit-non-appaire](../images/hb2-homekit-non-appaire.png)

* *Nome Homebridge*: permite dar um nome à ponte Homebridge (HomeKit e Matter). Tem de ser único na rede.


>A alteração do nome Homebridge pode obrigar a remover e voltar a adicionar a ponte na app Casa (divisões, cenas e automatizações a refazer), e o mesmo nas suas aplicações Matter: se a ponte já estiver emparelhada, uma confirmação lembra-o quando altera o nome.

* O bloco **HomeKit** mostra o *PIN Homebridge* e o *Código QR* da ponte: qualquer um deles pode ser lido com o iPhone na app Casa (+ > Adicionar acessório).

* *PIN Homebridge*: permite personalizar o código PIN do Homebridge (formato XXX-XX-XXX). Não é preciso alterá-lo, não acrescenta qualquer segurança.

* Ao lado do título HomeKit, uma etiqueta indica se a ponte já foi adicionada na app Casa: verde *Emparelhado* ou cinzenta *Ainda não emparelhado*. Depois de emparelhada, aparece um lembrete por baixo do PIN e do código QR: as câmaras, plataformas e acessórios adicionais são adicionados com o PIN, não com o código QR.

![homekit-appaire](../images/hb2-homekit-appaire.png)

* O bloco **Matter**, ao lado, mostra o *Código de emparelhamento manual* e o *Código QR* da ponte Matter, a usar no Google Home, na Amazon Alexa, no Samsung SmartThings… Estes códigos são criados pelo Homebridge e não podem ser alterados. A etiqueta indica se a ponte já está emparelhada e com quantos controladores, e os distintivos por baixo dos códigos mostram quais. Ver [Adicionar o Jeedom ao Matter](#adicionar-o-jeedom-ao-matter).

![matter-appaire](../images/hb2-matter-appaire.png)


>Para o HomeKit, os seguintes PIN não são aceites pela Apple: 000-00-000, 111-11-111 -> 999-99-999, 123-45-678, 876-54-321. A sua alteração obriga a reconfigurar as aplicações HomeKit.

### Opções

* *Interface(s) Homebridge*: mostrado se o Jeedom tiver várias interfaces de rede (ou se já tiver sido marcada uma), uma por linha com o seu endereço IP: interface(s) em que o Homebridge escuta. Se não selecionar nenhuma, o Homebridge decide por si. Se selecionar várias, cuidado com os ciclos. Uma interface marcada que já não existe é mostrada a vermelho (*ausente*) para poder ser desmarcada.

* *Enviar novos dispositivos Jeedom para Homebridge por padrão*: ao desmarcar esta caixa, qualquer novo equipamento adicionado ao Jeedom não será adicionado ao Homebridge no próximo reinício do daemon. Terá de marcar manualmente a caixa em frente ao nome do equipamento (ver capítulo seguinte). Marcada por predefinição, para manter o comportamento anterior.

* *Ativar os gráficos no Eve*: permite recolher os dados para serem usados no Eve como gráficos. (Sem suporte) Funciona para: temperatura, humidade, pressão, luminosidade, qualidade do ar, movimento, porta/janela, luz, interruptor, cenário, potência e termóstato. Um equipamento com vários sensores mostra todos os seus gráficos. Os gráficos foram desenvolvidos por engenharia inversa dos componentes Elgato Eve e pode haver incoerências. Os dados dos gráficos são os recolhidos enquanto o daemon Homebridge está a funcionar, pelo que podem faltar algumas informações. Os gráficos são apenas informativos.

* *Ativar a depuração integrada do Homebridge e dos seus plugins*: muito detalhado, a ativar apenas para um diagnóstico. Ativa o modo de depuração completo do Homebridge e dos outros plugins (modo DEBUG=* do Homebridge, é necessário reiniciar o daemon). Está separado do nível de registo do plugin para manter o registo legível, mesmo em debug.

* *Mostrar os registos internos do Matter*: acrescenta ao registo homebridge_daemon as mensagens internas do motor Matter do Homebridge (linhas `[Matter/...]`). Muito detalhado, a ativar apenas para um diagnóstico. Desmarcado, só são mostrados os seus erros. É necessário reiniciar o daemon.

* *Ativar o terminal no Config-UI-X*: dá acesso a um terminal (shell) a partir da interface Config-UI-X. Risco de segurança: só marcar em caso de necessidade.

### Ferramentas

* *Abrir o Config-UI-X*: abre a interface homebridge-config-ui-x (pré-instalada e configurada) num novo separador, após uma mensagem que lembra o que é mantido ou não. As alterações feitas nesta interface são aplicadas no próximo reinício do Homebridge, exceto:
  * a ponte Homebridge (nome, PIN, Matter…): a alterar na página de configuração do plugin;
  * o plugin homebridge-jeedom, gerido pelo plugin Jeedom;
  * o próprio plugin Config-UI-X;
  * a atualização do Homebridge, fortemente desaconselhada (instala um segundo Homebridge no sistema): relance antes as dependências do plugin, que voltarão a pôr tudo em ordem se já o fez;
  * se usar o plugin hkControl, as pontes dos equipamentos expostos através do Homebridge (plataforma HkControl): são recriadas a cada reinício, altere-as no hkControl (*Exposer via Homebridge*).

  O Config-UI-X só é acessível a partir da sua rede local (porta 33221). Se não vir a interface, tente com http://oseuIP:33221/

> **IMPORTANTE**: a interface Config-UI-X pede sempre para iniciar sessão (a opção para desativar a autenticação foi removida: esta interface é acessível a partir de toda a sua rede e permite alterar o Homebridge). Se nunca iniciou sessão, os valores predefinidos são: utilizador admin e palavra-passe admin. **Altere esta palavra-passe** no Config-UI-X, menu de três pontos no canto superior direito > Contas de utilizador. Se já tinha iniciado sessão antes, o seu cookie continua válido enquanto não terminar a sessão.

* *Plug-ins para o Homebridge*: permite instalar e gerir outros plugins Homebridge (módulos npm homebridge-xxx). Leia a documentação de cada plugin antes de o adicionar. A janela mostra as versões do Node.js e do Homebridge utilizadas e, depois:
  * *Instalar um plugin*: escreva o nome (`xxx`, `homebridge-xxx` ou `@autor/homebridge-xxx`) e depois *Pesquisar*. Uma ficha indica a última versão, a descrição, ligações para a página npm e para o GitHub, e se o plugin se declara compatível com o seu Node.js e o seu Homebridge. Clique depois em *Instalar*;
  * *Plug-ins instalados*: uma ficha por plugin, com a versão, as ligações npm / GitHub, a descrição e o botão *Desinstalar*. As atualizações são verificadas automaticamente na abertura («verificação…» ao lado da versão, o npm é lento): a margem da ficha fica verde se o plugin estiver atualizado, laranja se existir uma nova versão, e o botão *Atualizar* só aparece nesse caso. *Verificar as atualizações* repete a verificação;
  * *Configurar* (nos plugins que oferecem um formulário, a maioria): abre a página Plugins do Config-UI-X, onde o plugin é configurado com um formulário, mais simples do que colar JSON (apenas na rede local). Após a instalação de um plugin deste tipo, a janela propõe diretamente abrir o Config-UI-X; depois de configurar o plugin, reinicie o daemon. Continua a ser possível colar a configuração em *Plataformas e acessórios*;
  * durante uma instalação, atualização ou desinstalação, uma caixa «Instalação de …» indica-o: não feche a janela, pode demorar vários minutos;
  * na desinstalação, se uma plataforma ou um acessório adicional usar este plugin, a confirmação assinala-o e propõe eliminar também a sua configuração (sem o plugin, o Homebridge ignora-a ou recusa-se a arrancar);
  * em baixo, em letra pequena: os plugins geridos pelo plugin Jeedom (homebridge-jeedom, Config-UI-X…), atualizados com as dependências.

  Após uma instalação ou desinstalação, a janela propõe reiniciar o daemon.

* *Plataformas e acessórios*: abre uma janela com dois separadores, *Plataformas* e *Acessórios*. Cada configuração (fornecida pela documentação do seu plugin: homebridge-camera-ffmpeg ou homebridge-nest para uma plataforma, homebridge-freemote para um acessório, por exemplo) está no seu próprio bloco:
  * o título do bloco retoma o seu nome, com o plugin que o gere quando é reconhecido («provável» se for apenas deduzido pelo nome);
  * cada bloco é verificado durante a escrita: JSON inválido, array `"platforms"` colado por inteiro em vez do objeto que contém, plataforma colada no separador Acessórios (ou o contrário)…;
  * *Formatar* volta a indentar o JSON, a seta recolhe ou expande o bloco, o caixote do lixo elimina-o;
  * *Adicionar uma plataforma* (ou *um acessório*) cria um novo bloco vazio;
  * se o plugin oferecer um formulário, o botão *Configurar no Config-UI-X* do bloco abre-o: muitas vezes é mais simples. O que for guardado no Config-UI-X é retomado aqui no reinício do daemon.

  *Guardar* guarda os dois separadores (impossível enquanto houver um bloco com erro) e propõe reiniciar o daemon.

>Estas duas ferramentas são funções avançadas, sem suporte: é pedida uma confirmação antes de as abrir.

* *Importar câmaras* (mostrado apenas se um destes plugins estiver instalado): importa automaticamente as câmaras para as plataformas adicionais (BETA, a verificar):
  * *Do plugin Camera*: a câmara deve ter o campo "URL do fluxo" preenchido;
  * *Do plugin Hikvision*;
  * *Do Synology Surveillance Station*.

>A importação pode criar um duplicado se já tiver incluído a câmara antes; depois de importada, uma câmara já não é alterada por esta importação (graças ao "serialNumber").

>Reservado a utilizadores experientes. Não haverá qualquer suporte para estas configurações de plugins adicionais e importações.

### Resolução de problemas

Os botões de reparação não são visíveis de imediato: a secção está recolhida no fundo da página; **clique em *Resolução de problemas* para a expandir** e mostrar os botões (ver a parte de baixo da captura da página de configuração, no início deste capítulo).

* *Reparar*: recria a ponte HomeKit: novo identificador, novo nome («Jeedom Repaired xx»), cache dos acessórios apagada. O PIN não muda. A ponte Matter também é recriada, com um novo código QR. Uma confirmação explica o que vai acontecer.


>Remova primeiro a ponte da app Casa (Definições da casa > Pontes), e a ponte Matter de cada aplicação em que foi adicionada. Após a reparação, adicione-a de novo (código QR ou PIN) e volte a colocar os acessórios nas suas divisões: as cenas e automatizações HomeKit que os usavam têm de ser refeitas.

>**Mantenha o novo nome da ponte** dado pela reparação, não volte a pôr o antigo em *Nome Homebridge*. Na rede, a ponte anuncia-se pelo nome (Bonjour/mDNS) e o iPhone guarda esse anúncio em memória durante algum tempo. Se a nova ponte retomar o nome antigo, a app Casa pode confundi-la com a anterior: a adição falha ou a ponte não é encontrada. Um nome novo obriga todos os aparelhos a aceitar o novo anúncio. Depois pode mudar o nome da ponte na app Casa sem risco: não altera nada na rede.

* *Reparar e reinstalar*: repara como *Reparar* (novo identificador, novo nome a manter, cache eliminada) e depois reinstala completamente o Homebridge e as suas dependências.

>A efetuar apenas a conselho de um membro do fórum, e é preciso remover a ponte da app "Casa".

* *Reinstalar*: reinstala completamente o Homebridge SEM tocar na ponte (identificadores e cache mantidos).

>A efetuar apenas a conselho de um membro do fórum

* *Reparar o Matter*: recria apenas a ponte Matter (cache Matter apagada, novo código QR). A ponte HomeKit não é afetada. O daemon reinicia em 5 minutos, ou reinicie-o manualmente.

>Remova primeiro a ponte Matter de cada aplicação em que foi adicionada (Google Home, Alexa, Casa…) e, no iPhone, em Definições > Geral > Acessórios Matter. Depois adicione-a de novo com o novo código QR.


Depois de preencher corretamente os campos *Nome Homebridge* e *PIN Homebridge*, a configuração conclui-se clicando em **Guardar**. O daemon reinicia.


>É gerado automaticamente um código QR. Facilita a integração da ponte Jeedom no HomeKit. Ver a parte "Adicionar o Jeedom ao HomeKit".

Adicionar acessórios e cenários ao Homebridge
------------------------------------

Os equipamentos têm de ser adicionados manualmente: clique numa divisão na página do plugin.

Em cada divisão, a página indica o número de equipamentos e cenários **enviados** para o Homebridge, não o número total na divisão. O que está desativado no Jeedom não é enviado, por isso não é contado. Uma divisão desativada está a cinzento e não envia nada, nem equipamentos nem cenários. Os filtros por cima das divisões mostram apenas as que estão a verificar, ativadas ou desativadas.

Os distintivos de uma divisão indicam quantos equipamentos estão em causa no último arranque do daemon: a **vermelho** os que têm erros, a **laranja** os que estão a verificar. O detalhe está na divisão. Durante um arranque do daemon, é mostrado um aviso ao lado do título e os distintivos aparecem no fim.

O botão à direita da pesquisa muda para a vista em lista: uma linha por divisão, com as mesmas informações em colunas.

No topo da janela, o interruptor **Divisão enviada para o Homebridge** tem de estar ativado. Ao lado, um resumo indica o número de equipamentos, os enviados para o Homebridge, os que têm avisos e os que não têm tipo genérico. O campo de pesquisa (nome do equipamento, pseudónimo ou nome de um comando) e o filtro (*Todos*, *Enviados*, *Não enviados*, *Com alertas*, *Sem tipo genérico*) ajudam a orientar-se numa divisão grande.

Cada equipamento tem a sua ficha. Recolhida, mostra o essencial:

* o interruptor **Enviar para Homebridge** (vale para o HomeKit e para o Matter);
* as famílias dos tipos genéricos escolhidos (Luz, Estore, Tomada…) e o número de comandos que têm um tipo genérico;
* os avisos do Homebridge no último arranque do daemon, por exemplo « Pas de type générique "Info/Lumière Etat" » (estas mensagens estão em francês: aqui falta o tipo genérico Info/Estado da Luz): a ficha passa então a laranja (a vermelho se houver um erro). Ao passar o rato pelo distintivo dos avisos vê-se a data desse arranque. Se entretanto alterou o equipamento, reinicie o daemon para verificar que o aviso desapareceu.

A margem da ficha é verde se o equipamento for enviado, laranja se tiver avisos, vermelha se tiver um erro, cinzenta se não tiver nenhum tipo genérico, e azul se for gerido pelo hkControl ou vier do reverseHomebridge. Enquanto uma ficha tiver alterações não guardadas, toda a sua moldura fica laranja. As famílias, o número de comandos com tipo e a menção *Não enviado* seguem as suas escolhas sem esperar que guarde.

O menu **⋮** da ficha permite **mudar o nome do equipamento na Casa** (pseudónimo: o nome passa a poder ser editado diretamente no cabeçalho da ficha, Enter para validar, Esc para cancelar; também se pode clicar no pseudónimo mostrado ao lado do nome), abrir o equipamento no Jeedom ou copiar as suas informações de depuração. Se o equipamento já estiver na Casa com o nome antigo, é lá eliminado e recriado: aparecerá na divisão onde está a ponte. Acontece o mesmo se o nome do equipamento for alterado no Jeedom sem ter pseudónimo. Nesse caso, o banner no topo da configuração do plugin assinala-o antes do reinício do daemon (basta pôr o nome antigo como pseudónimo para manter o acessório tal como está), e o registo de criação indica-o no arranque.

Os cenários estão no fundo da janela, cada um com o seu interruptor. Na Casa tornam-se interruptores: ao ligá-lo, inicia o cenário; ao desligá-lo, para-o (se ainda estiver a correr). O interruptor fica ligado enquanto o cenário estiver a correr. Cada cenário conta como um acessório (149 no máximo por ponte). No Matter, aparecem como tomadas.

O botão **Guardar** está sempre visível no fundo da janela, com o número de alterações pendentes. Se fechar a janela com alterações não guardadas, uma confirmação lembra-o. Depois de guardar, o botão **Reiniciar o daemon** aplica as alterações: a janela recarrega sozinha assim que o Homebridge arranca, com os avisos deste novo arranque.

>Se fez alterações, como mudar o tipo genérico, alterar um parâmetro ou adicionar um acessório, é imprescindível reiniciar o daemon para que o Homebridge as tenha em conta.

Configuração dos tipos genéricos
=================================

Generalidades
----------

Ao clicar na ficha de um equipamento, os seus comandos aparecem com o valor atual e o tipo genérico, usado para a comunicação entre o seu Jeedom e o Homebridge. Para um comando de ação ligado a um estado (campo *Valor* da ação no Jeedom), a coluna do valor mostra o nome desse estado, precedido de uma pequena corrente.

O menu dos tipos genéricos propõe em **Sugestões** os que correspondem ao comando (info ou ação, binário, numérico…) nas famílias já escolhidas no equipamento, com a sua família como etiqueta. Seguem-se todos os tipos ordenados por família, começando pelas do equipamento; em cada família, os que correspondem ao comando estão no início e os outros aparecem a cinzento (mas podem ser escolhidos). Escreva algumas letras para procurar um tipo. Os tipos próprios do Homebridge têm a etiqueta *Homebridge*.

Se um comando de ação estiver ligado ao seu estado (campo *Valor* da ação no Jeedom) e os seus tipos genéricos não forem da mesma família (uma ação *Interruptor* num estado *Tomada*, por exemplo), aparece um conselho por baixo da tabela. Cada ação só é comparada com o seu próprio estado: um relé múltiplo com uma luz e uma tomada continua coerente.

Se um equipamento tiver vários *Interruptor Estado*, cada ação *Interruptor Botão On/Off* deve ter o seu estado no campo *Valor*: é assim que o Homebridge sabe que interruptor ela comanda (a ordem dos comandos não conta). Uma ação sem estado ligado mostra «Nenhum estado ligado» a laranja e um conselho lembra-o por baixo da tabela.

Alguns tipos genéricos têm definições adicionais (modos de alarme ou de termostato, estados de um portão ou de uma garagem, limiares de qualidade do ar, botões de um interruptor programável, iluminação adaptativa): aparecem por baixo da tabela assim que o tipo em causa é escolhido.

A maioria dos tipos genéricos já está preenchida. Em alguns casos, será necessária uma configuração manual (para o plugin Virtual ou se o programador do plugin não os tiver preenchido).

Eis os tipos genéricos disponíveis:

Luz
----------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:---------:|-------------|
|Info/Estado da Luz|`SIM`|Binário<br/>0 = Desligado<br/>1 = Ligado<br/>ou, se um único comando der o estado e a luminosidade, a luminosidade:<br/>0-100 ou 0-99 ou 0-255<br/>(consoante o máx. de Action/Controlo deslizante de luz)<br/>0 = Desligado<br/>diferente de 0 = Ligado|
|Info/Intensidade da luz|`NÃO`|Luminosidade<br/>0-100 ou 0-99 ou 0-255<br/>(consoante o máx. de Action/Controlo deslizante de luz)<br/>Com Info/Estado da Luz no comando binário|
|Action/Controlo deslizante de luz|`Se for regulável`|Ref. a Info/Intensidade da luz<br/>(ou Info/Estado da Luz se um único comando der o estado e a luminosidade)|
|Action/Luz do Botão On|`SIM`|Ref. a Info/Estado da Luz|
|Action/Luz do Botão Off|`SIM`|Ref. a Info/Estado da Luz|
|Info/Cor da Luz|`NÃO`|Formato #RRGGBB|
|Action/Cor da Luz|`Se Info/Cor da Luz`|Ref. a Info/Cor da Luz|
|Info/Temperatura da luz|`NÃO`|Mired (<=500) ou Kelvin (>500)|
|Action/Temperatura da luz|`Se Info/Temperatura da luz`|Ref. a<br/>- Info/Temperatura da luz<br/>Mín. e máx. obrigatórios|
|Action/Luz de alternância|`NÃO utilizado`|N/A|
|Action/Modo de luz|`NÃO utilizado`|N/A|

`(Ver os exemplos em 9.1 para explicações)`

Tomadas
----------

|Tipo genérico  | Obrigatório | Valores possíveis |
|----------------|:-----------:|------------|
|Info/Estado da tomada|`SIM`|0 = Desligado<br/>1 = Ligado|
|Action/Botão da tomada On|`SIM`|Ref. a Info/Estado da tomada|
|Action/Botão da tomada Off|`SIM`|Ref. a Info/Estado da tomada|
|Info/Tomada Em Uso|`NÃO`|0 = Não utilizada<br/>1 = Em utilização<br/>Se ausente: deduzido de Info/Potência elétrica (> 1 W)|
|Action/Tomada deslizante|`NÃO utilizado`|N/A|

Ventilador
----------

|Tipo genérico  | Obrigatório | Valores possíveis |
|----------------|:-----------:|------------|
|Info/Ventilador Estado|`SIM`|0 = Desligado<br/>1 = Ligado<br/>ou percentagem se tiver velocidade|
|Action/Ventilador Botão On|`SIM`|Ref. a Info/Ventilador Estado|
|Action/Ventilador Botão Off|`SIM`|Ref. a Info/Ventilador Estado|
|Action/Ventilador Velocidade Rotação|`NÃO`|0-100<br/>Ref. a Info/Ventilador Estado|

Válvulas
----------

|Tipo genérico  | Obrigatório | Valores possíveis |
|----------------|:-----------:|------------|
|Info/Torneira Estado|`SIM`|0 = Desligado<br/>1 = Ligado|
|Action/Torneira Botão On|`SIM`|Ref. a Info/Torneira Estado|
|Action/Torneira Botão Off|`SIM`|Ref. a Info/Torneira Estado|

|Tipo genérico  | Obrigatório | Valores possíveis |
|----------------|:-----------:|------------|
|Info/Irrigação Estado|`SIM`|0 = Desligado<br/>1 = Ligado|
|Action/Irrigação Botão On|`SIM`|Ref. a Info/Irrigação Estado|
|Action/Irrigação Botão Off|`SIM`|Ref. a Info/Irrigação Estado|

|Tipo genérico  | Obrigatório | Valores possíveis |
|----------------|:-----------:|------------|
|Info/Válvula genérica Estado|`SIM`|0 = Desligado<br/>1 = Ligado|
|Action/Válvula genérica Botão On|`SIM`|Ref. a Info/Válvula genérica Estado|
|Action/Válvula genérica Botão Off|`SIM`|Ref. a Info/Válvula genérica Estado|
|Action/Válvula genérica Tempo|`NÃO`|0-3600 segundos|
|Info/Válvula genérica Tempo Restante|`NÃO`|0-3600 segundos|

Interruptores
----------

|Tipo genérico  | Obrigatório | Valores possíveis |
|----------------|:-----------:|------------|
|Info/Interruptor Estado|`SIM`|0 = Desligado<br/>1 = Ligado|
|Action/Interruptor Botão On|`SIM`|Ref. a Info/Interruptor Estado|
|Action/Interruptor Botão Off|`SIM`|Ref. a Info/Interruptor Estado|

Botão de pressão
----------

|Tipo genérico  | Obrigatório | Valores possíveis |
|----------------|:-----------:|------------|
|Action/Botão de pressão|`NÃO`|tipo = "Predefinido" no Jeedom|

Estores
--------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Estado do Estore|`NÃO, mas um único estado`|Se for binário:<br/>0 = Fechado<br/>1 = Aberto<br/>Se for binário invertido:<br/>1 = Fechado<br/>0 = Aberto<br/>Se for numérico:<br/>mín. do controlo deslizante (senão 0) = Fechado <br/>máx. do controlo deslizante (senão 100) = Aberto|
|Info/Estore Estado Fecho|`NÃO, mas um único estado`|Se for binário:<br/>1 = Fechado<br/>0 = Aberto<br/>Se for binário invertido:<br/>0 = Fechado<br/>1 = Aberto<br/>Se for numérico:<br/>mín. do controlo deslizante (senão 0) = Aberto<br/>máx. do controlo deslizante (senão 100) = Fechado|
|Action/Botão Abrir Estore|`Se houver Descer`|Sem estado -> interruptor<br/>Com estado: ref. a Info/Estado do Estore|
|Action/Botão Fechar Estore|`Se houver Subir`|Sem estado -> interruptor<br/>Com estado: ref. a Info/Estado do Estore|
|Action/Botão Parar Estore|`NÃO`|Sem estado -> interruptor<br/>Com estado: botão de paragem, usado apenas no Matter|
|Action/Botão Deslizante do Estore|`Se estiver sozinho`|Ref. a Info/Estado do Estore|
|Info/Estore Estado Inclinação Horizontal|`NÃO`|Ângulo 0->90°|
|Action/Estore Slider Inclinação Horizontal|`Se houver estado de inclinação H`|Ângulo 0->90°<br/>modificável com o mín.-máx. do controlo deslizante|
|Info/Estore Estado Inclinação Vertical|`NÃO`|Ângulo 0->90°|
|Action/Estore Slider Inclinação Vertical|`Se houver estado de inclinação V`|Ângulo 0->90°<br/>modificável com o mín.-máx. do controlo deslizante|

Estores venezianos (BSO)
----------

Ainda não suportados (mas possível com os Estores normais e as inclinações)

Janelas motorizadas
-------------------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Janela motorizada Estado|`SIM`|0 = Fechado<br/>100 = Aberto|
|Action/Janela motorizada Subir|`Se houver Descer`|Ref. a Info/Janela motorizada Estado|
|Action/Janela motorizada Descer|`Se houver Subir`|Ref. a Info/Janela motorizada Estado|
|Action/Janela motorizada Slider|`Se estiver sozinho`|Ref. a Info/Janela motorizada Estado|

Aquecimento por fio piloto
---------------------

Use o plugin Thermostat.

Fechaduras
--------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Estado Fechadura|`SIM`|0 = Não segura (destrancada)<br/>1 = Segura (trancada)|
|Action/Botão Abrir Fechadura|`SIM`|Ref. a Info/Estado Fechadura|
|Action/Botão Trancar Fechadura|`NÃO`|Ref. a Info/Estado Fechadura|

Alarme
------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Estado do alarme|`SIM`|1 = Disparado<br/>(prioritário sobre o estado ativado e os modos)|
|Info/Alarme Estado Ativado|`SIM`|0 = Desarmado<br/>(prioritário sobre os modos)|
|Info/Modo do alarme|`SIM, se associado a um modo HomeKit`<br/>`NÃO caso contrário`|Exatamente o nome de um Action/Modo do alarme<br/> a associar a Noite, Presente ou Ausente|
|Action/Alarme armado|`SIM`|Arma o alarme|
|Action/Alarme desarmado|`SIM`|Desarma o alarme|
|Action/Modo do alarme|`NÃO`|Modo a associar a um modo HomeKit (máx. 3)|

Sirenes
-------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Estado Sirene|`SIM`|Diferente de 1 = Não toca<br/>1 = Toca|

Campainha
-------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Estado da campainha|`SIM`|Diferente de 1 = Não toca<br/>1 = Toca|

> A campainha aparece como "Não suportado" na Casa, é normal. Se tiver HomePods, estes tocam quando é acionada. Se tiver vários, pode escolher os que tocam na app Casa, no HomePod: "Toque da campainha" ou em "Definições da casa" > "Câmaras e campainhas" > "Campainha" > "Toque da campainha".

> No Matter, a campainha é um botão de pressão simples, utilizável nas automatizações.

Termóstatos
-------------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Estado do termostato (BINÁRIO)|`NÃO`|0 = Desligado<br/>1 = Em funcionamento (aquece ou arrefece consoante o modo)<br/>Só é usado sem o estado (HUMANO)|
|Info/Estado do termostato (HUMANO)|`NÃO`|'heat' ou 'chauffage'<br/>'cool' ou 'climatisation'<br/>outro valor ('off', 'arrêté'…) = desligado<br/>Sem o estado (HUMANO) nem (BINÁRIO), o estado mostrado é deduzido do modo|
|Info/Modo termostato|`SIM, se associado a um modo HomeKit`|'Off' ou 'Arret' = OFF<br/>'Aucun' ou 'Thermostat' = AUTO<br/>Exatamente o nome de um Action/Modo termostato<br/> a associar a HEAT ou COOL|
|Action/Modo termostato|`NÃO`|Modo a associar a um modo HomeKit: aquecer, arrefecer, desligado e auto (ver a personalização dos modos na configuração do equipamento)|
|Info/Termostato Temperatura Externa|`NÃO utilizado`|N/A|
|Info/Termostato Temperatura ambiente|`NÃO`|-50 → 100|
|Info/Definir temperatura|`SIM`|10 → 38|
|Action/Definir temperatura|`SIM`|10 → 38<br/>(ou o mín./máx. do comando de ação, se estiverem preenchidos)|
|Info/Bloquear termostato|`NÃO`|0 = Não bloqueado<br/>1 = Bloqueado|
|Action/Bloquear termostato|`SIM, se houver Info/Bloqueio`|N/A|
|Action/Desbloquear termostato|`SIM, se houver Info/Bloqueio`|N/A|

Termóstatos HC
-------------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Termostato HC Estado (BINÁRIO)|`NÃO`|0 = Desligado<br/>1 = Ligado<br/>Sem ele, o estado ligado / desligado é deduzido do modo (Desligado ou não)|
|Info/Termostato HC Estado (HUMANO)|`NÃO`|'heat' ou 'chauffage'<br/>'cool' ou 'climatisation'<br/>outro valor = em repouso<br/>Sem ele, o estado mostrado (aquece / arrefece) é deduzido do modo|
|Info/Termostato HC Modo|`SIM, se associado a um modo HomeKit`|'Aucun' ou 'Thermostat' = AUTO<br/>Exatamente o nome de um Action/Termostato HC Modo<br/> a associar a HEAT ou COOL|
|Action/Termostato HC Modo|`NÃO`|Modo a associar a um modo HomeKit: aquecer, arrefecer, desligado e auto (ver a personalização dos modos na configuração do equipamento)|
|Info/Termostato HC Temperatura ambiente|`NÃO`|-50 → 100|
|Info/Termostato HC ponto de ajuste Quente|`SIM`|10 → 38|
|Info/Termostato HC ponto de ajuste Frio|`SIM`|10 → 38|
|Action/Termostato HC ponto de ajuste Quente|`SIM`|10 → 38<br/>(ou o mín./máx. do comando de ação, se estiverem preenchidos)|
|Action/Termostato HC ponto de ajuste Frio|`SIM`|10 → 38<br/>(ou o mín./máx. do comando de ação, se estiverem preenchidos)|
|Info/Termostato HC Bloqueio|`NÃO`|0 = Não bloqueado<br/>1 = Bloqueado|
|Action/Termostato HC Bloqueio|`SIM, se houver Info/Bloqueio`|N/A|
|Action/Termostato HC Desbloqueio|`SIM, se houver Info/Bloqueio`|N/A|

Portões ou garagens
--------------------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Estado do portão (abertura)<br/>Info/Estado da garagem (abertura)<br/>(mesmo tratamento)|`SIM`|0 = Fechado<br/>252 = A fechar<br/>253 = Parado<br/>254 = A abrir<br/>255 = Aberto<br/>(configurável como número ou texto)|
|Action/Alternar botão de portão ou garagem|`Se estiver sozinho`|Ref. a Info/Estado do portão (abertura)<br/>ou<br/>Ref. a Info/Estado da garagem (abertura)|
|Action/Botão de abrir portão ou garagem|`Se não houver Toggle`|Ref. a Info/Estado do portão (abertura)<br/>ou<br/>Ref. a Info/Estado da garagem (abertura)|
|Action/Botão de fechar portão ou garagem|`Se não houver Toggle`|Ref. a Info/Estado do portão (abertura)<br/>ou<br/>Ref. a Info/Estado da garagem (abertura)|

Com o botão de alternância, o impulso não é enviado se o portão já estiver no estado pedido (aberto ou a abrir para «Abrir», fechado ou a fechar para «Fechar»), segundo Info/Estado do portão (abertura) ou Info/Estado da garagem (abertura). É útil para os comandos de grupo como «E aí Siri, fecha todos os portões»: um portão já fechado não volta a abrir. Se estiver parado ou num estado desconhecido, o impulso é enviado como antes.

Colunas (Eve e Matter)
-----------------------------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Altifalante Silenciar|`NÃO`|1 = Sem som<br/>0 = Com som|
|Action/Altifalante Silenciar|`Se não houver Toggle`|Ref. a Info/Altifalante Silenciar|
|Action/Altifalante Repor som|`Se não houver Toggle`|Ref. a Info/Altifalante Silenciar|
|Action/Altifalante Alternar silêncio|`Se estiver sozinho`|Ref. a Info/Altifalante Silenciar|
|Info/Altifalante Volume|`SIM`|%|
|Action/Altifalante Volume|`SIM`|Ref. a Info/Altifalante Volume|

Multimédia (Eve e Matter)
-----------------------------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Volume|`SIM`|Igual a Info/Altifalante Volume|
|Action/Volume|`SIM`|Ref. a Info/Volume<br/>Igual a Action/Altifalante Volume|

Interruptor programável multivalor
--------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Interruptor Programável (Multi-Valor)|`NÃO`|Valores correspondentes<br/>(uma coluna por botão)<br/>Separar com ;|

Interruptores programáveis binários
--------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Interruptor programável "binário"<br/>(Clique duplo)|`NÃO`|Número do botão<br/>para agrupar|
|Info/Interruptor programável "binário"<br/>(Clique longo)|`NÃO`|Número do botão<br/>para agrupar|
|Info/Interruptor programável "binário"<br/>(Clique simples)|`NÃO`|Número do botão<br/>para agrupar|

Genérico/Ambiente/Meteorologia
-------------

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Presença Ocupação|`NÃO`|0 = Ninguém<br/>1 = Alguém|
|Info/Qualidade do ar (Índice AQI)|`NÃO`|índice AQI|
|Info/Qualidade do ar (índice personalizado)|`NÃO`|ppb ou µg/m3<br/>Os limiares (Excelente, Bom, Médio, Inferior, Fraco) são definidos por baixo dos comandos do equipamento. O comando pode ser numérico ou um texto que contenha um número (como o MQTTDiscovery por vezes cria)|
|Info/Qualidade do ar (PM2.5)|`NÃO`|µg/m3 (0 → 1000)<br/>Com Info/Qualidade do ar (Índice AQI) no equipamento: mostrado com o índice<br/>Sem índice: a qualidade do ar é calculada a partir do PM2.5 segundo o índice europeu (EAQI), com limiares fixos de 5, 15, 50 e 90 µg/m3 (de Excelente a Má)|
|Info/Alarme CO|`NÃO`|0 = CO normal<br/>1 = CO anormal<br/>(os comandos binários que tinham o tipo CO passaram a Alarme CO com a atualização do plugin)|
|Info/CO (ppm)|`NÃO`|Nível de CO em ppm (0 → 100 no HomeKit)<br/>Sem Info/Alarme CO no equipamento: alarme a partir de 50 ppm|
|Info/Luminosidade|`NÃO`|0 → 100000 lux|
|Info/Presença|`NÃO`|0 = Sem movimento<br/>1 = Movimento|
|Info/Humidade|`NÃO`|%|
|Info/CO2 (ppm)|`NÃO`|PPM|
|Info/Meteorologia Índice UV|`NÃO`|Genérico (apenas Eve)|
|Info/Ultravioleta|`NÃO`|Índice UV (apenas Eve)|
|Info/Meteorologia Chuva|`NÃO`|0 = Sem chuva<br/>1 = Chuva<br/>(apenas Eve)|
|Info/Meteorologia Neve|`NÃO`|0 = Sem neve<br/>1 = Neve<br/>(apenas Eve)|
|Info/Meteorologia Visibilidade|`NÃO`|Genérico (apenas Eve)|
|Info/Potência elétrica|`NÃO`|Watts (Eve e Matter), valor negativo aceite (injeção solar)<br/><br/>*a adicionar a um equipamento existente*<br/>*Não como único comando de um equipamento*|
|Info/Consumo elétrico|`NÃO`|kWh (Eve e Matter)<br/><br/>*a adicionar a um equipamento existente*<br/>*Não como único comando de um equipamento*|
|Info/Produção de eletricidade|`NÃO`|kWh (apenas Matter)<br/><br/>*a adicionar a um equipamento existente*<br/>*Não como único comando de um equipamento*|
|Info/Temperatura|`NÃO`|-270 → 100 °C (limites do HomeKit)|
|Info/Bateria|`NÃO`|%|
|Info/Carregamento da bateria|`NÃO`|0 = NÃO<br/>Diferente de 0 = SIM<br/>Não presente = Não recarregável|
|Info/Detecção de fumo|`NÃO`|0 = Sem fumo<br/>1 = Fumo detetado|
|Info/Inundação<br/>Info/Fuga de água|`NÃO`|0 = Nenhuma fuga detetada<br/>1 = Fuga detetada|
|Info/Porta<br/>Info/Janela<br/>(mesmo tratamento)|`NÃO`|**Se não invertido:**<br/>0 = Sem contacto (aberto)<br/>1 = Contacto (fechado)<br/>**Se invertido:**<br/>0 = Contacto (fechado)<br/>1 = Sem contacto (aberto)|
|Info/Sabotagem|`NÃO`|**Se não invertido:**<br/>1 = Sem sabotagem<br/>0 = Sabotagem<br/>**Se invertido:**<br/>0 = Sem sabotagem<br/>1 = Sabotagem<br/><br/>*a adicionar a um equipamento existente*<br/>*Não como único comando de um equipamento*|
|Info/Choque|`NÃO`|Genérico (apenas Eve)|
|Info/Pressão|`NÃO`|Genérico (apenas Eve)|
|Info/Som (dB)|`NÃO`|Genérico (apenas Eve)|
|Info/Chuva (mm/h)|`NÃO`|Genérico (apenas Eve)|
|Info/Chuva (acumulação)|`NÃO`|Genérico (apenas Eve)|
|Info/Vento (direção)|`NÃO`|Genérico (apenas Eve)|
|Info/Vento (velocidade)|`NÃO`|Genérico (apenas Eve)|
|Info/Genérico|`NÃO`|Valor < 64 caracteres<br/>com ou sem unidade indicada<br/>(apenas Eve)|
|Action/Genérico|`NÃO`|Tipo "Predefinido"<br/>apenas<br/><br/>Como um botão de pressão|

Estados dos equipamentos
----------
Estes tipos genéricos adicionam-se a um equipamento, não podem estar sozinhos num equipamento.

|Tipo genérico  | Obrigatório | Valores possíveis |
|---------------|:----------------:|----------------|
|Info/Status Ativo|`NÃO`|0 = inativo<br/>1 = ativo|
|Info/Conectividade online|`NÃO`|0 = offline<br/>1 = online|
|Info/Status Defeituoso|`NÃO`|0 = não<br/>1 = sim|

*No fim da documentação há exemplos de configurações*

Para validar, vá à configuração do plugin e reinicie o daemon Homebridge clicando em "(Re)Iniciar".

![demon-homebridge](../images/demon-homebridge.png)

Adicionar o Jeedom ao HomeKit
===========================

Existem várias aplicações compatíveis com HomeKit na App Store. Esta documentação usa a app "Casa" da Apple.

![app-domicile](../images/app-domicile.jpg)

A ponte pode ser incluída manualmente, introduzindo ou lendo o código PIN e selecionando a ponte, ou automaticamente lendo o código QR.

Adicionar a ponte com o código QR
-------------------------

Para adicionar a ponte ao HomeKit, basta ler o código QR do bloco **HomeKit** com a app "Câmara". Aparece uma notificação no topo do ecrã. Basta tocar nela e a ponte é incluída automaticamente no HomeKit.

![qr-code](../images/qr-code.png)
![qr-code1](../images/qr-code1.png)
![qr-code21](../images/qr-code21.png)

>Como explicado acima na documentação, o Homebridge não é oficialmente reconhecido pela Apple. Uma mensagem indica que o acessório não é certificado; é preciso confirmar tocando em "Adicionar mesmo assim".

A ponte está agora integrada no HomeKit.

Adicionar a ponte manualmente
-------------------

Para incluir o Jeedom no HomeKit, abra a app "Casa" e toque em "Adicionar acessório".

![home-1](../images/home-1.jpg)


>No exemplo, a casa chama-se "Test". O nome pode ser alterado nas definições da aplicação.

É preciso ler o código PIN e selecionar a ponte a incluir. A ponte Jeedom será integrada no HomeKit

![home-2](../images/home-2.jpg)
![home-3](../images/home-3.jpg)
![home-4](../images/home-4.png)


>O código PIN também pode ser introduzido manualmente tocando em "Não tem um código ou não consegue lê-lo?"

>As plataformas e acessórios adicionais têm de ser incluídos manualmente (não com o código QR)

>Não é possível incluir a ponte Jeedom em vários dispositivos iOS. Para usar o Homebridge em vários dispositivos iOS, basta partilhar a casa seguindo este procedimento:

![partage](../images/partage.png)

Organizar os acessórios no HomeKit
====================================

Os acessórios devem ser bem organizados no HomeKit. Será preciso criar divisões para os colocar.


>As divisões do Jeedom não são importadas para o Homebridge. Isto não se deve ao Jeedom, mas à forma como a Apple gere as divisões.

O primeiro acessório a "arrumar" é a ponte Jeedom. Selecione a divisão onde ficará. Se não existir, crie-a tocando em "Criar" e defina depois o nome da nova divisão. Também é possível atribuir-lhe um fundo de ecrã próprio. Para concluir a criação da divisão, toque em "Guardar".

![home-5](../images/home-5.jpg)
![home-05](../images/home-05.jpg)
![home-051](../images/home-051.jpg)

Agora só falta arrumar todos os acessórios nas várias divisões.

![home-052](../images/home-052.jpg)


>A função "Incluir nos favoritos" permite mostrar o acessório na página principal da aplicação

![home-053](../images/home-053.jpg)

**Os acessórios têm de ser "arrumados" um a um. Se forem muitos, esta parte levará tempo**.

A documentação completa da app "Casa" da Apple está disponível em: [https://support.apple.com/pt-pt/HT204893](https://support.apple.com/pt-pt/HT204893){:target="_blank" rel="noopener"}.

Adicionar o Jeedom ao Matter
===========================

O Matter é uma norma de casa conectada comum à Apple, Google, Amazon, Samsung e outros. Além da ponte HomeKit, o plugin cria uma **ponte Matter** que contém os seus equipamentos Jeedom: pode controlá-los a partir do Google Home, da Amazon Alexa, do Samsung SmartThings, do Home Assistant ou de qualquer outra aplicação compatível com Matter. Tudo passa pela sua rede local.

>O Homebridge não tem certificação Matter. Ao adicionar a ponte, as aplicações avisam que o acessório não é certificado: é normal.

HomeKit ou Matter?
-------------------

* **Na app Casa (iPhone, iPad, Mac), mantenha o HomeKit**: mostra mais tipos de equipamentos (alarme, garagens, portões, válvulas, câmaras…).
* **Para o Google Home, a Amazon Alexa, o Samsung SmartThings e os outros, use o Matter.**

As duas pontes funcionam ao mesmo tempo, com os mesmos equipamentos.

>Não adicione as duas pontes na app Casa: cada equipamento apareceria duas vezes.

O que é preciso
-------------

* **Dependências atualizadas**: Homebridge 2.5.1 ou mais recente. A versão é mostrada no banner de estado.
* **IPv6 na sua rede local**: ver *A rede*, logo a seguir.
* **Um hub Matter**, da mesma marca que a aplicação:

|Aplicação|Hub doméstico|
|---------------|----------------|
|Apple Home (Casa)|HomePod, HomePod mini ou Apple TV 4K<br/>Desde o iOS 18, a ponte pode ser adicionada sem hub, mas é preciso um para controlar fora de casa|
|Google Home|Dispositivo Google que serve de hub Matter: coluna ou ecrã Nest, Google TV Streamer…|
|Amazon Alexa|Echo compatível com Matter|
|Samsung SmartThings|Hub SmartThings compatível com Matter|

>O Thread não é necessário: só diz respeito a pequenos aparelhos sem fios, não à ponte do Jeedom.

A rede
---------

O Matter funciona apenas em **IPv6**, na sua rede local. Não é preciso uma ligação à Internet em IPv6: basta o endereço local que cada aparelho atribui a si próprio (começa por `fe80::`).

* O Jeedom, os hubs e o telefone têm de estar na **mesma rede**. As VLAN, as redes de convidados e o encaminhamento entre redes **não são suportados**.
* No seu router: IPv6 ativado na rede local, isolamento Wi-Fi desativado, multicast (mDNS) não filtrado.
* Se houver uma firewall no Jeedom, deixe passar o mDNS (porta UDP 5353) e o Matter (porta UDP 5540; se já estivesse ocupada, o registo *homebridge* indica a porta usada).
* **Jeedom num contentor Docker**: rede *host*, ou *macvlan* com IPv6 ativado. Em rede *bridge*, o Matter não pode funcionar.

O banner de estado da página de configuração verifica estes pontos e indica o que fazer:

|Mensagem do banner|O que fazer|
|---------------|----------------|
|IPv6 desativado ou sem endereço fe80::|Ative o IPv6 na interface de rede indicada. Se foi desativado na instalação do Jeedom (opção de alguns scripts para Proxmox), o banner dá o comando a copiar e executar|
|Docker em rede «bridge»|Passe o contentor para a rede *host* (ou *macvlan*, com IPv6 ativado)|
|Os seus hubs respondem em IPv4 mas não em IPv6|Os seus HomePod ou Apple TV estão lá, mas a sua rede bloqueia o IPv6 entre eles e o Jeedom: verifique o router (IPv6 local, isolamento Wi-Fi, multicast), a firewall do Jeedom e se tudo está na mesma rede|
|A hora do sistema não está sincronizada|Acerte a hora do Jeedom (NTP): com uma hora errada, o emparelhamento pode falhar|
|A ponte Matter não arrancou|Veja os erros do registo *homebridge_daemon* e reinicie o daemon|

Adicionar a ponte
---------------

Os códigos estão na configuração do plugin, secção *Emparelhamento*, bloco **Matter**. Leia o *código QR* ou escreva o *código de emparelhamento manual*: o resultado é o mesmo.

![matter-non-appaire](../images/hb2-matter-non-appaire.png)

>O código QR do HomeKit e o do Matter são diferentes: use o do bloco **Matter**.

>A ponte aceita o primeiro emparelhamento durante 48 horas após o arranque do daemon. Passado esse prazo, reinicie o daemon.

### Google Home

A Google só aceita uma ponte não certificada se estiver declarada num projeto em seu nome. Faz-se uma única vez, **com a mesma conta Google da app Google Home**:

1. Abra a [Google Home Developer Console](https://console.home.google.com/projects){:target="_blank" rel="noopener"} e crie um projeto.
2. Adicione-lhe uma integração *Matter* e escolha um tipo de dispositivo (*Bridge*, se for proposto).
3. Em *Vendor ID*, escolha *Test VID* e depois `0xFFF1`. Em *Product ID*, ponha `0x8001`.
4. Guarde. Não há nada a publicar.

Depois, na app Google Home: *Dispositivos* > *Adicionar* > *Dispositivo compatível com Matter*, e leia o código QR.

### Amazon Alexa

Na app Alexa: *Dispositivos* > *+* > *Adicionar dispositivo* > *Matter*, e leia o código QR.

### Samsung SmartThings

Na app SmartThings: *+* > *Adicionar dispositivo*, e leia o código QR.

### Apple Home (Casa)

A fazer apenas se não usar a ponte HomeKit na Casa (senão aparece tudo em duplicado):

1. *+* > *Adicionar acessório*, e leia o código QR do bloco **Matter**.
2. Confirme a adição do acessório não certificado.
3. Arrume os acessórios nas suas divisões.

>Na Casa, a ponte chama-se «Matter Accessory» e não tem o nome dado no plugin: a aplicação não retoma esse nome. Os acessórios, esses, mantêm o seu.

Adicionar uma segunda aplicação
--------------------------------

Uma mesma ponte Matter pode estar em várias aplicações ao mesmo tempo. Mas **o código QR e o código do plugin só servem para a primeira**. Para as seguintes, é uma aplicação já emparelhada que dá um novo código:

* **Casa**: nas definições da ponte, ative o modo de emparelhamento;
* **Alexa**: nas definições do dispositivo, *Outros assistentes e aplicações* > *Adicionar outro*;
* **Google Home, SmartThings**: nas definições do dispositivo, a opção de partilha Matter.

Introduza este código na nova aplicação sem esperar: só é válido durante alguns minutos.

>Na Casa, uma ponte já adicionada por outra app do iPhone encontra-se em *Adicionar acessório* > *Mais opções*.

Por baixo dos códigos, o bloco **Matter** mostra as aplicações que adicionaram a ponte, com o nome que deram:

![matter-appaire](../images/hb2-matter-appaire.png)

>*iOS (partilha)* é adicionado automaticamente pelo iPhone ou iPad durante o emparelhamento, para poder partilhar a ponte com outras aplicações. Conta para o número de controladores, mas não é mais um aparelho. *Controlador não certificado* corresponde a um software de domótica (Gladys, um plugin…).

Equipamentos enviados em Matter
-----------------------------

Não há mais nada a configurar: um equipamento *enviado para o Homebridge* vai para o HomeKit **e** para o Matter, com os mesmos tipos genéricos e as mesmas definições.

Cada aplicação mostra os tipos que conhece:

|No Jeedom|Apple Home (Casa)|Google Home|Amazon Alexa|Samsung SmartThings|
|---------------|:------:|:------:|:------:|:------:|
|Luzes|✔|✔|✔|✔|
|Tomadas, interruptores, cenários|✔|✔|✔|✔|
|Modos, botões de pressão, estores sem estado|✔|✔|✔|✔|
|Estores|✔|✔|✔ (4)|✔|
|Fechaduras|✔|Parcial (1)|✔|✔|
|Termóstatos|✔|✔|✔|✔|
|Ventoinhas|✔|✔|✔|Parcial|
|Temperatura, humidade, luminosidade, meteorologia|✔|✔|✔|✔|
|Porta, janela, movimento, presença|✔|✔|✔|✔|
|Fumo, CO|✔|✔|✔|✔|
|Fuga de água, inundação|✔|✖|✔|✔|
|Qualidade do ar, CO2, PM2.5|✔|✔|✔ (4)|✔|
|Interruptores programáveis, campainhas|✔|✖|✔|✔|
|Garagens, portões, janelas motorizadas|✖|Parcial (2)|✖|✔|
|Colunas|✖|✔|✖|✔|
|Torneiras, rega, válvulas|✖|✖|✖|✔|
|Potência, consumo, produção|Parcial (3)|Não verificado|✖|Não verificado|

(1) O Google Home não permite destrancar uma fechadura Matter sem código PIN.<br/>
(2) Apenas na aplicação Android.<br/>
(3) A partir do iOS 27, e a potência apenas nas tomadas. Na secção Energia, os equipamentos de uma ponte contam apenas no total.<br/>
(4) A Amazon não indica nem a inclinação dos estores nem o CO2.

>Situação em dezembro de 2026, segundo a documentação das aplicações ([Google](https://developers.home.google.com/matter/supported-devices){:target="_blank" rel="noopener"}, [Amazon](https://developer.amazon.com/docs/alexaplus/smarthome/supported-matter-device-categories.html){:target="_blank" rel="noopener"}) e as opiniões da comunidade. Estas listas evoluem com as atualizações das aplicações: um equipamento ausente hoje pode aparecer mais tarde, sem mudar nada no Jeedom.

**O que não é enviado em Matter**: o alarme, as sirenes, a imagem das câmaras, a pressão, o ruído, os UV, o vento, a chuva, os choques, a sabotagem e os tipos genéricos «Info/Genérico». Continuam disponíveis no HomeKit.

Detalhe por tipo de equipamento
----------------------------

* **Luzes**: ligar/desligar simples sem *Action/Controlo deslizante de luz*, regulável com ele. A cor e a temperatura de cor são acrescentadas se o equipamento tiver a info **e** a ação. Uma luz de cor sem ação de temperatura de cor propõe na mesma os brancos: são enviados em forma de cor.
* **Cenários**: uma tomada por cenário, como os interruptores do HomeKit.
* **Estores**: posição, sentido do movimento e inclinação das lâminas (só uma no Matter: a horizontal, se o equipamento tiver as duas). O botão de paragem usa *Action/Botão Parar Estore*; sem este comando, não faz nada.
* **Estores sem estado**: uma tomada por botão (Subir, Descer, Stop) que se desliga sozinha.
* **Fechaduras**: trancar e destrancar. Sem *Action/Botão Trancar Fechadura*, o trancamento é recusado pela aplicação e nada é enviado.
* **Ventoinhas**: desligado, baixo (33 %), médio (66 %), alto (100 %), e a velocidade em % com *Action/Ventilador Velocidade Rotação*.
* **Garagens, portões, janelas motorizadas**: abrir e fechar. A paragem é recusada (o Jeedom não tem um tipo genérico para isso), e uma janela não pode ser enviada para uma percentagem. Com um botão de alternância, o impulso não é enviado se já estiver no estado pedido.
* **Torneiras, rega, válvulas**: abrir e fechar. A duração pedida pela aplicação é enviada para *Action/Válvula genérica Tempo*, se existir.
* **Termóstatos**: a temperatura desejada e os modos aquecer e desligado, mais arrefecer se estiver configurado na personalização dos modos do plugin. Não há modo Auto, porque o Matter exige duas temperaturas para ele: o modo Auto ou manual do Jeedom aparece como aquecer (ou arrefecer, se o termóstato estiver a arrefecer). Aquecer inicia o modo aquecer configurado ou, na sua falta, o modo Auto. Um modo sem comando é recusado.
* **Termóstatos HC**: as duas temperaturas desejadas e os modos escolhidos na personalização dos modos do plugin. Um modo sem comando é recusado, e Auto não é proposto se estiver oculto. O Matter impõe uma temperatura de arrefecimento pelo menos igual à do aquecimento.
* **CO**: o alarme, e o nível em ppm se o equipamento o tiver. Um detetor de fumo e de CO dá dois acessórios.
* **Qualidade do ar**: a qualidade, com os mesmos limiares que no HomeKit, mais o nível de CO2 (ppm) ou de PM2.5 (µg/m³) se o equipamento o tiver.
* **Interruptores programáveis e campainhas**: um único acessório por equipamento, com um botão por número. Nas automatizações só são propostas as pressões configuradas (simples, dupla, longa). Uma campainha é um botão de pressão simples.
* **Botões de pressão e Ação/Genérico**: uma tomada que se desliga sozinha.
* **Modos**: uma tomada por modo, ligada quando é o modo atual. Desligá-la volta ao modo anterior.
* **Colunas**: volume, e cortar ou repor o som.
* **Potência, consumo e produção**: acrescentados ao acessório quando o equipamento só tem uma coisa a comandar (tomada, luz, estore…). Caso contrário (contador, trifásico…), têm o seu próprio acessório. *Info/Produção de eletricidade* só existe no Matter. Um consumo sem potência não é acompanhado no Matter.
* **Bateria**: o nível e a carga são acrescentados a cada acessório do equipamento.
* **Meteorologia**: temperatura e humidade.

>Após um comando, a aplicação mostra de imediato o estado pedido. Se o equipamento não tiver respondido, o seu estado real volta alguns segundos depois (20 segundos para uma fechadura).

Nome, divisão e alterações
---------------------------

* **Nome**: o do equipamento, ou o seu pseudónimo. O Matter limita-o a 32 caracteres, e uma letra acentuada conta a dobrar: um nome demasiado longo é cortado.
* **Divisão**: as divisões do Jeedom não são transmitidas, é preciso arrumar os acessórios em cada aplicação. Para se orientar, a divisão e o nome no Jeedom são indicados no *fabricante* do acessório.
* **Identificar**: se a aplicação propuser identificar um acessório, o seu nome é escrito no registo *homebridge_daemon* e aparece na página de configuração do plugin se estiver aberta.
* **Reinício do daemon**: os acessórios retomam o estado atual do Jeedom.
* **Equipamento removido, desativado ou desmarcado**: desaparece também do Matter no reinício seguinte.
* **Potência, consumo ou bateria adicionados a um equipamento já em Matter**: não aparecem sozinhos, e o registo indica-o. Desmarque o equipamento, reinicie o daemon, volte a marcá-lo e reinicie de novo. Será preciso voltar a pô-lo na sua divisão.
* **Número de acessórios**: o limite de 149 da ponte HomeKit mantém-se, porque as duas pontes partilham os mesmos equipamentos.

Remover ou recriar a ponte Matter
---------------------------------

Para deixar de usar uma aplicação, basta eliminar a ponte nela. Se já não estiver em nenhuma aplicação, reinicie o daemon: o código QR do plugin pode voltar a ser usado. Com a Casa, pode ficar um vestígio: elimine-o também nas Definições do iPhone > Geral > Acessórios Matter (ou *Matter* > *Acessórios*, consoante a versão do iOS).

Para recomeçar do zero, use o botão *Reparar o Matter* da secção *Resolução de problemas*: é criada uma nova ponte, com um novo código QR. A ponte HomeKit não é afetada. Remova primeiro a ponte antiga de **todas** as aplicações.

Instalar plugins para o Homebridge
=====================================

>Atenção: reservado a utilizadores avançados que compreendam inglês.

Por vezes os tipos genéricos não chegam para integrar o seu equipamento, porque este não tem um comportamento **genérico** mas sim muito **específico**, ou porque não existe um plugin no Jeedom para o integrar. Nesses casos, pode recorrer a um "*plugin para o Homebridge*".

>**Atenção ao vocabulário**: como já percebeu, é fácil baralhar-se com a palavra plugin... de que plugin estamos a falar? Para o Jeedom? Para o Homebridge? Por isso foram escolhidas estas designações:

* ***Plugin para o Homebridge***: módulo que se adiciona ao Homebridge para se ligar ao seu equipamento.
* ***Plugin Homebridge***: o plugin do Jeedom que se chama Homebridge, instalado no Jeedom a partir do Market.
* ***Plugin Jeedom xxx***: um plugin xxx instalado no Jeedom a partir do Market (ou de outra fonte)

De facto, o software Homebridge foi concebido de forma modular e pode adicionar-lhe módulos (plugins) que se ligam diretamente aos seus equipamentos (um exemplo é o *plugin para o Homebridge* chamado homebridge-camera-ffmpeg, já incluído nas dependências, que permite importar as câmaras do *plugin Jeedom Camera*). Outro exemplo são os plugins
e homebridge-alexa (também pré-instalados), que são um pouco diferentes dos outros; pode consultar o [Tutorial do homebridge-gsh na Comunidade (em francês)](https://community.jeedom.com/t/tuto-homebridge-et-google-smart-home/13855){:target="_blank" rel="noopener"} e o [Tutorial do homebridge-alexa na Comunidade (em francês)](https://community.jeedom.com/t/homebridge-et-homebridge-alexa-question-sur-les-noms/66104/15){:target="_blank" rel="noopener"}.

![schema partiel](../images/partialSchema.png)

>Alguns *plugins para o Homebridge* também oferecem Matter: está indicado na sua documentação. Os seus equipamentos podem então ter o seu próprio código QR Matter.

Primeiro método (através da configuração do plugin)
----------------

>Este método pode ser usado tanto em casa (localmente) como à distância, porque utiliza a interface habitual do Jeedom.

Para adicionar um *plugin para o Homebridge*, primeiro é preciso encontrar o que lhe convém... Para isso, pesquise nesta lista: [http://www.homebridge.io](http://www.homebridge.io){:target="_blank" rel="noopener"} e depois em "Find a plugin" (há centenas!!). Talvez encontre vários: compare-os e veja os que foram atualizados recentemente, os que continuam ativos e os que têm as funções que deseja.
![findAPlugin.png](../images/findAPlugin.png)

Depois de encontrar o que lhe convém, vá à configuração do *plugin Homebridge* e clique no botão "*Plug-ins para o Homebridge*". ![bouton-plugins](../images/hb2-bouton-plugins.png)

Escreva o nome do plugin (com ou sem o homebridge- inicial, ou @autor/homebridge-xxx para um plugin publicado com o nome do seu autor), clique em "Pesquisar", verifique na ficha se se declara compatível com a sua instalação e clique em "Instalar".

![fenetre-plugins](../images/hb2-fenetre-plugins.png)

Primeira etapa concluída ;-) A página GitHub do *plugin para o Homebridge* que encontrou indica provavelmente um comando do tipo npm install ... **não o execute!** Esta primeira etapa já o fez por si :-) (alguns indicam também como instalar o Homebridge; como deve calcular, isso também já está feito...)

![noNPM](../images/noNPM.png)

Segunda etapa: é preciso indicar a configuração do *plugin para o Homebridge*... No seu GitHub, a maioria dos plugins indica uma estrutura JSON de configuração. Se o plugin oferecer um formulário no Config-UI-X (botão *Configurar* em *Plug-ins para o Homebridge*), é o mais simples, a partir da sua rede local. Caso contrário, é preciso copiá-la para um novo bloco do separador **Plataformas** ou **Acessórios** (botão *Plataformas e acessórios* da configuração do plugin Homebridge e depois *Adicionar uma plataforma* ou *Adicionar um acessório*).

![bouton-plateformes](../images/hb2-bouton-plateformes.png)

![fenetre-plateformes](../images/hb2-fenetre-plateformes.png)

É possível que o *plugin para o Homebridge* não seja uma plataforma mas um acessório

![thisIsAccessory](../images/thisIsAccessory.png)![thisIsPlatform](../images/thisIsPlatform.png)

Nesse caso, é preciso adicioná-lo nos **Acessórios adicionais**

>Atenção: é preciso copiar apenas o objeto platform (um objeto começa por { e termina em }), não todo o array platforms (com s!!). (O mesmo para accessories e accessory)

![onlyPlatform](../images/onlyPlatform.png)![onlyAccessory](../images/onlyAccessory.png)

>Cada plataforma (ou acessório) tem o seu próprio bloco: para adicionar outra, clique em *Adicionar uma plataforma*, já não é preciso pôr nenhum separador.

>Atenção: o formato JSON é bastante difícil de escrever; copie bem as " e as , no fim das linhas, etc.!!! Cada bloco é verificado durante a escrita e indica o erro.

![bloc-erreur](../images/hb2-bloc-erreur.png)

Depois de copiada, é preciso adaptá-la ao seu sistema... alterar logins/palavras-passe, chaves, IP, etc. (não posso ajudar nesta parte... cada *plugin para o Homebridge* tem a sua própria especificidade... é preciso ler bem as instruções no GitHub do plugin em causa...).

Quando estiver feito, pode guardar e reiniciar o daemon... e rezar ;-) Não, na verdade é preciso ver o registo homebridge_daemon, que indicará se há erros (normalmente as linhas começam com o nome do plugin entre parênteses retos...).

![logEx](../images/logEx.png)

Se houver erros, geralmente é um problema de palavra-passe, de chave ou de IP... verifique os seus dados e o GitHub para ver como os obter. Se mesmo assim não resolver, pode publicar uma mensagem na Comunidade com a etiqueta **#plugin-homebridge** para eu ver se tudo me parece coerente... se estiver, é muito provável que o encaminhe para o GitHub do *plugin para o Homebridge* em causa, para lhes fazer perguntas (em inglês...). **(Compreenderá que não posso dar suporte a centenas de plugins desenvolvidos por muitas pessoas em todo o mundo...)**

Se tudo correr bem, já configurou o seu *plugin para o Homebridge*! Divirta-se ;-)

Segundo método (através da interface Config-UI-X)
--------------------------------------------------------

>Este método só pode ser usado a partir de casa (localmente), porque esta interface utiliza uma porta diferente da do Jeedom (33221) e, por predefinição, não será acessível (através do DNS Jeedom, por exemplo) sem redirecionamento de porta (desaconselhado!) ou reverse proxy (já é melhor :))

Recentemente, a interface **Config-UI-X** foi adicionada ao *plugin Homebridge*; é acessível através do seguinte botão:

![bouton-configuix](../images/hb2-bouton-configuix.png)

O plugin também pode ser instalado no separador "Plugins" desta interface; pesquise na barra superior:

![cuixPlugins](../images/cuix-plugins.png)

E clique em "instalar".

![pluginEx](../images/pluginEx.png)

Depois de instalado o *plugin para o Homebridge*, ou não prevê Definições (nesse caso, clique em "Abrir o editor de config" e consulte no primeiro método as regras de escrita no ficheiro de configuração JSON (exceto o \|, claro))

![manualPlugin](../images/manualPlugin.png)

ou prevê um botão "Definições" para o ajudar a configurá-lo (infelizmente em inglês, ainda não traduzível):

![pluginExOK](../images/pluginExOK.png)

Quando terminar a configuração, clique em Guardar no fundo desta janela.

![enregistrer](../images/enregistrer.png)

Agora basta reiniciar o daemon para que a nova configuração seja aplicada; pode fazê-lo no Jeedom ou na interface, com o botão de ligar no canto superior direito

![imagem](https://user-images.githubusercontent.com/28622481/211325734-f348d49f-da65-4e16-a79d-2898fa191ba0.png)



Resolução de problemas
=================

Suporte
-------
**Por favor, use o fórum, crie *um* tópico por pedido e leia os outros tópicos se forem parecidos com o seu (os criados após o lançamento deste plugin, é lógico :-))**

Ponto importante para tomadas/relés múltiplos
------------------------------------------

>As referências ao estado nas ações são essenciais se tiver um equipamento com vários estados semelhantes (tomada múltipla, relé múltiplo)!! Caso contrário, não é possível ligar o estado às suas ações.

Para um "virtual":

![RefEtat](../images/reference-etat.png)

Para um acessório físico (Dimmer 2 da Fibaro, por exemplo):

![Dimmer](../images/ref2.png)

Perguntas frequentes
----

**-> A ponte Homebridge não aparece na app Casa!**

>Verifique se o estado do daemon Homebridge está OK.

![demon-homebridge.png](../images/demon-homebridge.png)

>Para incluir o seu Jeedom no HomeKit com uma app compatível (por exemplo, Casa ou Eve), verifique se o seu dispositivo iOS está ligado à mesma rede que o Jeedom. (Não pode haver **qualquer encaminhamento** entre o Jeedom e o seu dispositivo iOS)

![page-configuration](../images/hb2-matter-page-configuration.png)

**-> O daemon Homebridge não quer arrancar!**

>Verifique se tem a última versão das dependências. Em caso de dúvida, pode reinstalá-las clicando em "Relançar". Se a reinstalação das dependências não funcionar ou indicar um erro no registo das dependências, expanda a secção *Resolução de problemas* no fundo da página de configuração do plugin e clique em *Reparar e reinstalar*.

![dependances-homebridge](../images/dependances-homebridge.png)

**-> O meu equipamento não aparece no Homebridge!**

>Verifique se a caixa "Enviar para Homebridge" está marcada na configuração da divisão no plugin Homebridge.

**-> A caixa "Enviar para Homebridge" está marcada, mas o meu equipamento continua a não aparecer!**

>Verifique na configuração do equipamento se está ativado e numa divisão.

<br/>

>Verifique se os tipos genéricos estão bem configurados. Cada equipamento enviado para o Homebridge deve ter pelo menos um tipo genérico "Estado".

![ypegelumi](../images/ypegelumi.png)

>Veja o equipamento na janela da sua divisão. Se estiver a vermelho, um erro impediu a sua criação no arranque do daemon: está indicado no seu cartão. Se já estava na Casa, fica lá «Sem resposta», com a sua divisão e as suas automatizações, até à correção. Os outros equipamentos não são afetados.

**-> O meu Homebridge não executa os comandos!**

>É preciso ter o plugin atualizado. Verifique o tipo genérico do comando.

**-> Recebo o estado de um equipamento, mas não consigo controlá-lo!**

>Verifique se os tipos genéricos estão bem configurados. Tem de haver coerência entre os tipos. Se tiver o tipo "Info/Estado da Luz", verifique se as ações são do tipo "Action/Luz do Botão On", etc. Ver também a referência ao estado (o ponto importante acima)

**-> A mensagem "Sem resposta" aparece na app Casa ou Eve em vários equipamentos**

![sans-reponse](../images/sans-reponse.png)

1. Reinicie o seu iPhone, iPad ou Mac (o que indica "Sem resposta"). Se não ficar resolvido, passe ao ponto seguinte.
2. Se tiver hubs HomeKit (iPad (se for a antiga arquitetura HomeKit)/Apple TV/HomePod), reinicie-os todos!
3. Se não tiver nenhum hub HomeKit (iPad (se for a antiga arquitetura HomeKit)/Apple TV/HomePod), verifique se está ligado à mesma rede que o Jeedom. (O protocolo HomeKit não suporta encaminhamento)
4. Se não ficar resolvido, reinicie o seu router.
5. Se não ficar resolvido, verifique se o daemon está ativo. Se não estiver, reinicie-o. Verifique se não há nenhum erro no registo.
6. Se não ficar resolvido, faça uma reparação: botão *Reparar* da secção *Resolução de problemas* (a expandir) no fundo da configuração do plugin (é preciso remover a ponte da Casa).
7. Se não ficar resolvido, tem um problema de rede: garanta que o multicast/multicast DNS/mDNS está ativado em todo o percurso entre o Jeedom, o seu iPhone/iPad/... e o seu hub HomeKit (iPad (se for a antiga arquitetura HomeKit)/Apple TV/HomePod). Não é suportado qualquer encaminhamento entre estes três aparelhos. Teste também o parâmetro IGMP Snooping: se estiver ativado, desative-o e vice-versa (mas mantenha a coerência entre os seus aparelhos).

**-> A adição da ponte Matter falha ou a ponte não é encontrada**

1. Veja o banner de estado do plugin: verifica o IPv6, o Docker, a hora do sistema e o arranque da ponte.
2. Verifique se o telefone, o hub e o Jeedom estão na mesma rede (sem VLAN, sem rede de convidados, sem VPN ativa no telefone).
3. Verifique se está a ler o código QR do bloco **Matter**, e não o do HomeKit.
4. A ponte já está noutra aplicação? O código do plugin só serve para a primeira: ver *Adicionar uma segunda aplicação*.
5. O daemon está a funcionar há mais de dois dias sem que a ponte tenha sido adicionada? Reinicie-o: a ponte só aceita um primeiro emparelhamento durante 48 horas após o seu arranque.
6. Com o Google Home, verifique o projeto na Google Home Developer Console: mesma conta Google, *Vendor ID* `0xFFF1` e *Product ID* `0x8001`.
7. Em último recurso, *Reparar o Matter* na secção *Resolução de problemas*, e adicione a ponte com o novo código QR.

**-> Um equipamento está no HomeKit mas não na minha aplicação Matter**

>Talvez a aplicação não conheça este tipo de equipamento: ver a tabela do capítulo *Equipamentos enviados em Matter*. Se o tipo for suportado, verifique no registo homebridge_daemon se não há nenhum erro na criação do acessório.

**-> Os meus equipamentos aparecem duas vezes na Casa**

>As pontes HomeKit e Matter foram ambas adicionadas à Casa. Remova uma das duas (mantenha de preferência o HomeKit).

**-> Um comando falha ou o estado volta atrás**

>Veja o registo homebridge_daemon: se o comando não existir no Jeedom, indica « rien n'est envoyé » (nada é enviado) e o tipo genérico em falta.

>Os registos contêm muita informação; o próximo capítulo explica como os analisar.

Interpretação dos registos do Homebridge
-----------------------------------

<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 1 (111)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ Accessoire visible, pas coché pour Homebridge
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ KO : Accessoire Ignoré
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>O Acessório 1 está visível, mas a caixa "Enviar para Homebridge" não está marcada. Por isso, o acessório não será adicionado ao Homebridge.

<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 2 (222)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ Nouvel accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ OK : Ajout de l'accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>
ou
<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 2 (222)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ OK :  Mise à jour de l'accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>O Acessório 2 está visível e a caixa "Enviar para Homebridge" está marcada. Por isso, o acessório será adicionado ao Homebridge.

<pre><code>----
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 3 (333)
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Info/Prise Etat"
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] │ Accessoire sans Type Générique
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] │ KO : Accessoire Ignoré
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>O Acessório 3 está visível e a caixa "Enviar para Homebridge" está marcada. Mas não há nenhum tipo genérico "Estado" (ou não está visível). Por isso, o acessório não será integrado no Homebridge. Para corrigir, adicione o tipo genérico "Info/Estado da tomada" ao acessório (ou marque a caixa "visível").

<pre><code>----

[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 4 (444)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Info/Lumière Etat" ou "Info/Lumière Couleur"
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Action/Prise Bouton On" ou reférence à l'état non définie sur la commande On
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] │ Nouvel accessoire (Accessoire 4)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] │ OK : Ajout de l'accessoire (Accessoire 4)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>Há uma incoerência entre os tipos genéricos. Os tipos "ação" não correspondem ao tipo "info". Para corrigir, altere os tipos genéricos do acessório mantendo a coerência entre os tipos ação e info.

<pre><code>----
HAP Warning: Characteristic E863F129-079E-48FF-8F27-9C2605A29F52 not in required or optional characteristics for service 00000080-0000-1000-8000-0026BB765291. Adding anyway.
----</code></pre>

>Este aviso pode ser ignorado.

<pre><code>----
sh: 1: homebridge: not found
----</code></pre>

>As dependências do Homebridge não estão instaladas ou faltam ficheiros. Clique em "Relançar"

![dependances-homebridge](../images/dependances-homebridge.png)

<pre><code>----
[12/25/2026, 4:10:00 AM] [Jeedom] [INFO] [Commande de Matter] Nom:Volet salon(d1383075-0a3a-4bd7-bc78-4d8510e04a62):40%
[12/25/2026, 4:10:01 AM] [Jeedom] [INFO] [Commande envoyée à Matter] Cause de modif: "Etat" (1796) Envoi position:40% dans Volet salon
----</code></pre>

>A primeira linha é um pedido vindo de uma aplicação Matter. A segunda é um estado do Jeedom enviado para o Matter, com o comando Jeedom que o provocou e o seu ID.

<pre><code>----
[12/25/2026, 4:10:00 AM] [Jeedom] [INFO] [Matter] Lampe bureau : état remis à jour (onOff, levelControl)
----</code></pre>

>O estado da lâmpada tinha mudado enquanto o daemon estava parado: foi corrigido no arranque.


Exemplos de configuração
=========================

Luz
-------

Tipo de acessório: Dimmer 2 da Fibaro (Z-Wave)

![lumiere](../images/lumiere.png)

Tipo de acessório: Contacto duplo da Nodon (EnOcean)

![lumiere-2](../images/lumiere-2.png)

Se os dois contactos forem utilizados, copie os tipos genéricos de On-1 para On-2, de Off-1 para Off-2 e de Etat-1 para Etat-2.

**Exemplo de luz simples com 3 comandos: info de estado binário (0 ou 1)/botão ligar/botão desligar:**

|Tipo genérico|A que comando aplicar|
|--------------|-----------------------------|
|Info/Estado da Luz|Ao comando info que indica o estado binário da luz<br/>0 = Desligado<br/> 1 = Ligado|  
|Action/Luz do Botão On|Ao comando que liga a luz|
|Action/Luz do Botão Off|Ao comando que desliga a luz|

<br/>
**Exemplo de luz regulável (estado e luminosidade separados):**

|Tipo genérico|A que comando aplicar|
|--------------|-----------------------------|
|Info/Estado da Luz|Ao comando info que indica o estado binário da luz<br/>0 = Desligado<br/> 1 = Ligado<br/>**Este tipo genérico DEVE ser utilizado, caso contrário o seu equipamento não será considerado uma luz!**|
|Info/Intensidade da luz|Ao comando info que indica o valor da luminosidade|
|Action/Controlo deslizante de luz|Ao comando de ação que varia a luminosidade|
|Action/Luz do Botão On|Ao comando que liga a luz|
|Action/Luz do Botão Off|Ao comando que desliga a luz|

<br/>
**Exemplo de luz regulável, com um único comando que dá o estado e a luminosidade:**

|Tipo genérico|A que comando aplicar|
|--------------|-----------------------------|
|Info/Estado da Luz|Ao comando info que indica o valor da luminosidade, que também indica se está ligada:<br/>0 = Desligado<br/> diferente de 0 = Ligado<br/>**Este tipo genérico DEVE ser utilizado, caso contrário o seu equipamento não será considerado uma luz!**|
|Action/Controlo deslizante de luz|Ao comando de ação que varia a luminosidade|
|Action/Luz do Botão On|Ao comando que liga a luz|
|Action/Luz do Botão Off|Ao comando que desliga a luz|

Temperatura e higrometria
---------------------------

Tipo de acessório: Sonda Oregon (RFXCOM) e Xiaomi Aqara

![temperature](../images/temperature.png)

Detetor de abertura
----------------------

Tipo de acessório: Detetor Fibaro (Z-Wave)

### Janela #

![fenetre](../images/fenetre.png)

Se for usado um sensor de temperatura, ponha "Info/Temperatura" no comando Temperatura.

### Porta #

![porte](../images/porte.png)

Se for usado um sensor de temperatura, ponha "Info/Temperatura" no comando Temperatura.

Detetor de fugas
------------------

Tipo de acessório: Detetor Fibaro (Z-Wave)

![fuite](../images/fuite.png)

Detetor de fumo
--------------------

Tipo de acessório: Detetor Fibaro (Z-Wave)

![fumee](../images/fumee.png)

Estores
----------------- 

Tipo de acessório: Fibaro FGR-222 (Z-Wave)

![volet](../images/volet.png)

Porta de garagem
-----------------

Tipo de acessório: Aeotec - Controlador de porta de garagem (GEN5) (Z-Wave)

![garage](../images/garage.png)

Interruptor programável
-----------------------

### Interruptor programável multivalor #

Tipo de acessório: NODON Interruptor de parede Z-Wave Plus

![bouton](../images/bouton.png)

A tabela acima indica os valores devolvidos pelo interruptor para cada tipo de pressão. É preciso copiar estes valores para os parâmetros do plugin.

![tg-inter](../images/tg-inter.png)

Eis o resultado na app Casa:

![inter01](../images/inter01.png)
![inter02](../images/inter02.png)

Tipo de acessório: Botão simples Click Xiaomi Aqara

![bouton-xiaomi](../images/bouton-xiaomi.png)

### Interruptor programável binário #

Este tipo genérico tem 3 opções (clique simples, clique longo e clique duplo). O acessório tem de ter um comando info por tipo genérico. Este comando tem de ser binário.

Tipo de acessório: NODON Interruptor de parede EnOcean

O interruptor EnOcean da NODON tem 4 informações (bt1, bt2, bt3 e bt4). Cada uma é do tipo binário:

![enocean](../images/enocean.png)

Eis os parâmetros deste acessório:

![tg-bouton02](../images/tg-bouton02.png)

O Homebridge criará 1 acessório com 4 botões:

![bt01](../images/bt01.png)

Tipo de acessório: EDISIO interruptor de 4 botões:

Este acessório tem 2 ações por botão, mas com 2 ID binários diferentes (1 ID por ação).

![edisio](../images/edisio.png)

Eis os parâmetros deste acessório:

![edisio02](../images/edisio02.png)

O Homebridge criará 1 acessório com 4 botões e 2 ações por botão:

![edisio03](../images/edisio03.png)

Botão de pressão
------------------------------------------------

Este tipo genérico é usado por acessórios que não precisam de retorno de estado. O botão de pressão é o exemplo perfeito.
Neste exemplo, uma simples pressão no botão lança um script (com o plugin Script).

O botão de pressão será criado com o plugin Virtual.

![BP](../images/bp.png)

Eis os parâmetros deste acessório:

![TGBP](../images/tgbp.png)

Na app Casa, o botão de pressão é representado como um interruptor. Ao tocar nele, o script é lançado e o interruptor volta a OFF (0) sozinho.

>Os comandos de câmara (aproximar, afastar, cima, baixo, esquerda, direita, predefinições) e os Ação/Genérico (do tipo "Predefinido") são criados automaticamente como botões de pressão.

Virtual
--------

Tipo de acessório: Interruptor biestável com o plugin Virtual

![virtuel](../images/virtuel.png)

![virtuel-tg](../images/virtuel-tg.png)

Câmara
------

O Homebridge suporta câmaras.

![camera2.](../images/camera2.png)

Ao tocar na captura da câmara desejada, esta aparece em ecrã inteiro e em direto!

![camera3](../images/camera3.png)

Consoante a configuração do hardware, a qualidade da transmissão pode variar. Por exemplo, num NUC gen7 core i7, é quase em direto! A latência é muito baixa.

### Notificação com foto #
As câmaras podem mostrar uma notificação quando um sensor de presença deteta um movimento.

![notif](../images/notif.jpg)

**Antes do iOS 13**: a câmara e o sensor tinham de estar configurados na mesma divisão e as notificações do sensor tinham de estar ativadas.

**Desde o iOS 13**: o sensor de movimento tem de fazer parte do mesmo equipamento. Para contornar este problema, é preciso:
1. Adicionar *"motion":true,* no **JSON da sua câmara** como no exemplo (isto cria um detetor de movimento e um interruptor "virtuais" na câmara. Ao acionar o interruptor, o detetor integrado na câmara é ativado).
2. Criar uma **automatização** na Casa que ligue o interruptor da câmara quando o seu detetor de movimento Jeedom for ativado.
3. **Ativar as notificações** na câmara (roda dentada > Notificações).
4. Acione o seu detetor de movimento Jeedom: recebe uma notificação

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

> Mais informações (em inglês) aqui: [Wiki Homebridge-Camera-FFMPEG](https://sunoo.github.io/homebridge-camera-ffmpeg/automation/switch.html)

### Exemplos de configuração #

As câmaras descritas abaixo foram testadas, portanto funcionam no Homebridge.

As câmaras são integradas através do botão vermelho "Plataforma Homebridge adicional".

![plateforme-hb](../images/plateforme-hb.png)

Depois basta adicionar as câmaras configuradas a partir do menu "Casa" da app "Casa": toque no botão "+" e em "Adicionar acessório". Leia o código PIN Homebridge do plugin e selecione a câmara a adicionar (atenção: não leia o código QR, senão aparece a mensagem "Acessório já adicionado" e não será possível adicioná-la).

>Desde homebridge-camera-ffmpeg > 2.0.0, as câmaras são adicionadas automaticamente, já não é preciso adicioná-las manualmente!!!

### Foscam C1 #

>Esta câmara dá problemas por causa de um tamanho de pixel não conforme, por isso é quase impossível pô-la a funcionar corretamente: é desaconselhada!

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

Substitua xxx.xxx.xxx.xxx pelo endereço IP da câmara, login pelo login da câmara e password pela palavra-passe da câmara.

### Foscam C1 V2 #

>Esta câmara dá problemas por causa de um tamanho de pixel não conforme, por isso é quase impossível pô-la a funcionar corretamente: é desaconselhada!

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"O nome dela",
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

Substitua xxx.xxx.xxx.xxx pelo endereço IP da câmara, login pelo login da câmara e password pela palavra-passe da câmara.

### Foscam FI9821P #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"o nome dela",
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

Substitua xxx.xxx.xxx.xxx pelo endereço IP da câmara, login pelo login da câmara e password pela palavra-passe da câmara.

### Foscam FI9803 V3 #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"O nome dela",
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

Substitua xxx.xxx.xxx.xxx pelo endereço IP da câmara, login pelo login da câmara e password pela palavra-passe da câmara.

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

Substitua xxx.xxx.xxx.xxx pelo endereço IP da câmara, login pelo login da câmara e password pela palavra-passe da câmara.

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

Substitua xxx.xxx.xxx.xxx pelo endereço IP da câmara, login pelo login da câmara e password pela palavra-passe da câmara. Obrigado ao gui59169 pela integração desta câmara.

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

Substitua xxx.xxx.xxx.xxx pelo endereço IP da câmara, login pelo login da câmara e password pela palavra-passe da câmara. Obrigado ao mguyard pela integração desta câmara.

No Surveillance Station, clique com o botão direito na câmara e escolha "Share streaming Path"

### Netatmo Welcome #

Esta câmara passará a ser oficialmente compatível com HomeKit durante 2018.
No entanto, é possível integrá-la no Homebridge.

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


Substitua xxx.xxx.xxx.xxx pelo endereço IP da câmara e Local_Access_Key -> ver no plugin Camera o URL de captura /Local_Access_Key/live/snapshot_720.jpg.

![camera](../images/camera.png)

### Configurar várias câmaras (ou plataformas) #

Para configurar várias plataformas, basta pôr cada configuração no seu próprio bloco (*Adicionar uma plataforma*).
Para configurar várias câmaras, é preciso colocá-las no array "**cameras**" separadas por uma vírgula (ou, para simplificar, numa nova platform: "Camera-ffmpeg"; serão fundidas automaticamente).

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

E, noutro bloco:

<pre><code>{
    "platform": "Alexa",
    "name": "Alexa",
    "username": "....",
    "password": "...."
}</code></pre>

**Isto também é válido para qualquer outra plataforma, como o termóstato NEST, Alexa ou Google Smart Home, por exemplo.**

### Migração das câmaras para homebridge-camera-ffmpeg > 2.0.0 #

Desde a última versão do plugin homebridge-camera-ffmpeg, as câmaras aparecem automaticamente na Casa sem ser preciso adicioná-las manualmente. No entanto, se já as tinha adicionado manualmente, terá duplicados. Eis o procedimento para detetar a câmara antiga e eliminá-la da Casa:

![ProcedureMigrationCameras](../images/migrationCameras.png)

(este procedimento também aparece na configuração do Homebridge se o daemon estiver iniciado e ainda não tiver clicado em "J'ai fait ces modifications, merci!")


Estação meteorológica NETATMO
---------------------

Tipos de acessório: Módulo interior, módulo exterior e módulo interior adicional.

### Módulo interior #

![netatmo-1](../images/netatmo-1.png)

### Módulo exterior #

![netatmo-2](../images/netatmo-2.png)

### Módulo interior adicional #

![netatmo-3](../images/netatmo-3.png)

Representação gráfica na Casa:

![netatmo-4](../images/netatmo-4.png)

Representação gráfica no Eve com as curvas:

![netatmo-5](../images/netatmo-5.png)

Tipo genérico Info/Genérico
---------------------

O tipo genérico "Info/Genérico" permite mostrar no Homebridge qualquer valor "info" de qualquer tipo. **Neste capítulo são descritos alguns exemplos.**

**A informação a enviar para o Homebridge não pode ultrapassar 64 caracteres.**

>**Só a app Elgato Eve é compatível com este tipo genérico. Os equipamentos que usam este tipo genérico não aparecem na app Casa da Apple.**

>**As interações com a Siri e as automatizações não são possíveis com este tipo genérico**

>**Não é possível mudar o nome do acessório**


![custom-2](../images/custom-2.png)


### Utilização com o plugin Vigilance Météo #

![custom-7](../images/custom-7.png)

![custom-6](../images/custom-6.png)

Plugins específicos
===================

Plugin "Thermostat"
---------------------

>Para configurar o plugin "Thermostat", consulte a sua documentação neste endereço: (https://doc.jeedom.com/pt_PT/plugins/wellness/thermostat/).

### Configuração #

É preciso configurar os modos "Aquecer", "Arrefecer", "Desligado" e "Auto": atribua um modo do plugin "Thermostat" a cada modo do HomeKit.

Para "Desligado", é proposto automaticamente o comando cujo nome significa desligar (Off, Arrêt, Éteint, Stop…); pode escolher outro. Sem comando para "Desligado", "Desligado" na Casa não faz nada (é escrito um aviso no registo).

>Estas definições também valem para o Matter: só são aceites os modos configurados. No Matter, o modo Auto só existe para os termóstatos HC.

A linha "Auto" propõe três escolhas:
* **Reenviar a temperatura desejada** (predefinição): "Auto" na Casa volta a enviar a temperatura definida atual, o que repõe o plugin Thermostat no modo "Aucun" (nenhum) (ver **E** abaixo).
* **Ocultar**: "Auto" deixa de ser proposto na Casa (útil para um ar condicionado sem modo automático).
* **Um comando de modo**: "Auto" na Casa executa esse comando (por exemplo, o modo Auto de um ar condicionado). Um comando chamado Auto, Automatique… é proposto automaticamente.

![thermostat](../images/thermostat.png)


### Apresentação #

![thermostat1](../images/thermostat1.png)

* **A**: Temperatura desejada: temperatura enviada ao plugin Thermostat (passa a modo Auto na Casa e no Eve / modo "Aucun" no widget Thermostat)
* **B**: Temperatura ambiente: temperatura de referência para o plugin Thermostat.
* **C**: Comando de alteração da temperatura A: aumentar ou diminuir a temperatura com o cursor. Isto altera também o modo de aquecimento E, que passa a AUCUN no dashboard do Jeedom.
* **D**: Estado do termóstato devolvido pelo plugin Thermostat: Parado (ou Desativado ou Desligado) (círculo verde na Casa) / Aquecimento (círculo laranja na Casa) / Climatização (círculo azul na Casa).

* **E**: Modo Auto (na Casa ou no Eve): por predefinição, corresponde ao modo "Aucun" no Jeedom, em que o plugin Thermostat decide o que fazer em função da temperatura que lhe é enviada. Este modo permite definir uma temperatura desejada com o cursor C. Também pode executar um comando ou ser ocultado (linha "Auto" da configuração do termóstato no plugin Homebridge)

* **F**: Modo Clima / Arrefecer: modo personalizado associado manualmente na configuração do termóstato no plugin Homebridge. Permite lançar o modo associado no plugin Thermostat. (Volta ao modo AUTO se for indicada uma temperatura desejada)

* **G**: Modo Aquecimento / Aquecer: modo personalizado associado manualmente na configuração do termóstato no plugin Homebridge. Permite lançar o modo associado no plugin Thermostat. (Volta ao modo AUTO se for indicada uma temperatura desejada)

* **H**: Desligado / Off: permite desligar o termóstato (comando escolhido na linha "Desligado" da configuração do termóstato no plugin Homebridge).
* **I**: Bloqueio/Proteção para crianças (apenas no Eve): permite bloquear o termóstato. (alterado)

### Utilização #

Ao tocar em "AQUECER", ativa-se o modo associado do termóstato. O mesmo para "ARREFECER".

Plugin "Alarme"
---------------

>A funcionalidade de alarme no Homebridge só é compatível (por enquanto) com o plugin Jeedom "Alarme". Para configurar o plugin "Alarme", consulte a sua documentação, disponível neste endereço: https://jeedom.github.io/plugin-alarm/fr_FR/.

**Este modo funciona com a app Casa da Apple e com a da Elgato Eve.**

### Configuração #

No HomeKit, a função de alarme tem 4 modos: "Desativado", "Noite", "Fora de casa" e "Casa".

![alarme](../images/alarme.png)
![alarmeeve](../images/alarmeeve.png)

O modo "Desativado" inibe todos os modos de alarme do plugin "Alarme". São lançadas as ações do separador "Désactivation OK" (em função do modo de que se sai).

![inhibe](../images/inhibe.png)

Os outros 3 modos são definidos na configuração do plugin Homebridge.


![configalarme](../images/configalarme.png)


>O "Modo Jeedom" corresponde aos modos do plugin "Alarme".

![modealarme](../images/modealarme.png)

Basta atribuir o "Modo Jeedom" ao modo Homebridge escolhido.

### Utilização #

Basta tocar no ícone "Alarme" na app Casa.

![iconealarme](../images/iconealarme.png)

E selecionar o modo.

![selmodealarme](../images/selmodealarme.png)

O alarme está ativado.

No dashboard:

![alarmeactive](../images/alarmeactive.png)

Na app Casa:

![alarmeactive2](../images/alarmeactive2.png)

Para o desativar, basta selecionar "Desativado". São executadas as ações definidas na parte "Désactivation OK" do plugin "Alarme".

![desactivationok](../images/desactivationok.png)

Em caso de disparo do alarme, aparece uma notificação no telefone.

![alarmedeclanchee](../images/alarmedeclanchee.png)
![reinitialiseralarme](../images/reinitialiseralarme.png)

Para o desarmar, toque no ícone "Alarme" e selecione "Desativado".


São executadas as ações definidas na parte "Réinitialisation" do plugin "Alarme".

![reinitialisation](../images/reinitialisation.png)


Plugin "Météo" (meteorologia)
---------------

O plugin de meteorologia é compatível com as apps Casa e Eve. No entanto, a Casa (e o Matter) só mostra a temperatura e a humidade. No Eve estão disponíveis todas as informações.

![config-meteo](../images/config-meteo.png)

Para ativar o plugin de meteorologia, basta marcar a caixa "Enviar para Homebridge". A configuração faz-se sozinha.

![meteo-eve](../images/meteo-eve.png)
![meteo-home](../images/meteo-home.png)

Plugin "Mode"
---------------------

O plugin Mode é configurado automaticamente pelo plugin.
![mode](../images/mode.png)

Na app Casa, os modos são representados por interruptores (tomadas no Matter).

![modehk](../images/modehk.png)

Para ativar um modo, basta pôr em ON o interruptor do modo desejado. O interruptor do modo anterior passa automaticamente a OFF. Ao pôr um modo ativo em OFF, o modo anterior volta a ON.

Os modos funcionam com a Siri. No exemplo acima, os nomes dos modos são os seguintes:

* **1**: Je suis présent (Estou em casa).
* **2**: Je suis absent (Estou fora).
* **3**: Nuit (Noite).

O plugin acrescenta automaticamente a palavra "mode" antes. Os interruptores ficam assim:
* **1**: Mode je suis présent.
* **2**: Mode je suis absent.
* **3**: Mode nuit.

Se o nome original do modo já contiver a palavra "mode" (ou "modo", em espanhol e português), esta não é acrescentada.

Para ativar o modo "je suis absent", é preciso pedir à Siri (aqui em francês): "Dis Siri, Active le mode je suis absent".

![modesiri](../images/modesiri.png)

>Alguns modos não funcionam com a Siri, por exemplo um modo Noite ou um modo Dia. Se pedir à Siri para ativar o modo noite, ela ativa o Night Shift. Pode contornar isto pedindo explicitamente: "E aí Siri, liga o interruptor Modo Noite", ou associando o interruptor à cena "Boa noite".


Registo de alterações
=========
[Ver aqui](changelog)
