---
layout: default
lang: pt_PT
title: Plugin Homebridge - Changelog
description: Changelog do plugin Homebridge
---

Registo de alterações
=========

25-02-2022
----------

* Correção do apt-get update para os sistemas antigos. Lembrete: a V3 já não é atualizada! passe no mínimo para o jeedom v4 para aproveitar as novidades!

10-02-2022
----------

* Congelamento da versão do plugin para o Jeedom V3 na estável de 17-12-2021. A V3 já não terá atualizações do plugin. Fim do suporte para a V3. Se recebeu esta atualização, ainda está em V3: atualize para V4 no mínimo o mais depressa possível!

17-12-2021
----------

* Se um estore não tiver estado e apenas os botões Subir e/ou Descer e/ou Stop, são criados interruptores para esses botões.
* Correção de imagens na 4.2 + copiar e colar no debugInfo
* Compatibilidade GenType com a 4.2
* O tipo genérico "Fuga de água" passa a ser como o tipo genérico "Inundação" (é um duplicado, mas enfim...)
* Adicionado o modo 0 se não for encontrado nenhum modo para o alarme (a Casa comporta-se melhor em caso de uso não normal dos tipos genéricos de alarme)
* Não devolver nenhum valor para o alarme se ALARM_ENABLE_STATE = 1 (a Casa comporta-se melhor em caso de uso não normal dos tipos genéricos de alarme)
* O estado do estore pode agora ser binário (e o estado de fecho também), e nesse caso o invertBinary também é suportado.

08-12-2021
----------
* Homebridge 1.3.8
* Homebridge-gsh 2.2.0
* adicionado --allow-releaseinfo-change ao apt update para evitar erros se o debian mudar de release

16-09-2021
----------
* Homebridge-gsh 2.1.0

18-08-2021
----------
* Compatibilidade com Debian 11 (uso de node em vez de nodejs)

17-08-2021
----------
* Homebridge 1.3.4 (usando 'bonjour-hap' em vez de 'ciao' enquanto o 'ciao' não estiver afinado)
* Suporte de um novo tipo genérico específico do homebridge "Info/Persiana Estado Feixamento (homebridge)" que gere os estores com percentagem de fecho (100% = fechado / 0% = aberto) em vez de abertura
* Código QR mostrado mais depressa (colocação em cache)
* Simplificação do código se jeedom >3.2.1 (o que será sempre o caso, uma vez que o plugin requer 3.3.24)
* Gestão de várias interfaces de rede: se for o caso (além de tun), a configuração do plugin permite selecionar a interface na qual publicar o mDNS do homebridge (atenção aos ciclos!!! só deve ser usado se o sistema fizer a ponte entre duas redes!!!)
* Correção de um pequeno erro de apresentação dos termóstatos na configuração dos modos
* Melhor apresentação em caso de erro do código PIN no plugin
* Aumento do prazo de 3 para 7 segundos na verificação do github

16-03-2021
----------
* Correção para accessories vazio

20-02-2021
----------
* Correção da validação JSON em caso de plataformas e acessórios vazios
* Desativação da correção ortográfica nas textarea das plataformas e acessórios
* Mudança do modo de instalação do plugin homebridge-jeedom para ser compatível com o npm 7
* Bloquear o homebridge na 1.1.7 enquanto a 1.3.x não for testada em beta

08-02-2021
-----------
* Correção para voltar a Sem tipo genérico se o tipo genérico for um tipo (homebridge) no safari.
* Validador JSON nas plataformas e acessórios adicionais (obrigatório para guardar).
* Mensagem no config.json para evitar que os utilizadores o alterem diretamente e que seja substituído.
* Ocultar o "heartbeat" na configuração do plugin, porque não faz sentido por não haver eqLogic.
* Correção: um termóstato com apenas uma temperatura desejada (info+ação) mantém-se ativado

20-01-2021
-------------
* Atualização homebridge 1.1.7
* Novos tipos genéricos para gerir a inclinação dos estores, horizontal ou vertical. (um estado e uma ação)
	* Persiana Estado Inclinação Horizontal (Homebridge)
	* Persiana Slider Inclinação Horizontal (Homebridge)
	* Persiana Estado Inclinação Vertical (Homebridge)
	* Persiana Slider Inclinação Vertical (Homebridge)
* "scheduledBackupDisable" no config-ui-x: o jeedom trata da cópia de segurança, não é preciso.
* Melhor correção para os problemas de prefix do NodeJS.
* Correção de um problema com a ordem dos comandos nos Estores e Janelas automáticos.
* Adicionado o HomePod mini à lista dos hubs HomeKit reconhecidos.
* Correção de uma mensagem de erro se o google não responder na criação do código QR.
* O Homebridge já não recebe os eventos do jeedom dos comandos de equipamentos não enviados para o homebridge.
* Melhor indicação da utilidade do equipamento câmara na sua divisão. O JSON já não é mostrado aí (usar a importação).
* Melhoria do DebugInfo para a cache.
* Correção se o consumo total (elétrico) estiver em Wh -> converter para kWh e se a potência estiver em kW -> converter para W
* Correção da cor das luzes: deverá ser muito mais precisa (e já não vermelha quando era branca)
* Gestão da autenticação do Config-UI-X: depois de ativada na configuração do homebridge, pode alterá-la em Config-UI-X > três pontos no canto superior direito > Gestão de utilizadores. É possível que o seu cookie continue válido; termine a sessão do Config-UI-X (menu de três pontos) para verificar.
* Adicionado (?) na configuração, além do tooltip, para dar mais informações sobre algumas funções.
* Melhor paragem do daemon, mais respeitosa, para dar tempo ao homebridge de escrever a sua cache se o sistema for demasiado lento.

18-01-2021
----------
* Mensagem de erro no registo "homebridge" quando adiciona uma plataforma adicional com um JSON inválido.
* A plataforma é adicionada apesar do erro de JSON inválido -> falha do daemon, mas pelo menos terá uma mensagem de erro.
* Verificação de que o NodeJS está instalado para dependances_info.

07-01-2021
----------
* Nova imagem no market
* Ícone sem o nome do plugin (nova norma)

23-12-2020
----------
* Correção da descrição (multilingue) e das capturas no market

23&24-11-2020
-------------
* Correção do npm prefix apenas se o npm existir na máquina

16&17-11-2020
----------
* Atualização da documentação em vários pontos
* Correções ortográficas.
* Atualização da instalação do nodejs 12.19.0 em arm6l (Mini+, raspberry 1, 2 ou 0). não suportado, mas best effort.
* Correção de problemas de prefix na sua instalação (devidos a outro plugin ou a uma manipulação manual)
* Registo de comando vazio como erro (falha ao clicar em Testar no comando de outro plugin) no registo "homebridge"
* Bloqueio da instalação em i386 32 bits buster.

06&07-11-2020
-------------
* Fusão automática de várias plataformas camera-ffmpeg numa única plataforma com várias câmaras.
* Adicionada a possibilidade de não integrar automaticamente um equipamento no homebridge por predefinição (ver configuração do plugin).
* Importação através de um botão das câmaras do plugin camera (**se tiverem um "URL do fluxo"**; verifique depois a importação nas plataformas adicionais! **Não altere depois o serialNumber, senão na próxima importação terá um duplicado**).
* Importação através de um botão das câmaras do plugin Hikvision.
* Importação através de um botão das câmaras do plugin Synology Surveillance Station.
* A instalação das dependências corrige automaticamente certos erros do Linux no gestor de pacotes.
* Separação dos registos de depuração nativos do homebridge e dos seus plugins num botão na configuração do plugin. Assim o registo é mais simples e legível para os utilizadores, mesmo em modo debug, e o suporte é mais simples com registos mais concisos.
* Instalação do homebridge-config-ui-x através das dependências + botão para lhe aceder. (instalar/desinstalar/atualizar plugins + reiniciar o homebridge + ver se os acessórios funcionam (prático para quem usa homebridge-alexa ou homebridge-gsh e não tem um iDevice)!)

>**_ATENÇÃO_: qualquer alteração à configuração feita nesta interface não será (ainda) tida em conta, por enquanto é apenas para teste!**

* Removida a possibilidade de migrar do **homebridge do plugin mobile** para o **homebridge independente** (a separação ocorreu há 3 anos)
* Fim oficial do suporte para Debian 8 Jessie.
* Atualização do Homebridge para 1.1.6 e do HAP-NodeJS para 0.7.9 (as versões seguintes dão problemas a algumas pessoas...)
* Atualização do homebridge-alexa para a última versão
* Atualização do homebridge-camera-ffmpeg para a última versão (ffmpeg integrado que suporta áudio com codec nativo)
* Instalação do homebridge-config-ui-x na última versão
* Instalação do homebridge-gsh na última versão

>**_ATENÇÃO_: desde a versão 2.0.0 do homebridge-camera-ffmpeg, as câmaras fazem parte da ponte Jeedom!!! Após o reinício do daemon nesta atualização, terá as câmaras em duplicado na Casa: terá de eliminar a antiga e manter a que está ligada à ponte Jeedom. Para ver a diferença, toque na roda dentada da câmara: por baixo de "Incluir nos favoritos" verá "Ponte >"**

![Exemple](https://raw.githubusercontent.com/NebzHB/jeedom_docs/master/plugins/homebridge/images/exemple.jpg){:width="300px"}
**Exemplo de câmara a MANTER na migração!**

* Para o ajudar a fazer esta alteração, aparece uma pequena ajuda na configuração do plugin na primeira vez SE o daemon estiver iniciado e SE tiver câmaras e SE ainda não a tiver validado.

![ProcedureMigrationCameras](../images/migrationCameras.png){:height="300px"}

>**_ATENÇÃO_: se tiver problemas de fluxo após a migração, mude o nome da câmara nas plataformas adicionais e reinicie o daemon**



30-07-2020
----------
* Preparação do jeedom para o upgrade (isto não quer dizer que chegue a 1 de agosto ;) ainda há coisas a depurar)

11&12-05-2020
-------------
* Preparação do suporte do FFMPEG integrado se homebridge-camera-ffmpeg >= 0.1.17 (se não indicado em videoProcessor na plataforma adicional)
* Adicionado audio:true, se for o caso, na proposta de configuração da câmara na divisão.
* Alteração das prioridades da configuração personalizada para alarme e termóstato (pré-configuração nos plugins de alarme).
* Os modos voltam a ser mostrados para verisure, para permitir aos utilizadores reconfigurar a pré-configuração.
* **_ATENÇÃO_: após 30-06-2020, o plugin deixa de ser compatível com Debian Jessie (8). Já é um pouco o caso atualmente, mas para quem não atualiza há muito tempo era possível que o plugin funcionasse...**

> https://community.jeedom.com/t/homebridge-et-tous-mes-plugins-utilisant-nodejs-fin-de-support-de-debian-8-jessie-le-30-juin/26999

* **_ATENÇÃO_: os sistemas x86 de 32 bits já não são suportados há algum tempo no NodeJS12, pelo que a instalação das dependências se torna impossível nesse caso, com uma mensagem clara.**

27&28-04-2020
-------------
* Contornado um problema do repo jeedom

19-04-2020
-------------
* Correção das estimativas de framerate e tamanho das câmaras na proposta de JSON mostrada
* Correção se não houver URL de captura de imagem mas apenas um fluxo rtsp das câmaras na proposta de JSON mostrada
* Correção da deteção de RPi para propor OMX como codec das câmaras na proposta de JSON mostrada
* Predefinição dos modos de alarme e termóstato para os plugins de terceiros (Verisure, por exemplo)
* Correção da instalação das dependências em sistemas antigos e smart

30-03-2020
-------------

* Correção do branch no DebugInfo
* Correção das cores laranja nos select para Janelas motorizadas + CO
* Mudança do tipo de letra dos registos para monospaced
* Novo sistema de registo das dependências, mais claro: vê-se logo se há um problema ou não


13-02-2020
-------------

* Uso do método de filtragem (através da cache homebridge::event) dos eventos do core (event::changes) para deixar de receber os eventos de comandos sem tipo genérico (menos carga de processamento e registos mais simples, sobretudo para quem tem blea e unifi ou qualquer plugin que faça muitas atualizações)
* Mostrado o branch nas dependências
* Linha de informação do sistema no início da instalação das dependências
* correção do "copiar tudo" no debugInfo

28-01-2020
-------------

* Registos mais claros no daemon
* Arquitetura no DebugInfo
* Mostradas informações de depuração no início da instalação das dependências
* Verificação de que o npm existe antes de instalar/desinstalar um plugin para o homebridge

17-01-2020
-------------

* Correção de um erro se $eqLogicToSave estiver vazio
* Mostrados todos os tipos genéricos (mesmo Alarme, Câmara, Modo, Meteorologia, etc.)
* Mostrada a configuração dos modos de alarme mesmo sem plugin de alarme (é preciso recarregar depois de definir Action/Modo do alarme e guardar)
* Reclassificação do tipo genérico "Qualidade do ar (Índice AQI) (Homebridge)" em Ambiente
* Os tipos genéricos específicos do Homebridge voltam a estar a laranja (funcionava na V3) na V4

09-01-2020
-------------

* Correção do erro 500 na instalação de um plugin para o homebridge
* Arranque do daemon em Insecure se houver configuração para google-smarthome (como a alexa)

02-01-2020
-------------

* Melhor cálculo da resolução da câmara (menos 0) para o JSON da câmara e "UNKNOWN PLEASE SEE CAM DOCUMENTATION" se não for possível encontrar a informação.
* Instalação do nodejs v12 também em i686 32 bits. (revertido a 03-01-2020)
* Correção de um erro do core se object_id = -1.
* Adicionada a etiqueta V4 no info.json para aparecer no market.
* Instalação melhorada (remoção do package-lock.json e reposição das permissões www-data:www-data na pasta node_modules).
* Desativação do avahi no arranque do sistema apenas no smart (por causa do erro em que arranca em 1970) e já não nos outros sistemas.
* Plataformas adicionais: se um campo de uma plataforma contiver | no seu valor, não funciona (por causa do separador de plataformas); contorna-se deixando a possibilidade de pôr [pipe] no campo. Nesse caso, funciona! (para o homebridge-nest).
* Correção para as luzes que usam Info/Lumière Etat (binaire) e Info/Lumière Etat e o caso particular em que Info/Lumière Etat (binaire) está depois de Info/Lumière Etat na ordem dos comandos
* Correção para os botões de pressão (o interruptor volta automaticamente a desligado depois de ser ligado)
* Adicionados os tipos genéricos Info/Válvula genérica Tempo e Info/Válvula genérica Tempo Restante para as válvulas no Eve


30-12-2019
-------------

* Nenhuma alteração, versão para igualar uma mudança de linha com a beta


10-12-2019
-------------

* solução alternativa para uma alteração do plugin mode

15-10-2019
-------------

* atualizações de compatibilidade V4 (design)

09-09-2019
-------------

* versão mínima do jeedom: 3.3.24 (para compatibilidade com V4)

06-09-2019
-------------

* correção para i386 (i686) 32 bits (instala a versão 8)

v1.4.9 (28&29-08-2019) (e os dias seguintes...)
-------------

* mudança do limite para 149 dispositivos
* deteção do hub HomeKit + alerta se não houver nenhum (para indicar que o acesso à distância é impossível)
* compatibilidade com buster e nodejs12 (+ no smart)


v1.4.8 (22&23-03-2019) + (29&30-03-2019)
-------------

* BugFix: retirar um tipo genérico (homebridge)
* BugFix: --allow-unauthenticated para o pacote não assinado em repo.jeedom no smart

v1.4.7 (28&29-01-2019)
-------------

* Adicionado o tipo genérico CO (monóxido de carbono)
* Melhor remoção do homebridge-alexa global para não haver conflito com o existente
* Atualização do Homebridge para 0.4.46


v1.4.6 (09&10-01-2019)
-------------

* Mudança da documentação para uma documentação centralizada
* Correções na documentação

v1.4.5 (23&24-11-2018)
-------------

* Removido o tipo Humidade para o novo elemento do plugin Thermostat (inútil porque é uma ligação para outro elemento)
* Correção de um erro no tipo genérico Info/Carregamento da bateria
* Adicionado um detetor de CO2 no acessório de qualidade do ar para CO2, que dispara a >=1400ppm
* Deteção de Raspberry e das condições para usar h264_omx se houver uma câmara
* Correção de um erro no tipo genérico Info/Genérico do tipo Outro: agora aparece no Eve (para UPSAPC)
* Correção Nuki: o trinco já não é obrigatoriamente um interruptor + correção do estado
* Correção dos limiares de CO2 para corresponder à Netatmo
* Gestão do tipo genérico info/Ruído (dB) + avaliação do ruído (com base nos limiares da Netatmo)
* Correção de um erro de instalação das dependências em arquiteturas antigas (arm6l)
* Atualização do Homebridge para 0.4.45

v1.4.4 (18&19-10-2018)
-------------

* Novos tipos:
	* Sirene (configurada como um alarme sem modo)
	* Janela motorizada
* Ocultados os modos de termóstato ou alarme não configurados.
* Melhor integração do Jeelink para alarme e termóstato.
* Configuração automática da fechadura Nuki

v1.4.3 (05&06-09-2018)
-------------

* Novos tipos de válvulas:
	* Torneira
	* Rega
	* Válvula genérica (aparece como uma torneira na Casa, mas diferente no Eve)
* Novo tipo Ventilador (On/Off ou com um regulador de velocidade em percentagem)
* Melhor apresentação dos Info/Genérico
* Adicionado www-data ao grupo video (acesso à aceleração por hardware)
* Possibilidade de forçar o videoProcessor das câmaras (ffmpeg ou avconv)
* Pequena interface para gerir os módulos npm homebridge-* instalados no sistema (exceto Alexa e camera-ffmpeg, que já estão instalados)
* Atualização da documentação + traduções em inglês (no dia seguinte) + traduções em espanhol (gracias a Bull!)
* Possibilidade de mudar o nome de um acessório diretamente no Jeedom (pseudónimo)
* Alterações cosméticas nas divisões do plugin; a caixa "Enviar para Homebridge" está antes do nome do equipamento.

v1.4.2 (02&03-07-2018)
-------------

* Instalação das dependências mais rápida.

* Atualização da versão do Homebridge, menos compilação, já não há caracteres especiais no início dos registos

* Correção do reconhecimento do docker com os últimos Core (Docker -> docker)

* preparação para a configuração automática de câmaras com base no plugin camera, configuração mostrada.

* preparação para a gestão das listas para os termóstatos

* homebridge-alexa pré-instalado, só falta adicionar a configuração nas plataformas adicionais.

* integração do plugin Mode: criação de um interruptor por modo (são mutuamente exclusivos). Permite: "E aí Siri, ativa o modo férias". Se se desativar um interruptor ativo, é executada a ação jeedom "Mode Précédent" (modo anterior).

v1.4.1 (24&25-04-2018)
-------------

* Plugins de meteorologia, Darksky e METAR parcialmente compatíveis (temperatura e humidade na Casa) (mais informações no Elgato Eve! (pressão, velocidade e direção do vento, índice UV, etc.))

* Compatibilidade Smart em Stretch

* Tipo genérico CO2 com gráfico de qualidade do ar no Eve

* Correção de um erro se o Jeedom devolver "" num comando info do tipo numérico.

* Atualização para compatibilidade com o Jeedom Core 3.2.x

> Atenção: a atualização deve ser feita DEPOIS da atualização para o Jeedom Core 3.2.x para que os dados existentes sejam migrados para o novo sistema de tipos genéricos do Core.

v1.4.0 (22&23-03-2018)
-------------

* Documentação no novo formato + atualização por @BPhoque

* Melhor código de geração do código QR (em php).

* Mudança de vários textos na configuração do plugin.

* Novo tipo específico homebridge: "Ocupação", ligeiramente diferente de "movimento" na Casa e no Eve; é mais claro para mostrar, por exemplo, uma presença (em vez de um movimento).

* Novo tipo específico homebridge: "Online", que permite pôr o componente em "Sem resposta" na Casa se tiver o valor 0.

* Novo tipo específico homebridge: "Botão de pressão", que é na verdade um interruptor que se desliga sozinho. Permite associar qualquer comando de ação do tipo "outro".

* Suporte do tipo genérico Ação/Genérico apenas para os comandos de ação do tipo "Predefinido". (Como um botão de pressão).

* Suporte dos comandos de câmara como botão de pressão (Cima, Baixo, Esquerda, Direita, Aproximar, Afastar, Preset) e da gravação como interruptor.

* Melhor gestão do tipo Coluna (se não houver Mute).

* Gestão automática da fechadura TheKeys.

* Separação dos tipos "Tomada" e "Interruptor".

* As tomadas no Jeedom são agora verdadeiras tomadas no Homebridge.

* Os cenários do Jeedom são adicionados como interruptores no Homebridge (se selecionados na configuração).

* Componente "Pressão" alterado para aparecer melhor no Eve.

* Os interruptores programáveis fazem a sua estreia no HomeKit.

    * Interruptor programável (multivalor) (Homebridge):
        * Trata-se de um interruptor com um comando do tipo info que conterá vários valores em função do tipo de clique efetuado. ("click", "double_click", "long_click"

    * Interruptor programável binário (Clique simples) (Homebridge):
        * Trata-se de um interruptor em que o comando do tipo info é binário e corresponde a um clique simples no botão.
    * Interruptor programável binário (Clique duplo) (Homebridge):
        * Trata-se de um interruptor em que o comando do tipo info é binário e corresponde a um clique duplo no botão.
    * Interruptor programável binário (Clique longo) (Homebridge):
        * Trata-se de um interruptor em que o comando do tipo info é binário e corresponde a um clique longo no botão.
 
* Compatibilidade (Alpha) com Docker: (continua sem suporte), mas foram feitas algumas alterações para facilitar o uso do plugin no Docker oficial do Jeedom em modo de rede "Host".

* Gráficos na app Eve (suporte Alpha). Funciona para os seguintes tipos:

    * Temperatura (cada ponto de dados é uma média dos 10 min anteriores)
    * Humidade (cada ponto de dados é uma média dos 10 min anteriores)
    * Pressão (cada ponto de dados é uma média dos 10 min anteriores)
    * Porta ou Janela
    * Movimento
    * Potência elétrica (cada ponto de dados é uma média dos 10 min anteriores)

> É um suporte Alpha, só porque é divertido :) Os gráficos foram desenvolvidos por engenharia inversa dos componentes Elgato Eve e pode haver incoerências. Os dados dos gráficos são os recolhidos enquanto o daemon Homebridge está a funcionar, pelo que podem faltar algumas informações. Os gráficos são apenas informativos. À parte os três primeiros tipos, que podem estar no mesmo equipamento, os outros não podem ser combinados (é preciso seguir os produtos Elgato).

> Para que os gráficos apareçam são precisos dados e, se não vir nada na primeira vez, feche completamente a app Eve e volte a abri-la para que atualize os componentes.

v1.3.5 (12-12-2017)
------------------
* Já não é preciso selecionar o utilizador
* Já não é preciso que as ações refiram o estado a que estão ligadas, exceto em tomadas ou relés múltiplos (são divididos)
* Código QR para configurar a ponte (atenção: para as câmaras e plataformas adicionais é ainda preciso ler o PIN)
* Configuração mais bonita
* Mostrar um erro se o endereço interno estiver em https
* Atualização do Homebridge para 0.4.32 e do HAP-Nodejs para 0.4.36

v1.3.4 (29-11-2017)
-------------------
* Reescrita do modo de funcionamento dos termóstatos, mais lógico :)
* Acessório adicional para instalar os plugins Homebridge que só publicam um acessório
* Atualização da documentação.
* Correções de erros

v1.3.3 (13-11-2017)
-------------------
* Alteração da documentação
* Gestão das ações Abrir e Fechar para as portas de garagem.
* O DebugInfo mostra agora o registo de criação dos acessórios (se ainda não tiver sido truncado)

v1.3.2 (09, 10 e 12-11-2017)
---------------------
* Ficheiro fundido para a documentação
* Corrigido outro erro na inversão
* Corrigido o erro da Siri "Abre todos os estores da sala"
* Melhor reparação e reinstalação
* Documentação corrigida

v1.3.1 (31-10-2017)
---------------
* Erro invertBinary na presença sem inversão
* Atualização da documentação
* Compatibilidade com a fechadura Nuki

v1.3 (30-10-2017)
------------------
* Plugin separado do plugin App Mobile.
* Recuperação da configuração do plugin App Mobile se estiver instalado.
* Melhor reparação e instalação mais completa para evitar problemas diversos.
* Documentação completamente reescrita e adaptada por @bphoque, quase 60 páginas A4!!!
* Tipo "Info/Genérico" suportado para as infos Jeedom do tipo Numérico, Binário e Outro, apenas na app Eve (ainda não disponível na "Casa").

>Não alterar este tipo no Jeedom enquanto o Homebridge estiver a funcionar

* Os tipos genéricos "Info/Choque", "Info/Vento (direção)", "Info/Vento (velocidade)", "Info/Chuva (mm/h)", "Info/Chuva (acumulação)", "Info/Pressão" e "Info/Som (dB)" são tratados como "Info/Genérico" e mostrados no Eve.
* Luzes: funcionamento corrigido para certos plugins (ver anúncio no fórum)
> Se tinha uma ponte Philips Hue v1, tem agora acesso ao HomeKit.
* Alarme: os modos podem ser associados aos modos impostos pelo HomeKit: Ausente, Noite, Presente, Desativado. Funciona em consulta E em ação.
* Termóstato: (funciona melhor no Eve): a temperatura desejada funciona e os modos podem ser associados aos modos impostos pelo HomeKit: Aquecer, Arrefecer. Como a regulação é feita no Jeedom, o modo auto não serve para nada no HomeKit. O estado está num campo genérico (visível no Eve) (esta forma permite associar os modos e ter uma funcionalidade adicional em vez de mostrar simplesmente que o aquecimento aquece). O bloqueio também aparece no Eve.
* Novo design do plugin, simplificação: já não é preciso escolher os plugins a enviar para o Homebridge, a escolha é agora por equipamento.
* Janela "DebugInfo" (com nível de registo "info" ou "debug") para dar elementos importantes da sua configuração em caso de pedido de ajuda no fórum (a pedido).
* Os equipamentos invisíveis são adicionados ao Homebridge desde que "Enviar para Homebridge" esteja marcado.
* Temporização dos cursores das luzes, dos estores e dos volumes; senão todos os valores são enviados para o Jeedom. Agora só o são quando o cursor na Casa não se mexe há 500 ms.
* Tipo genérico oficial Sabotagem suportado (binário).
* Possibilidade de personalizar os estados das portas de garagem (Aberta (255), A abrir (254), Parada (253), A fechar (252), Fechada (0)) com outros valores.
* Os tipos específicos do Homebridge: tenho agora a possibilidade de criar tipos específicos para o Homebridge; não fazem parte do core (como os tipos genéricos), mas completam-nos. É, no entanto, preciso defini-los manualmente no plugin (os tipos genéricos continuam a ser os principais, estes tipos são um acréscimo para os tipos genéricos que não existem).
* Novos tipos específicos do Homebridge:
    * Estado Defeituoso (binário: 0:não/ 1:sim -> pode ser associado a um binário que represente, por exemplo, um nó morto no Z-Wave).
    * Estado Ativo (binário: 0:não/ 1:sim -> pode ser associado ao estado "online" de uma Xiaomi Yeelight, por exemplo).
* Colunas: deverá funcionar automaticamente com o plugin Sonos, por exemplo (a testar); os tipos são:
    * Info/Caixa de som Ativar Mudo (binário)
    * Info/Caixa de som Volume (percentagem)
    * Action/Caixa de som Ativar Mudo
    * Action/Caixa de som Desativar Mudo
    * Action/Caixa de som Trocar Mudo (ou Toggle ou Mute/Unmute, ambas as escolhas são possíveis separadamente)
    * Action/Caixa de som Volume (tipicamente um cursor)

>Info/Caixa de som Ativar Mudo é obrigatório; é estranho, mas é uma exigência do HomeKit.

v1.2.1
--------
* Bugfix: sensores de Janelas
* Bugfix: estores Somfy
* Bugfix: consumo elétrico que falha em componentes Z-Wave
* Bugfix: estado de carga para dispositivos com bateria

v1.2.0
-------
* Versão estável

v1.1.4
----
* Bugfix: unregister Accessories se houver um erro
* Atualização do Homebridge e do HAP-NodeJS
* Bugfix: Temperature isNaN -> 0
* pré-suporte de Sabotagem
* Bugfix: impedir que um valor Null ou Undefined seja enviado para o HomeKit
    
v1.1.2
----
* Suporte básico de alarme: é precisa uma configuração no plugin para associar os modos NOITE, AUSENTE, PRESENTE a ALARM_SET_MODE do Jeedom
    
v1.1.1
--------
* Bugfix: restauração dos valores em cache no reinício
* Bugfix: limites dos valores do detetor de luz

v1.1.0
--------
* Suporte das Plataformas Homebridge em modo perito (Câmaras, outros...)
* Documentação do código
* Congelamento das funcionalidades, depuração a fazer em vista de uma versão estável

v1.0.27
---------
* Simplificada a adição/remoção de serviços
* Começada a resolução dos problemas de LightBulbs, mas não terminada

v1.0.26
----------
* Gestão da percentagem de bateria através do tipo genérico "BATTERY"
* Se < 20%, ativa-se um flag "LowBattery" no HomeKit para mostrar na Casa/Eve/...
* Gestão de "a carregar" definida como "não recarregável" por enquanto, porque é preciso ver como se gere isso no Jeedom

v1.0.25
--------
* Limpeza e simplificação do código
* Melhor gestão dos serviços em caso de alteração dos mesmos (alteração dos tipos genéricos)

v1.0.24
----------
* Otimização (os ciclos são interrompidos quando se encontra o elemento, mais rápido em grandes instalações)

v1.0.23
--------
* se um estore estiver aberto a 95%, mostrar 100% na Casa (desgaste mecânico, recalibração)

v1.0.22
--------
* Preparação das Campainhas em previsão do suporte no HomeKit pela Apple

v1.0.21
----------
* Corrigida a gestão das Fechaduras, funcionam
*!!! se usar um iPad como hub HomeKit, lembre-se de desativar a Siri para evitar que alguém grite "Siri, abre a porta da entrada" pela caixa do correio (já aconteceu!) !!!*

v1.0.20
-------
* Registos mais claros e mais detalhados na criação das Characteristics

v1.0.19
---------
* Suporte para as portas de garagem/barreiras. Usar apenas BARRIER_STATE ou GARAGE_STATE (mesmo tratamento, estados 255,254,253,252,0) e GB_TOGGLE

v1.0.18
--------
* Combinados os tipos OPENING e OPENING_WINDOW porque são um mesmo tipo no Homebridge.
* Adicionados o Model (nome do tipo do eqLogic) e o Serial Number (id do objeto + id lógico) no Homebridge.

v1.0.17
--------
* O nível de depuração do plugin App Mobile é tido em conta (é preciso guardar o nível e reiniciar o daemon)
* Simplificação do código (retiradas coisas inúteis como a criação de um servidor http)

v1.0.16
--------
* ativação de um modo debug na plataforma, que ficará ligado ao estado do plugin.
* Mensagens do registo em francês, mais informação, mais clareza e mais detalhes para o ajudar ainda melhor em caso de problema.
* Alteração dos parâmetros de composição dos UUID: apenas o id Jeedom e o nome do dispositivo (antes a divisão do Jeedom era tida em conta).

>Isto significa que, ao instalar esta versão, os seus dispositivos na Casa vão desaparecer e reaparecer na divisão predefinida (e estragar as suas cenas e automatizações).

    * Ponto positivo: agora pode mudar os dispositivos de divisão no Jeedom sem os perder na Casa. Infelizmente, não mudam na Casa (não implementado no Homebridge).
    * por enquanto mantive o nome do dispositivo no identificador, porque mudar o nome de um dispositivo no Jeedom estragaria tudo na Casa (por enquanto) de qualquer forma.
* Alteração do intervalo de long polling para otimizar os sistemas com menos mudanças de estado.
* Alteração do modelo de funcionamento. Agora obtém-se o estado dos dispositivos no arranque do plugin e atualiza-se em tempo real a cada mudança no Jeedom ou na Casa. Menos pedidos à API do Jeedom, tempos de resposta mais curtos na Casa.
* Adicionada uma limpeza no fim da adição ao Homebridge dos dispositivos presentes no Jeedom: tudo o que não foi adicionado/alterado é eliminado do Homebridge (se tornou invisível um dispositivo ou o eliminou no Jeedom, por exemplo).
* Removido o botão Regenerar o ficheiro de configuração: já não é preciso; ao guardar a configuração, o ficheiro é regenerado automaticamente e o daemon reiniciado.
* Removido o botão Apagar a cache: já não é preciso, a eliminação individual dos dispositivos é gerida.

>Se, apesar de tudo, tiver um problema com um dispositivo: desmarque "Enviar para Homebridge" | reinicie o daemon | volte a marcar "Enviar para Homebridge" | reinicie o daemon: será recriado de forma limpa (e na divisão predefinida da Casa).

* Adicionados avisos e mensagens de atenção quando se aproxima do número fatídico de 100 acessórios enviados para o Homebridge (o HomeKit não suporta mais de 100 acessórios).
* No arranque do daemon, verifica-se se avahi-daemon e dbus estão a funcionar; se não, são iniciados.
* Na instalação das dependências, avahi-daemon e dbus passam a enabled se não o estiverem.
* Correções diversas, simplificações e otimizações.
    

